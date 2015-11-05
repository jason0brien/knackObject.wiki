Knack is great! (props to http://knackhq.com)

I want a fully relational javascript object for any record available to the knackAPI

##What does KnackObject.js do?

It is a small javascript that queries the Knack API and combines "field" and "record" queries recursively for a specific record in a knack database.
It allows the easy retrieval of those combined queries & a simple HTML templator to display the data all "web 5.6" style.

...A primer about the Knack API:
There are 2 types of GET calls to the Knack API: getting the "fields" (labels) of a database, or getting the "records" (data) from a database.  When you get a record, there can be a "connections" (relational) fields that link to information in another database. Each connection has to be queried to get the related field and record data.  KnackObject.js takes all the fuss out of out this kerfuffle.

##How does KnackObject work?

Example time!
Create a Knack app and define 2 databases. The first database could be called "My Information", 
and each record in it should have "First Name" and a "Last Name" short-text field, as well as a special Knack "address" field labeled... "Address".
Create another database called "My Data" which is referenced in Knack as "object_2".

@todo: show how to get the "object_#" name of a knack database

This database should have 2 fields: A short text field labeled "Introduction" and a "connection" to a record in the "My Information" database. 
Fill in some data for both databases... 
@todo: show how to get the id of a specific record in a knack database

Now we're ready, summon the API!

```example javascript

//create a new KnackObject using your KnackAPI credentials
//@todo: link to how to find your KnackAPI credentials

var example1 = new KnackObject( {
   'appId'     : 'your knack API ID',
   'apiKey'    : 'your knack API key',
} );

// get an object that represents the data for a record in "object_2" that has an ID of "exampleRecord"
var knackObject1  = example1.get('exampleRecord', 'object_2' );

/*
example1 = [ 
  {
    key: "field_21",
    label: "Introduction":
    required: false,
    type: "short_text",
    html: "Hi!",
    raw: "Hi!"
  },
  {
    key: "field_22",
    label: "My Information",
    relationship: Object,
    required: false,
    type: "connection",
    connection : [
    {
      id: "56177540bd9145477fe84be8",
      identifier: "My Name",
      records: [
        {
          key: "field_4"
          label: "Full Name"
          required: false
          type: "name"
          html: "Charles U Farley"
          raw: { 
            first: "Charles"
            middle:"U"
            last: "Farley"}
        },
        {
          key: "field_5",
          label: "Address",
          required: false,
          type: "address"
          html: "Seattle, WA ",
          raw: {
            city: "Seattle",
            latitude: "47.6038321",
            longitude: "-122.3300624",
            state: "WA",
            street: "",
            street2: "",
            zip: ""
          }
        }
      ]
    }
  }
]
*/

##Lets Get Filthy

```example javascript

    // Example 2: autorun KnackObject.render when knack app renders 'view_1'

    $( document ).on( 'knack-page-render.view_1', function() {
      var example2 = new KnackObject( {
        appId     : 'your knack API ID',
        apiKey    : 'your knack API key',
        objectId  : 'object_2',
        recordId  : 'exampleRecordID',
        renderNow : true
    } );
```

##Super Filthy


