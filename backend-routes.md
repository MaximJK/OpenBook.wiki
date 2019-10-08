HTML
GET / StaticPagesController#root
API Endpoints
## Users
* POST /api/users - sign up

## Session
* POST /api/session - log in
* DELETE /api/session - log out

## Books
* GET /api/books/ - gets all books
* POST /api/books/:id - book, info, reviews


## Bookshelves
* GET /api/bookshelves/- shows current_users bookshelf
* GET /api/bookshelves/:id - 
* POST /api/bookshelves/ - creates bookshelf
* PATCH /api/bookshelves/ - edits bookshelf
* DELETE /bookshelves/ - destroys bookshelf

## Bookshelf_books
* POST /api/bookshelf_books/ - adds book to bookshelf
* DELETE /api/bookshelf_books/ - removes book from bookshelf

## Reviews
* GET /api/books/:book_id/reviews/ For getting all reviews associated with a book
* POST /api/books/:book_id/reviews For creating a review
* DELETE /api/books/reviews/:id For deleting a review
* PATCH /api/books/reviews/:id For editing a review
