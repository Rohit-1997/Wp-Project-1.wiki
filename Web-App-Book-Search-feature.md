## Book Search Feature

- The Book search feature gets enabled once the user logs in
- Create a new Profile_base template that has a fixed nav-bar and extended this for all the webpages that are to displayed after login
- Redirect the user to the search page as soon as he/she logs in.
- Provide a search bar with search option like ISBN, Title, Author
- We should be able to provide details regardless of the option selected
- Based on the text entered in the search box we should find the books that match that query and also the books that follow the same pattern names as the search query.
- Display the results to the user in the form of a hyperlink so that when they click on it they should be redirected to the book's details page 
- The books DB-table has 4 columns ISBN, title, author, year
- Once the user clicks on the link provided from the search the user will be redirected to the books/isbn-of the book page. i.e the URL will be books/ISBN(of the book)
