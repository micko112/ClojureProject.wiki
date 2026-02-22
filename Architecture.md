# Architecture

This page explains how BeBetter is structured and most importantly why it is structured that way.

The system is intentionally simple. There is no unnecessary layering, every component exists because it has clear purpose.

Clojure backand communicate with browser throught HTTP. The backend renders HTML on the server and talks directly to Datomic. There is no separate API layer, no SPA, just simple logic. The server is the source of truth.

## Backend

The backend is written in Clojure and runs on Ring with Jetty while routing is done by Reitit.

The HTTP layer is intentionally thin. It accepts requests, validates input, and call backend to talk to database. Operations like CRUD have Logic and calculation done in Datomic transaction funciton. 

For example, when a user logs an activity, the backend does not calculate XP and then persist results in multiple steps. Instead, it delegates that logic to a Datomic transaction function. This ensures that domain rules are executed atomically and consistently.

## Database (Datomic)

Datomic is not just a storage. It is part of the domain model.

In this system, Datomic is the single source of truth. There is no duplicated logic in the application layer.

Because Datomic uses an immutable, append-only data model, every change to the system is recorded as a transaction. Nothing is overwritten. State is derived, not mutated. This makes reasoning about history and leaderboard calculations straightforward and deterministic.

Transaction functions are where the important domain rules live. When an activity is added, the same transaction both creates the activity entity and updates the user’s total XP. That operation is atomic. Either everything happens, or nothing happens. 

This eliminates race conditions between “add activity” and “update XP” because they are not separate operations. They are togheter executed as one inside the database.

Data used for Leaderboard is derived directly from database, so ranking is always on point, precise and consistent.

## Frontend

Frontend uses HTMX framework and Hiccup as compiler. 

All HTML and CSS are rendered on server. The browser doesn't think it just display what server sends. When a part of the page needs updating, HTMX makes a normal HTTP request and receives a new HTML fragment. There’s no full page reload, but there’s also no complex client-side state.
There is no SPA, no client-side router, that means that all important logic is on server, and server is only source of thruth. Because of this, system is predictable.

There’s no situation where the client and the server hold different versions of the same data and then try to “sync” them. The client doesn’t own state. It simply reflects the current state of the system.

Changes can be tested immediately through the REPL. You change the code, refresh the page, and see the result. No waiting, no unnecessary complexity.

## Validation

Before any transaction is executed, input is validated using Malli schemas.

The goal is to ensure that invalid data never reaches the database layer. 

Example Flow: Logging an Activity

When a user logs an activity, the system follows a strict sequence.

The request arrives at the backend. Input is validated. A transaction is submitted invoking the :activity/add database function. Inside that function, the system calculates gained XP based on duration, intensity, and activity type. The new activity entity is created, and the user’s total XP is updated in the same transaction.

After the transaction completes, users data used in leaderboard is derived from database. Assigning ranks to users is done right after executing querys. There is no manual recalculation outside the database.

Everything is derived from recorded true facts. At no point system update partially.