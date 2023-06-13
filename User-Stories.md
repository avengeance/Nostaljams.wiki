# 0. App Header

### * On every page of the site, the home button is on the top left of the page
### * On every page of the site, the browser tab shows the app name and fav icon
### * On every page, clicking the home link returns the user to the home page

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

### * While being in the User Playlist page, there should be a button with the text "Make a Playlist" that opens a modal that allows a user to input information for their new playlist
### * The modal should have a text of "Create Playlist" with a name field, a description field, a Select Song dropdown where the user can look at all the songs in the database, and a create and cancel button
### * After pressing the create button, the playlist should be created without the need of a refresh and displays on the user playlist page

## Read

### * In the User Page, pressing the playlists button navigates the user to a user playlist page that contains all the user's playlist
### * The user playlist page should have the user's profile picture still present, with their first name and their username. there should also be a button with the text "Make a Playlist" below it
### * if the user has no playlists present, there should be a text saying "You haven't created any playlists yet!"
### * If a user does have playlist the text mentioned above should not be present but the make a playlist button still persists
### * The Playlist box should have the playlist name, with the image of the top-most song in that playlist, the song name and the artist of that song with 2 other songs that are smaller visually next to it
### * Pressing the song image should navigate a user back to the song's detail page
### * The rest of the songs should not be visible even if there are more than three songs in the playlist
### * There should be an update playlist and a delete button inside the playlist box

## Update

### * Pressing the update playlist button inside the playlist box should open a modal with the text Edit Playlist, a name field, a description field, an update and cancel button, a select songs with a list of all the songs, and a browse songs in playlist that shows all the songs in the playlist with a delete button below each song to allow a user to delete a song
### * After pressing the update button, the playlist should have the new song added to it, should appear in the user page and should be in the database
### * Pressing the cancel button closes the modal

## Delete

### * In each playlist box, there should be a delete button inside that allows a user to open a modal with the confirmation message "are you sure you want to delete this playlist?" with a yes and no button
### * Pressing the cancel button closes the modal and the playlist is not deleted
### * Pressing the yes button deletes the playlist and no refresh should be necessary to see the changes
### * After a playlist is deleted, it should be removed from the playlist tab and no refresh should be necessary

# 3. Comments

## Create

### * There should be an add comment button that opens up a modal that allows a user to submit their text as a comment and a submit button
### * After pressing the submit button, the user should be navigated back to the song details page with the newly created comment without the need to refresh
### * Exiting out of the modal should reset the text back to its text placeholder and have no pre-existing comment

## View

### * On the song detail page, there should be a section below the song information that allows a user to view and create/edit comments
### * The user should be able to see their own comments with a delete comment below their comment if they wish to delete it
### * An authenticated user is required to see the add a comment button

## Delete

### * Only the owner of the comment and the owner of the song is authorized to delete comment
### * Below a comment, if a user owns that comment there should be a delete comment button that opens up a confirmation modal
### * The modal should have a text of "Are you sure you want to delete this comment?" with a Yes or No button that allows a user to either delete the 
comment or to exit the modal
### * After deleting the comment, the user should be able to see changes in the song comments section without the need for a refresh

# 4. Likes

## Create

### * When the like button is pressed, the likes counter should be visible and be increased by one.

## Read

### * In the song detail page, there should be a Like button inside the song information area
### * The total amount of likes should be next to the like button
### * In the user song page, there should be a visible like counter with red text showing the number of likes for that song

## Delete

### * When pressing the likes button after adding a like, it should be a thumbs down image
### * After pressing the thumbs down button, the likes counter should decrease by one

## Required Song Player

### * On the bottom of every page, there should be a progress bar for the song
