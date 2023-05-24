# Concept and Ideas
The concept behind myApp is to provide users with a platform for discovering and gathering cartoon shows. The idea originated from my own personal struggle of finding the right cartoon to watch. This can be very frustrating, Especially with the abundance of options available across various streaming platforms (Do we really need this many streaming platforms? It's getting a little ridiculous, I just want to watch my shows :cry: ). To address this, myApp aims to streamline the process by offering tailored recommendations based on individual preferences.

## Personalized Quiz
At the core of myApp is a short quiz designed to understand the user's specific preferences. The quiz consists of five questions that cover different aspects such as genre preference, age group, desired show length, preferred streaming platform, and the choice between ongoing or completed shows. By gathering this information, myApp's recommendation system can generate suggestions that align with the user's wants and needs.

## Recommendations and Watchlist
After completing the quiz, users are presented with a personalized cartoon recommendation. This recommendation is based on the user's quiz responses and should match their preferences. Each recommendation is accompanied by relevant details about the show, including it's title, a brief description and an image depicting the show.

MyApp also allows users to save their favorite recommendations and create a personalized watchlist. This feature enables users to keep track of the shows they plan to watch and easily access them at any time.

## Cartoon Show Library
In addition to personalized recommendations, myApp offers a library of cartoon shows. The app gets data about these shows from the Movie Database API, this guarantees the collection is up-to-date and includes pretty much every imaginable cartoon to ever exist. Users can browse through the collection, read information about the shows, and discover new cartoons.

# Research on similar apps
For the creation Of my App I looked at several apps that showcase animated shows. Including: Netflix, Disney+ and Prime video (which I will hence forth refer to as Prime). To get an accurate representation of the apps from the perspective of a new user I had to delete these apps off my phone. (Because I already had them). These are the things I found.

## Login screens
### Netflix
With Netflix I ran into the problem of not being able to take screenshots of my phone screen. So to fix this I used the browser version of Netflix.
When you first open Netflix you are presented with a sign up screen. With a relatively small but red button to navigate to a login screen.

![Afbeelding van WhatsApp op 2023-05-24 om 15 54 21](https://github.com/Quinesha/myApp/assets/113134070/4a274373-19f9-4c9c-953c-0d5e5d4ec419)

This makes sense, considering most people returning to Netflix will have already logged in before. and with Netflix you typically don't get logged out until you actively choose to. The page's intentions and functions are very clear and I doubt anyone would have issues with using it.

After clicking the sing in button I'm redirected to the sign in page which looks as follows:

![Afbeelding van WhatsApp op 2023-05-24 om 15 55 01](https://github.com/Quinesha/myApp/assets/113134070/d77114be-eb24-4ffa-9365-f426751f6fd9)

On this page the user is asked to enter their email address and password. But note that when I deviate from what is expected, an orange error message appears. This message goes away when the right requirements for those fields are met. The page also gives you the option to register. Which I imagine might be for people who ended up there by mistake. 

### Disney+
The login screen for Disney+ Is somewhat similar to that of Netflix. The page is also mainly focused on signing up rather than logging in. with the login somewhat visually disappearing into the background. Which again is very logical for an app most people don't really log out of. One thing I did find noteworthy is that Disney let's the user know up front what their streaming service costs. Whereas Netflix only shows this after all your information has already been gathered.

![Afbeelding van WhatsApp op 2023-05-24 om 16 11 16](https://github.com/Quinesha/myApp/assets/113134070/eb9cf331-6add-4e01-aafe-5b2982cffe87)

When I actually do try to log in I noticed that Disney has split it's login into 2 separate parts. One where you enter your email address and 1 where you enter you password. Each show error messages when the input isn't valid just like Netflix. Unlike Netflix, Disney let's the user know the password is case sensitive (I would assume most people know that though). But Disney seems to prefer an one action per screen kind of design. They do however still offer the option to sign up on the page. Just like Netflix does.

![Afbeelding van WhatsApp op 2023-05-24 om 16 11 17](https://github.com/Quinesha/myApp/assets/113134070/6e96348f-71ea-41b8-bf45-c71c56d1709a)
![Afbeelding van WhatsApp op 2023-05-24 om 16 11 17](https://github.com/Quinesha/myApp/assets/113134070/73018a89-4423-44b7-b649-bb4f76b34fd2)

## Prime video
For the final login page analysis I looked at Prime. Which just like Netflix also doesn't allow screenshots. It really doesn't make my work easier. So once again I resorted to using the browser version instead. 

The first thing I noticed when opening Prime was that while it still mainly focusses on signing up rather than logging in. It also offers it's potential users a free 30 day trial (Netflix and Disney would never). This gives the user the option to try the app first before actually committing to it. Which is an idea I actually quite like. Logging in however is even less prominent on this page however. It being visualized through a single blue piece of text. 

<img width="167" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/1e429267-7b9e-4dbe-a1fc-2044c78d44ed">

When Navigating to the login page I am met with a bright white page that looks visually barely anything like the rest of Prime. The only clue being the title at the top and my previous experiences using Amazon. Recognizing the similar style from when I log in there. The page is not very visually pleasing but works for it's intended purpose. Not unlike the other apps it also asks for my email and password. Not displaying any rules or seperating the process into 2 parts. It is very straightforward and doesn't leave much to the imagination. It also offers it's users the option to create a new account. On this page the user does get the option to make their password visible while and afte they enter it. which is not an option in the previous 2 apps.

<img width="162" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/f82ad871-6ef3-49f2-9a5e-7cbfe230f151">

Prime also shows an error message when the input fields don't hold the right content. But this is only visible after I've tried to log in. I can still add nonsensical information without is seeing any issue with it. Such as: email@email.email. which is obviously not an actual email address

<img width="168" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/6cf49a4d-6b71-4bc7-91ba-a4e23224bfac">

# What will I be using for my own app?
* Login page that consists of the user's password and email address.
* Error messaging when the user enters something incorrect.
* The option to try the app first before committing to anything.
* Design elements that look similar to the rest of my app.
* A pretty background image.
* A sign up option.

## Sources
* https://www.netflix.com/browse
* The Disney+ app
* https://www.primevideo.com/


