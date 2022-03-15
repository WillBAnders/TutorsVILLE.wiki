# Within the Bleeding Branch
| URL | Method | Parameters | Success Code | Success Response | Description |
| --- | --- | --- | --- | --- | --- |
| /courses | `GET` | None | 200 | Json of course data (code, name) | Returns json of all courses |

# In Development Branches
| URL | Method | Parameters | Success Code | Success Response | Description |
| --- | --- | --- | --- | --- | --- |
| /tutoring | `GET` | None | 200 | Json of tutoring data (email, code, class, price, rating, availablility) | Returns json of all tutoring options |
| /members | `GET` | None | 200 | Json of members data (name, email, phone, password, galleons) | Returns json of all members|
| /profile | `GET` | email | 200 | Json of user with email (name, email, phone, password, galleons) | Returns json of a single user, given the email |