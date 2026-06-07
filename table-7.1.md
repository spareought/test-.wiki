## User
| Method | Path | Purpose | Auth | Response |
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
| Method | Path | Purpose | Auth | Response |
|---|---|---|---|---|
| `GET` | /management | Render management home page | Requires Librarian or admin role | HTML page |
| `GET` | /management/books/add | Render management home page | Requires Librarian or admin role | HTML page |