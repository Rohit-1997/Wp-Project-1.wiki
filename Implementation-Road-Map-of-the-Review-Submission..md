# Review Submission.
 The Review submission is a feature that enables the user to post reviews about the particular book (i:e) what he felt while reading the book and certain other things.

At the frontend the review submission is part of the book.html page. Here the page is shown when the particular book is needed by the user. So the page contains the details of the book and also reviews given for the book by different Users. In this reviews part we need to have a review section for the users to write and drop down to select the rating and submit. (I need to extend the book.html file for incorporating the review section) The review section consists of a text area to write and a post button right below the corner to send the data to the reviews section of the page.

In the server side the review function will be responsible for the users to post the review. The table review needs to be used for submitting reviews. As the User can write a review only once, multiple reviews from the same users are not accepted. After a query check, we can insert the review into the review table along with the book title and username. Here the request is sent to the function which is  responsible to display the page.

As I discussed in the review class on the server side, I need to develop a class review having 5 columns  serial no., username, book-title,rating and  review text. I feel like username and book title can be as foreign key  of users and books tables respectively. And a unique constraint is defined as two cells of two columns (i:e) user_name and book_isbn , Combined to be unique.

In order,  check the feature, one should clone the branch review feature in the local machine and set the variables, then they need to execute the flask run command. To go to the book.html page one should register and login, then after searching a book and entering into  a particular book details, try to give review and after posting you can see your review and other reviews if they are present and again if you try to give review for the same book. You ‘ll find a flash message .This confirms the feature is working. 

