# Decisions

The main choices behind pin-mods: what was decided, when, and why. Dates come from the git log. Written on 2026-12-08 after the fact; where no reason was written down at the time, this file says "reason not recorded". From now on, a line is added the day a choice is made.

## 2026-10-09: three ways to pin, as mods for Claude Code

- **What:** one repository with three mods: `/pin` (a command), `pin-click` (a button under replies) and `pin-ask` (a checklist Claude pins when asked).
- **Why:** Claude's steps scrolled away while the chat went on (README). Codex had no safe place to draw above the prompt; Claude Code's mods do. Three versions were built the same day to see which one gets used.

## 2026-10-09: nothing leaves the session

- **What:** a pin lives in the session's memory (`$.state`); the mods write nothing to disk and import no networking library.
- **Why:** pinned text can be a whole reply. SECURITY.md treats any network use or storage outside the session as a problem to report.

## 2026-10-09: MIT licence

- **What:** MIT, declared in each manifest (0.1.1).
- **Why:** reason not recorded.

## 2026-10-09: a check that needs no login in CI, the full check on the maintainer's machine

- **What:** `scripts/check_repo.py` (manifests, versions, licence, marketplace) and a gitleaks scan run on GitHub. `scripts/check.sh` (`claude plugin validate` and `claude plugin test`) runs only locally.
- **Why:** the `claude` CLI needs a signed-in account, which CI does not have.

## 2026-10-13: a table followed by a call to action counts as steps

- **What:** the Pin button also shows under a reply whose plan is a table, when the reply ends with a call to action.
- **Why:** the button was missing under such a reply (README).

## 2026-10-21: one pin plugin instead of two (pin 0.2.0)

- **What:** `pin-click` merged into `pin`; `pin-click` removed from the marketplace.
- **Why:** two plugins drew two different bands, and a user could not tell which to use; `/pin` could only reach the last reply (CHANGELOG).

## 2026-10-21: the Steps shelf is the source of truth (pin 0.3.0, 0.4.0)

- **What:** ticks in the band, a "➕ Shelf" button, and `pin_from_shelf` so a pin can follow a shelf entry. The pin never reads the shelf itself.
- **Why:** the shelf needs the person's sign-in, which a mod does not have, so Claude refreshes the pin (CHANGELOG).
