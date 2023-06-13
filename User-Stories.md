# 1. Songs

## Create

 ## Feature: Create a new Song
### *	A logged out user cannot see the create song page unless they are signed in
### *	An authenticated user is required for a successful response
### *	After a user is logged in, a link with the text "Create Song" should be next to the user profile button in the navigation bar
### *	After clicking the "Create Song" button, the user should be navigated to a blank form to gather data for a new song
### *	On the new song form, there should be a title at the top with the text "Upload your Song!"
### *	The first section with the heading of "What is the name of your song?" with a text input with the placeholder of "Please provide a name for 
### *   your song" and also a text input for uploading a song image with a placeholder of "Please provide an image"
### *	The second section should have a heading of "Genre", "Description" and "Artists" each with their own text inputs and placeholders with the text "Please provide ___ "
### *	The last section should have a heading of "Upload your audio file below!" with a button that allows a user to upload an audio file
### *	The submit button have a text of "Upload your Song!"
### *	Validation messages must show at the top of the form or under each field with an error if the user tries to submit an incomplete form.
### *	When a song is successfully created, the user should be automatically navigated to the new song's detail page
### *	Navigating away and back to the create song form form resets any errors and clears all data entered, so it displays in the default state (no errors, empty inputs).

## Read

### * On the song's detail page, there should be a bigger image of the song's thumbnail song image, with a likes counter, the song name, the artist, genre and description
### * On the Landing page of the site, I should see a tile of songs that lists all our the songs from the database
### * Each song tile should have a thumbnail for the song image with the title of the song next to it and the artist name below it
### * There should be a play button that allows a user to listen to that song when they press it
### * Clicking any part of the song tile should navigate to the song's page

## Update

### * Clicking "Edit Song" in the User Songs page (Under user dropdown) will navigate user to a update song form which is essentially our create a new song form but pre-populated with values stored from the database with the headers in the update form modified to "Edit your Song", etc.
### * When the update form submission is successful, user is navigated back to the updated song's detail page
### * The updated song's detail page should display the updated information and no refresh is needed.

## Delete

### * Clicking "Delete Song" in the Tracks page (Under user dropdown) will open a confirmation modal popup that should contain a title: "Confirm Delete", with a message: "Are you sure you want to delete this song?" and a button with the text "Yes" and another button "No".
### * After a song is deleted, it should be removed from the song list and also from the playlist if it was included in a playlist. No refresh should be needed.


# 2. Playlists

## Create

## Read

## Update

## Delete

# 3. Comments

## Create

## View

## Delete

# 4. Likes

## Create


## Read


## Delete
