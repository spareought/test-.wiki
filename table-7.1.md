## User
| Method | Path | Purpose | Authorization required | Response |
|---|---|---|---|---|
| `GET` | `/user/login` | Display login form | — | HTML |
| `POST` | `/user/login` | Process login form | — | redirect/HTML  |
|`GET`|`/user/register`| Render registration page| — | HTML| 
| `POST` | `/user/register` | Process registration form and create a new account.| — | redirect/HTML |
|`GET`|`/user`|Display user account page | User must be logged in | HTML| 
|`GET`|`/user/dashboard`| Display user dashboard page| User must be logged in | HTML| 
|`GET`|`/user/loans`| Display user loan page| User must be logged in | HTML| 
|`GET`|`/user/holds`| Display user holds page| User must be logged in | HTML| 
|`GET`|`/user/fines`| Display user fines page| User must be logged in | HTML| 
|`GET`|`/user/saved`| Display user saved page| User must be logged in | HTML| 

## Service
| Method | Path | Purpose | Authorization required | Response |
|---|---|---|---|---|
| `GET` | `/` | Display the home page | — | HTML |
| `GET` | `/search` | Search the library catalog | — | HTML |
| `GET` | `/help` | Display help information page | — | HTML |
| `GET` | `/blog` | Display the blog page | — | HTML |
| `GET` | `/blog/{id}` | Display a specific blog post | — | HTML |
| `GET` | `/books/{id}` | Display information about a book | — | HTML |


## Management 
| Method | Path | Purpose | Authorization required | Response |
|---|---|---|---|---|
| `GET` | `/management` |Display management home page | Requires Librarian or admin role | HTML |
| `GET` | `/management/books/add` | Display add book search page | Requires Librarian role or higher| HTML  |
| `POST` | `/management/books/add` | Runs a google books search and display matching results | Requires Librarian role or higher| HTML fragment  |
| `PUT` | `/management/books/add` | Adds a google book to the library's local DB| Requires Librarian role or higher| HTML fragment |
| `GET` | `/management/books/{id}`| Display book metadata edit page| Requires Librarian or admin role | HTML |
| `PUT` | `/management/books/{id}`| fetches metadata from Google Books and overwrite local record in DB| Requires Librarian or admin role | HTML Fragment/Refresh/Redirect |
| `PATCH` | `/management/books/{id}`| updates edits from the metadata form| Requires Librarian or admin role | Redirect |
| `GET` | `/management/books/{id}/copies` | Display all copies of a book | Requires Librarian or admin role | HTML |
| `POST` | `/management/books/{id}/copies` | Add new book copy and refresh the copies list | Requires Librarian or admin role | HTML fragment |
| `GET` | `/management/books/{id}/copies/{copyId}` | Display details for a specific copy | Requires Librarian or admin role | HTML |
| `POST` | `/management/books/{id}/copies/{copyId}` | Delete a copy or load additional history records | Requires Librarian or admin role | HTML Fragment / Redirect |
| `GET` | `/management/users` | Render user management page | Requires Librarian or admin role | HTML |
| `POST` | `/management/users` |Update user information or roles | Requires Librarian or admin role | HTML fragment |
| `GET` | `/management/users/{id}` | Display information for a specific user Requires|Librarian or admin role | HTML |
| `GET` | `/management/transactions` |isplay transaction history and activity records page| Librarian or admin role | HTML |
| `GET` | `/management/overdue` | Display overdue items and fines page | Requires Librarian or admin role | HTML |
| `POST` | `/management/overdue` | Process overdue-item actions | Requires Librarian or admin role | HTML Fragment|

## Assets
| Method | Path | Purpose | Authorization required | Response |
|---|---|---|---|---|
|`GET`| `/assets/*` |Serve static files (CSS, JS, images|-|Static File|

### Response Type Notes 
|Response Type| Meaning|
|---|---|
|HTML|Returns a complete web page|
|HTML Fragment|Returns only part of a page, usually to update a section without reloading the entire page|
|Redirect|Sends the user to a different page after an action completes|
|Refresh|Reloads the current page to display updated information|
|Static File|Returns a CSS file, JavaScript file, image, or other asset|
|HTML / Redirect|Returns a page in some situations and redirects in others|
|HTML / HTML Fragment|Returns either a complete page or only a portion of a page depending on how the request was made|
|Redirect / HTML|Redirects on success but re-displays a page with validation errors when the action fails|
|HTML Fragment / Redirect|Updates part of the current page or redirects the user|
|HTML Fragment / Refresh / Redirect|May update part of the page, refresh the current page, or redirect the user|
