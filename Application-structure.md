Application Structure
Write about how you structured your server and the client / server flow.

# How does the client / server flow work in my application?

My application is relatively easy to use, When the client first opens the application they have to choose whether or not to log in or to continue as a guest. When they already haven an account they can continue to their personal page of shows they have saved during their previous use of myApp. They can also choose to retake the test that gives them a few new options of shows to watch. Or they can simply scroll through the catalog of cartoons myApp has in it's database. 

In case this is the first time the client visits myApp I want them to first be able to navigate through it before actually committing to signing up. The make sure potential users don't get scared off by having to sign up right away. Instead users get to continue as a guest and start the cartoon quiz. Which will tell myApp more about the personal preferences of the user. After finishing the quiz the user can choose to save the recommendation. At which point they'll have to sign up.

To sign up for myApp the user will have to fill out a form. After successful completion of this form they will be redirected to their now personalized page of the show's they just saved. 

# What data gets sent from the client to the server?

There are several types of data which get sent from the client to the server. While logging in this includes the username of the user and their password. While signing up this data includes: their name, age, email address, their password (which will be hashed ofc) and their username

# What do you I with the data on the server? (clean / filter etc.)
For starters the data received from the clients is stored in a database to keep track of interactions with the server and store account. Since the data is primarily used for creating and storing their personal accounts. This data can also be used to better recommend shows to them based on their personal information.

The data is also used for creating a more personalized experience by using the user's username to great them at specific point during the use of myApp. For example: 

```
<h1>Hello, {{#if username}}{{username}}{{else}}Guest{{/if}}!</h1>
```
where the username in the database is used to greet the user. Which looks a little something like this:

<img width="458" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/96f30394-41a0-45b2-b24b-fb76359850a6">

# How did I structure my routes?
I tried keeping my routing somewhat straightforward. Every route has a clear name and it should be easy to see which route goes where. I also included error messages for the user for when they might encounter problems navigating to the page they're trying to reach. I did place my routing inside of my mongoose to make sure creating accounts and logging in goes smoothly.

There are however some if/else's paired with some of the routes. This is mostly to ensure these can only be reaches when the right conditions are met. and cannot be visited otherwise.

```
// Routing
app.get("/", (req, res) => {
	const errorMessage = req.session.error
	req.session.error = "" // Clear the error message from the session
	const username = req.session.loggedIn ? req.session.username : "" // Get the username from the session
	res.render("index", { error: errorMessage, username: username })
})

app.get("/guest", (req, res) => {
	res.render("login", { error: "" })
})

app.get("/quiz", (req, res) => {
	res.render("quiz")
})

app.get("/quizQuestion2", (req, res) => {
	res.render("quizQuestion2")
})

app.get("/quizQuestion3", (req, res) => {
	res.render("quizQuestion3")
})

app.get("/quizQuestion4", (req, res) => {
	res.render("quizQuestion4")
})

app.get("/quizQuestion5", (req, res) => {
	res.render("quizQuestion5")
})

app.get("/results", (req, res) => {
	res.render("results")
})

app.get("/shows", (req, res) => {
	res.render("shows")
})

app.get("/savedShows", (req, res) => {
	// Check if the user is logged in
	if (req.session.loggedIn) {
		// Render the savedShows view
		const username = req.session.username
		res.render("savedShows", { username: username })
	} else {
		// User is not logged in, redirect to the login page
		res.redirect("/login")
	}
})

app.get("/login", (req, res) => {
	const errorMessage = req.session.error
	req.session.error = "" // Clear the error message from the session
	const username = req.session.loggedIn ? req.session.username : "" // Get the username from the session
	res.render("login", { error: errorMessage, username: username })
})

app.get("/signUp", (req, res) => {
	// Check if the user is already logged in
	if (req.session.loggedIn) {
		res.redirect("/savedShows")
	} else {
		res.render("signUp")
	}
})
```
