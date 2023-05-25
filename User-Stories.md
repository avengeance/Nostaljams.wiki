# 1. Songs

## Create

### * An authenticated user is required for a successful response
### * After a user is logged in, a button with the text "Upload" should be next to the user profile button in the navigation bar
### * After clicking the "Upload" button, the user should be navigated to a blank form to gather data for a new song
### * On the new song form, there should be a title at the top with the text "Upload your Song!"
### * The first section with the heading of "What is the name of your song?" with a text input with the placeholder of "Please provide a name for your song" and also a text input for uploading a song image with a placeholder of "Please provide an image"
### * The second section should have a heading of "Genre", "Description" and "Artists" each with their own text inputs and placeholders with the text "Please provide ___ "
### * The last section should have a heading of "Upload your audio file below!" with a button that allows a user to upload an audio file
### * The submit button have a text of "Upload your Song!"
### * Validation messages must show at the top of the form or under each field with an error if the user tries to submit an incomplete form.
### * When a song is successfully created, the user should be automatically navigated to the new song's detail page
### * Navigating away and back to the create song form form resets any errors and clears all data entered, so it displays in the default state (no errors, empty inputs, button disabled).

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
