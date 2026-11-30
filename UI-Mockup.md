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
  - **Owned Campsites Only (US 02.04.02):** Multi-campsite lotteries only permit selection from campsites owned by the current owner. Other owners' campsites are excluded from the picker and validated on save.
- **O09 (Lottery Details Screen):**
  - **Draw Now Action (US 02.05.01a):** An owner can run the draw early before registration deadline. A "Draw Now" button is available while registration is open and the lottery has not yet been drawn.
  - **Draw Confirmation Dialog:** Tapping "Draw Now" displays a "Draw Now?" confirmation dialog warning that registration will close and winners will be picked immediately.
  - **Post-Draw Summary Banner:** Once drawn, the screen updates with a result line (e.g. "Draw done: 2 of 3 entrants won") and unlocks the Waiting List (O11) and notification broadcast actions (O12).

## Admin (A00–A10)
![Admin screens](images/UI-Mockups-6-Admin.png)

### Admin · Remove Campsite Ratings & Reviews (A10)
When an admin views a campsite's details screen, each rating and review is displayed with a "Remove" button. Tapping "Remove" prompts a confirmation dialog before removing the review or rating. Removing a review takes down the offensive text while leaving the star rating intact; removing a rating adjusts the campsite's average.

## Stories without their own screen
- US 02.05.01a and 02.05.01b (the random draw, which starts automatically when registration closes) and T-12 (the replacement draw) run in the background. Their results appear on the Waiting List (O11) and in Notifications (E10).
- Each screen's code (E07c, E15d, …) matches the name of the screen on the design canvas.
- US 01.09.01 (device identity) has no screen of its own; it's why the Welcome screen (E01) asks for no password.
