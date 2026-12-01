# User Interface Mockups

Mockups of every screen in the app, grouped by user. Each screen shows its name, a short description, and the user stories it covers (US numbers). Any user can use the Entrant and Campsite Owner screens; only admin profiles can reach the Admin screens. Click an image to see it full size.

## Entrant · Browsing and Joining (E01–E09)
![Entrant browsing and joining](images/UI-Mockups-1-Entrant-Browse-and-Join.png)

### Screen Updates & Part 4 Features (E01–E09)
- **E05 (Campsite Details):**
  - **Full Promo Photo:** Features the campsite's full promo photo at the top (`FullPhoto`, US 02.01.02b), falling back to a nature placeholder when none is uploaded.
  - **Open in Maps (`CampsiteMapButton`):** An "Open in Maps" button is displayed in the location section when the campsite has saved coordinates (US 02.01.02c, T-04). Tapping launches external maps; Android Back returns to the details screen.
  - **Entrant Reviews (US 01.13.02):** Shows a "Reviews" section below details, newest first, with author display name (`ProfileRepository.getDisplayName`), star rating, formatted date, and review text.
- **E09 (Rate & Review Dialog):**
  - Updated from star-only (US 01.13.01) to include both 1–5 star selection and a written review text box (US 01.13.02).
  - Selected stars default to 5 for a first rating. Re-rating replaces the existing rating and review text.

## Entrant · Winning and Reserving (E10–E16)
![Entrant winning and reserving](images/UI-Mockups-2-Entrant-Win-and-Reserve.png)

### Screen Updates & Part 4 Features (E10–E16)
- **E10 (Notifications Screen):**
  - **Cross-Owner Lottery Invitations (US 02.04.08):** Owners receive a lottery invitation (`LOTTERY_INVITE`) when another owner invites their campsite to a shared lottery. Tapping the notification opens Lottery Details (O09), where the invited owner can accept the invitation.
- **E14b (My Reservations - Past Tab):**
  - Completed reservations feature a "Completed" status chip (US 01.06.02).
  - Eligible completed stays display a direct **"Rate"** button opening the Rate & Review dialog (E09) directly from reservation history (US 01.13.01, US 01.13.02).
- **E15 (Reservation Details):**
  - **Story Label:** Updated from legacy `W-02` to **US 01.14.01** (Message Owner).
  - Includes a direct "Message Owner" action navigating to the conversation thread (E17).

## Entrant · Messages, Profile and Settings (E17–E21)
![Entrant messages, profile and settings](images/UI-Mockups-3-Entrant-Messages-Profile-Settings.png)

### Screen Updates & Part 4 Features (E17–E21)
- **E17 (Messages Screen):**
  - **Story Label:** Updated from legacy `W-02` to **US 01.14.01** (Message Owner).
  - Displays real-time two-way messaging between entrant and owner for the reservation.
- **E18 (Profile Screen):**
  - Story labels: **US 01.07.03** (Edit Profile details), **US 01.08.01** (Delete Profile), and **US 01.08.02** (Profile Photo upload and removal).

## Campsite Owner · Campsite Management (O01–O07)
![Owner campsite management](images/UI-Mockups-4-Owner-Campsite-Management.png)

### Screen Updates & Part 4 Features (O01–O07)
- **O04 (Owner Campsite Screen):**
  - **Full Promo Photo:** Renders the full campsite promo photo at the top (`FullPhoto`, US 02.01.02b), falling back to a nature placeholder when none is set.
  - **Open in Maps (`CampsiteMapButton`):** An "Open in Maps" button appears in the location section when the campsite has saved coordinates (US 02.01.02c, T-04). Tapping launches external maps; Android Back returns to O04.

## Campsite Owner · Lotteries and Reservations (O08–O16)
![Owner lotteries and reservations](images/UI-Mockups-5-Owner-Lotteries-and-Reservations.png)

