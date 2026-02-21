# Leaderboard Ranking Logic

This section explains how users ranking and position changes (delta) are calculated.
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


# Activity Creation Logic

This section explains how new activities are created and how XP is calculated and applied to the user.

Activity creation is implemented as a **Datomic transaction function** _(:activity/add)_.

This ensures that activity insertion and XP update happen atomically inside the database.

## Transaction Function: :activity/add

The transaction function receives the following parameters:
* db
* username
* activity-type-key
* duration
* intensity
* start-time

### Step 1 - Pulling entities from Database

The system first pull user by username, then it pulls activity-type and xp-per-minute by activity-type key.

### Step 2 - Calculating XP

XP gained from an activity is calculated as:
gained-xp = duration × xp-per-minute × intensity

The system then:
1. Reads the user’s current XP (defaults to 0 if missing)
2. Calculate new total-xp as sum of current and gained XP

## Atomic Update

The transaction performs two operations in a single atomic step:
1. Inserts a new :activity entity
2. Updates the user's total XP

This logic runs in Datomic transactional function so:
* XP can't be out of sync with activities.
* XP can't be partially added

### Application-Level Function
The public function add-activity!:
1. Validates input using Malli
2. Executes the :activity/add transaction
3. Returns the transaction result

Validation is done before the transaction so only valid valid data can reach the database.




