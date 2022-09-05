## Best Personal Note Taker API Documentation

To allow the user to interact with the web interface, we've added some basic API functionality to assist us with the back-end logic. Below you will find the API routes that are currently available. 

Where ``{{baseURL}}`` is defined as the base URL of the environment that you are currently working with. For example, if you are working within a localhost server, this will be your base URL. If you are working with the webservice hosted through Heroku, the base URL is defined as `https://lit-oasis-69876.herokuapp.com/`.

#### GET `{{baseURL}}/`

This route is used to fetch the `index.html` file. This serves as our homepage for the application. 

#### GET `{{baseURL}}/notes`

This route is used to fetch the `notes.hml` file. This file is what the user interacts with on the notes page. 

#### GET `{{baseURL}}/api/notes`

This GET route is used to render all list of notes that are currently stored on our database file. This is what we use to render the note list on our HTML notes page. 

#### POST `{{baseURL}}/api/notes`

This POST route allows you to add a new note entry into our database file. To be able to create a new note entry, you will need to supply a note title and a note text/body. If the request is successful, we will return the new note object that is created. This note will contain a `noteId`. 

#### DELETE `{{baseURL}}/api/notes/:noteId`

This DELETE route allows you to delete an existing note. To be able to delete a note, you will need to reference the note via a `noteId`. We will use this `noteId` to delete the corresponding note from our local db.json file. 

#### GET `{{baseURL}}/*`

This get route acts as a catch all, when a user navigates to an invalid route, we redirect the user back to the main notes homepage.
