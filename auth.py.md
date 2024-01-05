### `auth.py`
Required files: `user.py`
Packages: `pymongo`, `bcrypt`

This file deals with all of the user authentication processes. So far, we have very limited methods for user authentication.

Methods:
| Name | Parameters | Return Value | Description |
| --- | --- | --- | --- |
| `authenticateUser` | `username (str)`, `password (str)` | `User (Object)` | Request user data from MongoDB. Compares hashed password data to authenticate user via bcrypt. If fields are correct, return the user object. Otherwise returns `None`.
