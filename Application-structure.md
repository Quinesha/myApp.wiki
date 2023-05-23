# How does the client/server flow work in my application?

My application is relatively easy to use. When the client first opens the application, they have to choose whether or not to log in or continue as a guest. If they already have an account, they can proceed to their personal page, where they can view the shows they have saved during their previous use of myApp. They can also choose to retake the test, which provides them with new options of shows to watch. Alternatively, they can simply scroll through the catalog of cartoons available in myApp's database.

In the case that a client visits myApp for the first time, I want them to be able to navigate through it before committing to signing up. This approach ensures that potential users are not discouraged by being required to sign up immediately. Instead, users can continue as guests and start the cartoon quiz, which helps myApp gather more information about their personal preferences. After completing the quiz, users can choose to save the recommendations, at which point they will be prompted to sign up.

To sign up for myApp, users need to fill out a form. Upon successful completion of the form, they will be redirected to their personalized page, displaying the shows they just saved.

# What data gets sent from the client to the server?

Several types of data are sent from the client to the server. During the login process, this includes the user's username and password. During the sign-up process, the data includes their name, age, email address, chosen password (which will be hashed for security), and username.

# What do I do with the data on the server? (clean/filter, etc.)

The data received from clients is primarily stored in a database to track interactions with the server and manage user accounts. This data can also be used to provide better show recommendations based on users' personal information.

The data is further utilized to create a more personalized experience. For example, the user's username is used to greet them at specific points during their use of myApp. This is achieved through code like:

```
<h1>Hello, {{#if username}}{{username}}{{else}}Guest{{/if}}!</h1>
```

Here, the username stored in the database is used to greet the user. The resulting greeting might look something like this:

<img width="458" alt="image" src="https://github.com/Quinesha/myApp/assets/113134070/96f30394-41a0-45b2-b24b-fb76359850a6">

# How did I structure my routes?

I aimed to keep my routing straightforward, with clear names that make it easy to understand where each route leads. I also included error messages for users in case they encounter problems navigating to their desired page. Additionally, I organized my routing within the Mongoose framework to ensure smooth account creation and login processes.

There are some conditional statements (if/else) associated with certain routes. These conditions are in place to ensure that these routes can only be accessed when specific requirements are met and cannot be visited otherwise.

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
## Sources
* https://chat.openai.com/
* https://mongoosejs.com/docs/
* https://www.mongodb.com/docs/manual/tutorial/getting-started/