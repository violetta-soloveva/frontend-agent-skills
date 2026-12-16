---
name: review-unit-test-frontend
description: Review the tests in a PR (or in files you name) for missing and lost coverage, tests that prove nothing, tests you don't need, misleading names and repeated setup, then add the comments you pick to your pending review.
disable-model-invocation: true
argument-hint: "[PR link, number or test files]"
---

# Test review

Review the tests in the PR the user names, in the current branch's PR if they name nothing, or in the files they name. The leading question is **would these tests catch the bug that matters, and is each one worth keeping**.

This is a review: it reports, and leaves tests, shared setup and source as they are. The review goes in chat only: never post it, or a summary of it, to the PR. Add only the comments the user picks, and only when they ask.

The testing rules live in the `add-unit-test-frontend` skill, which installs with this one. Load it, read its steps 1–7 first and use them as the standard. The project's own test docs win where they disagree.

## 1. Gather

- For a PR: `gh pr view` for description, base and head SHA, and existing comments; `gh pr checks` for CI. `git fetch` the head and read with `git show <head>:<path>`, so the user's checkout stays on its branch.
- Map the test setup at the **PR head** (step 1 of `add-unit-test-frontend`): test docs, shared test folder, global mocks. Where the docs name reference tests, compare against those.
- Read every changed test file in full, **and the source it covers**, including changed source files with no test change.
- If the project's rules ask for something the project doesn't have (a missing render helper, a library that isn't installed), say so once in the report instead of on each test.
- If the user already reviewed this PR, read only the commits since, and check whether each earlier comment was addressed.

Done when you can say, for every behavior the PR changed, which test covers it or that none does.

## 2. Review

Go through every lens, in this order. Each finding needs its **proof**.

| Lens | Look for | Proof |
|---|---|---|
| **Missing cases** | Changed defaults, empty values (`null`, `''`, `[]`), error paths and branches with no test. Only what step 2 of `add-unit-test-frontend` rates worth testing | Name the input and the wrong result no test would catch, and write the missing test's name |
| **Lost coverage** | Cases removed, merged into `it.each` or weakened (`toEqual` → `toBeDefined`) while the behavior still exists | List removed cases from the base and what covers each one now |
| **Proves nothing** | Passes when the rule is broken; tests code production doesn't use; mocks the thing under test; asserts props of a mocked child | See below |
| **Bypasses the user** | Sets form or store state directly where a user would click or type, so the real wiring is never exercised | Quote the shortcut and name the control it skips |
| **Not needed** | 1:1 mappers, trivial renders, library behavior, the same rule proven at several levels | Name the test that already covers it, or why it can't break |
| **Misleading names** | A name that promises what the test doesn't set up or assert; business words on a generic hook, or code words on a user flow | Quote the name and what the test does |
| **Repeated setup** | A factory, wrapper, stub or mock this PR adds that the shared folder or global mocks already have, or that another test file also has | `git grep` at the head shows the other copy |

To prove that a suspicious test **proves nothing**, read the assertion against the source first. When reading can't settle it, break the rule in the source in a throwaway worktree and run that one test: it should fail. Tell the user before a slow dependency install, and remove the worktree afterwards.

## 3. Verify and cut

Re-check each finding and try to disprove it. Search for coverage in other test files before calling a case missing or lost. Drop what lint or CI already reports, what is pure taste, and what is already in a comment on the PR.

Keep the 5–10 findings that matter most, and say how many smaller ones you left out.

## 4. Report in chat

- One line first: do the tests protect what this PR changes, and what matters most.
- A numbered list in lens order. Each item: `file:line` on the PR head, what is wrong, and the comment draft. Put a missing case on the source line it should cover.
- **Possible bugs in the source** noticed on the way, as questions.
- Problems in tests the PR didn't write go in a separate **Older tests** list.
- One line for anything you couldn't verify.

Then ask which numbers to add as pending comments, or which to fix when there is no PR.

### Comment drafts

Polite, one or two short, human sentences, plain words, no period at the end of the comment. No headings, no severity labels, no "Nit:" prefix. Match the wording to how sure you are: a clear fix can be direct, anything you are unsure about is a question, because the author may know a reason you don't. Examples for tests:

- Lost coverage: "We lost coverage for canceled, deleted and split meetings. Was it intended?"
- Not needed: "Do we need tests for this one? It's a very simple mapper, so I doubt they bring much value. What do you think?"
- Missing cases: "How about we add a test for this case as well? 'should hide a read-only filter when it has no value'"
- Repeated setup: "We already have this mock in the global ones, doesn't it work here?"
- Name: "The hook is generic, but the test names talk about unsaved changes. Maybe 'should ask for confirmation when leaving the page while blocked'?"

## 5. Add the picked comments

When the user picks, follow [PENDING-COMMENTS.md](PENDING-COMMENTS.md). Leave the review body empty unless the user asks for text there.
