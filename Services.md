# Services

These are the services that the node provides.

## Adventure
Path: `/rest/adventure`

Manipulation of adventure documents
#### GET
* :date - supplying a date in the format dd-mm-yyyy where mm in [0,11] returns the adventure document regarding that day.

#### POST
* /create - creates new adventure document on the database
Consumes: JSON with adventure content.