# Project Part 3: Weekly Breakdown

What the team, and each member, did in each week of Project Part 3 (the half-way checkpoint, due 2026-11-06).

### Contents
- [Overview](#overview)
- [Week 1 (Oct 20 – 26): Planning](#week-1-oct-20--26-planning)
- [Week 2 (Oct 27 – Nov 2): Project Setup](#week-2-oct-27--nov-2-project-setup)
- [Week 3 (Nov 3 – 6): Building the Stories](#week-3-nov-3--6-building-the-stories)
- [Missed work and what we learned](#missed-work-and-what-we-learned)
- [At the checkpoint](#at-the-checkpoint)

---

## Overview

| Week | Dates | Goal | Meeting | Result |
|---|---|---|---|---|
| 1 | Oct 20 – 26 | Plan Part 3 and split the work | [[Team Meeting 3\|Team-Meeting-3:-Part-3-Kickoff-with-TA]] (Oct 21) | Every member was assigned their issues |
| 2 | Oct 27 – Nov 2 | Set up the base every story builds on | [[Team Meeting 4\|Team-Meeting-4:-Progress-Check-and-Issue-Assignment]] (Oct 28) | Android project, Firebase, navigation, theme and data model merged; first two stories written |
| 3 | Nov 3 – 6 | Build, test, review and merge the half-way stories | [[Team Meeting 5\|Team-Meeting-5:-Status-and-Half-Way-Checkpoint]] (Nov 4) | 37 pull requests merged; all 41 milestone issues closed |

---

## Week 1 (Oct 20 – 26): Planning

**Sprint goal:** understand the Part 3 requirements and give everyone their work.

**Team**
- Went over the Part 3 requirements and deadlines with the TA, and read through our Part 2 feedback (see [[Part 2 Feedback Review|Part-2:-Feedback-Review]]).
- Chose the stories for the *Halfway Checkpoint* milestone, about half of the backlog.
- Split the milestone's issues equally between the six members and assigned them on GitHub.

**Each member**

| Member | Planned | Done | Not done |
|---|---|---|---|
| Maazin | Help plan Part 3; take the project setup issues | ✅ Planning done; took #82, #83 | — |
| Huan | Help plan Part 3 | ✅ Planning done; issues assigned | — |
| Felix | Help plan Part 3 | ✅ Planning done; issues assigned | — |
| Shail | Help plan Part 3 | ✅ Planning done; issues assigned | — |
| Angad | Help plan Part 3 | ✅ Planning done; issues assigned | — |
| Ihsan | Help plan Part 3 | ✅ Planning done; issues assigned | — |

No code was planned this week. Everyone had midterms, so the week was used only for planning.

---

## Week 2 (Oct 27 – Nov 2): Project Setup

**Sprint goal:** build the base of the app that every story depends on, so the team can then work on stories in parallel.

**Team**
- Decided the build order at Team Meeting 4: shared pieces (models, repositories, navigation) first, then the stories that use them, ordered by what each story depends on.

### Maazin (Maazin2007)
Set up the project base that the rest of the team builds on:
- [#84](https://github.com/CMPUT301F26vipers/vipers-camp/pull/84) **Firebase, navigation and theme** ([#82](https://github.com/CMPUT301F26vipers/vipers-camp/issues/82)): connected Firestore and added the app's navigation and the theme from the mockups.
- [#85](https://github.com/CMPUT301F26vipers/vipers-camp/pull/85) **Data model and repositories** ([#83](https://github.com/CMPUT301F26vipers/vipers-camp/issues/83)): the model classes (UserProfile, Campsite, Lottery, LotteryEntry, Reservation, Notification, …); each repository's interface, Firestore version and fake for tests; the AppContainer; and `doc/data-model.md` with the rules everyone follows (money in cents, dates as text, soft delete, name lookups).
- [#86](https://github.com/CMPUT301F26vipers/vipers-camp/pull/86) **Navigation from Home** (T-02, [#69](https://github.com/CMPUT301F26vipers/vipers-camp/issues/69)): the bottom tabs and the routes between the main screens.

### Shail (Shail2597)
- [#81](https://github.com/CMPUT301F26vipers/vipers-camp/pull/81) Created the Android Studio project.

### Huan (HuanZhang2006)
- Started Search Campsites (01.01.01, [#4](https://github.com/CMPUT301F26vipers/vipers-camp/issues/4)) as soon as the data model was merged: the search check on `Campsite`, `CampsiteSearchController`, the search bar on Home, and its unit and intent tests. Opened PR [#87](https://github.com/CMPUT301F26vipers/vipers-camp/pull/87) on Nov 2; it was reviewed and merged in Week 3.

### Ihsan (Ihsan-A14)
- Started View My Campsites (02.03.01, [#39](https://github.com/CMPUT301F26vipers/vipers-camp/issues/39)) on Nov 2: the view model, the My Campsites screen, and their tests. The PR ([#88](https://github.com/CMPUT301F26vipers/vipers-camp/pull/88)) was opened and merged in Week 3.

### Each member

| Member | Planned | Done | Not done |
|---|---|---|---|
| Maazin | Project setup (#82), data model and repositories (#83), navigation (T-02, #69) | ✅ All three merged (#84, #85, #86) | — |
| Huan | Start 01.01.01 once the data model was merged | ✅ Code and tests written; PR #87 opened Nov 2 | — (merged in Week 3) |
| Felix | No planned work this week (midterms) | — | — |
| Shail | Create the Android Studio project | ✅ Merged (#81) | — |
| Angad | No planned work this week (midterms) | — | — |
| Ihsan | Start 02.03.01 once the data model was merged | ✅ Code and tests written on Nov 2 | — (PR #88 opened and merged in Week 3) |

Most stories need the data model and navigation, so the week was mainly for setup. Huan and Ihsan started their first stories on Nov 1–2, right after the data model was merged; everyone else started in Week 3.

---

## Week 3 (Nov 3 – 6): Building the Stories

**Sprint goal:** each member builds, tests and merges their assigned issues for the half-way checkpoint.

**Team**
- Every story had its own branch and a pull request naming the issue it closes. Before merging, each PR was reviewed against the issue's acceptance criteria, the mockups and the CRC cards.
- Each story came with unit tests for its model and controller classes, and intent tests with realistic data.
- Met the TA for a status check (Team Meeting 5) and went over what's left for the checkpoint and the demo.
- On Nov 4, Huan and Ihsan swapped their remaining stories so that each could follow one chain of dependent stories: Huan took 01.01.05, T-09, T-10 and 01.04.01, and Ihsan took 01.01.02, 01.01.03, T-03 and 01.05.01. The tables below show the stories after the swap.

**Each member: planned vs. done**

| Member | Planned (half-way stories) | Done | Not done |
|---|---|---|---|
| Maazin | 01.09.01, T-01, 02.01.01, 02.01.02a, 02.09.01 | ✅ All 5 merged | — (#64 was moved to after the checkpoint) |
| Huan | 01.01.01, 01.01.04, 01.01.05, 02.01.04, T-09, T-10, 01.04.01 | ✅ All 7 merged | — |
| Felix | 02.01.03, T-11, T-13, 01.03.01, 01.03.02, 01.04.03, 02.07.01 | ✅ All 7 merged | — |
| Shail | 02.04.01, 02.04.03, 02.04.04, 02.04.05, 02.05.01a | ✅ All 5 merged | — (#21 was moved to after the checkpoint) |
| Angad | 03.11.01, 01.07.03, 03.04.01, 01.02.01, 02.04.07, 01.01.06, 01.02.02 | ✅ All 7 merged | — |
| Ihsan | 02.03.01, 01.01.02, 01.01.03, T-03, 01.05.01 | ✅ All 5 merged | — |

The details of each member's work are below.

### Maazin (Maazin2007) · 16 points
Profiles, campsite registration and the owner's waiting list.
- [#90](https://github.com/CMPUT301F26vipers/vipers-camp/pull/90) Register a campsite (02.01.01, [#52](https://github.com/CMPUT301F26vipers/vipers-camp/issues/52))
- [#91](https://github.com/CMPUT301F26vipers/vipers-camp/pull/91) Enter campsite details (02.01.02a, [#55](https://github.com/CMPUT301F26vipers/vipers-camp/issues/55))
- [#95](https://github.com/CMPUT301F26vipers/vipers-camp/pull/95) Create a profile on first launch and identify the user by device (T-01, 01.09.01, [#38](https://github.com/CMPUT301F26vipers/vipers-camp/issues/38), [#68](https://github.com/CMPUT301F26vipers/vipers-camp/issues/68))
- [#115](https://github.com/CMPUT301F26vipers/vipers-camp/pull/115) View the entrants on a lottery's waiting list, updating live (02.09.01, [#28](https://github.com/CMPUT301F26vipers/vipers-camp/issues/28))
- After the half-way checkpoint: View my active reservations (01.06.01, [#64](https://github.com/CMPUT301F26vipers/vipers-camp/issues/64))

### Huan (HuanZhang2006) · 21 points
Searching campsites, campsite details and availability.
- [#87](https://github.com/CMPUT301F26vipers/vipers-camp/pull/87) Search campsites from Home (01.01.01, [#4](https://github.com/CMPUT301F26vipers/vipers-camp/issues/4))
- [#89](https://github.com/CMPUT301F26vipers/vipers-camp/pull/89) Summary card for each campsite in the results (01.01.04, [#7](https://github.com/CMPUT301F26vipers/vipers-camp/issues/7))
- [#98](https://github.com/CMPUT301F26vipers/vipers-camp/pull/98) View my campsite's details from My Campsites (02.01.04, [#35](https://github.com/CMPUT301F26vipers/vipers-camp/issues/35))
- [#103](https://github.com/CMPUT301F26vipers/vipers-camp/pull/103) View a campsite's details from Home (01.01.05, [#9](https://github.com/CMPUT301F26vipers/vipers-camp/issues/9))
- [#108](https://github.com/CMPUT301F26vipers/vipers-camp/pull/108) Set a campsite's available nights (T-10, [#74](https://github.com/CMPUT301F26vipers/vipers-camp/issues/74))
- [#109](https://github.com/CMPUT301F26vipers/vipers-camp/pull/109) Set a campsite's nightly price (T-09, [#73](https://github.com/CMPUT301F26vipers/vipers-camp/issues/73))
- [#110](https://github.com/CMPUT301F26vipers/vipers-camp/pull/110) Close a date range while keeping booked nights open (T-10 follow-up)
- [#116](https://github.com/CMPUT301F26vipers/vipers-camp/pull/116) View available dates after winning (01.04.01, [#53](https://github.com/CMPUT301F26vipers/vipers-camp/issues/53))

### Felix (spectrian) · 19 points
Editing campsites, owner reservations and notifications.
- [#100](https://github.com/CMPUT301F26vipers/vipers-camp/pull/100) Edit campsite details (02.01.03, [#32](https://github.com/CMPUT301F26vipers/vipers-camp/issues/32))
- [#101](https://github.com/CMPUT301F26vipers/vipers-camp/pull/101) Owner's active reservations (02.07.01, [#23](https://github.com/CMPUT301F26vipers/vipers-camp/issues/23))
- [#106](https://github.com/CMPUT301F26vipers/vipers-camp/pull/106) Rules and cancellation policy (T-11, [#75](https://github.com/CMPUT301F26vipers/vipers-camp/issues/75))
- [#113](https://github.com/CMPUT301F26vipers/vipers-camp/pull/113) View my notifications inbox (T-13, [#77](https://github.com/CMPUT301F26vipers/vipers-camp/issues/77))
- [#119](https://github.com/CMPUT301F26vipers/vipers-camp/pull/119) Notify an entrant who wins the lottery (01.03.01, [#16](https://github.com/CMPUT301F26vipers/vipers-camp/issues/16))
- [#120](https://github.com/CMPUT301F26vipers/vipers-camp/pull/120) Notify an entrant who loses the lottery (01.03.02, [#51](https://github.com/CMPUT301F26vipers/vipers-camp/issues/51))
- [#121](https://github.com/CMPUT301F26vipers/vipers-camp/pull/121) Decline a reservation after winning (01.04.03, [#61](https://github.com/CMPUT301F26vipers/vipers-camp/issues/61))

### Angad (AngadChahal21) · 18 points
Admin features, editing profiles, and joining or leaving waiting lists.
- [#93](https://github.com/CMPUT301F26vipers/vipers-camp/pull/93) Use the admin profile as an entrant or owner (03.11.01, [#59](https://github.com/CMPUT301F26vipers/vipers-camp/issues/59))
- [#94](https://github.com/CMPUT301F26vipers/vipers-camp/pull/94) Edit profile information (01.07.03, [#30](https://github.com/CMPUT301F26vipers/vipers-camp/issues/30))
- [#96](https://github.com/CMPUT301F26vipers/vipers-camp/pull/96) Browse campsites as an admin (03.04.01, [#36](https://github.com/CMPUT301F26vipers/vipers-camp/issues/36))
- [#102](https://github.com/CMPUT301F26vipers/vipers-camp/pull/102) Join a lottery's waiting list (01.02.01, [#12](https://github.com/CMPUT301F26vipers/vipers-camp/issues/12))
- [#107](https://github.com/CMPUT301F26vipers/vipers-camp/pull/107) Set a waiting list's capacity (02.04.07, [#19](https://github.com/CMPUT301F26vipers/vipers-camp/issues/19))
- [#117](https://github.com/CMPUT301F26vipers/vipers-camp/pull/117) Join an active lottery from campsite details (01.01.06, [#10](https://github.com/CMPUT301F26vipers/vipers-camp/issues/10))
- [#118](https://github.com/CMPUT301F26vipers/vipers-camp/pull/118) Leave a lottery's waiting list (01.02.02, [#14](https://github.com/CMPUT301F26vipers/vipers-camp/issues/14))

### Shail (Shail2597) · 18 points
Creating lotteries and running the draw.
- [#92](https://github.com/CMPUT301F26vipers/vipers-camp/pull/92) Create a lottery (02.04.01, [#41](https://github.com/CMPUT301F26vipers/vipers-camp/issues/41))
- [#99](https://github.com/CMPUT301F26vipers/vipers-camp/pull/99) Set the registration period (02.04.03, [#44](https://github.com/CMPUT301F26vipers/vipers-camp/issues/44))
- [#104](https://github.com/CMPUT301F26vipers/vipers-camp/pull/104) Set the booking period (02.04.04, [#45](https://github.com/CMPUT301F26vipers/vipers-camp/issues/45))
- [#105](https://github.com/CMPUT301F26vipers/vipers-camp/pull/105) Set the number of winners (02.04.05, [#47](https://github.com/CMPUT301F26vipers/vipers-camp/issues/47))
- [#112](https://github.com/CMPUT301F26vipers/vipers-camp/pull/112) Randomly draw the lottery winners (02.05.01a, [#20](https://github.com/CMPUT301F26vipers/vipers-camp/issues/20))
- After the half-way checkpoint: Start the draw automatically (02.05.01b, [#21](https://github.com/CMPUT301F26vipers/vipers-camp/issues/21))

### Ihsan (Ihsan-A14) · 17 points
Owner campsites, filters and reserving nights.
- [#88](https://github.com/CMPUT301F26vipers/vipers-camp/pull/88) View my campsites (02.03.01, [#39](https://github.com/CMPUT301F26vipers/vipers-camp/issues/39))
- [#111](https://github.com/CMPUT301F26vipers/vipers-camp/pull/111) Filter campsites (01.01.02, [#5](https://github.com/CMPUT301F26vipers/vipers-camp/issues/5))
- [#114](https://github.com/CMPUT301F26vipers/vipers-camp/pull/114) View filtered campsites (01.01.03, [#6](https://github.com/CMPUT301F26vipers/vipers-camp/issues/6))
- [#122](https://github.com/CMPUT301F26vipers/vipers-camp/pull/122) Reserve the chosen nights (T-03, [#70](https://github.com/CMPUT301F26vipers/vipers-camp/issues/70))
- [#123](https://github.com/CMPUT301F26vipers/vipers-camp/pull/123) Receive a reservation confirmation (01.05.01, [#62](https://github.com/CMPUT301F26vipers/vipers-camp/issues/62))

| Planned | Done | Carried over |
|---|---|---|
| All 41 milestone issues | ✅ All 41 closed | [#64](https://github.com/CMPUT301F26vipers/vipers-camp/issues/64) and [#21](https://github.com/CMPUT301F26vipers/vipers-camp/issues/21) were moved to after the checkpoint |

---

## Missed work and what we learned

| What was missed | Why | What got in the way | Next time |
|---|---|---|---|
| Little story code in Weeks 1 and 2 (mostly setup) | Midterms, and every story needed the data model and navigation first | All six members had midterms in the same two weeks; the stories were blocked on the setup | Set up the shared base right after planning, before exams, and start the smaller stories that don't depend on it |
| 01.06.01 View My Active Reservations ([#64](https://github.com/CMPUT301F26vipers/vipers-camp/issues/64)) and 02.05.01b Start the Draw Automatically ([#21](https://github.com/CMPUT301F26vipers/vipers-camp/issues/21)) | Moved to after the half-way checkpoint | #64 needs reservations (T-03), and #21 needs the draw (02.05.01a); both of those were only merged on Nov 6 | Plan both early in the next sprint, now that reservations and the draw exist |
| 02.01.04 View My Campsite Details was built twice ([#97](https://github.com/CMPUT301F26vipers/vipers-camp/pull/97) and [#98](https://github.com/CMPUT301F26vipers/vipers-camp/pull/98)) | After Huan and Ihsan swapped stories, the GitHub assignees were not updated straight away | Both members thought the story was theirs; #98 was merged and #97 was closed | Update the assignee on GitHub as soon as work is handed over, and check the board before starting a story |
| Most PRs were merged in the last three days | Coding started late (see above) | Many PRs waited on review and on merges from main at the same time | Merge smaller PRs earlier, and spread the work across the whole sprint |

## At the checkpoint

- **Merged:** 41 pull requests in Part 3 (4 in Week 2, 37 in Week 3).
- **Milestone:** all 41 *Halfway Checkpoint* issues closed.
- **Next sprint:** 01.06.01 ([#64](https://github.com/CMPUT301F26vipers/vipers-camp/issues/64)) and 02.05.01b ([#21](https://github.com/CMPUT301F26vipers/vipers-camp/issues/21)) first, then the rest of the backlog for the final checkpoint.
