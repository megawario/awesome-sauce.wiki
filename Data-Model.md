# Data Model

We use mongodb to store information regarding the adventures.
Each adventure can be considered a single document, and should be stored in its own collection.

## Adventure
Document model for adventure (pseudo)

    {date: String index "date of gameday",
    time: String index "time of the event",    
    name: String index "Name of the DM",
    system: String "gameplay system",
    adventure: String "adventure name",
    slots: String "number of available slots",
    players: [ String "registered players"],
    synopsis: String "Adventure synopsis and notes"}

There is space here to register other required stuff, for example email notification and other things.