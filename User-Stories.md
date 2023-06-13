# 1. Songs

## Create

 ## Feature: Create a new Song
### *	A logged out user cannot see the create song page unless they are signed in
### *	 An authenticated user is required for a successful response
### *	After a user is logged in, a link with the text "Create Song" should be next to the user profile button in the navigation bar
### *	After clicking the "Create Song" button, the user should be navigated to a blank form to gather data for a new song
### *	On the new song form, there should be a title at the top with the text "Upload your Song!"
### *	The first section with the heading of "What is the name of your song?" with a text input with the placeholder of "Please provide a name for 
### *   your song" and also a text input for uploading a song image with a placeholder of "Please provide an image"
### *	The second section should have a heading of "Genre", "Description" and "Artists" each with their own text inputs and placeholders with the 
### *   text "Please provide ___ "
### *	The last section should have a heading of "Upload your audio file below!" with a button that allows a user to upload an audio file
### *	The submit button have a text of "Upload your Song!"
### *	Validation messages must show at the top of the form or under each field with an error if the user tries to submit an incomplete form.
### *	When a song is successfully created, the user should be automatically navigated to the new song's detail page
### *	Navigating away and back to the create song form form resets any errors and clears all data entered, so it displays in the default state 
        (no errors, empty inputs, button disabled).

## Read

### * On the song's detail page, there should be a div that includes a play button on the top-left, the name of the song and the artist name below it, waveform at the bottom of the div and also a big thumbnail picture of the song album on the right side of the div
### * When the user presses the play button, it should be able to play the song and also change into a pause button that allows the user to also pause the song
### * Below the div mentioned above, there should be a comment section that has the placeholder "Write a comment" with a Like button below it 
### * Below the comment input section, there should be a picture of the artist on the left side with the artist name 
### * On the right side of the artist section, there should be a list of comments that has comments made by other users in chronological order with newer comments at the top-most part by default
### * For the comment section, there should be a button that has a dropdown with Sorted By: Newest, Oldest and by Track Time. Each dropdown should modify the comments section accordingly
### * The comments section in the song page should show a picture for the user, at a certain time in the track with the comment right below the track time and user name and also the time in which the comment was made on the right side of the comment
### * On the right side of the comments section, there should be sections "In Playlists" that show user playlists that includes that song and "Likes" that show profile icons of users that liked the song and the number of likes  

## Update

### * Clicking "Edit Song" in the Tracks page (Under user dropdown) will navigate user to a update song form which is essentially our create a new song form but pre-populated wit hvalues stored from the database with the headers in the update form modified to "Edit your Song", etc.
### * When the update form submission is successful, user is navigated back to the updated song's detail page
### * The updated song's detail page should dispaly the updated information and no refresh is needed.

## Delete

### * Clicking "Delete Song" in the Tracks page (Under user dropdown) will open a confirmation modal popup that should contain a title: "Confirm Delete", with a message: "Are you sure you want to delete this song?" and a button with the text "Yes" and another button "No".
### * After a song is deleted, it should be removed from the song list and also from the playlist if it was included in a playlist. No refresh should be needed.


# 2. Comments

## Create

### * When clicking on the waveform opens up a text field to 'Write a comment'
### * The comment box should have a placeholder text of "Write a Comment" and on the left-side of the comment section, there should be a visible avatar for your user profile picture
### * An authenticated user is required for a successful response; if user is logged in, they should be able to post a comment in the comment box and if the user is NOT logged in, the login modal popup should show
### * Clicking the enter button on your keyboard submits the comment and clicking outside of the comment retains the text inputted by the user and only resets when the page is refreshed
### * Experimental: typing "rick roll" starts up the rick roll audio

## Read

### * On the right side of the artist section, there should be a list of comments that has comments made by other users in chronological order with newer comments at the top-most part by default
### * For the comment section, there should be a button that has a dropdown with Sorted By: Newest, Oldest and by Track Time. Each dropdown should modify the comments section accordingly
### * The comments section in the song page should show a picture for the user, at a certain time in the track with the comment right below the track time and user name and also the time in which the comment was made on the right side of the comment

## Update

### * When hovering over a user's comment, if the user owns that comment, there should be a button on the right side with the text "Update" which modifies the comment into a text input area that includes the previous value as a placeholder and can be changed into a different comment after pressing the "Update" button
### * When the user's comment is updated, the comment should be modified without requiring a refresh and the text input area disappears

## Delete

### * Only the owner of the comment and the owner of the song is authorized to delete comment
### * When hovering over a user's comment, if the user owns that comment, there should be a button next to the update button with the text "Delete" which opens a conformational modal popup with the title "Delete Message?" and two buttons with the texts "Yes" and "No"

# 3. Playlists

## Create

### * Under the comments text area in the song detail page, there should be a "Add to Playlist" button that when pressed, opens a popup modal with the header "Create a New Playlist" with a caption of "Playlist Title" and a input area and a save button below it if the user does not have a playlist yet
### * Pressing anywhere outside the popup modal will close it and refresh any written text inputs back to default
### * After pressing the save button, the playlist should have the new song added to it, should appear in the user page and should be in the database

## Update

### * Under the comments text area in the song detail page, there should be a "Add to Playlist" button when pressed, should show a list of playlists that the user can press to add their song to that particular playlist
### * Pressing anywhere outside the popup modal will close it and refresh any written text inputs back to default
### * After pressing the save button, the playlist should have the new song added to it, should appear in the user page and should be in the database

## Delete

### * In the User Page, under the tab "Playlists" a user should be able to view their list of playlists with a picture of the first song in the playlist, a play button, the user name, the name of the playlist, and a waveform below the username and the playlist name
### * Below the waveform, there should be a list of the first 3 songs in that playlist with the song name and below the list there should be a like button, an update button and a delete button

# 4. Likes

## Create

### * When the like button is pressed, it should change into an orange outlined button with the text "Liked" and should incrementally increase the likes counter by 1

## Read

### * In the song detail page, there should be a Like button below the comment text area 
### * There should be a section on the right side of the comments text area that should show the total amount of likes for that song

## Delete

### * When pressing the button with the text "Liked" it should revert back to a button with the text "Like" and the counter for likes should decrease by 1