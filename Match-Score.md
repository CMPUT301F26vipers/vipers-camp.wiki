# Campsite match score

On **Campsites**, open **Filters** to set a region, dates, guests or preferred tags. The name search and the region and guest filters still exclude campsites that do not fit. When dates are set, a campsite needs at least one requested night open and unbooked. Preferred tags affect the score only.

| Component | Maximum points | Calculation |
| --- | ---: | --- |
| Free requested nights | 40 | Multiply 40 by the share of requested nights that are open and unbooked (`free / requested`). Both endpoints count; a single date requests one night. When no dates are chosen, earns all 40 points. |
| Date proximity | 10 | Rewards campsites whose free nights are closer to the reservation dates (see below). Together with free requested nights, availability accounts for 50 points. |
| Preferred tags | 30 | Multiply 30 by the share of selected tags the campsite offers. Count each distinct tag once, ignoring case and surrounding spaces. When no preferred tags are chosen, earns all 30 points. |
| Rating | 20 | Multiply 20 by the average star rating divided by five. An unrated campsite earns zero rating points. |

## Date proximity (10 points)

- **Dates chosen, all requested nights free:** earns all 10 points (50 availability points total).
- **Dates chosen, partially free:** splits the 10 points in half:
  - Up to **5 points** for how close the earliest free night in the requested range is to the requested start date: `5 × (1 − gapDays / (requestedNights − 1))`.
  - Up to **5 points** for the nearest non-past free night within **7 days** before or after the requested range: `5 × ((8 − daysAway) / 7)`, or `0` if none is free within 7 days.
- **No dates chosen:** earns **10 points** when a night is free today, falling linearly to **0** at **60 days** ahead (`10 × (60 − daysAway) / 60`), or `0` when no upcoming night is free.

Add all four components and round once to the nearest whole percent, with halves rounded up. Home accepts at most 365 requested nights.

## Examples

- **Full vs partial availability (May 8–9, 2027, tags Cookhouse and Showers):**
  - Hinton Ridge Campground has both requested nights free, one of two preferred tags and a 4.5-star average: `40 + 10 + 15 + 18` = **83% match**.
  - Aspen Lake Campground has May 8 free (May 9 booked, no adjacent nights), one of two preferred tags and a 4.5-star average: `20 + 5 + 15 + 18` = **58% match**.
- **Date-proximity bias (May 8–9, 2027, no tags, 4.5 stars, each with 1 of 2 requested nights free):**
  - Cedar Creek (free May 8 and adjacent May 10): `20 + 10 + 30 + 18` = **78% match**.
  - Birch Point (free May 8 only): `20 + 5 + 30 + 18` = **73% match**.
  - Aspen Late (free May 9 only): `20 + 0 + 30 + 18` = **68% match**.

## Sorting

With filters active, **Sort: Best match** ranks the displayed percentages highest first. Equal percentages use the higher average rating, then alphabetical campsite name. Choose **Name** for alphabetical order with scores still visible. Clearing the filters restores alphabetical order and hides the scores. Searching by name alone also uses this unscored order.
