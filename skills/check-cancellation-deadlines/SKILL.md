---
name: check-cancellation-deadlines
description: Find which hotel bookings the user can still cancel for free, and until when. Use for questions about free cancellation, refundable bookings, or what to decide this week or month.
---

# Check cancellation deadlines

1. Call `list_cancellation_deadlines`. For "this month", set `deadline_to` to the last day of the month. For all open deadlines, send no dates.
2. Answer first with the stays in `can_cancel_free`, soonest first. For each stay give the hotel, the dates, `free_until` with the time zone, and `time_left`.
3. If the user is in another time zone, also convert `free_until_utc` to their time and say which time is which.
4. Say in one line if other stays are not refundable or if free cancellation has ended.
5. If `deadline_not_saved` has stays, ask the user for the deadline from the confirmation. Then call `update_stay` with `free_cancellation_until` in hotel time.
6. Call `list_double_bookings`. If the user holds two hotels for the same night, say which one they can still cancel for free, and until when.

If the user wants to cancel, tell them to do it with the hotel or the site in `booking_site` (call `get_stay` for it). TrackStays cannot cancel a booking. After they cancel, call `update_stay` with status `cancelled`.

Tell the user to check the terms in the confirmation before they rely on a deadline.
