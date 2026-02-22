# Data Model

In this model, activities are THE source of truth. Everything else is derived from them.

User can't get XP by itself, it must be earned throught activity. User log an activity, activity has _duration_, _intensity _and default _xp per minute_, it calculate and then, only then XP is added to the user. 

Users are entities with identity and accumulated XP. Activities are separate entities linked to users. Activity type allow system to recognize different activities (e.g. studying, working, training) and assign proper amount of XP earned by doing particular activity.

Datomic’s immutable model is one of the reasons i picked it over technologies like mysql or postgre. Every activity is permanently recorded. Nothing is overwritten. If XP changes, it changes because a new fact was transacted, old fact remains in history and can be accessed. That means the entire history of a user’s progress is preserved right there.

 

