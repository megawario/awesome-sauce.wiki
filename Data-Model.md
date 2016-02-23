# Data Model

We use MongoDB to store information regarding the adventures and the mongoose module for providing a data schema.
Each adventure can be considered a single document, and should be stored in its own collection.

## Adventure
Document model for adventure (pseudo)
    
    {
      date: {type:String, required:true, index:true, unique:false},
      time_start: Date,                                    //adventure start time
      time_end: Date,                                      //adventure end time
      name: {type: String, required: true},                //dm name
      system: {type: String},                              //game system
      adventure: {type: String, required: true} ,          //adventure title
      slots_min: {type: Number, min:0, max: 20},           //minumum slots
      slots_max: {type: Number, required: true},           //maximum slots
      players: Array,                                      //players
      synopsis: {type: String},                            //adventure synopsis
      image: {type:String, default:"image/brand.png"},     //image to display on card for adventure.
      userID: {type: Number, required: false}              //user id, owner of the adventure.
    }

##### Custom validations:

## Session
The session is the schema required by passport to store information regarding the active sessions for the logged in users.

    {
      userID: Number,
      displayName: String,
      email: String,
      accessToken: String,
      cookieID: String
    }