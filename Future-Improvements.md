# Future Improvements

This page describes improvements that should be implemented in the future.
The current version of the system is focused on correctness and functionality.
It works. It is consistent. It proves the concept.

It is not optimized for scale or full product readiness.

## Architecture improvements

Current architecture is clean but minimal. It is built to demonstrate domain logic and system correctness, not production system architecture.

In the future, the system should introduce clearer separation between domain logic and persistence logic. Some leaderboard calculations and aggregation logic could be pushed closer to the database layer.

Caching should be done for heavy queries such as leaderboard and period reports.

The goal is not to make architecture “pretty”, but working, stable and resilient.

## User

Authentication is currently non existent because this project demonstrates functionality, not full product behavior.

User visibility must become configurable. A user should be able to:
* Make profile public or private
* Hide certain activities
* Control who can see their reports

Blocking users should also exist. Any real social system requires basic moderation controls.

Profile customization could be added. Not cosmetic-heavy, but meaningful:

* Short bio
* Focus areas
* Preferred activity categories

Following system should be introduced. Users should be able to follow specific users instead of seeing global activity only. This creates smaller, meaningful accountability circles instead of one large pool.

## Social aspect
Currently, s
Currently, social interaction is limited to activity visibility and global leaderboard.

Private groups should be introduced. Groups could have:

* Their own leaderboard
* Shared challenges
* Group-only activity visibility

Challenge system should be implemented. Users could join time-bound challenges such as:

* 30-day discipline streak
* Weekly intensity goal
* Category-based competitions

## Analytics & Reporting

Current reporting is functional but basic, daily report only contains daily activities and XP earned in day.

Future improvements should include:
* Weekly and monthly performance comparison
* XP trend over time
* Category distribution analysis
* Personal best tracking

## Frontend improvements

Frontend is intentionally minimal. Future updates may improve:

* Visual clarity
* Progress visualization
* Leaderboard presentation
* Smoother partial updates
