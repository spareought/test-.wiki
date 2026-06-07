## User
| Method | Path | Purpose | Authorization required | Response |
|---|---|---|---|---|
| `GET` | `/user/login` | Render login form | — | HTML page |
| `POST` | `/user/login` | Process login form | — | redirect/HTML page |
|`GET`|`/user/register`| Render registration page| — | HTML| 
| `POST` | `/user/register` | Process registration form and create a new account.| — | redirect/HTML page |
|`GET`|`/user`|Render user account page | User must be logged in | HTML| 
|`GET`|`/user/dashboard`| Render user dashboard page| User must be logged in | HTML| 
|`GET`|`/user/loans`| Render user loan page| User must be logged in | HTML| 
|`GET`|`/user/holds`| Render user holds page| User must be logged in | HTML| 
|`GET`|`/user/fines`| Render user fines page| User must be logged in | HTML| 
|`GET`|`/user/saved`| Render user saved page| User must be logged in | HTML| 

## Management 
| Method | Path | Purpose | Authorization required | Response |
|---|---|---|---|---|
| `GET` | /management | Render management home page | Requires Librarian or admin role | HTML page |
| `GET` | /management/books/add | Render add book search page | Requires Librarian role or higher| HTML page |
| `POST` | /management/books/add | Runs a google books search and display matching results | Requires Librarian role or higher| HTML fragment  |
| `PUT` | /management/books/add | Adds a google book to the library's local DB| Requires Librarian role or higher| HTML fragment |
| `GET` | /management/books/:Id| Render book metadata edit page| Requires Librarian or admin role | HTML |
| `PUT` | /management/books/:Id| fetches metadata from Google Books and overwrite local record in DB| Requires Librarian or admin role | HTML Fragment/Refresh/Redirect |
| `patch` | /management/books/:Id| updates edits from the metadata form| Requires Librarian or admin role | Redirect |