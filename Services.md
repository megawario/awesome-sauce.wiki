# Services

The services will provide the connection to the data on the mongodb instance. They are divided according to the datamodel logic.

## Adventure
Path: `/rest/adventure`

Manipulation of adventure documents
#### GET
* :date - supplying a date in the format dd-mm-yyyy where mm in [0,11] returns the adventure document regarding that day.
Produces a JSON with array containing the adventures for that game day (see datamodel).

#### POST
* /create - creates new adventure document on the database
Consumes: JSON with adventure content (see datamodel).
Produces: Adventure JSON and 200 on OK. 500 on error.

* /edit- Edits an existing adventure document.
Consumes: JSON with adventure content (see datamodel).
Produces: Adventure JSON and 200 on OK. 500 on error.

* /remove - removes adventure document from database
Consumes: JSON {_id:String}
Produces: Status 200 on OK. 500 on error.

* /player/add - adds new player to adventure.
Consumes: JSON {_id:String, player:String}
Produces: Adventure JSON and 200 on OK. 500 on error.

* /player/remove - removes player from adventure.
Consumes: JSON {_id:String, player:String}
Produces: Adventure JSON and 200 on OK. 500 on error.