---
name: setup
description: Set up TrackStays and save the user's first hotel booking. Use when the user installs the TrackStays plugin, runs /trackstays:setup, or asks to get started with TrackStays.
---

# Set up TrackStays

Goal: the user ends with one saved hotel stay, and knows when its free cancellation ends. Keep it to a few messages.

## 1. Check the connection

Call `get_account`. Each tool needs a TrackStays sign-in, so the first call can open a browser window. The user can create a free account there. If the TrackStays tools are not available, tell the user to turn on the TrackStays connector in their app and to start a new chat.

## 2. Look for stays

Call `list_stays`. If the user already has stays, go to step 4.

## 3. Save the first stay

Ask the user to paste one hotel confirmation, or to give the hotel name, city, dates and free cancellation deadline. Then follow the `add-hotel-stays` skill. Do not guess a date, a deadline or a price.

## 4. Show the result

Call `list_cancellation_deadlines`. Show the hotels that the user can still cancel for free, soonest first, with each deadline in hotel time and its time zone.

## 5. Finish

- Tell the user which reminders are on. `get_account` shows them, and `set_reminders` changes them.
- Say that they can forward hotel confirmations to the private address from `get_account`, if `forwarding_active` is true.
- Give two questions to ask next: "Which of my hotels can I still cancel for free this month?" and "Do I hold two hotels for the same night?"
