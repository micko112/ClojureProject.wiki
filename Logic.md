# Leaderboard Ranking Logic

This pageexplains how users ranking and position changes (delta) are calculated.
The leaderboard ranks users based on their earned XP within a selected time period (:daily, :weekly, :monthly, :all-time). The system secure that ranking is in right order, good handling of ties and clear position changes between periods.

## Ranking With Ties

First, users are pulled from the database.
The ranking process follows three steps:
1.	Users are sorted in descending order by XP.
2.	If two or more users have the same XP, they share the same rank.
3.	The next rank is adjusted accordingly.
Example:

| Username | XP | Rank |
| -------- | -------- | -------- |
| A | 120 | 1 |
| B | 100 | 2 |
| C | 100 | 2 |
| D | 20 | 4 |

User B and C have same rank 2.
User D have rank 4 as it skip rank 3.

## Delta Calculation (Position Changes)

Delta represents how a user's position has changed compared to the previous period.

For example:
* Daily -> compared to yesterday
* Weekly -> compared to last week
* Monthly -> compared to last month

Delta is calculated using the difference between old rank and new rank:

* If a user moved up ->positive delta
* If a user moved down -> negative delta
* If position did not change -> delta = 0

### Edge Case: New Users

If a user appears in the current leaderboard but did not exist in the previous one, the system treats them as entering from the bottom of the previous ranking. So new user rank will be the last one, and delta will be 0.

The system calculates their delta relative to the last known rank from the previous period.
This prevents extreme or misleading position jumps.

## Final Leaderboard Output
The final leaderboard result includes:
* :user/username
* :user/xp
* :rank
* :delta

Each ranking snapshot is deterministic:

* Same inputs always produce the same ordering
* No randomness is involved
* Ranking logic is stable and transparent




