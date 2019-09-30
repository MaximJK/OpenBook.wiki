HTML
GET / StaticPagesController#root
API Endpoints
## users
* POST /api/users - sign up
## session
* POST /api/session - log in
* DELETE /api/session - log out
## books
* GET /api/books/ - gets all books
* POST /api/books/:id - book, info, reviews

## bookshelf
* GET /api/bookshelf/- shows current_users bookshelf
* POST /api/bookshelf/:id - adds book to bookshelf
* DELETE /api/bookshelf/:id - removes book from bookshelf

## reviews
* GET /api/books/reviews/:id For getting a review
* POST /api/books/:book_id/reviews For creating a review
* DELETE /api/books/reviews/:id For deleting a review
* PATCH /api/books/:book_id/reviews/:id For editing a review
