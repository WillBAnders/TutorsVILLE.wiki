# Frontend


# Backend
* /courses
    * Returns Course table data
    * Schema
    `courses: []Course {`
    `code: String`
    `name: String`
    `}`

* /courses/:code
    * Returns the course info and tutor names, give the course code. Returns an error string otherwise
    * Schema
    `course: Course {`
    `code: String`
    `name: String`
    `}`
    `tutors: []Tutor {`
    `username: String`
    `}`

* /tutors
    * Returns all tutor usernames
    * Schema
    `tutors: []Tutor {`
    `username: String`
    `}`

* /tutors/:username
    * Returns tutor's info, give the username, along with profile info from the user table, and the course info that the tutor teaches and the tutor availability from that table
    * Schema
    `tutor: Tutor {`
    `username: String`
    `rating: Float`
    `bio: String`
    `}`
    `profile: User {`
    `username: String`
    `firstname: String`
    `lastname: String`
    `email: String`
    `phone: String`
    `}`
    `courses: []Course {`
    `code: String`
    `name: String`
    `}`
    `availability: []String {}`

* /signup
    * Returns a success or error message after creating a new user, given the username and password
    * Schema
    `message: String`

* /signin
    * Returns JWT token when logging in, given username and password. Else, returns error string
    * Schema
    `token: JWT`

* /signout
    * Returns a success or error message if correctly signed out
    * Schema
    `message: String`

* /user
    * Returns user profile information if logged in or a message string if not
    * Schema
    `{`
    `username: String,`
    `firstname: String,`
    `lastname: String,`
    `email: String,`
    `phone: String`
    `}`

* /users/:username
    * Returns the user's profile info, given a username
    * Schema
    `user: User {`
    `username: String`
    `firstname: String`
    `lastname: String`
    `email: String`
    `phone: String`
    `}`

* /tutors/class/:code
    * <ADD Desc> (new route)
    * Schema
    * <ADD Schema>