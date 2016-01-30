# Services

These are the services that the node provides.

## Adventure
Path: `/rest/adventure`

Manipulation of adventure documents
#### GET
* :date - supplying a date in the format dd-mm-yyyy where mm in [0,11] returns the adventure document regarding that day.
Produces: JSON with array containing the adventures for that game day (see datamodel).

#### POST
* /create - creates new adventure document on the database
Consumes: JSON with adventure content (see datamodel).
* /remove - removes adventure document from database
Consumes: JSON {_id:String}
* /player/add - adds new player to adventure.
Consumes: JSON {_id:String,player:String}
* /player/remove - removes player from adventure.
Consumes: JSON {_id:String, player:String}