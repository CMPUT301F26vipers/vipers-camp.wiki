# CRC Cards

> **Initial object-oriented analysis for Project Part 2.** This page covers the most important classes we expect to need. Names, responsibilities and collaborators will change as we build the app, and we will keep this page up to date.

### Contents

- **Model:** [UserProfile](#userprofile) · [Campsite](#campsite) · [AvailabilityCalendar](#availabilitycalendar) · [Lottery](#lottery) · [LotteryEntry](#lotteryentry) · [Reservation](#reservation) · [Notification](#notification) · [Message](#message) · [Rating](#rating) · [ImageAsset](#imageasset)
- **Data:** [ProfileRepository](#profilerepository) · [CampsiteRepository](#campsiterepository) · [LotteryRepository](#lotteryrepository) · [ReservationRepository](#reservationrepository) · [NotificationRepository](#notificationrepository) · [MessageRepository](#messagerepository) · [ImageRepository](#imagerepository)
- **Controllers:** [DeviceIdentityManager](#deviceidentitymanager) · [ProfileController](#profilecontroller) · [CampsiteSearchController](#campsitesearchcontroller) · [CampsiteController](#campsitecontroller) · [LotteryController](#lotterycontroller) · [LotteryDrawer](#lotterydrawer) · [DrawAndNotifyWorker](#drawandnotifyworker) · [ReservationController](#reservationcontroller) · [CsvExporter](#csvexporter) · [NotificationService](#notificationservice) · [MessageController](#messagecontroller) · [AdminController](#admincontroller) · [DeletionService](#deletionservice)
- **Views:** [Screens in the storyboard](#screens-in-the-storyboard) · [MainActivity](#mainactivity) · [HomeScreen](#homescreen) · [MyReservationsScreen](#myreservationsscreen) · [MyCampsitesScreen](#mycampsitesscreen) · [NotificationsScreen](#notificationsscreen) · [ProfileScreen](#profilescreen) · [AdminHomeScreen](#adminhomescreen)

---

## Model layer

### UserProfile

*One person using the app, identified by their device. The same profile can act as entrant, owner and admin; there is no separate owner account.*

| Responsibilities | Collaborators |
|---|---|
| Know its user ID, which is the device identity | — |
| Know name (required), email and phone (optional); reject badly formatted email or phone | — |
| Know its profile image, if any | ImageAsset |
| Know whether the user wants notifications (on by default) | — |
| Know whether it has admin rights (`isAdmin`, set by hand in the Firestore console) | — |
| Know when the profile was created (shown to admins as "Joined") | — |

### Campsite

*A campsite an owner lists. Entrants search for it and join its lotteries.*

| Responsibilities | Collaborators |
|---|---|
| Know its owner, name, address, region, description/amenities, maximum occupancy and tags | UserProfile |
| Know its nightly price in whole cents (`Long`), its optional rules and its optional cancellation policy | — |
| Check that the required fields are filled in: name, address, region, maximum occupancy (a whole number of at least 1) and nightly price (0 or more) | — |
| Know its optional promo image and optional map coordinates | ImageAsset |
| Know its average rating and rating count ("No ratings yet" when the count is 0) | Rating |
| Know whether it has been removed, so every list and search skips it | — |

### AvailabilityCalendar

*The nights one campsite can be booked, and which of those nights are taken.*

| Responsibilities | Collaborators |
|---|---|
| Know which nights the owner marked available | Campsite |
| Mark a date range or a single night available or unavailable; refuse past nights and nights that are already reserved | — |
| Know which nights are held by Confirmed reservations | Reservation |
| Tell which nights in a range are free (available and not reserved) | — |
| Hold nights for a new reservation; release them when a reservation is cancelled or rejected | Reservation |

### Lottery

*One lottery: a registration period, a booking period and a draw for one or more campsites.*

| Responsibilities | Collaborators |
|---|---|
| Know its owner and the list of campsites it covers | UserProfile, Campsite |
| Know the range of nights it offers | AvailabilityCalendar |
| Know its registration and booking periods; check that registration ends after it starts and that booking starts after registration ends; when creating, also check that registration does not start in the past | — |
| Know the number of winners (at least 1) and the optional waiting-list limit | — |
| Work out its status from the clock and whether the draw has run: Upcoming, Open, Drawn or Closed. The screens show Open as "Registration open" ("Lottery open" in lists) and Drawn as "Booking period" | — |
| Know when the draw ran | — |
| Tell whether registration is open and how many waiting-list spots are left | LotteryEntry |
| Tell whether it can still be edited (only until registration ends; the limit can never drop below the current number of entrants) | LotteryEntry |
| Know whether it was removed together with its campsite | Campsite |

### LotteryEntry

*One entrant's place on one lottery's waiting list.*

| Responsibilities | Collaborators |
|---|---|
| Know its ID (`lotteryId_userId`), so a user can join a waiting list only once | Lottery, UserProfile |
| Know the group size and join time | — |
| Know its status: Waiting, Won, Lost, Declined, Reserved, Expired or Removed | — |
| Tell whether the entrant can still leave (Waiting and the draw has not run) | Lottery |
| Tell whether the win can still be used (Won and the booking period is open) | Lottery |
| Tell whether the win has expired (Won and the booking period has ended) | Lottery |

### Reservation

*A winner's booking of specific nights at one campsite.*

| Responsibilities | Collaborators |
|---|---|
| Know its reservation number, entrant, campsite, lottery entry, check-in, check-out and group size | UserProfile, Campsite, LotteryEntry |
| Know its total price in cents, fixed at the nightly price on the day it was reserved | Campsite |
| Know when the entrant accepted the campsite rules (`rulesAcceptedAt`) | — |
| Know its status: Confirmed, Cancelled (by the entrant) or Rejected (by the owner); know when it was cancelled or rejected and, for a rejection only, the owner's reason | — |
| Tell whether it is Active (Confirmed and check-out today or later) or Past (everything else: completed, cancelled or rejected stays) | — |
| Tell whether it can be cancelled (Confirmed and check-in has not passed) | — |
| Tell whether the stay can be rated (Confirmed and check-out has passed) | — |

### Notification

*One item in a user's inbox. All notifications are kept in one top-level collection, which also serves as the admin notification log.*

| Responsibilities | Collaborators |
|---|---|
| Know its recipient, sender (the system, an owner or an admin), campsite, text and time | UserProfile, Campsite |
| Know its type: WON, NOT_SELECTED, RESERVATION_CONFIRMED, RESERVATION_CANCELLED, RESERVATION_REJECTED, OWNER_BROADCAST, NEW_MESSAGE or CAMPSITE_REMOVED | — |
| Know what to open when tapped (the Reserve screen, a reservation, a message thread or a campsite) | Lottery, Reservation |
| Know whether it has been read, and whether it has already been shown as a device notification | — |
| Know its batch ID: every notification created by one send (a draw's results, an owner broadcast or a removal notice) shares it, so the owner's sent list and the admin log can show one row per send with its recipient count | Lottery |
| Reject an empty owner message | — |

### Message

*One message in the thread between an owner and the entrant who holds a reservation.*

| Responsibilities | Collaborators |
|---|---|
| Know its reservation (which identifies the thread), sender, text and time | Reservation, UserProfile |
| Reject an empty message | — |
| Stay stored so admins can review it | — |

### Rating

*One entrant's star rating of one campsite.*

| Responsibilities | Collaborators |
|---|---|
| Know the campsite, the entrant and 1 to 5 stars | Campsite, UserProfile |
| Use the ID `campsiteId_userId`, so rating again replaces the old rating | — |

### ImageAsset

*A record of one uploaded image, so admins can browse every image.*

| Responsibilities | Collaborators |
|---|---|
| Know its storage location, who uploaded it and what it belongs to (a campsite or a profile) | Campsite, UserProfile |
| Know the label shown in the admin browser (campsite name or user name) | — |

---

## Data layer

Each repository gets its Firestore or Storage instance passed in, so tests can use a fake one. Repositories list only the model classes they store; the controllers that call them list the repository instead.

### ProfileRepository

*Reads and writes user profiles in Firestore.*

| Responsibilities | Collaborators |
|---|---|
| Load the profile for the device's user ID, or report that none exists yet (first launch) | UserProfile, DeviceIdentityManager |
| Create and update profiles, including the notification setting | UserProfile, ProfileController |
| Look up a display name by user ID; return "Deleted user" if the profile no longer exists | UserProfile, LotteryController, ReservationController |
| List all profiles for admins, with whether each one owns campsites | UserProfile, CampsiteRepository, AdminController |
| Hard-delete a profile | UserProfile, DeletionService, ProfileController |

### CampsiteRepository

*Reads and writes campsites in Firestore, together with the data kept under each campsite: its availability calendar and its ratings.*

| Responsibilities | Collaborators |
|---|---|
| Save new and edited campsites | Campsite, CampsiteController |
| Search campsites by name prefix, ignoring case and skipping removed campsites | Campsite, CampsiteSearchController |
| List one owner's campsites, and list all campsites for admins | Campsite, CampsiteController, AdminController, ProfileRepository |
| Load one campsite by ID (for details and QR links), or report "Campsite not found" if it was removed | Campsite, CampsiteController |
| Read and save the availability calendar | AvailabilityCalendar, CampsiteController |
| Save a rating and update the campsite's average in the same transaction | Rating, Campsite, ReservationController|
| Mark a campsite as removed | Campsite, DeletionService |

### LotteryRepository

*Reads and writes lotteries and their waiting-list entries in Firestore, including the join and draw transactions.*

| Responsibilities | Collaborators |
|---|---|
| Save new and edited lotteries; list a campsite's lotteries and find its active one | Lottery, LotteryController, CampsiteController |
| Load the current user's entry for a lottery, if there is one | LotteryEntry, LotteryController|
| Add an entry in a transaction that refuses duplicates, a full waiting list, and joins outside the registration period | LotteryEntry, Lottery, LotteryController |
| Delete a Waiting entry | LotteryEntry, LotteryController |
| Listen to a waiting list in real time | LotteryEntry, LotteryController, NotificationService |
| Find lotteries whose registration has ended but whose draw has not run | Lottery, DrawAndNotifyWorker |
| Find Won entries whose booking period has ended | LotteryEntry, Lottery, DrawAndNotifyWorker |
| Run the draw transaction: check the draw has not already run, write every entry's status, mark the lottery Drawn and record when the draw ran | Lottery, LotteryEntry, LotteryDrawer |
| Run the replacement transaction: mark the chosen Lost entry Won, at most once per decline | LotteryEntry, LotteryDrawer |
| Mark lotteries and entries as removed | Lottery, LotteryEntry, DeletionService |

### ReservationRepository

*Reads and writes reservations in Firestore, including the transactions that hold and release nights.*

| Responsibilities | Collaborators |
|---|---|
| Create a reservation in a transaction that also holds its nights and sets the entry to Reserved; fail if another winner took any of those nights first | Reservation, AvailabilityCalendar, LotteryEntry, ReservationController |
| Cancel or reject a reservation in a transaction that releases its nights | Reservation, AvailabilityCalendar, ReservationController |
| Load one reservation by ID | Reservation, ReservationController |
| List an entrant's reservations, and the reservations for an owner's campsites | Reservation, ReservationController |
| Cancel every Confirmed reservation for a campsite or a user | Reservation, DeletionService |

### NotificationRepository

*Reads and writes inbox notifications in Firestore.*

| Responsibilities | Collaborators |
|---|---|
| Write notifications, including owner broadcasts | Notification, NotificationService |
| Listen to one user's inbox, newest first; mark items as read | Notification, NotificationService |
| Find inbox items that have not yet been shown on the device | Notification, DrawAndNotifyWorker |
| List one owner's sent broadcasts, one row per batch with its recipient count | Notification, NotificationService |
| List every notification for the admin Notification Log, newest first, one row per batch | Notification, AdminController |

### MessageRepository

*Reads and writes owner–entrant message threads in Firestore.*

| Responsibilities | Collaborators |
|---|---|
| Save a message, and listen to one reservation's thread in order | Message, MessageController |
| List all threads, most recent first, for the admin message log | Message, AdminController |

### ImageRepository

*Uploads and deletes images in Firebase Storage, and keeps a record of each one.*

| Responsibilities | Collaborators |
|---|---|
| Upload an image to Firebase Storage and record an ImageAsset for it | ImageAsset, ProfileController, CampsiteController |
| List all ImageAssets for the admin image browser | ImageAsset, AdminController |
| Delete an image from storage, together with its record | ImageAsset, DeletionService, ProfileController, CampsiteController, AdminController |

---

## Controllers (Logic Layer)

Each controller lists the screens it serves.

### DeviceIdentityManager

*Works out who the current user is from their device, with no username or password.*

| Responsibilities | Collaborators |
|---|---|
| Get a stable ID for this device that stays the same across restarts | — |
| At launch, decide whether to open the Welcome screen (no profile yet) or Home | ProfileRepository, WelcomeScreen, HomeScreen |
| Keep the current user's ID and profile, and give them to the rest of the app | UserProfile, ProfileRepository |
| Treat the device as new once its profile has been deleted, and go back to the Welcome screen | WelcomeScreen |

### ProfileController

*Handles a user creating, editing and deleting their own profile, and their settings.*

| Responsibilities | Collaborators |
|---|---|
| Create the profile from the Welcome screen; Continue stays disabled until a name is entered | UserProfile, ProfileRepository, WelcomeScreen |
| Load and save name, email and phone; check the email and phone formats and show errors next to the fields | UserProfile, ProfileRepository, ProfileScreen |
| Change or remove the profile photo | ImageRepository, ProfileScreen |
| Turn notifications on or off, and keep the choice after restarts | UserProfile, ProfileRepository, SettingsScreen |
| Delete the user's own profile after confirmation, then return to the Welcome screen | DeletionService, DeviceIdentityManager, ProfileScreen |

### CampsiteSearchController

*Turns the entrant's search text and filters into a ranked list of campsites.*

| Responsibilities | Collaborators |
|---|---|
| Get name-prefix results, then apply the region, date-range and guest filters on the device | CampsiteRepository, Campsite, AvailabilityCalendar, HomeScreen |
| Combine the filters (including optional preferred tags) with the search text; clear all filters | HomeScreen |
| Give the Home screen the result list, result count and loading or empty state ("No campsites found") | HomeScreen |
| Mark which results have an active lottery | LotteryRepository |
| When filters are set, score each result from 0 to 100% (free requested nights 50%, preferred tags matched 30%, rating 20%) and sort by best match, breaking ties by rating; show no score when no filters are set. The score is a pure function, so it is easy to unit test | Campsite, AvailabilityCalendar, HomeScreen |

### CampsiteController

*Loads campsites for the details screens, and handles an owner's work on their own campsites: details, photo, location, availability and QR code.*

| Responsibilities | Collaborators |
|---|---|
| Load one campsite for the entrant's details screen, or report "Campsite not found" if it was removed | CampsiteRepository, CampsiteDetailsScreen |
| Show the campsite's location on an OpenStreetMap (osmdroid) map, and open a larger map or the phone's maps app when tapped; hide the map when there is no location | Campsite, CampsiteDetailsScreen, OwnerCampsiteScreen |
| List the user's own campsites with location and lottery status | CampsiteRepository, LotteryRepository, MyCampsitesScreen |
| Validate and save a new campsite (Publish) or an edited one; only its owner can edit it | Campsite, CampsiteRepository, CampsiteFormScreen |
| Upload, replace or remove the promo image; keep the other fields if the upload fails | ImageRepository, CampsiteFormScreen |
| Look up the address with Android's Geocoder (up to 5 places, no API key), show each place's latitude and longitude so the owner can check it, and save the chosen coordinates | Campsite, CampsiteFormScreen |
| Load the owner's view of a campsite: its details, map and lotteries with their status | CampsiteRepository, LotteryRepository, OwnerCampsiteScreen |
| Load and save availability (date ranges and single nights); booked and past nights cannot be changed | AvailabilityCalendar, CampsiteRepository, AvailabilityScreen |
| Generate the campsite's QR code on demand with ZXing (a link holding the campsite ID, so it is the same every time; never stored in Firestore), and save the image to the device for printing | Campsite, OwnerCampsiteScreen |

### LotteryController

*Handles what owners and entrants do with a lottery before its draw: creating, editing, joining, leaving and viewing the waiting list.*

| Responsibilities | Collaborators |
|---|---|
| Validate and create a lottery for one or more of the owner's own campsites | Lottery, LotteryRepository, LotteryFormScreen |
| Edit a lottery: only its owner can, and only until registration ends (after that it is read-only and the screen says why); the registration start may already be past while registration is open, and the waiting-list limit cannot go below the current number of entrants | Lottery, LotteryRepository, LotteryFormScreen |
| Join: check that the group size is between 1 and the campsite's maximum occupancy, then add the entry | LotteryEntry, Campsite, LotteryRepository, CampsiteDetailsScreen |
| Leave the waiting list before the draw | LotteryEntry, LotteryRepository, CampsiteDetailsScreen |
| Give the Campsite Details screen the active lottery's registration deadline, time left and spots left, or "No active lottery" | Lottery, LotteryRepository, CampsiteDetailsScreen |
| Give the Campsite Details screen the user's own entry: on the waiting list (with group size), won, or not selected | LotteryEntry, LotteryRepository, CampsiteDetailsScreen |
| Give the owner one lottery's nights, periods, number of winners, status and number joined | Lottery, LotteryRepository, LotteryDetailsScreen |
| Give the owner a live waiting list with names, group sizes, join times and statuses, filtered by All, Won or Lost, plus the count against the limit and when the draw ran | LotteryEntry, LotteryRepository, ProfileRepository, WaitingListScreen |

### LotteryDrawer

*Runs the random draw for a lottery, and the replacement draw when a winner declines.*

| Responsibilities | Collaborators |
|---|---|
| Randomly pick the set number of winners from the Waiting entries (everyone, if fewer joined) and mark the rest Lost | Lottery, LotteryEntry |
| Run the draw through a transaction, so it happens only once even if several devices start it | LotteryRepository |
| Close a lottery with an empty waiting list, with no winners and no error | Lottery |
| Send exactly one WON or NOT_SELECTED notification to each entrant after the draw | NotificationService |
| Replacement draw: when a winner declines while the booking period is open, randomly pick one Lost entry and mark it Won through a transaction (at most one replacement per decline); if nobody is left, do nothing | LotteryEntry, LotteryRepository |
| Send the replacement winner a WON notification | NotificationService |
| Use an injected `Random`, so tests are repeatable | — |

### DrawAndNotifyWorker

*The background job that keeps lotteries moving while nobody has the app open.*

| Responsibilities | Collaborators |
|---|---|
| Find lotteries whose registration has ended and start their draw; never start one early | LotteryRepository, LotteryDrawer |
| Find unused wins whose booking period has ended and mark them Expired | LotteryRepository, LotteryEntry |
| Show new inbox items as Android notifications, at most once each, skipping users who turned notifications off | NotificationService, NotificationRepository |

### ReservationController

*Handles a reservation from start to finish: reserving or declining a win, cancelling, rejecting, listing and rating the stay.*

| Responsibilities | Collaborators |
|---|---|
| Give the Reserve screen the won lottery's campsites, their free nights (taken nights greyed out), the nightly price, the total and the booking deadline, or say the offer has expired | LotteryEntry, Lottery, AvailabilityCalendar, Campsite, ReserveScreen |
| Reserve: check that the win is usable, the group size fits and the rules were accepted; create the reservation, send the confirmation and show the Reservation Confirmed screen | Reservation, ReservationRepository, NotificationService, ReserveScreen, ReservationConfirmedScreen |
| Decline a win: set the entry to Declined; if the booking period is still open, ask for one replacement draw | LotteryEntry, LotteryRepository, LotteryDrawer, ReserveScreen |
| Cancel (entrant): only a Confirmed reservation whose check-in has not passed; release the nights and send a cancellation notification | Reservation, ReservationRepository, NotificationService, ReservationDetailsScreen |
| Reject (owner): require a reason; release the nights and tell the entrant why | Reservation, ReservationRepository, NotificationService, OwnerReservationDetailsScreen |
| List an entrant's Active and Past reservations, and an owner's Active, Past and Cancelled ones (the Cancelled tab shows both cancelled and rejected stays) | Reservation, ReservationRepository, MyReservationsScreen, OwnerReservationsScreen |
| Give a details screen one reservation, with the entrant's name and contact details for the owner | Reservation, ReservationRepository, ProfileRepository, ReservationDetailsScreen, OwnerReservationDetailsScreen |
| Show Rate on Campsite Details only to an entrant with a completed stay there; save 1 to 5 stars, replacing any earlier rating | Reservation, Rating, CampsiteRepository, CampsiteDetailsScreen |

### CsvExporter

*Turns a reservation into a CSV file the user can keep outside the app.*

| Responsibilities | Collaborators |
|---|---|
| Build a CSV with a header row: reservation number, campsite, location, check-in, check-out, group size, total price, status | Reservation, Campsite |
| Escape commas and quotes so the file opens correctly in a spreadsheet app | — |
| Write the file to the location chosen in the system save dialog; do nothing if the dialog is cancelled | ReservationDetailsScreen |

### NotificationService

*Decides who gets each notification and delivers it, in the inbox and as a device notification.*

| Responsibilities | Collaborators |
|---|---|
| Give every notification created by one send the same batch ID | Notification |
| Send the WON and NOT_SELECTED notifications that a draw asks for | Notification, NotificationRepository |
| Send the reservation confirmed, cancelled and rejected (with the owner's reason) notifications | Notification, Reservation, NotificationRepository |
| Send a non-empty owner broadcast to everyone on a lottery's waiting list, and list the owner's sent broadcasts | Notification, LotteryRepository, NotificationRepository, SendNotificationScreen, SentNotificationsScreen |
| Send a NEW_MESSAGE notification to the other side of a message thread | Notification, NotificationRepository |
| Send CAMPSITE_REMOVED notifications, with an admin as the sender, to entrants affected by a removal | Notification, NotificationRepository |
| Skip users who turned notifications off | UserProfile, ProfileRepository |
| Give the Notifications screen the user's inbox, and mark items as read | NotificationRepository, NotificationsScreen |
| Post an Android notification that opens the same screen as the inbox item; if permission was refused, use the inbox alone | MainActivity |

### MessageController

*Handles the message thread between an owner and the entrant who holds a reservation.*

| Responsibilities | Collaborators |
|---|---|
| Send a message on a reservation: the owner can message the entrant, and the entrant who made the reservation can reply (our two-way messaging feature); reject empty messages | Message, Reservation, MessageRepository, MessagesScreen |
| Show a thread in order, with the sender and time of each message | Message, MessageRepository, MessagesScreen |
| Ask for a NEW_MESSAGE notification to the other side | NotificationService |

### AdminController

*Loads the admin lists and logs, and passes confirmed removals to DeletionService.*

| Responsibilities | Collaborators |
|---|---|
| Show admin screens only when the current profile has admin rights | UserProfile, DeviceIdentityManager, AdminHomeScreen |
| List every campsite with its location and owner name, with search | CampsiteRepository, ProfileRepository, BrowseCampsitesScreen |
| List every profile with contact details and whether it owns campsites, with search; show one profile with the campsites it owns | ProfileRepository, CampsiteRepository, BrowseProfilesScreen, ProfileDetailsScreen |
| Show every uploaded image, labelled with the campsite or user it belongs to | ImageRepository, BrowseImagesScreen |
| Show the read-only Notification Log and Message Log (one screen with a tab for each), and one conversation from the Message Log | NotificationRepository, MessageRepository, LogsScreen, MessageLogConversationScreen |
| Pass a confirmed removal of a campsite, profile, owner or image to DeletionService | DeletionService, BrowseCampsitesScreen, BrowseProfilesScreen, ProfileDetailsScreen, BrowseImagesScreen |

### DeletionService

*Removes profiles, campsites, owners and images: deletes personal data and marks everything linked to it as removed.*

| Responsibilities | Collaborators |
|---|---|
| Delete a profile: hard-delete the profile and its photo, mark its waiting-list entries Removed, cancel its Confirmed reservations and release their nights, and remove every campsite it owns (as in the next row) | ProfileRepository, ImageRepository, LotteryRepository, ReservationRepository, CampsiteRepository, NotificationService |
| Remove a campsite: mark the campsite and its lotteries removed, delete its photo, cancel its Confirmed reservations and send CAMPSITE_REMOVED to those entrants | CampsiteRepository, LotteryRepository, ReservationRepository, ImageRepository, NotificationService |
| Remove a policy-violating owner: an admin-only version of deleting a profile (first row), with an optional reason | ProfileRepository |
| Remove one image, leaving a placeholder or the default avatar | ImageRepository |
| Let only admins remove other users' data; an admin cannot remove their own profile from the admin screens | UserProfile |

---

## Views (UI Layer)

Every screen in our storyboard is shown inside `MainActivity`. The six tab screens in the bottom navigation bar each get a card. Every other screen is listed as a collaborator on the controller that serves it and on the screen that opens it; the table below shows where. Screen layouts are on the [[UI Mockup]] page, and the codes match it.

### Screens in the storyboard

| Mockup code | Screen class | Mockup screen | Card, or collaborator on |
|---|---|---|---|
| E01 | `WelcomeScreen` | Welcome | [DeviceIdentityManager](#deviceidentitymanager), [MainActivity](#mainactivity), [ProfileController](#profilecontroller) |
| E02, E02b, E02c, A00 | `HomeScreen` | Home (Searching, No Results, Admin View) | Own card |
| E04 | — | Scan QR Code: the Google code scanner's own screen, so no class of ours; `MainActivity` starts it | — |
| E05, E05b, E07, E07b | `CampsiteDetailsScreen` | Campsite Details (No Lottery, Joined, Not Selected) | [CampsiteController](#campsitecontroller), [HomeScreen](#homescreen), [LotteryController](#lotterycontroller), [MainActivity](#mainactivity), [NotificationsScreen](#notificationsscreen), [ReservationController](#reservationcontroller) |
| E10 | `NotificationsScreen` | Notifications | Own card |
| E11 | `ReserveScreen` | Reserve | [NotificationsScreen](#notificationsscreen), [ReservationController](#reservationcontroller) |
| E13 | `ReservationConfirmedScreen` | Reservation Confirmed | [ReservationController](#reservationcontroller) |
| E14, E14b | `MyReservationsScreen` | My Reservations (Past) | Own card |
| E15, E15b, E15c | `ReservationDetailsScreen` | Reservation Details (Cancelled, Rejected) | [CsvExporter](#csvexporter), [MyReservationsScreen](#myreservationsscreen), [NotificationsScreen](#notificationsscreen), [ReservationController](#reservationcontroller) |
| E17 | `MessagesScreen` | Messages | [MessageController](#messagecontroller), [NotificationsScreen](#notificationsscreen) |
| E18, E18b | `ProfileScreen` | Profile (Saved) | Own card |
| E20, E20b | `SettingsScreen` | Settings (Notifications Off) | [ProfileController](#profilecontroller), [ProfileScreen](#profilescreen) |
| E21 | `PolicyScreen` | Policy | [ProfileScreen](#profilescreen) |
| O01 | `MyCampsitesScreen` | My Campsites | Own card |
| O02, O05 | `CampsiteFormScreen` | Add Campsite, Edit Campsite | [CampsiteController](#campsitecontroller), [MyCampsitesScreen](#mycampsitesscreen) |
| O04 | `OwnerCampsiteScreen` | Owner Campsite | [CampsiteController](#campsitecontroller), [MyCampsitesScreen](#mycampsitesscreen) |
| O07 | `AvailabilityScreen` | Availability | [CampsiteController](#campsitecontroller) |
| O08, O10 | `LotteryFormScreen` | Create Lottery, Edit Lottery | [LotteryController](#lotterycontroller) |
| O09 | `LotteryDetailsScreen` | Lottery Details | [LotteryController](#lotterycontroller) |
| O11 | `WaitingListScreen` | Waiting List | [LotteryController](#lotterycontroller) |
| O12 | `SendNotificationScreen` | Send Notification | [NotificationService](#notificationservice) |
| O13 | `SentNotificationsScreen` | Sent Notifications | [MyCampsitesScreen](#mycampsitesscreen), [NotificationService](#notificationservice) |
| O14, O14b, O14c | `OwnerReservationsScreen` | Owner Reservations (Cancelled, Past) | [MyCampsitesScreen](#mycampsitesscreen), [ReservationController](#reservationcontroller) |
| O15 | `OwnerReservationDetailsScreen` | Owner Reservation Details | [ReservationController](#reservationcontroller) |
| A01 | `AdminHomeScreen` | Admin Home | Own card |
| A02 | `BrowseCampsitesScreen` | Browse Campsites | [AdminController](#admincontroller), [AdminHomeScreen](#adminhomescreen) |
| A04 | `BrowseProfilesScreen` | Browse Profiles | [AdminController](#admincontroller), [AdminHomeScreen](#adminhomescreen) |
| A05 | `ProfileDetailsScreen` | Profile Details | [AdminController](#admincontroller) |
| A07 | `BrowseImagesScreen` | Browse Images | [AdminController](#admincontroller), [AdminHomeScreen](#adminhomescreen) |
| A09 | `LogsScreen` | Logs (Notification Log and Message Log tabs) | [AdminController](#admincontroller), [AdminHomeScreen](#adminhomescreen) |
| A09b | `MessageLogConversationScreen` | Message Log Conversation | [AdminController](#admincontroller) |

**Dialogs** belong to the screen they open over, and the action they confirm goes to that screen's controller: Filters (E03), Join Waiting List (E06), Leave Waiting List (E08), Rate Campsite (E09), Decline Win (E12), Download CSV (E15d), Cancel Reservation (E16), Delete Profile (E19), Find Location (O03), QR Code (O06), Reject Reservation (O16), Remove Campsite (A03), Remove Profile (A04b, A06), Image Preview (A07b) and Remove Image (A08).

### MainActivity

*The app's single activity: it holds the bottom navigation bar, switches between screens and starts the app's background work.*

| Responsibilities | Collaborators |
|---|---|
| Show the bottom navigation bar: Home, Reservations, Campsites, Notifications and Profile, plus Admin for admin profiles only | UserProfile, HomeScreen, MyReservationsScreen, MyCampsitesScreen, NotificationsScreen, ProfileScreen, AdminHomeScreen |
| Host every screen; Back returns to the previous screen with its state kept (for example Home's search text and filters) | — |
| At launch, open the Welcome screen on the first launch and Home after that | DeviceIdentityManager, WelcomeScreen, HomeScreen |
| Schedule the background worker with WorkManager (about every 15 minutes), and run one check whenever the app opens | DrawAndNotifyWorker |
| On Android 13 and later, ask for notification permission; if it is refused, the app keeps working with the in-app inbox | NotificationService |
| Start the QR scanner (Google code scanner) and open the scanned campsite, or show "Not a valid campsite code" or "Campsite not found" | CampsiteController, CampsiteDetailsScreen |
| Open the screen linked to a device notification | NotificationService |

### HomeScreen

*The Home tab, where entrants search, filter and scan to find campsites.*

| Responsibilities | Collaborators |
|---|---|
| Show the search bar and the Filters dialog (region, dates, guests and optional preferred tags, with Clear and Apply), and pass changes on | CampsiteSearchController |
| Show results as cards (name, location, maximum occupancy, rating or "No ratings yet", and an active-lottery badge), with the result count and the loading and empty states | Campsite, CampsiteSearchController |
| When filters are set, show each result's match score, sorted by best match | CampsiteSearchController |
| Start the QR scanner from the Scan QR button | MainActivity |
| Open a campsite's details when its card is tapped | CampsiteDetailsScreen |

### MyReservationsScreen

*The Reservations tab, where entrants see their upcoming and past stays.*

| Responsibilities | Collaborators |
|---|---|
| Show the Active tab (Confirmed stays with check-out today or later) and the Past tab (completed, cancelled and rejected stays, newest first), with empty states | ReservationController, Reservation |
| Open a reservation's details when it is tapped | ReservationDetailsScreen |

### MyCampsitesScreen

*The Campsites tab, where any user manages the campsites they own.*

| Responsibilities | Collaborators |
|---|---|
| List the user's own campsites with location and lottery status, or an empty state with an Add Campsite prompt | CampsiteController, Campsite |
| Open the Add Campsite form from the + button | CampsiteFormScreen |
| Open a campsite's owner view when it is tapped | OwnerCampsiteScreen |
| Open the owner's Reservations list and Sent notifications list from the buttons at the top | OwnerReservationsScreen, SentNotificationsScreen |

### NotificationsScreen

*The Notifications tab: the user's inbox of lottery results, reservation updates and owner messages.*

| Responsibilities | Collaborators |
|---|---|
| Show the inbox newest first, with type, campsite, text, time and unread marks, or an empty state | NotificationService, Notification |
| Mark an item as read when it is opened | NotificationService |
| Open the linked screen: Reserve for a win, Reservation Details for a reservation update (such as a rejection), Messages for a new message, and Campsite Details otherwise | ReserveScreen, ReservationDetailsScreen, MessagesScreen, CampsiteDetailsScreen |

### ProfileScreen

*The Profile tab, where users see and edit their own details.*

| Responsibilities | Collaborators |
|---|---|
| Show and edit name, email and phone, with errors next to the fields; Save shows "Profile saved" | ProfileController, UserProfile |
| Change or remove the profile photo | ProfileController |
| Delete the profile after a confirmation dialog that warns that owned campsites are removed too | ProfileController |
| Open the Settings and Policy screens | SettingsScreen, PolicyScreen |

### AdminHomeScreen

*The Admin tab, shown only to admins, which links to the moderation screens.*

| Responsibilities | Collaborators |
|---|---|
| Appear only when the current profile has admin rights | AdminController, MainActivity |
| Link to the admin Campsites, Profiles, Images, Notification Log and Message Log; both logs open the Logs screen on the matching tab | BrowseCampsitesScreen, BrowseProfilesScreen, BrowseImagesScreen, LogsScreen |
