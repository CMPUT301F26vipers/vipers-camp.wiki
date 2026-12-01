# Project Part 4: Weekly Breakdown

What the team, and each member, planned and did in each week of Project Part 4 (the final checkpoint).

### Contents
- [Overview](#overview)
- [Week 1 (Nov 7 – 13): Planning Part 4](#week-1-nov-7-13-planning-part-4)
- [Week 2 (Nov 14 – 20): Round 1 stories](#week-2-nov-14-20-round-1-stories)
- [Week 3 (Nov 21 – 27): Rounds 2 and 3](#week-3-nov-21-27-rounds-2-and-3)
- [Week 4 (Nov 28 – Dec 4): Admin, reviews and finishing up](#week-4-nov-28-dec-4-admin-reviews-and-finishing-up)
- [Each member: planned vs. done](#each-member-planned-vs-done)
- [Missed work and what we learned](#missed-work-and-what-we-learned)

---

## Overview

| Week | Dates | Goal | Sprint review with the TA | Result |
|---|---|---|---|---|
| 1 | Nov 7 – 13 | Read the Part 3 feedback, add the new course stories to the backlog and plan the rounds | No lab (reading week) | Planning only |
| 2 | Nov 14 – 20 | Round 1: the stories other stories depend on (reservations, opt-out, photos, CI) | Nov 18: [[Team Meeting 6|Team-Meeting-6:-Part-3-Demo]] (Part 3 demo) | 10 pull requests merged |
| 3 | Nov 21 – 27 | Rounds 2 and 3: messaging, QR codes, the automatic draw, admin browsing, profile photo and delete | Nov 25: [[Team Meeting 7|Team-Meeting-7:-Part-4-Demo-Planning]] (Part 4 demo planning) | 18 pull requests merged |
| 4 | Nov 28 – Dec 4 | Admin removal, reviews and ratings, past and cancelled reservations, and the final deliverables | Dec 2 lab | 21 pull requests merged so far |

---

## Week 1 (Nov 7 – 13): Planning Part 4

**Sprint goal:** go over the Part 3 feedback and plan the rest of the backlog.

**Team**
- Went over our Part 3 feedback (see [[Part 3 Feedback Review|Part-3:-Feedback-Review]]).
- Added the six new course stories to the backlog on Nov 13 ([#126](https://github.com/CMPUT301F26vipers/vipers-camp/issues/126) – [#129](https://github.com/CMPUT301F26vipers/vipers-camp/issues/129) created; [#72](https://github.com/CMPUT301F26vipers/vipers-camp/issues/72), [#80](https://github.com/CMPUT301F26vipers/vipers-camp/issues/80), [#34](https://github.com/CMPUT301F26vipers/vipers-camp/issues/34), [#60](https://github.com/CMPUT301F26vipers/vipers-camp/issues/60) and [#66](https://github.com/CMPUT301F26vipers/vipers-camp/issues/66) updated).
- Split the remaining stories into rounds by what each one depends on, and gave every member their stories. Shared pieces (opt-out, images, messaging, reservation status changes, deletion, the background worker and QR links) went first, in Round 1 and 2.
- Got the TA's approval for the new libraries (ZXing, the Google code scanner and WorkManager) and for W-01 Match Score as our WOW factor.

No pull requests were merged this week.

---

## Week 2 (Nov 14 – 20): Round 1 stories

**Sprint goal:** round 1: the stories other stories depend on (reservations, opt-out, photos, CI).

### Maazin (Maazin2007)
- [#132](https://github.com/CMPUT301F26vipers/vipers-camp/pull/132) Cancel a reservation (01.07.01) ([#66](https://github.com/CMPUT301F26vipers/vipers-camp/issues/66))
- [#138](https://github.com/CMPUT301F26vipers/vipers-camp/pull/138) View my active reservations (01.06.01) ([#64](https://github.com/CMPUT301F26vipers/vipers-camp/issues/64))
- [#142](https://github.com/CMPUT301F26vipers/vipers-camp/pull/142) Show the app policy and guidelines (01.11.01) ([#43](https://github.com/CMPUT301F26vipers/vipers-camp/issues/43))

### Huan (HuanZhang2006)
- [#130](https://github.com/CMPUT301F26vipers/vipers-camp/pull/130) Opt out of notifications from Settings (01.10.01) ([#40](https://github.com/CMPUT301F26vipers/vipers-camp/issues/40))
- [#131](https://github.com/CMPUT301F26vipers/vipers-camp/pull/131) Set a campsite's map location (02.01.02c) ([#25](https://github.com/CMPUT301F26vipers/vipers-camp/issues/25))
- [#140](https://github.com/CMPUT301F26vipers/vipers-camp/pull/140) Add a promo photo to a campsite (02.01.02b) ([#58](https://github.com/CMPUT301F26vipers/vipers-camp/issues/58))
- [#143](https://github.com/CMPUT301F26vipers/vipers-camp/pull/143) Message an entrant from their reservation (02.12.01) ([#17](https://github.com/CMPUT301F26vipers/vipers-camp/issues/17))
- [#146](https://github.com/CMPUT301F26vipers/vipers-camp/pull/146) Open a campsite location in Maps (T-04) ([#71](https://github.com/CMPUT301F26vipers/vipers-camp/issues/71))

### Shail (Shail2597)
- [#135](https://github.com/CMPUT301F26vipers/vipers-camp/pull/135) Add Android build and instrumentation workflows
- [#134](https://github.com/CMPUT301F26vipers/vipers-camp/pull/134) Update campsite lottery listing (02.04.06) ([#18](https://github.com/CMPUT301F26vipers/vipers-camp/issues/18))

_No merged pull requests this week:_ Felix, Angad, Ihsan (stories still in progress or in review).

**Each member: planned vs. done**

| Member | Planned at the start of the week | Done | Not done |
|---|---|---|---|
| Maazin | 01.06.01, 01.07.01, 01.11.01 | ✅ 01.06.01 ([#138](https://github.com/CMPUT301F26vipers/vipers-camp/pull/138)), 01.07.01 ([#132](https://github.com/CMPUT301F26vipers/vipers-camp/pull/132)), 01.11.01 ([#142](https://github.com/CMPUT301F26vipers/vipers-camp/pull/142)) | — |
| Huan | 01.10.01, 02.01.02b | ✅ 01.10.01 ([#130](https://github.com/CMPUT301F26vipers/vipers-camp/pull/130)), 02.01.02b ([#140](https://github.com/CMPUT301F26vipers/vipers-camp/pull/140)); ahead of plan: 02.01.02c ([#131](https://github.com/CMPUT301F26vipers/vipers-camp/pull/131)), 02.12.01 ([#143](https://github.com/CMPUT301F26vipers/vipers-camp/pull/143)), T-04 ([#146](https://github.com/CMPUT301F26vipers/vipers-camp/pull/146)) | — |
| Felix | 02.07.02 | — | 02.07.02: moved to Week 3 |
| Shail | 02.04.06, T-12 | ✅ 02.04.06 ([#134](https://github.com/CMPUT301F26vipers/vipers-camp/pull/134)), CI workflows ([#135](https://github.com/CMPUT301F26vipers/vipers-camp/pull/135)) | T-12: moved to Week 3 |
| Angad | 03.05.01 | — | 03.05.01: moved to Week 3 |
| Ihsan | 02.11.01, 01.05.02 | — | 02.11.01, 01.05.02: moved to Week 3 |

---

## Week 3 (Nov 21 – 27): Rounds 2 and 3

**Sprint goal:** rounds 2 and 3: messaging, QR codes, the automatic draw, admin browsing, profile photo and delete.

### Maazin (Maazin2007)
- [#145](https://github.com/CMPUT301F26vipers/vipers-camp/pull/145) Generate a campsite QR code (02.02.01) ([#37](https://github.com/CMPUT301F26vipers/vipers-camp/issues/37))
- [#148](https://github.com/CMPUT301F26vipers/vipers-camp/pull/148) Start the draw automatically and add Draw Now (02.05.01b) ([#21](https://github.com/CMPUT301F26vipers/vipers-camp/issues/21))
- [#149](https://github.com/CMPUT301F26vipers/vipers-camp/pull/149) Open a campsite by scanning its QR code (01.12.01) ([#46](https://github.com/CMPUT301F26vipers/vipers-camp/issues/46))
- [#155](https://github.com/CMPUT301F26vipers/vipers-camp/pull/155) Add, update or remove the profile photo (01.08.02) ([#72](https://github.com/CMPUT301F26vipers/vipers-camp/issues/72))
- [#159](https://github.com/CMPUT301F26vipers/vipers-camp/pull/159) Delete my profile (01.08.01) ([#33](https://github.com/CMPUT301F26vipers/vipers-camp/issues/33))

### Huan (HuanZhang2006)
- [#147](https://github.com/CMPUT301F26vipers/vipers-camp/pull/147) Message the owner about a reservation (01.14.01) ([#80](https://github.com/CMPUT301F26vipers/vipers-camp/issues/80))
- [#150](https://github.com/CMPUT301F26vipers/vipers-camp/pull/150) Rank campsites by match score (W-01) ([#79](https://github.com/CMPUT301F26vipers/vipers-camp/issues/79))

### Felix (spectrian)
- [#144](https://github.com/CMPUT301F26vipers/vipers-camp/pull/144) Send notifications to waiting list (02.10.01) ([#11](https://github.com/CMPUT301F26vipers/vipers-camp/issues/11))
- [#137](https://github.com/CMPUT301F26vipers/vipers-camp/pull/137) View List of Past Reservations (Owner) (02.07.02) ([#24](https://github.com/CMPUT301F26vipers/vipers-camp/issues/24))
- [#160](https://github.com/CMPUT301F26vipers/vipers-camp/pull/160) Show device notifications (T-14) ([#78](https://github.com/CMPUT301F26vipers/vipers-camp/issues/78))
- [#157](https://github.com/CMPUT301F26vipers/vipers-camp/pull/157) Reject reservation (02.08.01) ([#27](https://github.com/CMPUT301F26vipers/vipers-camp/issues/27))

### Shail (Shail2597)
- [#153](https://github.com/CMPUT301F26vipers/vipers-camp/pull/153) Draw Replacement Winner (T-12) ([#76](https://github.com/CMPUT301F26vipers/vipers-camp/issues/76))
- [#154](https://github.com/CMPUT301F26vipers/vipers-camp/pull/154) Include multiple campsites (02.04.02) ([#42](https://github.com/CMPUT301F26vipers/vipers-camp/issues/42))

### Angad (AngadChahal21)
- [#151](https://github.com/CMPUT301F26vipers/vipers-camp/pull/151) Complete admin profile browsing (03.05.01) ([#48](https://github.com/CMPUT301F26vipers/vipers-camp/issues/48))
- [#152](https://github.com/CMPUT301F26vipers/vipers-camp/pull/152) Complete admin image browsing (03.06.01) ([#50](https://github.com/CMPUT301F26vipers/vipers-camp/issues/50))
- [#156](https://github.com/CMPUT301F26vipers/vipers-camp/pull/156) Add Admin Message Logs (US 03.12.01) ([#60](https://github.com/CMPUT301F26vipers/vipers-camp/issues/60))

### Ihsan (Ihsan-A14)
- [#133](https://github.com/CMPUT301F26vipers/vipers-camp/pull/133) Feature/02.11.01 require rules acceptance
- [#136](https://github.com/CMPUT301F26vipers/vipers-camp/pull/136) Download a reservation as CSV (01.05.02) ([#63](https://github.com/CMPUT301F26vipers/vipers-camp/issues/63))

**Each member: planned vs. done**

| Member | Planned at the start of the week | Done | Not done |
|---|---|---|---|
| Maazin | 02.02.01, 02.05.01b, 01.08.01, 01.12.01, 01.08.02 | ✅ 02.02.01 ([#145](https://github.com/CMPUT301F26vipers/vipers-camp/pull/145)), 02.05.01b ([#148](https://github.com/CMPUT301F26vipers/vipers-camp/pull/148)), 01.12.01 ([#149](https://github.com/CMPUT301F26vipers/vipers-camp/pull/149)), 01.08.02 ([#155](https://github.com/CMPUT301F26vipers/vipers-camp/pull/155)), 01.08.01 ([#159](https://github.com/CMPUT301F26vipers/vipers-camp/pull/159)) | — |
| Huan | 01.14.01 | ✅ 01.14.01 ([#147](https://github.com/CMPUT301F26vipers/vipers-camp/pull/147)); ahead of plan: W-01 ([#150](https://github.com/CMPUT301F26vipers/vipers-camp/pull/150)) | — |
| Felix | 02.07.02, 02.10.01, 02.08.01, T-14, 02.07.03, 02.10.02 | ✅ 02.07.02 ([#137](https://github.com/CMPUT301F26vipers/vipers-camp/pull/137)), 02.10.01 ([#144](https://github.com/CMPUT301F26vipers/vipers-camp/pull/144)), 02.08.01 ([#157](https://github.com/CMPUT301F26vipers/vipers-camp/pull/157)), T-14 ([#160](https://github.com/CMPUT301F26vipers/vipers-camp/pull/160)) | 02.07.03, 02.10.02: moved to Week 4 |
| Shail | T-12, 02.04.02, 02.06.01, 01.04.02, 02.04.08 | ✅ T-12 ([#153](https://github.com/CMPUT301F26vipers/vipers-camp/pull/153)), 02.04.02 ([#154](https://github.com/CMPUT301F26vipers/vipers-camp/pull/154)) | 01.04.02, 02.04.08, 02.06.01: moved to Week 4 |
| Angad | 03.05.01, 03.06.01, 03.12.01, 03.01.01, 03.02.01, 03.03.01 | ✅ 03.05.01 ([#151](https://github.com/CMPUT301F26vipers/vipers-camp/pull/151)), 03.06.01 ([#152](https://github.com/CMPUT301F26vipers/vipers-camp/pull/152)), 03.12.01 ([#156](https://github.com/CMPUT301F26vipers/vipers-camp/pull/156)) | 03.01.01, 03.02.01, 03.03.01: moved to Week 4 |
| Ihsan | 02.11.01, 01.05.02, 01.06.02, 01.07.02, 01.13.01 | ✅ 02.11.01 ([#133](https://github.com/CMPUT301F26vipers/vipers-camp/pull/133)), 01.05.02 ([#136](https://github.com/CMPUT301F26vipers/vipers-camp/pull/136)) | 01.06.02, 01.07.02, 01.13.01: moved to Week 4 |

---

## Week 4 (Nov 28 – Dec 4): Admin, reviews and finishing up

**Sprint goal:** admin removal, reviews and ratings, past and cancelled reservations, and the final deliverables.

### Maazin (Maazin2007)
- [#178](https://github.com/CMPUT301F26vipers/vipers-camp/pull/178) Add the app description, team table and references to the README

### Felix (spectrian)
- [#169](https://github.com/CMPUT301F26vipers/vipers-camp/pull/169) Revert "Show real lottery status on My Campsites (02.03.01)"
- [#161](https://github.com/CMPUT301F26vipers/vipers-camp/pull/161) View sent notifications (02.10.02) ([#13](https://github.com/CMPUT301F26vipers/vipers-camp/issues/13))
- [#171](https://github.com/CMPUT301F26vipers/vipers-camp/pull/171) List cancelled reservations (owner) (02.07.03) ([#26](https://github.com/CMPUT301F26vipers/vipers-camp/issues/26))
- [#162](https://github.com/CMPUT301F26vipers/vipers-camp/pull/162) Review notification logs (admin) (03.08.01) ([#57](https://github.com/CMPUT301F26vipers/vipers-camp/issues/57))

### Shail (Shail2597)
- [#158](https://github.com/CMPUT301F26vipers/vipers-camp/pull/158) Choose campsite and dates in a multi-campsite lottery (01.04.02) ([#56](https://github.com/CMPUT301F26vipers/vipers-camp/issues/56))
- [#174](https://github.com/CMPUT301F26vipers/vipers-camp/pull/174) List campsites with other owners in one lottery (02.04.08) ([#127](https://github.com/CMPUT301F26vipers/vipers-camp/issues/127))
- [#181](https://github.com/CMPUT301F26vipers/vipers-camp/pull/181) Refresh booked campsite dates on resume (02.06.01) ([#22](https://github.com/CMPUT301F26vipers/vipers-camp/issues/22))

### Angad (AngadChahal21)
- [#167](https://github.com/CMPUT301F26vipers/vipers-camp/pull/167) Remove Campsites (Admin) (03.01.01) ([#29](https://github.com/CMPUT301F26vipers/vipers-camp/issues/29))
- [#170](https://github.com/CMPUT301F26vipers/vipers-camp/pull/170) Remove Profiles (Admin) (03.02.01) ([#31](https://github.com/CMPUT301F26vipers/vipers-camp/issues/31))
- [#172](https://github.com/CMPUT301F26vipers/vipers-camp/pull/172) Remove Images (Admin) (03.03.01) ([#34](https://github.com/CMPUT301F26vipers/vipers-camp/issues/34))
- [#180](https://github.com/CMPUT301F26vipers/vipers-camp/pull/180) Remove Policy-Violating Owners (Admin) (03.07.01) ([#54](https://github.com/CMPUT301F26vipers/vipers-camp/issues/54))

### Ihsan (Ihsan-A14)
- [#163](https://github.com/CMPUT301F26vipers/vipers-camp/pull/163) Show real lottery status on My Campsites (02.03.01) ([#141](https://github.com/CMPUT301F26vipers/vipers-camp/issues/141))
- [#165](https://github.com/CMPUT301F26vipers/vipers-camp/pull/165) View entrant past reservations (01.06.02) ([#65](https://github.com/CMPUT301F26vipers/vipers-camp/issues/65))
- [#166](https://github.com/CMPUT301F26vipers/vipers-camp/pull/166) Receive cancellation confirmation by notification or CSV (01.07.02) ([#67](https://github.com/CMPUT301F26vipers/vipers-camp/issues/67))
- [#168](https://github.com/CMPUT301F26vipers/vipers-camp/pull/168) Rate a campsite after completed stay (01.13.01) ([#49](https://github.com/CMPUT301F26vipers/vipers-camp/issues/49))
- [#173](https://github.com/CMPUT301F26vipers/vipers-camp/pull/173) Show real lottery status on My Campsites (02.03.01) ([#141](https://github.com/CMPUT301F26vipers/vipers-camp/issues/141))
- [#179](https://github.com/CMPUT301F26vipers/vipers-camp/pull/179) Fix compilation in MyCampsitesControllerTest after the CampsiteRepository update ([#141](https://github.com/CMPUT301F26vipers/vipers-camp/issues/141))
- [#175](https://github.com/CMPUT301F26vipers/vipers-camp/pull/175) Post a review for a campsite (01.13.02)
- [#176](https://github.com/CMPUT301F26vipers/vipers-camp/pull/176) Remove a campsite rating (03.09.01)
- [#177](https://github.com/CMPUT301F26vipers/vipers-camp/pull/177) Remove a campsite review (03.10.01)

_No merged pull requests this week:_ Huan (uploaded the final UML class diagrams and completed the final consistency check; diagram updates are pending).

**Each member: planned vs. done (so far)**

| Member | Planned at the start of the week | Done | Not done yet |
|---|---|---|---|
| Maazin | README update, Part 4 wiki records, demo script | ✅ README ([#178](https://github.com/CMPUT301F26vipers/vipers-camp/pull/178)), Part 3 Feedback Review, Part 4 Weekly Breakdown | Demo script |
| Huan | Final UML class diagrams with design patterns (feedback points 1–3), final consistency check | ✅ UML diagrams uploaded, final consistency check completed | Final UML synchronization and consistency fixes |
| Felix | 02.07.03, 02.10.02, 03.08.01 | ✅ 02.10.02 ([#161](https://github.com/CMPUT301F26vipers/vipers-camp/pull/161)), 03.08.01 ([#162](https://github.com/CMPUT301F26vipers/vipers-camp/pull/162)), 02.07.03 ([#171](https://github.com/CMPUT301F26vipers/vipers-camp/pull/171)) | — |
| Shail | 01.04.02, 02.04.08, 02.06.01 | ✅ 01.04.02 ([#158](https://github.com/CMPUT301F26vipers/vipers-camp/pull/158)), 02.04.08 ([#174](https://github.com/CMPUT301F26vipers/vipers-camp/pull/174)), 02.06.01 ([#181](https://github.com/CMPUT301F26vipers/vipers-camp/pull/181)) | — |
| Angad | 03.01.01, 03.02.01, 03.03.01, 03.07.01 | ✅ 03.01.01 ([#167](https://github.com/CMPUT301F26vipers/vipers-camp/pull/167)), 03.02.01 ([#170](https://github.com/CMPUT301F26vipers/vipers-camp/pull/170)), 03.03.01 ([#172](https://github.com/CMPUT301F26vipers/vipers-camp/pull/172)), 03.07.01 ([#180](https://github.com/CMPUT301F26vipers/vipers-camp/pull/180)) | — |
| Ihsan | 01.06.02, 01.07.02, 01.13.01, 01.13.02, 03.09.01, 03.10.01, real lottery status on My Campsites (#141) | ✅ 01.06.02 ([#165](https://github.com/CMPUT301F26vipers/vipers-camp/pull/165)), 01.07.02 ([#166](https://github.com/CMPUT301F26vipers/vipers-camp/pull/166)), 01.13.01 ([#168](https://github.com/CMPUT301F26vipers/vipers-camp/pull/168)), lottery status ([#173](https://github.com/CMPUT301F26vipers/vipers-camp/pull/173)), 01.13.02 ([#175](https://github.com/CMPUT301F26vipers/vipers-camp/pull/175)), 03.09.01 ([#176](https://github.com/CMPUT301F26vipers/vipers-camp/pull/176)), 03.10.01 ([#177](https://github.com/CMPUT301F26vipers/vipers-camp/pull/177)) | — |

---

## Each member: planned vs. done

| Member | Planned for Part 4 | Done | Not done yet |
|---|---|---|---|
| Maazin | 01.06.01, 01.07.01, 01.11.01, 02.02.01, 02.05.01b, 01.08.01, 01.12.01, 01.08.02; deliverables D-1 to D-3 | ✅ All 8 stories merged | — |
| Huan | 01.10.01, 02.01.02b, 02.12.01, 02.01.02c, 01.14.01, T-04, W-01 (WOW); final UML (D-5), final consistency check (D-8) | ✅ All 7 stories merged; UML diagrams uploaded and final consistency check completed | Final UML synchronization and consistency fixes |
| Felix | 02.07.02, 02.10.01, 02.08.01, 02.07.03, 02.10.02, T-14, 03.08.01 | ✅ All 7 merged | — |
| Shail | 02.04.06, T-12, 02.04.02, 02.06.01, 02.04.08, 01.04.02 | ✅ All 6 merged | — |
| Angad | 03.05.01, 03.06.01, 03.01.01, 03.02.01, 03.03.01, 03.12.01, 03.07.01 | ✅ All 7 merged | — |
| Ihsan | 02.11.01, 01.05.02, 01.06.02, 01.07.02, 01.13.01, 01.13.02, 03.09.01, 03.10.01 | ✅ All 8 merged | — |

---

## Missed work and what we learned

| What was missed | Why | Next time |
|---|---|---|
| Nothing merged in Week 1 | The week went on the Part 3 feedback, the new course stories and planning the rounds | Plan the rounds in the first lab so coding starts the same week |
| The real lottery status on My Campsites ([#163](https://github.com/CMPUT301F26vipers/vipers-camp/pull/163)) was merged, reverted ([#169](https://github.com/CMPUT301F26vipers/vipers-camp/pull/169)) and reopened as [#173](https://github.com/CMPUT301F26vipers/vipers-camp/pull/173), merged on Nov 30 | The reviewer merged it by accident while the review was still going, so it was reverted the same day and opened again as #173 | Only the author merges, and only after the reviewer approves on GitHub |
| CI failures that only showed on the CI emulator (e.g. rows below the screen on a small phone) | Tests were only run on our own, bigger phones | Run the intent tests on a small screen too, or scroll to rows before tapping them |
| Merge conflicts in shared files (`AppContainer`, `AppNavigation`, the repositories) | Several stories added to the same files in the same days | Merge main often, and say in the PR when it touches a shared file |
| Most PRs merged in the second half of the part | Later rounds waited on the shared pieces from Rounds 1 and 2 | Keep the shared pieces small so they can merge in the first week |

