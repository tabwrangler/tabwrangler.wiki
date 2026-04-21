## Executive Summary

This proposal consolidates Tab Wrangler's tab management logic into a unified **"Tab Rules"** framework. Instead of scattered settings (whitelist, audio lock, group lock, timeout), users would configure rules that determine when and how tabs are managed.

The goal is to enable powerful customization while maintaining a simple default experience.

---

## Motivation

### Current Pain Points

1. **Fragmented settings** - Lock conditions are spread across multiple toggles and a whitelist
2. **No per-site timeouts** - All tabs share one global timeout (#358)
3. **Static behavior** - Timeout doesn't adapt to browsing patterns (#278)
4. **No scheduling** - Can't pause on weekends or outside work hours (#533)
5. **No close prioritization** - Can't mark "disposable" tabs to close first (#469)
6. **Limited matching** - Only URL patterns, no title matching (#351)

### Vision

A rules engine where:
- Each rule defines **conditions** (when it applies) and **actions** (what to do)
- Rules are evaluated in **deterministic order**
- Users can understand: "This tab was closed because of Rule X"
- Good defaults make it easy to start; full power available when needed

---

## Related Issues & Feature Requests

| Issue | Request | How Rules Address It |
|-------|---------|---------------------|
| #87 | Lock specific sites, close everything else | Lock rules for specific sites + catch-all close rule |
| #220 | Regex filter + delete without saving | Regex in `when` conditions + `save_to_corral: false` modifier |
| #221 | Limit tabs per auto-lock pattern | `max_matching` modifier on rules |
| #255 | Custom timers for certain URLs | Each rule has its own `timeout` |
| #278 | Tab pressure / dynamic timeouts | Rule set with `tabs.count` condition |
| #303 | Blocklist mode (only close specific sites) | Catch-all `lock` rule at bottom inverts behavior |
| #351 | Match by title pattern | Title as matchable condition |
| #358 | Unified rules framework | Core proposal |
| #469 | Close priority list | Deferred - use different timeouts instead |
| #533 | Auto-freeze on weekends | Rule set with `time.dayOfWeek` condition |

---

## Design Space

### 1. Rule Structure

A rule consists of:

```
RULE: <name>
  WHEN: <conditions>
  THEN: <action>
  WITH: <modifiers>
```

**Example rules:**

```yaml
# Lock GitHub tabs
- name: "Lock GitHub"
  when:
    url.hostname: "github.com"
  then: lock

# Close search tabs quickly
- name: "Disposable searches"
  when:
    url.hostname:
      - "google.com"
      - "duckduckgo.com"
    url.path.startsWith: "/search"
  then: close
  timeout: 10 minutes  # Short timeout = closes sooner

# Keep documentation longer
- name: "Documentation"
  when:
    url.hostname.matches: "docs.*"
  then: close
  timeout: 4 hours  # Long timeout = stays open longer

# Default behavior
- name: "All other tabs"
  when: always
  then: close
  timeout: 30 minutes
```

### 2. Rule Evaluation Model

**Decision: First-Match Wins**

Rules are evaluated top-to-bottom. The first rule that matches determines the outcome. Evaluation stops.

```
Rules (in order):
  1. Lock audio tabs
  2. Lock github.com
  3. Close searches after 10min
  4. Close after 30min (default)

Tab: github.com/search (not playing audio)
  → Rule 1: no match
  → Rule 2: MATCH → Lock (stop)
```

**Why first-match?**
- Simple mental model familiar from email filters, firewalls, IFTTT
- Predictable - order is explicit and visible in the UI
- No ambiguity about "which rule won" - easy to debug
- No conflict resolution needed (lock vs. close is decided by whichever comes first)
- Easy to explain in a tooltip

**Rejected alternatives:**
- *Most-specific wins*: "Most specific" is ambiguous and hard to communicate
- *Priority numbers*: Extra configuration burden, priority inflation over time
- *All rules apply*: Conflict resolution is complex and surprising

**UX requirements:**
- Drag-and-drop rule reordering (order matters!)
- Visual indication of which rule matched each tab
- "Test a URL" feature to preview which rule would match
- Consider warning if a broad rule might shadow more specific ones below it

### 3. Conditions

#### Tab Properties

| Property | Type | Example |
|----------|------|---------|
| `url` | string/pattern/regex | `"*://github.com/*"` or `"/^https://.*\\.google\\.com/search/"` |
| `url.hostname` | string/pattern | `"github.com"` |
| `url.path` | string/pattern | `"/search*"` |
| `title` | string/pattern/regex | `"*- YouTube"` or `"/Meeting.*\\|.*Teams/"` |
| `pinned` | boolean | `true` |
| `audible` | boolean | `true` (playing audio) |
| `groupId` | boolean/number/name | `true` (in any group), `"Research"` (by name), `42` (by ID) |

> **Implementation note (`groupId`):** Chrome represents "not in a group" using the constant `chrome.tabGroups.TAB_GROUP_ID_NONE` (value: `-1`; [docs](https://developer.chrome.com/docs/extensions/reference/api/tabGroups#property-TAB_GROUP_ID_NONE)). So `groupId: true` maps to `tab.groupId !== chrome.tabGroups.TAB_GROUP_ID_NONE` and `groupId: false` maps to `tab.groupId === chrome.tabGroups.TAB_GROUP_ID_NONE`. Use the named constant in code, never the raw `-1`.

**Pattern matching:**
- Simple wildcards: `*` matches any characters (e.g., `"*.google.com"`)
- Regex: Wrap in `/` for full regex support (e.g., `"/^https://.*\\.google\\.com/search/"`)
- Exact match: Plain string with no wildcards

#### Global Context

| Property | Type | Example |
|----------|------|---------|
| `tabs.count` | number | `> 50` |
| `tabs.countInWindow` | number | `> 20` |
| `time.dayOfWeek` | enum | `in [Mon, Tue, Wed, Thu, Fri]` |
| `time.hour` | number | `between 9 and 17` |

#### Compound Conditions

```yaml
# AND (all must match)
when:
  url.hostname: "slack.com"
  audible: false

# OR (any can match)
when:
  any:
    - url.hostname: "mail.google.com"
    - url.hostname: "outlook.office.com"
```

### 4. Actions

| Action | Description |
|--------|-------------|
| `lock` | Never close this tab |
| `close` | Close after timeout (or immediately if timeout: 0) |

Each rule also has an **`enabled`** flag (default: `true`). Disabled rules are skipped during evaluation, as if they didn't exist. This lets users temporarily suspend a rule without deleting it.


### 5. Action Modifiers

| Modifier | Applies To | Description |
|----------|------------|-------------|
| `timeout` | `close` | How long to wait before closing |
| `save_to_corral` | `close` | Whether to save to corral (default: `true`). Set to `false` to delete without saving. |
| `max_matching` | `lock`, `close` | Only apply this rule to up to N matching tabs. Additional matches fall through to subsequent rules. For `lock`, keeps most recently active tabs; for `close`, closes oldest inactive first. |

---

## Rule Sets (#278, #533)

### Concept

Instead of separate "tab pressure" and "schedule" features, Tab Wrangler uses **rule sets** - groups of rules that activate based on conditions. This provides a unified model for:

- **Tab pressure** (#278): A rule set that activates when tab count is high
- **Weekend mode** (#533): A rule set that activates on weekends
- **Work hours**: A rule set that activates during business hours
- **Any custom scenario**: Users define their own conditions

### Structure

```yaml
rule_sets:
  - name: "High tab pressure"
    condition: tabs.count > 50
    min_tabs: 3  # More aggressive - keep fewer tabs
    rules:
      - name: "Close searches quickly"
        when: { url.path.startsWith: "/search" }
        then: close
        timeout: 5 minutes

      - name: "All other tabs"
        when: always
        then: close
        timeout: 15 minutes

  - name: "Weekend"
    condition: time.dayOfWeek in [Sat, Sun]
    min_tabs: 5
    rules:
      - name: "Lock everything"
        when: always
        then: lock

  - name: "Normal"
    condition: always  # Default fallback
    min_tabs: 5  # Keep at least 5 tabs open
    rules:
      - name: "Lock pinned"
        when: { pinned: true }
        then: lock

      - name: "Lock audio"
        when: { audible: true }
        then: lock

      - name: "All other tabs"
        when: always
        then: close
        timeout: 30 minutes
```

### Rule Set Properties

| Property | Required | Description |
|----------|----------|-------------|
| `name` | Yes | Display name for the rule set |
| `enabled` | No | Whether this rule set participates in evaluation. Default: `true`. Disabled rule sets are skipped entirely. |
| `condition` | Yes | When this rule set is active (e.g., `always`, `tabs.count > 50`) |
| `min_tabs` | No | Minimum tabs to keep open (won't close below this). Default: 1 |
| `rules` | Yes | List of rules to evaluate when this set is active |

### Evaluation

1. **Rule sets** are checked top-to-bottom
2. **First rule set** whose condition matches becomes active
3. **Rules within** that set are checked top-to-bottom (first-match)

This is consistent: first-match at both levels.

### Rule Set Conditions

| Condition | Example | Use Case |
|-----------|---------|----------|
| `tabs.count` | `> 50` | Tab pressure |
| `tabs.countInWindow` | `> 30` | Per-window pressure |
| `time.dayOfWeek` | `in [Sat, Sun]` | Weekend mode |
| `time.hour` | `between 9 and 17` | Work hours |
| `always` | (no condition) | Default fallback |

### What This Replaces

| Original Concept | Now Expressed As |
|------------------|------------------|
| Tab pressure curve | Rule set with `tabs.count > X` condition, with shorter timeouts |
| Global schedule | Rule set with time condition (e.g., weekend rule set that locks everything) |
| "Research mode" | Rule set user can manually activate, or auto-trigger on rapid tab opening |

### Benefits

- **One unified concept** instead of three separate features
- **Composable**: same mechanism handles pressure, time, and future conditions
- **Understandable**: "When X is true, use these rules"
- **Extensible**: easy to add new condition types later

### Known Limitation: Combining Independent Conditions

Because only one rule set is active at a time, scenarios that combine two independent conditions — such as "high pressure on weekdays" vs. "high pressure on weekends" — require duplicating rules across separate rule sets. For most users this is rare: rule sets are configured infrequently and the number of combinations stays small. If duplication becomes a real pain point, compound rule set conditions (e.g. `tabs.count > 50 AND time.dayOfWeek in [Mon-Fri]`) are the natural path forward, but are not in scope for v1.

---

## Deferred: Close Priority (#469)

> **Status**: Removed from v1 scope. May revisit if needed.

Issue #469 requested closing certain tabs (like searches) before others. This concept is deferred because:

1. **Conceptually complex** to explain the difference between rule order and close priority
2. **Timeouts achieve similar results** - give "disposable" tabs shorter timeouts
3. **Simpler v1** - can add later if users request it

For now, tabs past their timeout close in order of oldest inactive first (current behavior).

---

## Evaluation Flow

```
Tab State
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│                 RULE SET SELECTION                       │
│     Check rule set conditions top-to-bottom              │
│     First matching rule set becomes active               │
│                                                          │
│     Example:                                             │
│       "High pressure" (tabs > 50)  → no match            │
│       "Weekend" (Sat/Sun)          → MATCH, use this     │
└─────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│                  RULE EVALUATION                         │
│     Within active rule set, check rules top-to-bottom    │
│     First matching rule determines action                │
│                                                          │
│     → action: lock | close                               │
│     → timeout: duration (if close)                       │
└─────────────────────────────────────────────────────────┘
    │ action = close, timeout elapsed
    ▼
┌─────────────────────────────────────────────────────────┐
│                    CLOSE TAB                             │
│     Tabs past timeout close oldest-inactive-first        │
└─────────────────────────────────────────────────────────┘
    │
    ▼
  Tab Closed
```

### Summary

1. **Select rule set** - First rule set whose condition matches
2. **Evaluate rules** - First rule within that set that matches the tab
3. **Close tabs** - Tabs past their timeout, oldest inactive first

---

## User Experience

### Rule Sets View

**Key UX elements:**
- Rule sets shown at top level with condition summary
- "ACTIVE" indicator shows which rule set is currently in use
- Toggle on each rule set enables/disables it without deleting it
- Drill down into a rule set to see/edit its rules
- Drag handles (↕) for reordering at both levels
- Icons indicate action (🔒 lock, ⏱️ close)

**Inactive warning — all rule sets disabled or deleted:**

When no rule set is enabled, a banner appears at the top of the rule sets view:

```
┌─────────────────────────────────────────────────────────┐
│  ⚠️  Tab Wrangler is inactive.                           │
│  No rule sets are enabled. Tabs will not be closed.     │
└─────────────────────────────────────────────────────────┘
```

**Inactive warning — active rule set has no enabled rules:**

When the active rule set exists but all its rules are disabled, a banner appears inside that rule set's view:

```
┌─────────────────────────────────────────────────────────┐
│  ⚠️  This rule set has no enabled rules.                 │
│  Tabs will not be closed or locked while it is active.  │
└─────────────────────────────────────────────────────────┘
```

### Default Rule Sets

New installations come with one pre-configured rule set that matches current Tab Wrangler behavior:

```yaml
# Default installation
rule_sets:
  - name: "Normal"
    condition: always
    min_tabs: 5
    rules:
      - name: "Lock pinned tabs"
        when: { pinned: true }
        then: lock

      - name: "Lock tabs playing audio"
        when: { audible: true }
        then: lock

      - name: "All other tabs"
        when: always
        then: close
        timeout: 20 minutes
```

Users who want tab pressure or weekend mode can add additional rule sets above "Normal".

**Restore defaults:**

"Restore Defaults" re-adds the default rule set(s). Options:
- **Append**: Add defaults to end of existing rule sets
- **Replace**: Delete all rule sets and start fresh with defaults

**Empty state:**
```
┌─────────────────────────────────────────────────────────┐
│  No rule sets configured. Tabs will not be               │
│  automatically closed or locked.                         │
│                                                          │
│  [+ Add Rule Set]              [Restore Defaults]        │
└─────────────────────────────────────────────────────────┘
```

### "All other tabs" Rule

Every rule set should end with an **"All other tabs"** rule (`when: always`) so that every tab has a defined outcome. Tabs that match no rule in the active rule set are left open with no countdown — which is almost never what the user wants.

**Guardrails:**
- When a new rule set is created, it is pre-populated with a default "All other tabs" rule at the bottom (action: close, timeout: 30 minutes). The user can edit or delete it.
- If the "All other tabs" rule is deleted, the rule list shows a prompt in its place:

```
┌────────────────────────────────────────────────────┐
│  Tabs not matched by any rule above will be left   │
│  open with no countdown.                           │
│                              [+ Add "All other tabs" rule] │
└────────────────────────────────────────────────────┘
```

- The button pre-fills the rule editor with `when: always, then: close, timeout: 30 minutes` — one click to add, still fully editable before saving.
- The rule is a normal rule internally; it receives no special treatment beyond being the default starting point.

---

## Migration Strategy

### Existing Settings → Rules

| Current Setting | Generated Rule |
|-----------------|----------------|
| Auto-lock pinned | `when: pinned → lock` |
| Auto-lock audible | `when: audible → lock` |
| Auto-lock grouped | `when: groupId: true → lock` |
| URL whitelist | `when: url matches X → lock` |
| Timeout: 30min | `when: always → close (30min)` |

### Migration Flow

1. **Detect existing settings** on upgrade
2. **Generate equivalent rules** automatically
3. **Show migration summary** to user explaining the new rules
4. **User can immediately edit** the generated rules if needed

### Backwards Compatibility

- Settings storage format changes
- Offer "export old settings" before migration
- No way to downgrade (rules → old format) - warn user

---

## Open Questions

### Decided

1. **Evaluation model**: ~~First-match wins vs. priority-based vs. all-rules-apply?~~ → **First-match wins**. Simple, predictable, matches existing mental models (email filters, firewalls). Other options add complexity without sufficient value, and would be hard to communicate in UI.

2. **Simple vs. Advanced mode**: ~~Two-tier UI with progressive disclosure?~~ → **One mode only**. No hidden "simple" mode. Rules are the primary interface. Reduces implementation complexity, forces cleaner UX design, and avoids the "can users switch back?" problem entirely.

3. **Default rules**: Fresh installs get a set of default rules pre-configured. These are regular rules (not special-cased internally) that users can edit or delete. The defaults should include an "All other tabs" rule at the bottom of each rule set.

4. **"No rule matches" behavior**: Tab Wrangler leaves the tab alone in two cases: (a) the user has deleted all rule sets, or (b) a tab does not match any rule within the active rule set. In both cases the tab stays open indefinitely and shows no countdown in the Lock Tab view. Rule sets are hard boundaries — there is no fall-through from one rule set to the next. This is intentional: each rule set fully owns the behavior of all tabs while it is active.

5. **Rule sets with conditions**: Tab pressure, scheduling, and other contextual behaviors are implemented as rule sets with conditions (e.g., `tabs.count > 50`, `time.dayOfWeek in [Sat, Sun]`). This unifies three concepts (pressure, schedule, rules) into one: rule sets. First matching rule set is used, then first matching rule within that set.

6. **Enabled/disabled toggles**: Both rule sets and individual rules have an `enabled` flag. Disabled rule sets are skipped during rule set selection; disabled rules are skipped during rule evaluation. It is valid for all rule sets or all rules to be disabled — Tab Wrangler simply does nothing. The UI surfaces this explicitly with a warning banner in both cases so the user is never silently unprotected without realizing it.

7. **Time granularity**: ~~Just day-of-week and hour, or more complex?~~ → **Day-of-week and hour for v1.** Covers all requested features (#533 weekend mode, work hours). Cron-like scheduling is speculative and not worth the UX cost.

8. **Rule condition complexity**: ~~Allow nested AND/OR within rules, or keep flat?~~ → **Flat AND + one-level OR for v1.** Multiple keys in `when` express AND; `any:` expresses OR. Deep nesting would require a tree editor UI with significant implementation cost and covers cases almost no user will need.

### Critical (must answer before implementation)

9. **Timer behavior on rule set switch**: ~~Should timers reset or evaluate immediately when a rule set changes?~~ → **Clamp, don't reset**. When a rule set switches and a tab's new matching rule has a different timeout, the tab's remaining time is clamped to the new timeout — but never extended beyond it. Formally: `timeRemaining = min(timeRemaining, newTimeout)`. This means:
   - Pressure increases (timeout shrinks): remaining time is capped at the shorter timeout. Tabs close sooner.
   - Pressure decreases (timeout grows): remaining time is unchanged, since it is already below the larger timeout. Tabs continue counting down from where they were — no timer laundering.
   - Example: tab has 50m remaining → pressure rule sets timeout to 10m → clamped to 10m. Pressure eases, timeout returns to 50m → tab has ~8m remaining → clamped to min(8, 50) = 8m (no change).

### Important (should answer before implementation)

10. **Tab count scope for rule set conditions**: Per-window (`tabs.countInWindow`) or global (`tabs.count`) or both?

---

## Appendix: Example Configurations

### Minimal Config (like current TW)

One rule set, simple rules:

```yaml
rule_sets:
  - name: "Normal"
    condition: always
    min_tabs: 5
    rules:
      - name: "Lock pinned"
        when: { pinned: true }
        then: lock

      - name: "Lock audible"
        when: { audible: true }
        then: lock

      - name: "All other tabs"
        when: always
        then: close
        timeout: 30 minutes
```

### Limit Tabs Per Pattern (#221)

Lock up to 5 GitHub tabs, close the rest:

```yaml
rule_sets:
  - name: "Normal"
    condition: always
    min_tabs: 5
    rules:
      - name: "Lock pinned"
        when: { pinned: true }
        then: lock

      # Lock up to 5 GitHub tabs
      - name: "Lock GitHub (limit 5)"
        when: { url.hostname: "github.com" }
        then: lock
        max_matching: 5  # 6th+ GitHub tab falls through

      # Close excess GitHub tabs (and everything else)
      - name: "All other tabs"
        when: always
        then: close
        timeout: 30 minutes
```

The `max_matching: 5` modifier means the lock rule only applies to up to 5 matching tabs. When there are more than 5 GitHub tabs:
- The 5 most recently active GitHub tabs remain locked
- The older GitHub tabs fall through to the close rule

This keeps your most relevant tabs while automatically cleaning up excess.

### Delete Without Saving (#220)

Close search tabs quickly and don't save them to the corral:

```yaml
rule_sets:
  - name: "Normal"
    condition: always
    min_tabs: 5
    rules:
      - name: "Lock pinned"
        when: { pinned: true }
        then: lock

      # Delete search tabs - don't save to corral
      - name: "Delete search tabs"
        when:
          url.matches: "/^https://(www\\.)?(google|bing|duckduckgo)\\.com/search/"
        then: close
        timeout: 2 minutes
        save_to_corral: false  # Just delete, don't save

      - name: "All other tabs"
        when: always
        then: close
        timeout: 30 minutes
```

The `save_to_corral: false` modifier causes tabs to be deleted without appearing in the corral. Useful for throwaway tabs like search results.

### Blocklist Mode (#303)

Only close specific distracting sites, leave everything else alone:

```yaml
rule_sets:
  - name: "Blocklist Mode"
    condition: always
    min_tabs: 1
    rules:
      # Sites to auto-close (the "blocklist")
      - name: "Close Gmail"
        when: { url.hostname: "mail.google.com" }
        then: close
        timeout: 5 minutes

      - name: "Close Reddit"
        when: { url.hostname: "reddit.com" }
        then: close
        timeout: 10 minutes

      - name: "Close Twitter"
        when: { url.hostname: "twitter.com" }
        then: close
        timeout: 10 minutes

      # Everything else - leave alone (this inverts default behavior)
      - name: "Lock everything else"
        when: always
        then: lock
```

The catch-all `lock` rule at the bottom inverts Tab Wrangler's default behavior. Only explicitly listed sites are closed.

### With Weekend Mode (#533)

Two rule sets - weekend prevents all closures:

```yaml
rule_sets:
  - name: "Weekend"
    condition: time.dayOfWeek in [Sat, Sun]
    min_tabs: 5
    rules:
      - name: "Lock everything"
        when: always
        then: lock

  - name: "Normal"
    condition: always
    min_tabs: 5
    rules:
      - name: "Lock pinned"
        when: { pinned: true }
        then: lock

      - name: "All other tabs"
        when: always
        then: close
        timeout: 30 minutes
```

### With Tab Pressure (#278)

High tab count triggers more aggressive cleanup:

```yaml
rule_sets:
  - name: "High Pressure"
    condition: tabs.count > 50
    min_tabs: 3  # More aggressive when overwhelmed
    rules:
      - name: "Lock pinned"
        when: { pinned: true }
        then: lock

      - name: "Close searches fast"
        when: { url.path.startsWith: "/search" }
        then: close
        timeout: 5 minutes

      - name: "All other tabs"
        when: always
        then: close
        timeout: 10 minutes

  - name: "Normal"
    condition: always
    min_tabs: 5
    rules:
      - name: "Lock pinned"
        when: { pinned: true }
        then: lock

      - name: "All other tabs"
        when: always
        then: close
        timeout: 30 minutes
```

### Power User Config

Multiple rule sets for different scenarios:

```yaml
rule_sets:
  # Extreme pressure - very aggressive
  - name: "Extreme Pressure"
    condition: tabs.count > 100
    min_tabs: 2  # Desperate times
    rules:
      - name: "Lock pinned only"
        when: { pinned: true }
        then: lock

      - name: "Close searches immediately"
        when: { url.path.startsWith: "/search" }
        then: close
        timeout: 2 minutes

      - name: "All other tabs"
        when: always
        then: close
        timeout: 5 minutes

  # High pressure - aggressive
  - name: "High Pressure"
    condition: tabs.count > 50
    min_tabs: 3
    rules:
      - name: "Lock pinned and audio"
        when:
          any:
            - { pinned: true }
            - { audible: true }
        then: lock

      - name: "Close searches"
        when: { url.path.startsWith: "/search" }
        then: close
        timeout: 5 minutes

      - name: "Close social"
        when:
          url.hostname:
            - "twitter.com"
            - "reddit.com"
        then: close
        timeout: 10 minutes

      - name: "All other tabs"
        when: always
        then: close
        timeout: 15 minutes

  # Weekend - relaxed
  - name: "Weekend"
    condition: time.dayOfWeek in [Sat, Sun]
    min_tabs: 5
    rules:
      - name: "Lock everything"
        when: always
        then: lock

  # Normal operation
  - name: "Normal"
    condition: always
    min_tabs: 5
    rules:
      - name: "Lock work apps"
        when:
          url.hostname:
            - "github.com"
            - "linear.app"
            - "figma.com"
        then: lock

      - name: "Lock pinned and audio"
        when:
          any:
            - { pinned: true }
            - { audible: true }
        then: lock

      - name: "Disposable searches (close quickly)"
        when: { url.path.startsWith: "/search" }
        then: close
        timeout: 10 minutes

      - name: "Documentation (keep longer)"
        when: { url.hostname.matches: "docs.*" }
        then: close
        timeout: 2 hours

      - name: "All other tabs"
        when: always
        then: close
        timeout: 45 minutes
```

---

## References

- [Discussion #358: Tab Rules Proposal](https://github.com/tabwrangler/tabwrangler/discussions/358)
- [Issue #87: Lock Specific Sites Only](https://github.com/tabwrangler/tabwrangler/issues/87)
- [Issue #220: Regex Filter + Delete Without Saving](https://github.com/tabwrangler/tabwrangler/issues/220)
- [Issue #221: Limit Tabs Per Pattern](https://github.com/tabwrangler/tabwrangler/issues/221)
- [Issue #255: Custom Timers for URLs](https://github.com/tabwrangler/tabwrangler/issues/255)
- [Issue #278: Tab Pressure](https://github.com/tabwrangler/tabwrangler/issues/278)
- [Issue #303: Blocklist Mode](https://github.com/tabwrangler/tabwrangler/issues/303)
- [Issue #533: Weekend Scheduling](https://github.com/tabwrangler/tabwrangler/issues/533)
- [Issue #469: Close Priority](https://github.com/tabwrangler/tabwrangler/issues/469)
- [Issue #351: Title Pattern Matching](https://github.com/tabwrangler/tabwrangler/issues/351)
- [IFTTT](https://ifttt.com/) - UX inspiration for condition/action model
