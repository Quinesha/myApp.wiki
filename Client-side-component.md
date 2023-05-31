# Client-side Component

# My component
The component I chose to work out the progressive enhancement for is the login and signup forms. The user can use these for you guessed it! Singing up or logging in. The idea was that it should stay usable no matter what and that every layer actually adds something to the experience of the user. Which I did in the following ways: 

## HTML
For the HTML I used forms and input fields to make sure that the user knows what the issue is in case of an incomplete form I added require to each of my input fields. Because of this the user is presented with a bubble over the input field that shows them exactly what is expected from them if they want to continue logging in or signing up. Which looks like this:

<img width="228" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/44455428-0e82-44d9-988a-c5ca0ea454e3">

The code behind this looks as follows and is used for every input field in both the login and the sign up form:
```
<div>
    <label for="username">Username:</label>
    <input type="text" id="username" name="username" required>
</div>
```
This code makes sure the user can only submit the form if all the requirements of that field have been met. 

## CSS
Next when I added the CSS I wanted to give the user a visual indication of whether of not they have entered the required information of the field. I did this by adding a purple or green colored border to the input field to indicate whether or not the user filled them out. I did this with the following code:

```
input:required:invalid {
  color: rgb(109, 47, 176);
  border-color: rgb(109, 47, 176);
  border-width: .2em;
  border-style: solid;
}

input:required:valid,
input:required:placeholder-shown {
  border-color: rgb(18, 221, 75);
  border-width: .2em;
  border-style: solid;
}
```
With this code I added the border to the field. This border turns green when the user has met the requirements of the input field. With this the user can see whether of not they are ready to submit the form. With CSS the login page looks like this:

<img width="960" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/96827cba-ef9e-4a60-b059-151b10849c2c">
<img width="960" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/88ce847f-6271-45e0-90fe-4dc011fe2951">

Obviously I also added the styling for the form and the hover animations. This creates a more pleasant and user friendly GUI. Lastly I added a background image and colored error possible messages which I made red to make them stand out more and create a sense of urgency in the user. 

## JavaScript 
And finally, Like I mentioned before I have created error messages with JavaScript. These give the user more specific information about what exactly went wrong in the case of an unsuccessful login or sign up form. I visualized this as follows:

<img width="960" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/adcf15f9-dfda-4e0d-9279-36746589aea9">

I created these with the following code:
In the handlebars of the pages that hold the login and signup code I added these conditional statements
```
<form id="signupForm" action="/signup" method="POST">
    {{#if error}}
        <p class="error-message">{{error}}</p>
    {{/if}} 
``` 
These statements are only used if the server-side of my code signifies that there was an error after trying to finish a certain action. In very simple terms it say: if there is an error, display a paragraph with the error message associated with that specific error.

This is the code behind these statements in my server.js:
```
.catch((error) => {
    console.error("Error creating user:", error)
    if (error.code === 11000) {
    // Duplicate key error
        req.session.error = "Email already in use"
    } else {
	req.session.error = "Failed to create user"
    }
    res.render("signUp", { error: req.session.error }) // Render the signup page with the error message
})
```
This code generates an error message if the email the user is trying to sign up with is already used within the database which has the error code 11000. Or if there is another error with an unspecified error code it will send an error message with the message "failed to create user". Either way this error will be sent to the client-side and displayed through the if statement in the handlebars.

## Browser support
### HTML attribute: required
The required attribute I use in my HTML should be supported by most modern webbrowsers. Including: Chrome, Firefox and Brave.
However, it might not work in older versions of these browsers or other browsers.

### localStorage API
<img width="503" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/76039f91-8be9-4fe2-83a0-18f62aeee34a">

### fetch
<img width="507" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/a314caec-3c9a-4943-952c-057ae50460f2">

## Sources
- https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/required
- https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage
- https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API
- https://stackoverflow.com/
- https://chat.openai.com/