### Screen Updates & Part 4 Features (O08–O16)
- **O08 & O10 (Create Lottery & Edit Lottery):**
  - **Multiple Owned Campsites (US 02.04.02):** Owners can select multiple active campsites they own to include in one lottery.
  - **Cross-Owner Lotteries (US 02.04.08):** The "Invite Other Owners' Campsites (Optional)" section allows the creator to invite campsites owned by other users. Invited campsites remain pending until their owners accept the invitation.
  - **Accepted Co-Owner Campsites:** The edit form displays accepted co-owner campsites separately. Only the lottery creator can edit the lottery or invite additional campsites.
- **O09 (Lottery Details Screen):**
  - **Lottery Invitation (US 02.04.08):** Invited owners see a "Lottery Invitation" card with an "Accept Invite" action. Acceptance validates campsite ownership and availability before adding the campsite to the shared lottery.
  - **Shared Ownership:** Participating owners can view the shared waiting list, send notifications and remove their own campsites. Removing their last campsite revokes their co-owner access.
  - **Draw Now Action (US 02.05.01a):** The lottery creator can run the draw early before the registration deadline. A "Draw Now" button is available while registration is open and the lottery has not yet been drawn.
  - **Draw Confirmation Dialog:** Tapping "Draw Now" displays a "Draw Now?" confirmation dialog warning that registration will close and winners will be picked immediately.
  - **Post-Draw Summary Banner:** Once drawn, the screen updates with a result line (e.g. "Draw done: 2 of 3 entrants won"). Participating owners can view the Waiting List (O11) and send notification broadcasts (O12).

## Admin (A00–A10)
![Admin screens](images/UI-Mockups-6-Admin.png)

### Screen Updates & Part 4 Features (A00–A10)
- **A01 (Admin Home):** The landing screen for administrators (only visible if `isAdmin == true`), linking to Campsites (A02), Profiles (A04), Images (A07), Notification Log (A09), and Message Log (A09).
- **A02 / A03 (Browse Campsites & Remove Campsite Dialog):** Search and browse all registered campsites with owner names. "Remove" button prompts A03 dialog and cascades cancellations to active reservations.
- **A04 / A04b / A05 / A06 (Browse Profiles, Details & Remove Profile Dialog):** Browse all users, view their owned campsites, and remove policy-violating profiles.
- **A07 / A07b / A08 (Browse Images, Preview & Remove Image Dialog):** Grid of all uploaded promo and profile images. Tapping opens full preview (A07b) with "Remove" action (A08) to remove offending photos.
- **A09 / A09b (Notification Log & Message Log Conversation):** System logs displaying chronological notifications across the app and full entrant-owner conversation threads for any reservation.
- **A10 (Campsite Moderation · Remove Ratings & Reviews):**
  - When an administrator views `CampsiteDetailsScreen` (mockup E05/A10), moderation controls become visible:
    1. **Ratings Section (US 03.09.01):** Displays active entrant ratings with author name, stars (1–5), and a "Remove" button. Tapping "Remove" opens the confirmation dialog (`dialog_remove_rating`), which marks the rating as removed (`ratingRemoved = true`), subtracts the stars from `ratingSum` and decrements `ratingCount` in an atomic transaction.
    2. **Reviews Moderation (US 03.10.01):** Each visible review card displays an individual "Remove" button. Tapping "Remove" opens the confirmation dialog (`dialog_remove_review`), soft-deleting the review (`reviewRemoved = true`) to take down offensive text while leaving the entrant's star rating and campsite averages intact.

## Stories without their own screen
- US 02.05.01a and 02.05.01b (the random draw, which starts automatically when registration closes) and T-12 (the replacement draw) run in the background. Their results appear on the Waiting List (O11) and in Notifications (E10).
- Each screen's code (E07c, E15d, …) matches the name of the screen on the design canvas.
- US 01.09.01 (device identity) has no screen of its own; it's why the Welcome screen (E01) asks for no password.
