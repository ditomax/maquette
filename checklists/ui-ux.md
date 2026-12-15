# UI/UX — Checklist (maquette)

**Version 1**

**The maquette is where the flow is shaped: keep every slice short, every state visible and every screen usable without a mouse — then the demo convinces and build inherits a lean flow.**

Companion to `RULES.md`. The light form of build's `checklists/ui-ux.md` (build is its reference): no full WCAG audit, no CI checks, no link to an error-handling matrix — those are build's. Used by plan-board (§3), design-3 (§2) and harden (§2); a maquette without a screen (a script, a report) skips it.

---

## 1. Words

| Term | Meaning | Example |
| --- | --- | --- |
| flow | the path through a slice: step → step → result | open the list → pick a product → see the comparison |
| step | one thing the viewer must do: a click, a choice, a typed field, a page change | three steps to the comparison |
| step ceiling | the maximum number of steps a slice's flow may take — written into its flow line | "(≤ 3 steps)" |
| primary action | the one thing a screen exists for; at most one per screen | "Compare" |

## 2. Efficiency — six questions per slice flow

| Principle | Ask |
| --- | --- |
| Step minimisation | which step can go or be merged; is anything typed twice? |
| Progressive disclosure | what does this step need — what is a rare option that can wait behind one control? |
| Smart defaults | what can be preselected or suggested from context instead of typed? |
| Fitts's law | is the primary action large, clear and where the eye already is? |
| Hick's law | how many choices does one screen offer at once — would grouping or a search do better? |
| Error prevention | can the wrong input be made impossible (format shown, choices instead of free text)? |

An answer that changes the flow changes the slice's flow line or adds a `cU` row; an answer that is a wish for later goes to §7 out of scope.

## 3. States — per slice, shown or out of scope

loading · empty · error · success (visible feedback after every action that changes something). plan-board asks them as edge cases (P4); harden checks the ones the plan says are shown.

## 4. Three accessibility basics

1. **Contrast** — text readable against its background (aim ≥ 4.5:1; no light grey on white).
2. **Real labels** — every input has a visible label; a placeholder is an example, not a label.
3. **Keyboard** — every step of every slice can be done with Tab, Enter and Space, with visible focus.

They cost minutes in the maquette and save rework in build. Full WCAG 2.2 AA is build's job (its `checklists/ui-ux.md` §5).

## 5. Short UX audit (harden)

Walk every slice flow in the running prototype. One finding per row in the harden findings table, principle named in the finding:

- the flow takes more steps than its ceiling;
- a screen has no clear primary action, or two;
- a state the plan says is shown is missing (empty, error, loading, feedback);
- one of the three basics fails.

A finding fixed in harden is fixed; one left open gets the decision `leave → cU-new`, and the brief takes it over as a `cU` candidate (Origin: harden) — build receives it without a contract change.

## 6. Pitfalls

| Don't | Do instead |
| --- | --- |
| "Intuitive" as a slice acceptance | a step ceiling in the flow line |
| Three design variants that differ only in colour | they differ in layout, density and flow (design-3 anti-convergence rule) |
| Polish accessibility to AA in a demo | the three basics; AA goes to build |
| Hide a missing state in the demo script | show it or put it in §7 out of scope |
