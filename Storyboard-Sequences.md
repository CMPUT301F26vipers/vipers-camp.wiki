# Storyboard Sequences

Each storyboard starts from where that user begins: the entrant boards from app launch (Welcome on first launch, then Home), the owner boards from My Campsites (the Campsites tab) and the admin boards from Admin Home (the Admin tab, which only admin profiles see). Each one follows the user through every screen they reach. The US numbers above each screen are the user stories that step covers; the hand shows what the user taps, and arrows show the order. The mockup for every screen is on the [[UI Mockup]] page. Click an image to see it full size.

## Use-case flows

### Storyboard A1 · Entrant: launch, search, scan, join and rate
![Storyboard A1 · Entrant: launch, search, scan, join and rate](images/Storyboard-01-SSB1-Entrant-Flows.png)

*Part 4 Sequence Updates:*
- **Open in Maps (E05 $\rightarrow$ External Maps):** When a campsite has saved coordinates, tapping "Open in Maps" on E05 launches Google Maps via geo-URI. Pressing Android Back returns cleanly to E05.
- **Rate and Review Stay (E05 / E14b $\rightarrow$ E09):** Tapping "Rate" opens the updated Rate & Review dialog (E09). Selecting stars and writing a review updates the campsite's rating stats and appends the stay review to E05's reviews list.

### Storyboard A2 · Entrant: win and reserve, managing reservations, profile and switching to the owner side
![Storyboard A2 · Entrant: win and reserve, managing reservations, profile and switching to the owner side](images/Storyboard-02-SSB1b-Entrant-Flows-2.png)

*Part 4 Sequence Updates:*
- **Message Owner Navigation Edge (E15 $\rightarrow$ E17):** Entrant opens Reservation Details (E15) and taps "Message Owner", navigating directly to the Messages conversation thread (E17, US 01.14.01).

### Storyboard A3 · Entrant: losing the draw, other notifications, past reservations and CSV, rest of Profile
![Storyboard A3 · Entrant: losing the draw, other notifications, past reservations and CSV, rest of Profile](images/Storyboard-03-SSB1c-Entrant-Flows-3.png)

*Part 4 Sequence Updates:*
- **Past Reservation Review (E14b $\rightarrow$ E09):** Completed stays show the "Completed" chip and a "Rate" action, enabling review submission directly from past reservation history.

### Storyboard B · Campsite Owner: campsites, QR, availability, lotteries and reservations
![Storyboard B · Campsite Owner: campsites, QR, availability, lotteries and reservations](images/Storyboard-04-SSB2-Owner-Flows.png)

*Part 4 Sequence Updates:*
- **Owner Open in Maps (O04 → External Maps):** When coordinates are saved, tapping "Open in Maps" launches Google Maps via geo-URI; pressing Android Back returns cleanly to O04.
- **Early Draw Sequence (O09 → Draw Confirmation → Results):** On Lottery Details (O09), the lottery creator taps "Draw Now" → confirms in "Draw Now?" dialog → the draw runs, status transitions to Drawn, and the result summary ("Draw done: X of Y entrants won") is displayed.
- **Multi-Campsite Picker (O08 / O10, US 02.04.02):** The owner can select multiple active campsites they own to include in a single lottery.
- **Cross-Owner Lottery Invitation (O08 / O10 → E10 → O09, US 02.04.08):** The lottery creator selects another owner's campsite from the optional invitation section. The invited owner receives a lottery invitation in Notifications (E10), opens Lottery Details (O09), and taps "Accept Invite". Once ownership and availability are validated, the campsite joins the shared lottery.
- **Shared Lottery Management (O09 → O11 / O12):** Participating owners can view the shared waiting list, send notification broadcasts and remove their own campsites. Removing their last campsite revokes their co-owner access. Only the lottery creator can edit the lottery, invite additional campsites or run the manual draw.
- **Shared Lottery Reservation (E10 → E11):** Entrants from the participating campsites join the same waiting list. Winners can select an eligible accepted campsite and its available nights when reserving.

### Storyboard B2 · Campsite Owner: past and cancelled bookings, sent notifications
![Storyboard B2 · Campsite Owner: past and cancelled bookings, sent notifications](images/Storyboard-05-SSB2b-Owner-Flows-2.png)

### Storyboard C · Admin: removing campsites, profiles and images, the Notification Log and the Message Log
![Storyboard C · Admin](images/Storyboard-06-SSB3-Admin-Flows.png)

### Storyboard C2 · Admin: removing a user from the list
![Storyboard C2 · Admin: removing a user from the list](images/Storyboard-07-SSB3b-Admin-Flows-2.png)

### Storyboard C3 · Admin: moderating campsite ratings and reviews (A10)
- **Remove Campsite Rating Flow (US 03.09.01):**
  1. An administrator opens Campsite Details (E05/A10).
  2. The Admin Ratings list shows each active entrant rating with an individual "Remove" button.
  3. The admin taps "Remove" on an unfair or policy-violating rating.
  4. The confirmation dialog `dialog_remove_rating` ("Remove rating?") is presented.
  5. The admin confirms → `removeRating` executes inside an atomic Firestore transaction.
  6. The rating is marked `ratingRemoved = true`, its stars are subtracted from `ratingSum`, and `ratingCount` is decremented. The campsite's average rating reflects the updated totals.
- **Remove Policy-Violating Review Flow (US 03.10.01):**
  1. An administrator opens Campsite Details (E05/A10).
  2. In the Reviews section, each visible review card displays a "Remove" button.
  3. The admin taps "Remove" on an offensive or abusive review.
  4. The confirmation dialog `dialog_remove_review` ("Remove review?") is presented.
  5. The admin confirms → `removeReview` marks the rating record `reviewRemoved = true`.
  6. The review text is excluded from `hasVisibleReview` and disappears from the campsite details screen, while preserving the entrant's numerical star rating and campsite rating totals.

## Customer scenarios

The three scenarios from the project description, shown step by step.

### Scenario 1 · Banff: scan a poster, win, then decline
![Scenario 1 · Banff: scan a poster, win, then decline](images/Storyboard-08-SSC1-Scenario-1-Banff.png)

### Scenario 2 · Hinton–Grande Cache: an owner publishes a campsite and a lottery
![Scenario 2 · Hinton–Grande Cache: an owner publishes a campsite and a lottery](images/Storyboard-09-SSC2-Scenario-2-Hinton.png)

### Scenario 3 · Jasper: no lottery, win elsewhere, then a forest fire
![Scenario 3 · Jasper: no lottery, win elsewhere, then a forest fire](images/Storyboard-10-SSC3-Scenario-3-Jasper.png)
