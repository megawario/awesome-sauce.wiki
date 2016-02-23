# Data Model

We use mongodb to store information regarding the adventures and the mongoose module for providing a data schema.
Each adventure can be considered a single document, and should be stored in its own collection.

## Adventure
Document model for adventure (pseudo)
    
    {
        _id: ObjectId,               //object id
        time_start: Date,            //adventure start time
        time_end: Date,              //adventure end time
        name: {type: String, required: true},             //dm name
        system: {type: String},      //game system
        adventure: {type: String, required: true} ,       //adventure title
        slots_min: {type: Number, min:0, max: slot_max},  //minumum slots
        slots_max: {type: Number,required: true},         //maximum slots
        players: Array,              //players
        synopsis: {type: String}     //adventure synopsis
    }

##### Custom validations:

## User
