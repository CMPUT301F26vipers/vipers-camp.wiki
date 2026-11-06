# Project Part 2: Feedback Review

Our TA's feedback on Project Part 2 (**5/5, Excellent**) and what we did about it for Part 3.

### Contents
- [Summary of the feedback](#summary-of-the-feedback)
- [What we changed](#what-we-changed)
- [What we kept doing](#what-we-kept-doing)

---

## Summary of the feedback

| Area | Result | Main comments |
|---|---|---|
| 1. Product Backlog | All requirements met | Every story has points, risk and acceptance criteria, and there's a half-way milestone. The Kanban board and labels help. **Suggestion:** set issue relationships (blocked by / blocking, parent / child). |
| 2. UI Mockups and Storyboards | All requirements met | Mockups, dialogs and sequences are clear, well commented and well organized |
| 3. Object-Oriented Analysis | All requirements met | CRC cards are split into model, data, controller and view layers, with a contents section and a card-to-mockup map |
| 4. Tool use | Met | Regular and consistent use of GitHub by everyone |

---

## What we changed

### 1. Missing CRC cards for ProfileController and AdminController
> *Feedback:* the contents list mentions ProfileController and AdminController, but neither has a card.

**What we did:** both classes are part of our half-way checkpoint (`ui/profile/ProfileController.kt` and `ui/admin/AdminController.kt`), so we kept them and added their cards to [[Part 2 CRC Cards|Part-2:-CRC-Cards]]:
- [ProfileController](Part-2:-CRC-Cards#profilecontroller): loading, checking, creating and saving the user's profile, the notification setting, the photo and deleting the profile.
- [AdminController](Part-2:-CRC-Cards#admincontroller): the admin browse screens for campsites, profiles, images and logs, and removing them.

Every link in the CRC contents now points to a card.

### 2. Keep acceptance criteria up to date
> *Feedback:* update the acceptance criteria as the project changes, so we don't build an out-of-date solution.

**What we did:**
- Every pull request says which issue it closes (`Closes #N`). The reviewer checks the code against that issue's acceptance criteria before approving.
- When we decided something during the build that changes a story, we updated the issue or noted it in the PR. For example, all of a draw's "You won" and "Not selected" notices are now sent by `NotificationService` (#16, #51), and the waiting list for owners got its own screen (#28).
- Shared rules that several stories depend on (money in cents, soft delete, how names are looked up, notification IDs) live in `doc/data-model.md` in the repo, so every story uses the same, current version.

### 3. Issue relationships (suggestion)
> *Feedback:* consider setting blocked by / blocking, or parent / child, relationships between issues.

**What we did:** at Team Meeting 4 we decided the order to build features in, building shared pieces (models, repositories, navigation) first. We have now also set GitHub "blocked by" links on the remaining stories, so the order shows on each issue. For example, 02.05.01b ([#21](https://github.com/CMPUT301F26vipers/vipers-camp/issues/21)) is blocked by the draw ([#20](https://github.com/CMPUT301F26vipers/vipers-camp/issues/20)), and 01.06.01 ([#64](https://github.com/CMPUT301F26vipers/vipers-camp/issues/64)) and 01.07.01 ([#66](https://github.com/CMPUT301F26vipers/vipers-camp/issues/66)) are blocked by Reserve Chosen Nights ([#70](https://github.com/CMPUT301F26vipers/vipers-camp/issues/70)).

---

## What we kept doing
- **Backlog:** every story still has points, risk, acceptance criteria and labels, and the *Halfway Checkpoint* milestone tracks the stories for Part 3.
- **Small stories:** we kept the split stories (for example, the draw and the notices it sends), which made each one easier to test.
- **Using the docs:** PR reviews check the mockup screen code (E01–E21, O01–O16, A00–A09) and the CRC card for the classes they touch.
- **GitHub:** all work goes through issues, branches and reviewed pull requests.
