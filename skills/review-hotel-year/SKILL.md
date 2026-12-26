---
name: review-hotel-year
description: Sum up the user's hotel nights, hotel groups and progress to elite status. Use for questions about nights this year, elite levels or a review of past stays.
---

# Review the hotel year

1. Call `get_stay_stats` for total nights, nights by hotel group and progress to the next elite level.
2. Call `list_stays` with scope `past` for the stays. Use `from` and `to` to limit the dates to one year.
3. For planned nights, call `list_stays` with scope `upcoming`. Add these nights separately, and say that they are not completed yet.
4. Give the totals first, then one or two facts that are interesting, such as the longest stay or the most visited city.

Say that the numbers count only the stays saved in TrackStays. The hotel program can show a different number, because it also counts credits and bonuses.

If past stays are missing, offer to add them with `add_stay`.
