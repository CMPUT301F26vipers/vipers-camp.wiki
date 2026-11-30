# Project Part 3: Feedback Review

Our TA's feedback on Project Part 3, the half-way checkpoint (**10/10, Excellent**), and what we did about it for Part 4.

### Contents
- [Summary of the feedback](#summary-of-the-feedback)
- [What we changed](#what-we-changed)
- [What we kept doing](#what-we-kept-doing)

---

## Summary of the feedback

| Area | Result | Main comments |
|---|---|---|
| 1. Addressing the Part 2 feedback | All requirements met | Every point from Part 2 has its own section on [[Part 2 Feedback Review\|Part-2:-Feedback-Review]] with how we addressed it |
| 2. Backlog: half-way checkpoint | All requirements met | Every half-way issue was closed, and they make up about half of the user stories |
| 3. Codebase conventions | Met | Files are consistent, follow the same patterns, and are well documented and organized |
| 4. Codebase tests | All requirements met | Unit tests for the main components and intent tests for every main screen flow |
| 5. Code comments | All requirements met | "Very comprehensive code commenting. Above and beyond." KDoc on the model classes and their public methods |
| 6. UML class diagram | 2 of 3 met | Matches the app and is on the wiki, but **is not legible or well organized**: the arrows are messy and there are too many classes |
| 7. CRC cards and storyboards | Met | Updated to match the app at the checkpoint |
| 8. Sprint planning and team meetings | All requirements met | Minutes for each planning meeting; planned vs. done for the team and each member, with notes on missed work and how to avoid it |
| 9. Collaboration and tool use | All requirements met | "Above and beyond": reviewers genuinely challenge the authors, and authors take the feedback on. "Your PR histories are A1." |
| 10. Demo | All requirements met | Working Firestore database, every closed half-way issue could be shown, and every member took part |

---

## What we changed

### 1. Make the UML diagram legible
> *Feedback:* the relationships (arrows) between the classes are messy and hard to follow, and the diagram is largely illegible. Reduce unnecessary classes, use an editor such as draw.io or Figma so the arrows don't jump all over the diagram, and try different sizes so it renders legibly inside GitHub.

**Status: in progress (final UML, Huan).** What we are doing for the final diagrams:
- Leave out small helper and result classes that don't add anything to the design, and keep each diagram to one part of the app.
- Lay the diagrams out so the arrows don't cross the whole page, and check that each one is readable at the size GitHub shows it.
- Replace the diagrams on [[UML Class Diagrams|Part-3:-UML-Class-Diagrams]] with the final ones.

### 2. Use one interface for the repositories
> *Tip:* if several repository classes have the same relationship with another class and only differ in the data they access, use a common interface in the UML instead of every repository.

**Status: in progress (final UML).** Our controllers already depend on repository interfaces (e.g. `ProfileRepository`, `CampsiteRepository`), each with a Firestore and a fake version. The final diagram will show the controllers pointing to the repositories as one group, instead of an arrow from every controller to every repository and its two versions.

### 3. Add multiplicities
> *Feedback:* include multiplicities in relationships where needed.

**Status: in progress (final UML).** The final model diagram will show multiplicities, e.g. one `Campsite` has many `Lottery`s, one `Lottery` has many `LotteryEntry`s, and one `UserProfile` has many `Reservation`s.

### 4. Update the README
> *Feedback:* the README should describe the app, have a table with each member's name and CCID, and list any references or sources we used.

**Done** in [#178](https://github.com/CMPUT301F26vipers/vipers-camp/pull/178). `README.md` now has:
- a description of Vipers Camp and what entrants, owners and admins can do
- a table with each member's name, CCID and GitHub username
- the references we used: the Android, Jetpack Compose and Firestore docs, WorkManager, ZXing, the Google code scanner, and the course lab materials

---

## What we kept doing
- **Code comments:** every file still starts with a header (purpose and known issues), and public classes and methods have KDoc.
- **Reviews:** every pull request is reviewed against its issue's acceptance criteria, the mockups and the CRC cards, and authors answer each review comment before merging.
- **Tests:** each story comes with unit tests and intent tests, and CI runs the unit and intent tests on every pull request.
- **Sprint records:** see [[Part 4 Weekly Breakdown|Part-4:-Weekly-Breakdown]] for what was planned and done each week of Part 4.
