# CRC Cards

> **Initial object-oriented analysis for Project Part 2.** This page covers the most important classes we expect to need. Names, responsibilities and collaborators will change as we build the app, and we will keep this page up to date.

## How to read this page

Each card is one class. It starts with a one-line description of the concept the class represents, followed by:

- **Responsibilities**: what the class *knows* or *does*.
- **Collaborators**: the classes it works with to carry out that responsibility.

The cards are grouped into four layers, the same split as Model–View–Controller:

| Layer | What it does | Rule |
|---|---|---|
| [Model](#model-layer) | Plain data objects plus simple rules about themselves | No Android or Firebase code, so they can be unit tested |
| [Data](#data-layer) | Reads and writes Firestore and Firebase Storage | The only layer that talks to Firebase |
| [Logic](#logic-layer) | Multi-step rules: search, join, draw, reserve, notify, delete | Called by the UI and by the background worker; uses the Data layer |
| [UI](#ui-layer) | Screens: show data, take input, call the Logic layer (simple reads and saves with no extra rules can go straight to a repository) | The six tab screens get cards; every other screen is a collaborator on the cards it works with |

### Design decisions behind these cards

1. **One `UserProfile` per device, with no Entrant, Owner or Admin subclasses.** Anyone who creates a campsite is its owner. An `isAdmin` flag adds the Admin tab, so an admin can still act as an entrant or owner.
2. **`Lottery` and `LotteryEntry` are separate classes.** An entry's ID is `lotteryId_userId`, so each user can be on a waiting list only once.
3. **Join, draw, reserve, cancel and reject each run in a Firestore transaction**, so two devices can never double-book a night or run the same draw twice.
4. **Removal is soft for records and hard for personal data.** Campsites, lotteries, entries and reservations get a removed flag or status; profiles and images are deleted.
5. **There is no paid backend.** A WorkManager worker on each device starts due draws and shows device notifications.

### Status values

| Class | Values |
|---|---|
| `Lottery` | UPCOMING, OPEN, DRAWN, CLOSED (plus a removed flag) |
| `LotteryEntry` | WAITING, WON, LOST, DECLINED, RESERVED, EXPIRED, REMOVED |
| `Reservation` | ACTIVE, CANCELLED, REJECTED |
| `Notification` type | WON, NOT_SELECTED, RESERVATION_CONFIRMED, RESERVATION_CANCELLED, RESERVATION_REJECTED, OWNER_BROADCAST, NEW_MESSAGE, CAMPSITE_REMOVED |

### Contents

- **Model:** [UserProfile](#userprofile) · [Campsite](#campsite) · [AvailabilityCalendar](#availabilitycalendar) · [Lottery](#lottery) · [LotteryEntry](#lotteryentry) · [Reservation](#reservation) · [Notification](#notification) · [Message](#message) · [Rating](#rating) · [ImageAsset](#imageasset)
- **Data:** [ProfileRepository](#profilerepository) · [CampsiteRepository](#campsiterepository) · [LotteryRepository](#lotteryrepository) · [ReservationRepository](#reservationrepository) · [NotificationRepository](#notificationrepository) · [MessageRepository](#messagerepository) · [ImageRepository](#imagerepository)
- **Logic:** [DeviceIdentityManager](#deviceidentitymanager) · [CampsiteSearchController](#campsitesearchcontroller) · [CampsiteController](#campsitecontroller) · [LotteryController](#lotterycontroller) · [LotteryDrawer](#lotterydrawer) · [DrawAndNotifyWorker](#drawandnotifyworker) · [ReservationController](#reservationcontroller) · [CsvExporter](#csvexporter) · [NotificationService](#notificationservice) · [MessageController](#messagecontroller) · [DeletionService](#deletionservice)
- **UI:** [Screens in the storyboard](#screens-in-the-storyboard) · [MainActivity](#mainactivity) · [HomeScreen](#homescreen) · [MyReservationsScreen](#myreservationsscreen) · [MyCampsitesScreen](#mycampsitesscreen) · [NotificationsScreen](#notificationsscreen) · [ProfileScreen](#profilescreen) · [AdminHomeScreen](#adminhomescreen)

---

## Model layer

### UserProfile

*One person using the app, identified by their device. The same profile can act as entrant, owner and admin.*

| Responsibilities | Collaborators |
|---|---|
| Know its user ID, which is the device identity | DeviceIdentityManager |
| Know name (required), email and phone (optional); reject badly formatted email or phone | — |
| Know its profile image, if any | ImageAsset |
| Know whether the user wants notifications (on by default) | NotificationService |
| Know whether it has admin rights (`isAdmin`, set by hand in the Firestore console) | — |
| Give the name owners see, or "Deleted user" once the profile is gone | — |
| Track the user's current active role (Entrant or Campsite Owner) and any internal system privileges (Admin) to determine UI screen choice | - |

### Campsite

*A campsite an owner lists. Entrants search for it and join its lotteries.*

| Responsibilities | Collaborators |
|---|---|
| Know its owner, name, address, region, description/amenities, maximum occupancy and tags | UserProfile |
| Check that the required fields are filled in and that maximum occupancy is a whole number of at least 1 | — |
| Know its nightly price (stored in cents), its optional rules and its optional cancellation policy | — |
| Know its optional promo image and optional map coordinates | ImageAsset |
| Know its average rating and rating count ("No ratings yet" when the count is 0) | Rating |
| Know whether it has been removed, so every list and search skips it | — |

### AvailabilityCalendar

*The nights one campsite can be booked, and which of those nights are taken.*

| Responsibilities | Collaborators |
|---|---|
| Know which nights the owner marked available | Campsite |
| Mark a date range or a single night available or unavailable; refuse past nights and nights that are already reserved | Reservation |
| Know which nights are held by active reservations | Reservation |
| Tell which nights in a range are free (available and not reserved) | — |
| Hold nights for a new reservation; release them when a reservation is cancelled or rejected | ReservationController |

### Lottery

*One lottery: a registration period, a booking period and a draw for one or more campsites.*

| Responsibilities | Collaborators |
|---|---|
| Know its owner and the list of campsites it covers | UserProfile, Campsite |
| Know the range of nights it offers | AvailabilityCalendar |
| Know its registration and booking periods; check that registration ends after it starts and does not start in the past, and that booking starts after registration ends | — |
| Know the number of winners and the optional waiting-list cap | — |
| Work out its status from the clock and whether the draw has run | — |
| Tell whether registration is open and how many waiting-list spots are left | LotteryEntry |
| Tell whether it can still be edited (only until registration ends; the cap can never drop below the current count) | — |
| Know whether it was removed together with its campsite | Campsite |

### LotteryEntry

*One entrant's place on one lottery's waiting list.*

| Responsibilities | Collaborators |
|---|---|
| Know its ID (`lotteryId_userId`), so a user can join a waiting list only once | Lottery, UserProfile |
| Know the group size, join time and status | — |
| Tell whether the entrant can still leave (WAITING and the draw has not run) | Lottery |
| Tell whether the win can still be used (WON and the booking period is open) | Lottery |
| Change status on decline, reservation, expiry or removal | — |

### Reservation

*A winner's booking of specific nights at one campsite.*

| Responsibilities | Collaborators |
|---|---|
| Know its reservation number, entrant, campsite, lottery entry, check-in, check-out and group size | UserProfile, Campsite, LotteryEntry |
| Know its total price, fixed at the nightly price on the day it was reserved | Campsite |
| Know when the entrant accepted the campsite rules (`rulesAcceptedAt`) | — |
| Know its status and, if cancelled or rejected, when and why | — |
| Tell whether it is active (check-out today or later) or past (check-out before today) | — |
| Tell whether it can be cancelled (check-in not passed) and whether the stay can be rated (completed, not cancelled or rejected) | — |

### Notification

*One item in a user's inbox. All notifications are kept in one top-level collection, which also serves as the admin log.*

| Responsibilities | Collaborators |
|---|---|
| Know its recipient, sender (system or an owner), type, campsite, text and time | UserProfile, Campsite |
| Know what to open when tapped (the Reserve screen, a reservation or a campsite) | Lottery, Reservation |
| Know whether it has been read, and whether it has already been shown as a device notification | — |
| For an owner broadcast, know its lottery and broadcast ID, so the owner's sent list can show one row per broadcast with a recipient count | Lottery |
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

Each repository gets its Firestore or Storage instance passed in, so tests can use a fake one.

### ProfileRepository

*Reads and writes user profiles in Firestore.*

| Responsibilities | Collaborators |
|---|---|
| Load the profile for the device's user ID, or report that none exists yet (first launch) | DeviceIdentityManager, UserProfile |
| Create and update profiles, including the notification setting | UserProfile, OnboardingScreen, ProfileScreen |
| List all profiles for admins, with whether each one owns campsites | UserProfile, CampsiteRepository |
| Hard-delete a profile | DeletionService |

### CampsiteRepository

*Reads and writes campsites in Firestore, together with the data kept under each campsite: its availability calendar and its ratings.*

| Responsibilities | Collaborators |
|---|---|
| Save new and edited campsites | Campsite |
| Search campsites by name prefix, ignoring case and skipping removed campsites | Campsite, CampsiteSearchController |
| List one owner's campsites, and list all campsites for admins | Campsite, MyCampsitesScreen, AdminCampsitesScreen |
| Load one campsite by ID (for details and QR links), or report "Campsite not found" if it was removed | Campsite, CampsiteDetailsScreen |
| Read and save the availability calendar | AvailabilityCalendar |
| Save a rating and update the campsite's average in the same transaction | Rating, Campsite |
| Mark a campsite as removed | DeletionService |

### LotteryRepository

*Reads and writes lotteries and their waiting-list entries in Firestore, including the join and draw transactions.*

| Responsibilities | Collaborators |
|---|---|
| Save new and edited lotteries; list a campsite's lotteries and find its active one | Lottery |
| Add an entry in a transaction that refuses duplicates, a full waiting list, and joins outside the registration period | LotteryEntry, Lottery |
| Delete a WAITING entry | LotteryEntry |
| Listen to a waiting list in real time | LotteryEntry |
| Find lotteries whose registration has ended but whose draw has not run | DrawAndNotifyWorker |
| Run the draw transaction: check the draw has not already run, write every entry's status, mark the lottery drawn | LotteryDrawer |
| Mark lotteries and entries as removed | DeletionService |

### ReservationRepository

*Reads and writes reservations in Firestore, including the transactions that hold and release nights.*

| Responsibilities | Collaborators |
|---|---|
| Create a reservation in a transaction that also holds its nights and sets the entry to RESERVED; fail if another winner took any of those nights first | ReservationController, AvailabilityCalendar, LotteryEntry |
| Cancel or reject a reservation in a transaction that releases its nights | ReservationController, AvailabilityCalendar |
| List an entrant's reservations, and the reservations for an owner's campsites | Reservation |
| Cancel every active reservation for a campsite or a user | DeletionService |

### NotificationRepository

*Reads and writes inbox notifications in Firestore.*

| Responsibilities | Collaborators |
|---|---|
| Write notifications, including owner broadcasts | Notification |
| Listen to one user's inbox, newest first; mark items as read | Notification, NotificationsScreen |
| Find inbox items that have not yet been shown on the device | DrawAndNotifyWorker |
| List one owner's sent broadcasts with their recipient counts | Notification |
| List every notification for the admin notification log | Notification |

### MessageRepository

*Reads and writes owner–entrant message threads in Firestore.*

| Responsibilities | Collaborators |
|---|---|
| Save a message, and listen to one reservation's thread in order | Message |
| List all threads, most recent first, for the admin message log | Message |

### ImageRepository

*Uploads and deletes images in Firebase Storage, and keeps a record of each one.*

| Responsibilities | Collaborators |
|---|---|
| Upload an image to Firebase Storage and record an ImageAsset for it | ImageAsset |
| List all ImageAssets for the admin image browser | ImageAsset |
| Delete an image from storage, together with its record | ImageAsset, DeletionService |

---

## Logic layer

### DeviceIdentityManager

*Works out who the current user is from their device, with no username or password.*

| Responsibilities | Collaborators |
|---|---|
| Get a stable ID for this device that stays the same across restarts | — |
| At launch, open the first-launch profile screen if there is no profile, and Home if there is one | ProfileRepository, MainActivity, OnboardingScreen, HomeScreen |
| Give every other class the current user's ID and profile | UserProfile |
| Treat the device as new once its profile has been deleted | DeletionService |

### CampsiteSearchController

*Turns the entrant's search text and filters into a ranked list of campsites.*

| Responsibilities | Collaborators |
|---|---|
| Get name-prefix results, then apply the region, date-range and guest filters on the device | CampsiteRepository, Campsite, AvailabilityCalendar |
| Combine the filters with the search text; clear all filters | — |
| Give the Home screen the result list, result count and loading or empty state | HomeScreen |
| Mark which results have an active lottery | LotteryRepository |
| Score each result from 0 to 100% (free requested nights 50%, preferred tags 30%, rating 20%) and sort by best match; the score is a pure function, so it is easy to unit test | Campsite, AvailabilityCalendar |

### CampsiteController

*Handles an owner's work on their own campsites: details, photo, location, availability and QR code.*

| Responsibilities | Collaborators |
|---|---|
| Validate and save a new or edited campsite; only its owner can edit it | Campsite, CampsiteRepository, CampsiteFormScreen |
| Upload, replace or remove the promo image; keep the other fields if the upload fails | ImageRepository, CampsiteFormScreen |
| Look up the address with Android's Geocoder (up to 5 places) and save the chosen coordinates | Campsite, CampsiteFormScreen |
| Load and save availability (date ranges and single nights) | AvailabilityCalendar, CampsiteRepository, AvailabilityScreen |
| Make the campsite's QR code (ZXing; a link with the campsite ID, the same every time) and save it as an image | Campsite, OwnerCampsiteDetailsScreen |
| Load the owner's view of a campsite with its lotteries and reservations | CampsiteRepository, LotteryRepository, ReservationRepository, OwnerCampsiteDetailsScreen |

### LotteryController

*Handles what owners and entrants do with a lottery before its draw: creating, editing, joining, leaving and viewing the waiting list.*

| Responsibilities | Collaborators |
|---|---|
| Validate and create a lottery for one or more of the owner's own campsites | Lottery, LotteryRepository, LotteryFormScreen |
| Edit a lottery while registration is open; after that, explain that it is read-only | Lottery, LotteryFormScreen |
| Join: check that the group size is between 1 and the campsite's maximum occupancy, then add the entry | LotteryEntry, Campsite, LotteryRepository, CampsiteDetailsScreen |
| Leave the waiting list before the draw | LotteryRepository, CampsiteDetailsScreen |
| Give the campsite details screen the active lottery, time left and spots left | Lottery, CampsiteDetailsScreen |
| Give the owner a live waiting list with names, group sizes, join times and statuses | LotteryRepository, LotteryEntry, WaitingListScreen |
| Give the owner one lottery's nights, periods, number of winners, status and waiting-list count | Lottery, LotteryDetailsScreen |

### LotteryDrawer

*Runs the random draw for a lottery, and the replacement draw when a winner declines.*

| Responsibilities | Collaborators |
|---|---|
| Randomly pick the set number of winners from the WAITING entries (everyone, if fewer joined) and mark the rest LOST | Lottery, LotteryEntry |
| Run the draw through a transaction, so it happens only once even if several devices start it | LotteryRepository |
| Close a lottery with an empty waiting list, with no winners and no error | Lottery |
| Draw one replacement winner from the LOST entries when a winner declines during the booking period | LotteryEntry, ReservationController |
| Ask for the win and loss notifications | NotificationService |
| Use an injected `Random`, so tests are repeatable | — |

### DrawAndNotifyWorker

*The background job that keeps lotteries moving while nobody has the app open. WorkManager runs it about every 15 minutes, and it also runs whenever the app opens.*

| Responsibilities | Collaborators |
|---|---|
| Find lotteries whose registration has ended and start their draw; never start one early | LotteryRepository, LotteryDrawer |
| Mark unused wins EXPIRED once the booking period ends | LotteryEntry, LotteryRepository |
| Show new inbox items as Android notifications, at most once each, skipping users who opted out | NotificationService, NotificationRepository |

### ReservationController

*Handles a reservation from start to finish: reserving or declining a win, cancelling, rejecting, listing and rating the stay.*

| Responsibilities | Collaborators |
|---|---|
| Load the Reserve screen: the won lottery's campsites, their free nights, the nightly price and the total | LotteryEntry, Lottery, AvailabilityCalendar, Campsite, ReserveScreen |
| Reserve: check that the win is usable, the group size fits and the rules were accepted, then create the reservation and send the confirmation | ReservationRepository, Reservation, NotificationService, ReserveScreen, ReservationConfirmationScreen |
| Decline a win: set the entry to DECLINED and trigger one replacement draw | LotteryEntry, LotteryDrawer, ReserveScreen |
| Cancel (entrant) or reject with a reason (owner), then notify the entrant | ReservationRepository, NotificationService, ReservationDetailsScreen |
| List an entrant's Active and Past reservations, and an owner's Active, Past and Cancelled ones | ReservationRepository, Reservation, MyReservationsScreen, OwnerReservationsScreen |
| Let an entrant rate a completed stay | Rating, CampsiteRepository |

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
| After a draw, send each entrant exactly one WON or NOT_SELECTED notification | Notification, NotificationRepository |
| Send the reservation confirmed, cancelled and rejected (with reason) notifications | Reservation |
| Send a non-empty owner broadcast to a whole waiting list | LotteryRepository |
| Tell the other side about a new message | MessageController |
| Tell affected entrants when a campsite or its owner is removed | DeletionService |
| Skip users who turned notifications off | UserProfile |
| Post an Android notification that opens the same screen as the inbox item; fall back to the inbox alone if permission is refused | MainActivity |

### MessageController

*Handles the message thread between an owner and the entrant who holds a reservation.*

| Responsibilities | Collaborators |
|---|---|
| Send a message on a reservation the sender belongs to (the owner, or the entrant if two-way messaging is built); reject empty messages | Message, Reservation, MessageRepository |
| Ask for a NEW_MESSAGE notification to the other side | NotificationService |
| Give admins read-only access to every thread | MessageRepository |

### DeletionService

*Removes profiles, campsites, owners and images: deletes personal data and marks everything linked to it as removed.*

| Responsibilities | Collaborators |
|---|---|
| Delete a profile: hard-delete the profile and its image, mark its entries REMOVED, cancel its active reservations, remove the campsites it owns | ProfileRepository, ImageRepository, LotteryRepository, ReservationRepository |
| Remove a campsite: mark the campsite and its lotteries removed, delete its image, cancel its active reservations and notify those entrants | CampsiteRepository, LotteryRepository, ReservationRepository, NotificationService |
| Remove a policy-violating owner: their profile plus all of their campsites | ProfileRepository, CampsiteRepository |
| Remove one image, leaving a placeholder or the default avatar | ImageRepository |
| Let only admins remove other users' data; an admin cannot remove their own profile from the admin screens | UserProfile |

---

## UI layer

Every screen in our storyboard is shown inside `MainActivity`. The six tab screens in the bottom navigation bar each get a card. Every other screen is listed as a collaborator on the cards of the classes it works with; the table below shows where. Screen layouts are on the UI Mockups page.

### Screens in the storyboard

| Screen class | Mockup screen | Card, or collaborator on |
|---|---|---|
| `OnboardingScreen` | Onboarding (first launch) | [DeviceIdentityManager](#deviceidentitymanager), [MainActivity](#mainactivity), [ProfileRepository](#profilerepository) |
| `HomeScreen` | Home (search, filters, Scan QR) | Own card |
| `CampsiteDetailsScreen` | Campsite Details | [CampsiteRepository](#campsiterepository), [HomeScreen](#homescreen), [LotteryController](#lotterycontroller), [MainActivity](#mainactivity), [NotificationsScreen](#notificationsscreen) |
| `NotificationsScreen` | Notifications | Own card |
| `ReserveScreen` | Reserve | [NotificationsScreen](#notificationsscreen), [ReservationController](#reservationcontroller) |
| `ReservationConfirmationScreen` | Reservation Confirmation | [ReservationController](#reservationcontroller) |
| `MyReservationsScreen` | My Reservations | Own card |
| `ReservationDetailsScreen` | Reservation Details (entrant and owner views) | [CsvExporter](#csvexporter), [MyReservationsScreen](#myreservationsscreen), [NotificationsScreen](#notificationsscreen), [ReservationController](#reservationcontroller) |
| `ProfileScreen` | Profile | Own card |
| `MyCampsitesScreen` | My Campsites | Own card |
| `CampsiteFormScreen` | Create / Edit Campsite | [CampsiteController](#campsitecontroller), [MyCampsitesScreen](#mycampsitesscreen) |
| `OwnerCampsiteDetailsScreen` | Owner Campsite Details (with QR code) | [CampsiteController](#campsitecontroller), [MyCampsitesScreen](#mycampsitesscreen) |
| `AvailabilityScreen` | Availability Calendar | [CampsiteController](#campsitecontroller) |
| `LotteryFormScreen` | Create / Edit Lottery | [LotteryController](#lotterycontroller) |
| `LotteryDetailsScreen` | Lottery Details | [LotteryController](#lotterycontroller) |
| `WaitingListScreen` | Waiting List | [LotteryController](#lotterycontroller) |
| `OwnerReservationsScreen` | Owner Reservations | [ReservationController](#reservationcontroller) |
| `AdminHomeScreen` | Admin Home | Own card |
| `AdminCampsitesScreen` | Admin Campsites | [AdminHomeScreen](#adminhomescreen), [CampsiteRepository](#campsiterepository) |

The QR scanner is the Google code scanner's own screen, so it has no class of ours; `MainActivity` starts it.

### MainActivity

*The app's single activity: it holds the bottom navigation bar and switches between screens.*

| Responsibilities | Collaborators |
|---|---|
| Show the bottom navigation bar (Home, My Reservations, My Campsites, Notifications, Profile), plus the Admin tab for admin profiles only | UserProfile, HomeScreen, MyReservationsScreen, MyCampsitesScreen, NotificationsScreen, ProfileScreen, AdminHomeScreen |
| Host every screen; Back returns to the previous screen with its state kept (for example Home's search text and filters) | — |
| At launch, open Onboarding on the first launch and Home after that | DeviceIdentityManager, OnboardingScreen, HomeScreen |
| Start the QR scanner and open the scanned campsite, or show "Not a valid campsite code" or "Campsite not found" | CampsiteRepository, CampsiteDetailsScreen |
| Open the screen linked to a device notification | NotificationService |

### HomeScreen

*The Home tab, where entrants search, filter and scan to find campsites.*

| Responsibilities | Collaborators |
|---|---|
| Show the search bar and the Filters dialog (region, dates, guests), and pass changes on | CampsiteSearchController |
| Show results as cards (name, location, maximum occupancy, rating, active-lottery badge), with the result count and the loading and empty states | Campsite, CampsiteSearchController |
| Show the match score and the "Sort by: Best match" option | CampsiteSearchController |
| Start the QR scanner from the Scan QR button | MainActivity |
| Open a campsite's details when its card is tapped | CampsiteDetailsScreen |

### MyReservationsScreen

*The My Reservations tab, where entrants see their upcoming and past stays.*

| Responsibilities | Collaborators |
|---|---|
| Show Active and Past tabs, each sorted by date, with empty states | ReservationController, Reservation |
| Open a reservation's details when it is tapped | ReservationDetailsScreen |

### MyCampsitesScreen

*The My Campsites tab, where any user manages the campsites they own.*

| Responsibilities | Collaborators |
|---|---|
| List the user's own campsites with location and an active-lottery badge, or an empty state with an Add Campsite prompt | CampsiteRepository, Campsite |
| Open the create form from the Add Campsite button | CampsiteFormScreen |
| Open a campsite's owner view (edit, availability, QR code, lotteries and reservations) when it is tapped | OwnerCampsiteDetailsScreen |

### NotificationsScreen

*The Notifications tab: the user's inbox of lottery results, reservation updates and owner messages.*

| Responsibilities | Collaborators |
|---|---|
| Show the inbox newest first, with type, campsite, text, time and unread marks, or an empty state | NotificationRepository, Notification |
| Mark an item as read when it is opened | NotificationRepository |
| Open the linked screen: Reserve for a win, Reservation Details for a reservation update (such as a rejection), Campsite Details otherwise | ReserveScreen, ReservationDetailsScreen, CampsiteDetailsScreen |

### ProfileScreen

*The Profile tab, where users see and edit their own details.*

| Responsibilities | Collaborators |
|---|---|
| Show and edit name, email and phone, with inline errors; Save keeps the changes | UserProfile, ProfileRepository |
| Change or remove the profile photo | ImageRepository |
| Delete the profile after a confirmation dialog | DeletionService |
| Open Settings (notification switch) and the Policy & Guidelines screen | — |

### AdminHomeScreen

*The Admin tab, shown only to admins, which links to the moderation screens.*

| Responsibilities | Collaborators |
|---|---|
| Appear only when the current profile has admin rights | UserProfile, MainActivity |
| Link to the admin Campsites, Profiles, Images, Notification Log and Message Log screens | AdminCampsitesScreen |
