# Client-side Component
Explain how your client-side progressive enhancement works.

* What client-side JavaScript are you using? Explain your code.
* What features of ES6 are you using?
* What did you enhance with CSS?
* What is the fallback when JavaScript is not being used?
* How is browser support? Does the feature work in all browsers?

# My component
The component I chose to work out the progressive enhancement for is the login and signup forms. The user can use these for you guessed it! Singing up or logging in. The idea was that it should stay usable no matter what and that every layer actually adds something to the experience of the user. Which I did in the following ways: 

For the HTML I used forms and input fields to make sure that the user knows what the issue is in case of an incomplete form I added require to each of my input fields. Because of this the user is presented with a bubble over the input field that shows them exactly what is expected from them if they want to continue logging in or signing up. Which looks like this:

<img width="228" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/44455428-0e82-44d9-988a-c5ca0ea454e3">

The code behind this looks as follows and is used for every input field in both the login and the sign up form:
```
 <div>
            <label for="username">Username:</label>
            <input type="text" id="username" name="username" required>
        </div>
```

My feature makes use of several forms with input fields. and to add progressive enhancement to these features I have made sure that the form stays usable while css and javaScript are both disabled. The form might not look as good without them. But hey, you can't be picky when your browser doesn't even work properly. The HTML contains required fields so the user does get some directions on what is expected of them.

Then to add enhancement using CSS I've styled the forms to create a more pleasant experience for the user and I have also added a different coloured border depending on whether or not the user has actually filled out the required information.

And for the final enhancement I have added red error messages displaying what went wrong during the process of filling the forms.

## my ES6 features

## CSS enhancements

## JavaScript fallback

## Browser support

## Sources