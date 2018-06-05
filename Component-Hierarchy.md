# React Component Hierarchy with Wireframes

## Functional Component Hierarchy

* Root
  * App
    * Nav Page
    * Main Page
    * Side Bar

## Session Form

* SessionFormContainer
  * SessionForm/LoginForm

![Session Form](https://s22.postimg.cc/6ou9qfgpt/Session_Form_1.png)

![Login Form](https://s20.postimg.cc/q5j2uivil/Login_Form.png)

## Main Page/Photo Feed

* PhotoFeedContainer, FollowersContainer, CommentFormContainer,PhotoIndexContainer
  * PhotoFeed, PhotoIndex(can be reused), FollowerIndex, CommentIndex, LikeIndex, CommentForm
    * PhotoIndexItems, FollowerIndexItems, CommentIndexItems, LikeIndexItem

![Main Page ](https://s20.postimg.cc/jydnu3tn1/Main_Page.png)

## User Profile

* UserIndexContainer, PhotoIndexContainer
  * UserIndex, PhotoIndex(reusing)
    * PhotoIndexItems

![User Profile](https://s20.postimg.cc/w091omkzh/User_Profile_4.png)

## Add Photo

* UserIndexContainer, PhotoIndexContainer
  * PhotoIndex, CommentIndex, LikeButton
    * PhotoIndexItem, CommentIndexItems

![Picture](https://s20.postimg.cc/h4aih24fx/User_Profile_Pic.png)

    