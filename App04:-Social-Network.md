# App04: Social Network - Using Inheritance

## Description
A console-version Social Media application that allows multiple users to interact with each other.

## Features

The user can:

1. Create an account.
2. Log into an account.
3. Log out an account.
4. Share a message with everyone.
5. Share an image with everyone.
6. See all the posts from all users.
7. Remove its own posts.
8. Add comments to a particular post.
9. Like and unlike a particular post.
10. Like and unlike a particular comment.
11. Send Friend Requests.
12. Accept Friend Requests.
13. Add Friends.
14. Send messages to other users.
15. Read Messages from other users.
16. See all the comments on a post.
17. Delete its own comments from posts.
18. Add reactions to posts.

## Design

### UML: Use Case Diagram

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/Social%20Network%20Diagram.jpg)

### UML: Class Diagram

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/Class%20Diagram2.jpg)

## Testing

### Screen Shots of Each Feature


Fail to create a new account.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/failed_new_account.JPG)


Fail to log in.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/failled_login.JPG)


Success in creating a new account.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/success_new_account.JPG)


Success in logging in.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/success_login.JPG)


Create an Image Post.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/image_post.JPG)


Create a message post.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/message_post.JPG)


See all posts.

![Screen Shots](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/all_posts.JPG)


User 1 adds a comment.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/comments.JPG)


User 2 and 3 add comments to the same post.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/multiple_comments.JPG)


Seeing all the posts will show the amount of comments for each post changing.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/post_with_comments.JPG)


User 1 sends a friend request.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/friend_request.JPG)


User 2 receives a friend request.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/2user_friend_request.JPG)


User 2 accepts friend request.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/add_friend.JPG)


User 2 sends mail to user 1.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/send_mail.JPG)


User 1 receives mail.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/2user_mail.JPG)


User Logout.

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/ConsoleAppProject/App04/Documentation/logout.JPG)

### Black Box Testing
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 1 | Create new account with 0 or less than 3 username characters  | A1 | Error | Error. Username must be between 3 and 10 characters. |  |
| 2 | Log in with wrong credentials | username: test password: 1234 | Error. User doesn't exist! | Error. User could not be found. | |
| 3 | See all posts from all users | - | print all posts | print all posts in descending timeline order | |
| 4 | See own user posts | - | print all user posts | print all user posts | |
| 5 | Share an image without adding Reaction or/and Caption | blank | Error | Error. Can not leave blank! | |
| 6 | Share thoughts without adding a Message and/or Reaction | blank | Error | Error. Can not leave blank! | |
| 7 | Share an image and add valid data | Feeling: Happy Caption: Me and my dog! | Post saved! | Post saved. | |
| 8 | Share thoughts and add valid data | Feeling Happy! Message: Programming is fun! | Post saved! | Post saved. | |
| 9 | Select a post with non-existing ID | wrong id | Error | Error. Post could not be found! | |
| 10 | Select a post with existing ID | valid id | Retrieve post | Post retrieved | |
| 11 | Send friend request to non-existing user | wrong username | Error | Error. Username does not exist! | |
| 12 | Accept friend request from non-existing user | wrong username | Error | Error. User did not send you a request! | |
| 13 | Send friend request to existing user | valid username | retrieve user| User retrieved. | |
| 14 | Accept friend request from existing user | valid username | friend added | Both users add each other to friend list. | |
| 15 | Send mail message to non-existing user | wrong username | Error | Error. User does not exist! | |
| 16 | Send mail message to existing user | valid username | Message sent| Message sent! Friend received mail. | |
| 17 | Read mail | blank | Print messages | Print messages on screen. | |
| 18 | Leave a blank comment | blank | Error | Error. Can not leave blank! | |
| 19 | Leave a valid comment | valid data | comment saved | Comment saved. | |
| 20 | Like a post/comment more than once | - | Error | Error. You already liked this post/comment! | |
| 21 | Like your own post/comment | - | Error | Error. You cannot like your own post/comment. | |
| 22 | Dislike a post/comment more than once | - | Error | Error. You already disliked this post/comment! | |
| 23 | Dislike your own post/comment | - | Error | Error. You cannot dislike your own post/comment. | |
| 24 | Delete own post/comment | blank | post/comment deleted and saved | Data saved. | |
| 25 | Delete other user's post/comment | blank | Error. | Error. You do not own this post/comment! | |
| 26 | Display all comments | blank | Print comments | Print comments on screen | |
| 27 | Input invalid comment ID | invalid id | Error | Error. Id does not exist. | |
| 28 | Input valid comment ID | valid id | Comment retrieved. | Retrieved comment. | |
| 29 | Input invalid reaction ID | invalid id | Error. | Error. Id does not exist. | |
| 30 | Input valid reaction ID | valid id | Use Reaction. | Reaction used. | |


## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Multi user System.
2. Mail System. Allow users to communicate with each other by mail.
3. Friendship System. Allow user to add other users as friends.
4. Allow user to create individual accounts.
5. Local Database. Users data, posts data and comment data are saved on local files.

