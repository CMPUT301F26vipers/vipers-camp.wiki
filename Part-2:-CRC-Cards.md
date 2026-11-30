# CRC Cards

> **Initial object-oriented analysis for Project Part 2.** This page covers the most important classes we expect to need. Names, responsibilities and collaborators will change as we build the app, and we will keep this page up to date.

> **Updated for the half-way checkpoint.** While building, each screen got its own controller (for example `OwnerCampsiteController` for O04), so some responsibilities moved from the larger Part 2 cards to new, smaller ones. Responsibilities for stories that aren't built yet stay on the Part 2 cards until a story builds them. Small helper and result types (for example `FormMode`, `DrawResult`, `NotificationTarget`) don't get their own card; the card that uses them names them where it matters.

### Contents

- **Model:** [UserProfile](#userprofile) · [Campsite](#campsite) · [AvailabilityCalendar](#availabilitycalendar) · [Lottery](#lottery) · [LotteryEntry](#lotteryentry) · [Reservation](#reservation) · [Notification](#notification) · [Message](#message) · [Rating](#rating) · [ImageAsset](#imageasset)
- **Data:** [ProfileRepository](#profilerepository) · [CampsiteRepository](#campsiterepository) · [RatingRepository](#ratingrepository) · [LotteryRepository](#lotteryrepository) · [ReservationRepository](#reservationrepository) · [NotificationRepository](#notificationrepository) · [MessageRepository](#messagerepository) · [ImageRepository](#imagerepository) · [PhotoReader](#photoreader)  · [PlaceFinder](#placefinder)
- **Controllers:** [DeviceIdentityManager](#deviceidentitymanager) · [ProfileController](#profilecontroller) · [CampsiteSearchController](#campsitesearchcontroller) · [CampsiteDetailsController](#campsitedetailscontroller) · [CampsiteController](#campsitecontroller) · [OwnerCampsiteController](#ownercampsitecontroller) · [AvailabilityController](#availabilitycontroller) · [LotteryController](#lotterycontroller) · [LotteryDetailsController](#lotterydetailscontroller) · [WaitingListController](#waitinglistcontroller) · [LotteryDrawer](#lotterydrawer) · [DrawAndNotifyWorker](#drawandnotifyworker) · [ReserveController](#reservecontroller) · [ReservationController](#reservationcontroller) · [OwnerReservationDetailsController](#ownerreservationdetailscontroller) · [ReservationDetailsController](#reservationdetailscontroller) · [RateCampsiteController](#ratecampsitecontroller) · [CsvExporter](#csvexporter) · [NotificationService](#notificationservice) · [NotificationsController](#notificationscontroller) · [MessageController](#messagecontroller) · [AdminController](#admincontroller) · [DeletionService](#deletionservice)  · [MyCampsitesController](#mycampsitescontroller) · [DeleteProfileController](#deleteprofilecontroller) · [SendNotificationController](#sendnotificationcontroller) · [SentNotificationsController](#sentnotificationscontroller)  · [DeviceNotifier](#devicenotifier) · [AppContainer](#appcontainer)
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
| Score how close the campsite's free nights are to the entrant's preferred dates | CampsiteSearchController |

### Lottery

*One lottery: a registration period, a booking period and a draw for one or more campsites.*

| Responsibilities | Collaborators |
|---|---|
| Know its owner and the list of campsites it covers | UserProfile, Campsite |
| Know the range of nights it offers | AvailabilityCalendar |
| Tell which of its offered nights are still free to reserve (open, not booked and not past) | AvailabilityCalendar |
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
| Tell whether the entrant can message the campsite owner (`canMessageOwner`: Confirmed status and the entrant holds the reservation) | UserProfile, MessageController, ReservationDetailsScreen |

### Notification

*One item in a user's inbox. All notifications are kept in one top-level collection, which also serves as the admin notification log.*

| Responsibilities | Collaborators |
|---|---|
| Know its recipient, sender, campsite, lottery, reservation, title, message and time | UserProfile, Campsite, Lottery, Reservation |
| Know its type: WON, NOT_SELECTED, RESERVATION_CONFIRMED, RESERVATION_CANCELLED, RESERVATION_REJECTED, OWNER_BROADCAST, NEW_MESSAGE or CAMPSITE_REMOVED | — |
| Know what to open when tapped (the Reserve screen, a reservation, a message thread or a campsite) | Lottery, Reservation |
| Know whether it has been read, and whether it has already been shown as a device notification | — |
| Know its optional batch ID, which groups notifications from one owner broadcast so the owner's sent list and the admin log can show one row per send with its recipient count | — |
| Reject an empty or blank owner message | — |

### Message

*One message in the thread between an owner and the entrant who holds a reservation.*

| Responsibilities | Collaborators |
|---|---|
| Know its reservation (which identifies the thread), sender, text and time | Reservation, UserProfile |
| Reject an empty message | — |
| Stay stored so admins can review it | — |

### Rating

*One entrant's star rating and review of one campsite (US 01.13.01, US 01.13.02).*

| Responsibilities | Collaborators |
|---|---|
| Know the campsite, the entrant, 1 to 5 stars, review text, creation time, and removed status | Campsite, UserProfile |
| Use the ID `campsiteId_userId`, so rating and reviewing again replaces the old rating and review | RatingRepository, RateCampsiteController |
| Validate that review text cannot be empty or blank, and check visible review eligibility | — |

### ImageAsset

*A record of one uploaded image, so admins can browse and remove every image.*

| Responsibilities | Collaborators |
|---|---|
| Know its JPEG image data stored as Base64 text | — |
| Know who uploaded it, when it was uploaded and what it belongs to (a campsite or a profile) | Campsite, UserProfile |
| Know the label shown in the admin browser (campsite name or user name) | — |
| Decode the Base64 data into JPEG bytes and check that the image is small enough to fit in a Firestore document | ImageRepository |

---

## Data layer

Each repository gets its Firestore or Storage instance passed in, so tests can use a fake one. Repositories list only the model classes they store; the controllers that call them list the repository instead.

### ProfileRepository

*Reads and writes user profiles in Firestore.*

| Responsibilities | Collaborators |
|---|---|
| Load the profile for the device's user ID, or report that none exists yet (first launch) | UserProfile, DeviceIdentityManager |
| Create and update profiles, including the notification setting | UserProfile, ProfileController |
| Look up a display name by user ID; return "Deleted user" if the profile no longer exists | UserProfile, LotteryDetailsController, WaitingListController, ReservationController, AdminController |
| List all profiles for admins | UserProfile, AdminController |
| Update or remove a profile's photo | UserProfile, ImageAsset, ProfileController |
| Clear a profile's image reference only if it matches the image being removed, and delete that image in the same transaction | UserProfile, ImageAsset, DeletionService |
| Hard-delete a profile and its image | UserProfile, ImageAsset, DeletionService |

### CampsiteRepository

*Reads and writes campsites in Firestore, together with the data kept under each campsite: its availability calendar.*

| Responsibilities | Collaborators |
|---|---|
| Save new and edited campsites | Campsite, CampsiteController |
| Search campsites by name prefix, ignoring case and skipping removed campsites | Campsite, CampsiteSearchController |
| List one owner's campsites, and list all campsites for admins | Campsite, MyCampsitesController, AdminController |
| Load one campsite by ID | Campsite, CampsiteController, CampsiteDetailsController, OwnerCampsiteController, ReserveController, ReservationDetailsController |
| Read and save the availability calendar | AvailabilityCalendar, AvailabilityController, CampsiteSearchController, LotteryController, ReserveController |
| Mark a campsite as removed | Campsite, DeletionService |
| Clear a campsite's image reference only if it matches the image being removed, and delete that image in the same transaction | Campsite, ImageAsset, DeletionService |

### RatingRepository

*Reads and writes campsite ratings and reviews in Firestore, and updates campsite rating totals in a transaction (US 01.13.01, US 01.13.02).*

| Responsibilities | Collaborators |
|---|---|
| Load an entrant's rating for a campsite, or all ratings and reviews for a campsite | Rating, RateCampsiteController, CampsiteDetailsController |
| Save or replace an entrant's rating (1–5 stars) and optional review text using the ID `campsiteId_userId`, and update the campsite's ratingSum and ratingCount in the same transaction | Rating, Campsite, RateCampsiteController |
| Remove a rating, updating ratingSum and ratingCount in the same transaction | Rating, Campsite, CampsiteDetailsController |
| Remove a review, marking reviewRemoved = true while keeping the star rating (US 03.10.01) | Rating, CampsiteDetailsController |

### LotteryRepository

*Reads and writes lotteries and their waiting-list entries in Firestore, including the join and draw transactions.*

| Responsibilities | Collaborators |
|---|---|
| Save new and edited lotteries; list a campsite's lotteries and find its active one | Lottery, LotteryController, CampsiteDetailsController, OwnerCampsiteController, CampsiteSearchController, MyCampsitesScreen |
| Load the current user's entry for a lottery, if there is one | LotteryEntry, CampsiteDetailsController, LotteryDetailsController, ReserveController |
| Add an entry in a transaction that refuses duplicates, a full waiting list, and joins outside the registration period | LotteryEntry, Lottery, LotteryDetailsController |
| Delete a Waiting entry | LotteryEntry, LotteryDetailsController |
| Listen to a waiting list in real time | LotteryEntry, WaitingListController, NotificationService |
| Set a Won entry to Declined in a transaction, so a win is declined only once | LotteryEntry, ReserveController |
| Find lotteries whose registration has ended but whose draw has not run | Lottery, DrawAndNotifyWorker |
| Find Won entries whose booking period has ended | LotteryEntry, Lottery, DrawAndNotifyWorker |
| Run the draw transaction: check the draw has not already run, write every entry's status, mark the lottery Drawn and record when the draw ran | Lottery, LotteryEntry, LotteryDrawer |
| Run the replacement transaction: mark the chosen Lost entry Won, at most once per decline | LotteryEntry, LotteryDrawer |
| Mark lotteries and entries as removed | Lottery, LotteryEntry, DeletionService |

### ReservationRepository

*Reads and writes reservations in Firestore, including the transactions that hold and release nights.*

| Responsibilities | Collaborators |
|---|---|
| Create a reservation in a transaction that also holds its nights and sets the entry to Reserved; fail if another winner took any of those nights first | Reservation, AvailabilityCalendar, LotteryEntry, ReserveController |
| Cancel or reject a reservation in a transaction that releases its nights | Reservation, AvailabilityCalendar, ReservationDetailsController, OwnerReservationDetailsController, DeletionService |
| Load one reservation by ID | Reservation, ReservationDetailsController, OwnerReservationDetailsController |
| List an entrant's reservations, and the reservations for an owner's campsites | Reservation, ReservationController, DeletionService |
| Save reservation status changes and their associated notifications | Reservation, Notification |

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

*Saves and deletes Base64 images in the Firestore images collection, and keeps a record of each ImageAsset (US 02.01.02b, US 01.08.02).*

| Responsibilities | Collaborators |
|---|---|
| Save a photo as Base64 JPEG in a Firestore document, returning its ID | ImageAsset, CampsiteController, ProfileController |
| Read an image's Base64 data by ID with in-memory caching | ImageAsset |
| List all ImageAssets for the admin image browser | ImageAsset, AdminController |
| Delete an image document from Firestore | ImageAsset, DeletionService, ProfileController, CampsiteController |

### PhotoReader

*Reads a photo picked from the device and compresses it into a small JPEG that fits in a Firestore document (US 02.01.02b).*

| Responsibilities | Collaborators |
|---|---|
| Read a picked photo from content URI and shrink it to at most maxBytes JPEG data | ImageAsset, CampsiteController, ProfileController |

### PlaceFinder

*Looks up possible map locations for a campsite's address.*

| Responsibilities | Collaborators |
|---|---|
| Find possible locations matching an address | — |
| Return matching place names and coordinates for the owner to choose from | CampsiteController |

---

## Controllers (Logic Layer)

### AppContainer

*Provides the repositories and shared services used throughout the app.*

| Responsibilities | Collaborators |
|---|---|
| Provide the repositories used by the app, allowing fake repositories in tests | Repository interfaces |
| Provide the shared services and device identity used by controllers | DeviceIdentityManager, NotificationService, DeletionService, LotteryDrawer |

### DeviceIdentityManager

*Works out who the current user is from their device, with no username or password.*

| Responsibilities | Collaborators |
|---|---|
| Provide a stable ID for the current device | — |
| Load the profile associated with the device's user ID | UserProfile, ProfileRepository |
| Tell whether the device already has a profile, so the app can open Welcome or Home | ProfileRepository, MainActivity |

### ProfileController

*Handles the current user's own profile: creating it on the first launch, editing it, and the settings.*

| Responsibilities | Collaborators |
|---|---|
| Create the profile on the first launch with a name (required) and optional email and phone | UserProfile, ProfileRepository, DeviceIdentityManager, WelcomeScreen |
| Load the profile, check edits to name, email and phone with an error next to each wrong field, and save them | UserProfile, ProfileRepository, ProfileScreen |
| Read and compress a picked photo, then change or remove the profile photo | PhotoReader, ProfileRepository, ImageAsset, ProfileScreen |
| Turn notifications on or off | UserProfile, ProfileRepository, SettingsScreen |

### DeleteProfileController

*Handles deleting the current user's own profile (US 01.08.01).*

| Responsibilities | Collaborators |
|---|---|
| Check whether the user owns any campsites so the confirmation dialog can warn them | CampsiteRepository, ProfileScreen |
| Delete the profile and its associated data after confirmation | DeletionService |
| Give the screen the deletion progress, success or error state | ProfileScreen |

### CampsiteSearchController

*Turns the entrant's search text and filters into a ranked list of campsites.*

| Responsibilities | Collaborators |
|---|---|
| Get name-prefix results, then apply the region, date-range and guest filters on the device | CampsiteRepository, Campsite, AvailabilityCalendar |
| Combine the filters with the search text; clear all filters | — |
| Give the Home screen the result list, result count and loading or empty state | HomeScreen |
| Mark which results have an active lottery | LotteryRepository |
| Score each result from 0 to 100% (free requested nights 50%, preferred tags 30%, rating 20%) and sort by best match; the score is a pure function, so it is easy to unit test | Campsite, AvailabilityCalendar |

### CampsiteDetailsController

*Handles the entrant's Campsite Details screen (E05) for one campsite.*

| Responsibilities | Collaborators |
|---|---|
| Load one campsite by ID for an entrant; a removed campsite shows "Campsite not found" | Campsite, CampsiteRepository, CampsiteDetailsScreen |
| Find the campsite's lottery that is open for registration, with its deadline | Lottery, LotteryRepository, CampsiteDetailsScreen |
| Tell whether this entrant has joined, whether the waiting list is full and whether they can join (not their own campsite, not drawn yet); Join opens the lottery's details | LotteryEntry, LotteryRepository, LotteryDetailsScreen |
| Load entrant reviews for the campsite, sorted newest first, showing author name, stars, date, and text while excluding removed reviews (US 01.13.02) | Rating, RatingRepository, ProfileRepository, CampsiteDetailsScreen |
| Remove a rating as an admin, updating the average in a transaction (US 03.09.01) | Rating, RatingRepository, CampsiteRepository, CampsiteDetailsScreen |
| Remove a review as an admin after confirmation, hiding the review text while keeping the star rating (US 03.10.01) | Rating, RatingRepository, CampsiteDetailsScreen |

### CampsiteController

*Handles the Add Campsite and Edit Campsite form (details, price, rules, photo and location).*

| Responsibilities | Collaborators |
|---|---|
| Validate and save a new or edited campsite; only its owner can edit it | Campsite, CampsiteRepository, CampsiteFormScreen |
| Pick and compress a promo photo using PhotoReader, upload it to ImageRepository as an ImageAsset, or delete/replace an existing photo while preserving form fields | ImageRepository, PhotoReader, ImageAsset, CampsiteFormScreen |
| Find possible locations for the campsite's address and save the chosen coordinates | PlaceFinder, Campsite, CampsiteFormScreen |

### OwnerCampsiteController

*Handles the owner's view of one campsite (O04).*

| Responsibilities | Collaborators |
|---|---|
| Load one campsite with all its saved details, and tell whether the current user owns it (only the owner can edit it) | Campsite, CampsiteRepository, OwnerCampsiteScreen |
| Load the campsite's lotteries with their status and how many entrants joined or reserved each one | Lottery, LotteryEntry, LotteryRepository, OwnerCampsiteScreen |

### MyCampsitesController

*Handles the owner's My Campsites screen (O01).*

| Responsibilities | Collaborators |
|---|---|
| Load the current user's own campsites | Campsite, CampsiteRepository |
| Work out the lottery status of each campsite from its lotteries | Lottery, LotteryRepository |
| Give the screen the campsite list, lottery status labels, loading and error states | MyCampsitesScreen |

### AvailabilityController

*Handles the owner's Availability screen (O07) for one campsite: opening and closing its nights.*

| Responsibilities | Collaborators |
|---|---|
| Load one campsite's availability calendar | CampsiteRepository, AvailabilityCalendar, AvailabilityScreen |
| Open or close a single night or a date range as the owner taps; refuse past and booked nights and say why | AvailabilityCalendar, AvailabilityScreen |
| Save the open nights, reading the calendar again first so booked nights stay booked and open | CampsiteRepository, AvailabilityCalendar |

### LotteryController

*Handles the Create Lottery and Edit Lottery form.*

| Responsibilities | Collaborators |
|---|---|
| Validate and create a lottery for one or more of the owner's own campsites | Lottery, LotteryRepository, LotteryFormScreen |
| Edit a lottery while registration is open; after that, explain that it is read-only | Lottery, LotteryFormScreen |

### LotteryDetailsController

*Handles the Lottery Details screen (O09) for one lottery, including joining, leaving and drawing its waiting list.*

| Responsibilities | Collaborators |
|---|---|
| Give the screen one lottery's nights, periods, number of winners, status and waiting-list count | Lottery, LotteryRepository, LotteryDetailsScreen |
| Determine the current user's ownership and waiting-list status | Lottery, LotteryEntry, LotteryRepository |
| Join the waiting list after checking registration eligibility, capacity and group size against the covered campsites | LotteryEntry, Campsite, CampsiteRepository, LotteryRepository |
| Leave the waiting list before the draw | LotteryEntry, LotteryRepository, LotteryDetailsScreen |
| Check whether the owner can draw the lottery and run the draw when requested | Lottery, LotteryDrawer |
| Refresh the lottery details after joining, leaving or drawing, and report success or errors | LotteryDetailsScreen |

### WaitingListController

*Handles the owner's Waiting List screen (O11) for one lottery.*

| Responsibilities | Collaborators |
|---|---|
| Load the lottery and listen to its entries, so the list updates live as entrants join, leave or get their draw result | Lottery, LotteryEntry, LotteryRepository, WaitingListScreen |
| Give each entrant's name, group size, join time and status, and how many joined out of the limit | ProfileRepository, WaitingListScreen |

### LotteryDrawer

*Runs the random draw for a lottery, and the replacement draw when a winner declines.*

| Responsibilities | Collaborators |
|---|---|
| Randomly pick the set number of winners from eligible WAITING entries and mark the remaining entrants LOST | Lottery, LotteryEntry |
| Close registration before running an owner's manual draw | LotteryRepository, LotteryDetailsController |
| Stage and commit the draw results safely, preventing multiple devices from committing different draws | LotteryRepository |
| Reconcile entry statuses and notifications after a committed draw, allowing interrupted operations to finish safely | LotteryRepository, NotificationService |
| Close a lottery with an empty waiting list, with no winners and no error | Lottery |
| Atomically decline a win and promote an eligible LOST entrant during the booking period, if one is available | LotteryEntry, LotteryRepository, ReserveController |
| Send draw notifications and prepare replacement winner notifications | NotificationService |
| Use an injected Random, so tests are repeatable | — |

### DrawAndNotifyWorker

*The background job that keeps lotteries moving while nobody has the app open. WorkManager runs it about every 15 minutes, and it also runs whenever the app opens.*

| Responsibilities | Collaborators |
|---|---|
| Find lotteries whose registration has ended and start their draw; never start one early | LotteryRepository, LotteryDrawer |
| Mark unused wins EXPIRED once the booking period ends | LotteryEntry, LotteryRepository |
| Show new inbox items as Android notifications, at most once each, skipping users who opted out | NotificationService, NotificationRepository |

### ReserveController

*Handles the Reserve screen (E11) for a winner: picking nights, reserving them, or declining the win.*

| Responsibilities | Collaborators |
|---|---|
| Load the Reserve screen: the won lottery's campsites, their free nights, the nightly price and the total | LotteryEntry, Lottery, AvailabilityCalendar, Campsite, LotteryRepository, CampsiteRepository, ReserveScreen |
| Reserve: check that the win is usable, the group size fits and the rules were accepted, then create the reservation, show the confirmation dialog and send the confirmation notice | ReservationRepository, Reservation, NotificationService, ReserveScreen |
| Decline a win: set the entry to DECLINED and trigger one replacement draw | LotteryEntry, LotteryRepository, LotteryDrawer, ReserveScreen |

### ReservationController

*Handles the entrant's and owner's reservation lists.*

| Responsibilities | Collaborators |
|---|---|
| List an entrant's Active and Past reservations | ReservationRepository, Reservation, MyReservationsScreen |
| List an owner's Active, Past and Cancelled reservations, with the entrant's name | ReservationRepository, Reservation, ProfileRepository, OwnerReservationsScreen |
| Give the screens their loading, empty and error states | MyReservationsScreen, OwnerReservationsScreen |

### OwnerReservationDetailsController

*Handles the owner's view of one reservation (O15).*

| Responsibilities | Collaborators |
|---|---|
| Load one reservation and the entrant who made it (name, email and phone) | Reservation, ReservationRepository, ProfileRepository, OwnerReservationDetailsScreen |
| Reject the reservation with a reason, then notify the entrant | ReservationRepository, NotificationService, OwnerReservationDetailsScreen |
| Open the message thread with the entrant | MessagesScreen |

### ReservationDetailsController

*Handles the entrant's view of one of their reservations (E15), opened from the confirmation notice or My Reservations (US 01.05.01).*

| Responsibilities | Collaborators |
|---|---|
| Load one reservation by ID, but only if it belongs to this device's user | Reservation, ReservationRepository, DeviceIdentityManager, ReservationDetailsScreen |
| Load the reservation's campsite for its name, address and photo | Campsite, CampsiteRepository, ReservationDetailsScreen |
| Give the screen the dates, group size, total price and reservation number, or an error if loading failed | Reservation, ReservationDetailsScreen |
| Check whether the reservation can still be cancelled and cancel it after confirmation | Reservation, ReservationRepository, ReservationDetailsScreen |
| Enable messaging the campsite owner when eligible | Reservation, MessagesScreen, MessageController |

### RateCampsiteController

*Handles rating a campsite and posting a review after a completed stay (US 01.13.01, US 01.13.02, mockup E09).*

| Responsibilities | Collaborators |
|---|---|
| Check whether the entrant has a completed stay at the campsite to see if they are eligible to rate | Reservation, ReservationRepository |
| Load the entrant's existing rating and review if one exists | Rating, RatingRepository |
| Track the selected star count (1 to 5 stars) and written review text | RateCampsiteDialog |
| Validate that review text is not empty and save or replace the rating and review | Rating, RatingRepository, RateCampsiteDialog |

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
| After a draw, send each entrant a WON or NOT_SELECTED notification, using deterministic IDs to avoid duplicates | Notification, NotificationRepository, LotteryDrawer |
| Prepare the notification for a replacement winner | Notification, LotteryDrawer |
| Give the Notifications tab the user's live inbox, and mark items as read | NotificationRepository, NotificationsController |
| Send reservation rejection notifications, including the reason | Reservation, NotificationRepository |
| Find waiting-list recipients and send a non-empty owner broadcast, using a batch ID to avoid duplicates on retries | LotteryRepository, NotificationRepository, SendNotificationController |
| Load an owner's sent broadcasts with their recipient counts and campsite details | NotificationRepository, LotteryRepository, CampsiteRepository, SentNotificationsController |
| Tell the other side about a new message | Message, MessageController |
| Tell affected entrants when a policy-violating owner is removed, including the optional reason | DeletionService |
| Respect users' notification preferences | UserProfile, ProfileRepository |
| Show new inbox items as Android notifications, avoiding duplicate device alerts | DeviceNotifier, NotificationRepository |

### DeviceNotifier

*Shows inbox notifications as Android device notifications.*

| Responsibilities | Collaborators |
|---|---|
| Tell whether the device can display notifications | NotificationService |
| Show a notification that opens the appropriate screen when tapped | Notification, NotificationService |

### NotificationsController

*Handles the Notifications tab (E10): the live inbox and opening an item.*

| Responsibilities | Collaborators |
|---|---|
| Listen to the user's inbox while the tab is open, newest first | Notification, NotificationService, NotificationsScreen |
| When an item is opened, mark it as read and work out which screen it opens (Reserve, a reservation, a message thread or a campsite) | Notification, NotificationService |

### SendNotificationController

*Handles the owner's Send Notification screen (O12) for one lottery.*

| Responsibilities | Collaborators |
|---|---|
| Load the waiting-list recipient information for the lottery | NotificationService |
| Keep the message the owner types; refuse an empty or blank message | SendNotificationScreen |
| Send the broadcast and report how many entrants received it, or an error if sending failed | NotificationService, SendNotificationScreen |
| Keep the same batch ID when retrying a failed send, so nobody gets a second copy | NotificationService |

### SentNotificationsController

*Handles the owner's Sent Notifications screen (O13).*

| Responsibilities | Collaborators |
|---|---|
| Load the owner's sent broadcasts, newest first | NotificationService |
| Give the screen each broadcast's message, time and recipient count | SentNotificationsScreen |
| Give the screen the loading, empty and error states | SentNotificationsScreen |

### MessageController

*Handles the message thread between an owner and the entrant who holds a reservation.*

| Responsibilities | Collaborators |
|---|---|
| Load the reservation, check that the current user belongs to it, and find the other person's name | ReservationRepository, ProfileRepository, Reservation |
| Listen to the reservation's messages so the conversation updates live | Message, MessageRepository, MessagesScreen |
| Send a message on an eligible reservation; reject empty or blank messages | Message, Reservation, MessageRepository, MessagesScreen |
| Ask for a NEW_MESSAGE notification to the other side | NotificationService |

### AdminController

*Handles the admin screens: browsing and removing campsites, profiles, owners and images, and reading the logs.*

| Responsibilities | Collaborators |
|---|---|
| List all campsites with their owner's name | CampsiteRepository, ProfileRepository, BrowseCampsitesScreen |
| List all profiles, identify which users own campsites, and show one profile's details and its campsites | ProfileRepository, CampsiteRepository, BrowseProfilesScreen, ProfileDetailsScreen |
| List all images with their associated owner names and show individual image details | ImageRepository, ProfileRepository, CampsiteRepository, BrowseImagesScreen, ImageDetailsScreen |
| Show the notification log and the message log, newest first, and one conversation | NotificationRepository, MessageRepository, ReservationRepository, ProfileRepository, LotteryRepository, LogsScreen, MessageLogConversationScreen |
| Remove a campsite, profile or image after a confirmation | DeletionService |
| Remove a policy-violating owner and their campsites after confirmation, with an optional reason | DeletionService, ProfileDetailsScreen |
| Prevent admins from removing their own profile through the admin screens | UserProfile, ProfileDetailsScreen |
| Refresh the affected lists after removal and give the screens their progress, success and error states | DeletionService |

### DeletionService

*Handles the removal of profiles, campsites, owners and images, together with their associated data.*

| Responsibilities | Collaborators |
|---|---|
| Delete a profile and its image, remove its active lottery entries, cancel its active reservations and remove the campsites it owns | ProfileRepository, LotteryRepository, ReservationRepository, CampsiteRepository |
| Remove a campsite and its image, cancel its active reservations and notify affected entrants | CampsiteRepository, ImageRepository, ReservationRepository, NotificationService |
| Update or remove affected lotteries and their entries when a campsite is removed | LotteryRepository, CampsiteRepository |
| Remove a policy-violating owner and their campsites, notifying affected entrants and reservation holders with an optional reason | ProfileRepository, CampsiteRepository, NotificationService |
| Remove an image and atomically clear its associated profile or campsite image reference if it still matches | ImageAsset, ImageRepository, ProfileRepository, CampsiteRepository |
| Preserve past reservations and existing message logs | ReservationRepository |

---

## Views (UI Layer)

Every screen in our storyboard is shown inside `MainActivity`. The six tab screens in the bottom navigation bar each get a card. Every other screen is listed as a collaborator on the controller that serves it and on the screen that opens it; the table below shows where. Screen layouts are on the [[UI Mockup]] page, and the codes match it.

### Screens in the storyboard

| Mockup code | Screen class | Mockup screen | Card, or collaborator on |
|---|---|---|---|
| E01 | `WelcomeScreen` | Welcome | [DeviceIdentityManager](#deviceidentitymanager), [MainActivity](#mainactivity), [ProfileController](#profilecontroller) |
| E02, E02b, E02c, A00 | `HomeScreen` | Home (Searching, No Results, Admin View) | Own card |
| E04 | — | Scan QR Code: the Google code scanner's own screen, so no class of ours; `MainActivity` starts it | — |
| E05, E05b, E07, E07b, A10 | `CampsiteDetailsScreen` | Campsite Details (No Lottery, Joined, Not Selected, Admin Ratings View) | [CampsiteDetailsController](#campsitedetailscontroller), [AdminController](#admincontroller), [HomeScreen](#homescreen), [MainActivity](#mainactivity), [NotificationsScreen](#notificationsscreen), [ReservationController](#reservationcontroller) |
| E10 | `NotificationsScreen` | Notifications | Own card |
| E11 | `ReserveScreen` | Reserve | [NotificationsScreen](#notificationsscreen), [ReserveController](#reservecontroller) |
| E13 | `ReserveScreen` (shown as `ReservationConfirmationDialog`) | Reservation Confirmed | [ReserveController](#reservecontroller) |
| E14, E14b | `MyReservationsScreen` | My Reservations (Past) | Own card |
| E15, E15b, E15c | `ReservationDetailsScreen` | Reservation Details (Cancelled, Rejected) | [CsvExporter](#csvexporter), [MyReservationsScreen](#myreservationsscreen), [NotificationsScreen](#notificationsscreen), [ReservationDetailsController](#reservationdetailscontroller), [MessageController](#messagecontroller) |
| E17 | `MessagesScreen` | Messages | [MessageController](#messagecontroller), [NotificationsScreen](#notificationsscreen), [ReservationDetailsController](#reservationdetailscontroller) |
| E18, E18b | `ProfileScreen` | Profile (Saved) | Own card |
| E20, E20b | `SettingsScreen` | Settings (Notifications Off) | [ProfileController](#profilecontroller), [ProfileScreen](#profilescreen) |
| E21 | `PolicyScreen` | Policy | [ProfileScreen](#profilescreen) |
| O01 | `MyCampsitesScreen` | My Campsites | Own card, [MyCampsitesController](#mycampsitescontroller) |
| O02, O05 | `CampsiteFormScreen` | Add Campsite, Edit Campsite | [CampsiteController](#campsitecontroller), [MyCampsitesScreen](#mycampsitesscreen) |
| O04 | `OwnerCampsiteScreen` | Owner Campsite | [OwnerCampsiteController](#ownercampsitecontroller), [CampsiteController](#campsitecontroller), [MyCampsitesScreen](#mycampsitesscreen) |
| O07 | `AvailabilityScreen` | Availability | [AvailabilityController](#availabilitycontroller) |
| O08, O10 | `LotteryFormScreen` | Create Lottery, Edit Lottery | [LotteryController](#lotterycontroller) |
| O09 | `LotteryDetailsScreen` | Lottery Details | [LotteryDetailsController](#lotterydetailscontroller), [CampsiteDetailsController](#campsitedetailscontroller) |
| O11 | `WaitingListScreen` | Waiting List | [WaitingListController](#waitinglistcontroller) |
| O12 | `SendNotificationScreen` | Send Notification | [SendNotificationController](#sendnotificationcontroller), [NotificationService](#notificationservice) |
| O13 | `SentNotificationsScreen` | Sent Notifications | [MyCampsitesScreen](#mycampsitesscreen), [SentNotificationsController](#sentnotificationscontroller), [NotificationService](#notificationservice) |
| O14, O14b, O14c | `OwnerReservationsScreen` | Owner Reservations (Cancelled, Past) | [MyCampsitesScreen](#mycampsitesscreen), [ReservationController](#reservationcontroller) |
| O15 | `OwnerReservationDetailsScreen` | Owner Reservation Details | [OwnerReservationDetailsController](#ownerreservationdetailscontroller) |
| A01 | `AdminHomeScreen` | Admin Home | Own card |
| A02 | `BrowseCampsitesScreen` | Browse Campsites | [AdminController](#admincontroller), [AdminHomeScreen](#adminhomescreen) |
| A04 | `BrowseProfilesScreen` | Browse Profiles | [AdminController](#admincontroller), [AdminHomeScreen](#adminhomescreen) |
| A05 | `ProfileDetailsScreen` | Profile Details | [AdminController](#admincontroller) |
| A07 | `BrowseImagesScreen` | Browse Images | [AdminController](#admincontroller), [AdminHomeScreen](#adminhomescreen) |
| A07b | `ImageDetailsScreen` | Image Preview | [AdminController](#admincontroller) |
| A09 | `LogsScreen` | Logs (Notification Log and Message Log tabs) | [AdminController](#admincontroller), [AdminHomeScreen](#adminhomescreen) |
| A09b | `MessageLogConversationScreen` | Message Log Conversation | [AdminController](#admincontroller) |

**Dialogs** belong to the screen they open over, and the action they confirm goes to that screen's controller: Filters (E03), Join Waiting List (E06), Leave Waiting List (E08), Rate Campsite (E09), Decline Win (E12), Reservation Confirmed (E13), Download CSV (E15d), Cancel Reservation (E16), Delete Profile (E19), Find Location (O03), QR Code (O06), Reject Reservation (O16), Remove Campsite (A03), Remove Profile (A04b), Remove Owner (A06), Remove Image (A08), Remove Rating (A10) and Remove Review (A10).

### MainActivity

*The app's single activity: it holds the bottom navigation bar, switches between screens and starts the app's background work.*

| Responsibilities | Collaborators |
|---|---|
| Show the bottom navigation bar: Home, Reservations, Campsites, Notifications and Profile, plus Admin for admin profiles only | UserProfile, HomeScreen, MyReservationsScreen, MyCampsitesScreen, NotificationsScreen, ProfileScreen, AdminHomeScreen |
| Host every screen; Back returns to the previous screen with its state kept (for example Home's search text and filters) | — |
| At launch, open the Welcome screen on the first launch and Home after that, or "Couldn't connect" with Retry if the check fails. `AppRoot` (the activity's screen content, in its own file so tests can run it) makes this choice | DeviceIdentityManager, WelcomeScreen, HomeScreen |
| Schedule the background worker with WorkManager (about every 15 minutes), and run one check whenever the app opens | DrawAndNotifyWorker |
| On Android 13 and later, ask for notification permission; if it is refused, the app keeps working with the in-app inbox | NotificationService |
| Start the QR scanner (Google code scanner) and open the scanned campsite, or show "Not a valid campsite code" or "Campsite not found" | CampsiteDetailsController, CampsiteDetailsScreen |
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
| List the user's own campsites with location and lottery status, or an empty state with an Add Campsite prompt | MyCampsitesController, Campsite |
| Open the Add Campsite form from the + button | CampsiteFormScreen |
| Open a campsite's owner view when it is tapped | OwnerCampsiteScreen |
| Open the owner's Reservations list and Sent notifications list from the buttons at the top | OwnerReservationsScreen, SentNotificationsScreen |

### NotificationsScreen

*The Notifications tab: the user's inbox of lottery results, reservation updates and owner messages.*

| Responsibilities | Collaborators |
|---|---|
| Show the inbox newest first, with type, campsite, text, time and unread marks, or an empty state | NotificationsController, Notification |
| Mark an item as read when it is opened | NotificationsController |
| Open the linked screen: Reserve for a win, Reservation Details for a reservation update (such as a rejection), Messages for a new message, and Campsite Details otherwise | ReserveScreen, ReservationDetailsScreen, MessagesScreen, CampsiteDetailsScreen |

### ProfileScreen

*The Profile tab, where users see and edit their own details.*

| Responsibilities | Collaborators |
|---|---|
| Show and edit name, email and phone, with errors next to the fields; Save shows "Profile saved" | ProfileController, UserProfile |
| Change or remove the profile photo | ProfileController |
| Show the profile deletion confirmation, warn about owned campsites, and display deletion progress or errors | DeleteProfileController |
| Open the Settings and Policy screens | SettingsScreen, PolicyScreen |

### AdminHomeScreen

*The Admin tab, shown only to admins, which links to the moderation screens.*

| Responsibilities | Collaborators |
|---|---|
| Appear only when the current profile has admin rights | AdminController, MainActivity |
| Link to the admin Campsites, Profiles, Images, Notification Log and Message Log; both logs open the Logs screen on the matching tab | BrowseCampsitesScreen, BrowseProfilesScreen, BrowseImagesScreen, LogsScreen |
