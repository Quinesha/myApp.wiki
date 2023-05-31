# What is Progressive enhancement?
Progressive enhancement has to do with the functionality of your user interface. And how it behaves when certain components are removed or disabled. I perfect way to visualize this is through this image that kept popping up during classes about progressive enhancement (now it's my turn to show it 😂 ):

![image](https://github.com/Quinesha/myApp/assets/113134070/8a85a9a6-ee92-483a-a156-40539c8816fe)


a good example of well performed progressive enhancement would be the second row. Every stage of enhancement is functional on it's own. The first row now so much. if that was how you would handle progressive enhancement, the user basically wouldn't have a functioning product untill you've added them all. And it would break as soon as a part is missing.

In order to do progressive enhancement well in coding terms. you'd have to create different stages of enhancements to fall back on when certain needed coding languages aren't available. like Javascript or CSS. A form still needs to work even when it might not look good. Or doesn't have any fancy addons. but each stage of enhancement also needs to add something useful for the user. 

## Examples of progressive enhancements on other websites

### Bol.com login/sign up

- When everything functions like normal:

![Afbeelding van WhatsApp op 2023-05-31 om 19 12 40](https://github.com/Quinesha/myApp/assets/113134070/4be8350d-17b3-442e-a388-f354dcc7a7a0)

- When JavaScript is disabled:

![Afbeelding van WhatsApp op 2023-05-31 om 19 13 26](https://github.com/Quinesha/myApp/assets/113134070/007fabb7-3e9c-492a-b783-3d6148e31cd1)

It seems to look completely normal. but as soon as you actually try to login or sign up this happens:

<img width="960" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/51dea835-88a1-4ddb-92ca-23f79672e8e6">

The login isn't usable without JavaScript

<img width="959" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/06185010-792d-4fd1-81db-c714851e6b34">

But the error messages do still work fine

- When CSS is disabled:

![Afbeelding van WhatsApp op 2023-05-31 om 19 14 00](https://github.com/Quinesha/myApp/assets/113134070/637f519c-4ee3-439c-85a1-c5903e9607c5)

I had to realllyyy look to find the login part but the signup seems to have disappeared completely. But eventually I find the login:

![Afbeelding van WhatsApp op 2023-05-31 om 19 15 26](https://github.com/Quinesha/myApp/assets/113134070/613df35d-8fb2-41c5-bbf7-197ce165a9d4)

I wouldn't exactly call this site usable without CSS. 

### Coolblue login/sign up
- When everything functions like normal:

<img width="960" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/bdd8b0dc-2eea-4b56-a528-7dab8099fb56">

- When JavaScript is disabled:

<img width="960" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/5f864045-eea3-41f1-91a9-97f352f44ede">

<img width="960" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/04dcc804-fdd3-4ddb-98f1-83bccc0d0304">

Everything seems normal. The login still works (unlike bol.com), and the error messages seem to work fine as well.

- When CSS is disabled:

<img width="960" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/9df3fc11-8a20-46f9-b775-52d0ee9d4ad5">

Coolblue's login is actually srurpisingly usable even without the CSS which I found surprising considering Bol.com was such a mess. However, signing up still doesn't seem to be possible without CSS.

## Thoughts on these sites
Overall I'd say these sites don't do too bad in terms of progressive enhancement, but also not too great. The sites remain mostly functional when JavaScript is removed. Especially Coolblue. But Coolblue takes the win here. This is because it stays more usable overall, even without CSS and JavaScript whereas Bol has some drawbacks that makes it basically unusable. Same goes for when CSS is removed. There don't seem to be very obvious fallbacks in place for either of these sites. 

## How did I apply progressive enhancement to my feature?
My feature makes use of several forms with input fields. and to add progressive enhancement to these features I have made sure that the form stays usable while css and javaScript are both disabled. The form might not look as good without them. But hey, you can't be picky when your browser doesn't even work properly. The HTML contains required fields so the user does get some directions on what is expected of them.

Then to add enhancement using CSS I've styled the forms to create a more pleasant experience for the user and I have also added a different coloured border depending on whether or not the user has actually filled out the required information.

And for the final enhancement I have added red error messages displaying what went wrong during the process of filling the forms.

## Sources
- https://stackoverflow.com/questions/16952526/detect-if-an-input-has-text-in-it-using-css-on-a-page-i-am-visiting-and-do-no
- https://chat.openai.com/
- https://www.bol.com/nl/account/login.html?redirectUrl=/nl/rnwy/account/overzicht
- https://www.coolblue.nl/inloggen
- Sabrina
- Classmates