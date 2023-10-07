***

# Software Requirements Specification for Game Community Platform

**Prepared by** : [**Group 7**](https://github.com/bounswe/bounswe2023group7)

* [Melih Gezer](https://github.com/bounswe/bounswe2023group7/wiki/Melih-Gezer)
* [Yunus Emre Altuğ](https://github.com/bounswe/bounswe2023group7/wiki/Yunus-Emre-Altu%C4%9F)
* [Fatma Sena Alçı](https://github.com/bounswe/bounswe2023group7/wiki/Fatma-Sena-Alçı)
* [Furkan Ülke](https://github.com/bounswe/bounswe2023group7/wiki/Furkan-Ülke)
* [Hakan Karakuş](https://github.com/bounswe/bounswe2023group7/wiki/Hakan-Karaku%C5%9F)
* [Muhammet Tayyip Kamiloğlu](https://github.com/bounswe/bounswe2023group7/wiki/Muhammet-Tayyip-Kamilo%C4%9Flu)
* [Elif Kızılkaya](https://github.com/bounswe/bounswe2023group7/wiki/Elif-K%C4%B1z%C4%B1lkaya)
* [Ömer Şafak Bebek](https://github.com/bounswe/bounswe2023group7/wiki/%C3%96mer-%C5%9Eafak-Bebek)
* [Hatice Erk](https://github.com/bounswe/bounswe2023group7/wiki/Hatice-Erk)
* [Kardelen Erdal](https://github.com/bounswe/bounswe2023group7/wiki/Kardelen-Erdal)
* [Burak Eren](https://github.com/bounswe/bounswe2023group7/wiki/Burak-Eren)
* [~Güney Yüksel~](https://github.com/bounswe/bounswe2023group7/wiki/G%C3%BCney-Y%C3%BCksel)
* [~Mehmet Tuluyhan Sözen~](https://github.com/bounswe/bounswe2023group7/wiki/Mehmet-Tuluyhan-S%C3%B6zen)
* [~Marcel Namyslo~](https://github.com/bounswe/bounswe2023group7/wiki/Marcel)


**Prepared for**:

Boğaziçi University - CMPE 352 Fundamentals of Software Engineering - Spring 2023
<br>
Boğaziçi University - CMPE 451 Project Development in Software Engineering - Fall 2023

# Introduction

<details><summary> <b> Purpose </b> </summary>
<br>
Our purpose with this project is to create an online gaming platform where gamers can do various activites. Our algorithm will provide users to find numerous like-minded companion(s) on said activities.
</details>

<details><summary><b>Document conventions </b></summary>
<br>
The reqiurements constructed as the format "a.b.c.d", a, b, c and d being integers. When we add a new requirement, the part corresponding to its value increments by one. For example in "1.2.3.3. System shall notify the user when another user follows the user." The main 'a' part is "1 Functional Requirements" the second 'b' part is its subtitle "1.2 System Requirements" and the 'c' part is the previous' subtitle "1.2.3 Notifications". The requirement 1.2.3.3 is the 3rd one under that specific subtitle.

</details>

<details><summary><b>Product scope </b></summary>
<br>
Our platform will have different parts to provide users a good experience. Users will be able to create their own profile page. They will be able to follow, unfollow other users. They'll be able to attend various events and create/participate in certain groups. The platform will also have admins to keep the platform in check. Further detail is explained in the Requirements part below.

</details>

## 1. Functional Requirements

### 1.1.  User Requirements

<details><summary>1.1.1.  Authentication</summary><blockquote>

<details><summary>1.1.1.1. Register</summary>

* 1.1.1.1.1. Guests shall be able to register to the platform.
* 1.1.1.1.2. Guests should be able to register with their other social media accounts which are, Facebook, Google.
* 1.1.1.1.3. Users should be able to verify their accounts via e-mails.
* 1.1.1.1.4. Famous developers, professional e-sports players, famous streamers, famous video producers should be able to get verified accounts.
* 1.1.1.1.5. Users shall agree to the privacy policy and terms & conditions.

</details>

<details><summary>1.1.1.2. Login</summary><blockquote>

* 1.1.1.2.1. Users shall be able to login the platform with email and password.
* 1.1.1.2.2. Users shall be able to logout.
* 1.1.1.2.3. Users should be able to keep accounts signed in for a week.
* 1.1.1.2.4. Users shall be able to sign in without validation when they requested to be remembered with the “Remember Me” option.

<details><summary> 1.1.1.2.5. Password</summary>

* 1.1.1.2.5.1. Users shall be able to change their password.
* 1.1.1.2.5.2. Users shall be able to reset their password.
</details>
</blockquote>

</details>
</blockquote></details>

<details><summary>1.1.2.  Profile Page</summary><blockquote>
 
* 1.1.2.1. Users shall have a profile page.
* 1.1.2.2. Users shall be able to edit their profile page.
* 1.1.2.3. Users shall be able to add a profile photo to their profiles.
* 1.1.2.4. Users should be able to share their game achievements on their profiles.
* 1.1.2.5. Users should be able to get and share badges on their profiles for experiences in the platform.

<details><summary>1.1.2.6. Personal Information </summary>

* 1.1.2.6.1. Users shall be able to have and display their username on their profile page.
* 1.1.2.6.2. Users shall have a bio in their profile pages.
* 1.1.2.6.3. Users shall be able to add tags related to their favorite genre to their profiles.
* 1.1.2.6.4. Users shall be able to add their favorite games on their profiles.
* 1.1.2.6.5. Users shall be able to share the number of comments on the forum, the number of posts on the forum and number of reviews they published, on their profiles.
* 1.1.2.6.6. Developers and e-sports players shall be able to add their associated titles/teams/companies to their profiles.
* 1.1.2.6.7. Users shall be able to share their gaming platform profiles, which are Steam, Epic, IndieGala, Humble Bundle, Ubisoft Connect, GOG, Origins, Xbox Live, itch.io, Google Play Games, on their profiles.
* 1.1.2.6.8. Users shall be able to display their user types, that are gamer, developer, and e-sports player.



</details>



<details><summary>1.1.2.7. Activity Tracking</summary>

* 1.1.2.7.1. Users’ last activities shall be seen on their profiles.

</details>

<details><summary>1.1.2.7. Events</summary>

* 1.1.2.7.1. Users should be able to display the events they attended.
* 1.1.2.7.2. Users should be able to display the events they organized.



</details>

<details><summary>1.1.2.8. Forum </summary>

* 1.1.2.8.1. Users should be able to display previews for posts which they created on their profiles.
* 1.1.2.8.2. Users shall be able to display their comments on other users’ posts.

</details>


<details><summary>1.1.2.9. Games</summary>

* 1.1.2.9.1. Users shall be able to display their reviews of the games.
* 1.1.2.9.2. Developers shall be able to display their upcoming titles on their profile page.


</details>

<details><summary>1.1.2.10. Actions </summary>

* 1.1.2.10.1. Users shall be able to view the other user’s profiles.
* 1.1.2.10.2. Users should be able to follow the other users.
* 1.1.2.10.3. Users should be able to unfollow the other users.
* 1.1.2.10.4. Users should be able to block some users.
* 1.1.2.10.5. Users should be able to unblock some users which they blocked.


</blockquote></details>

<details><summary>1.1.3. Game Page</summary><blockquote>

* 1.1.3.1. Users and guests shall be able to view game profiles and reviews.
* 1.1.3.2. Users shall be able to rate a game out of 5.
* 1.1.3.3. Users shall be able to write reviews for the game.
* 1.1.3.4. Users shall be able to edit their reviews.
* 1.1.3.5. Users shall be able to like or dislike the other reviews.
* 1.1.3.6. Users shall be able to share their rating on their reviews. 
* 1.1.3.7. Users shall be able to delete their reviews.
* 1.1.3.8. Users should be able to follow the game page.

</blockquote></details>

<details><summary>1.1.4. Upcoming Titles</summary><blockquote>

* 1.1.4.1. Developers shall be able to use the platform to promote their upcoming titles to other users.
* 1.1.4.2. Developers shall be able to share their new developments for the game.
* 1.1.4.3. Developers shall be able to share the launching date.
* 1.1.4.4. Developers should be able to share a demo version of the game.
* 1.1.4.5. Developers shall be able to edit their posts.
* 1.1.4.6. Developers shall be able to tag their promotion posts.
* 1.1.4.7. Users and guests shall be able to view upcoming titles.
* 1.1.4.8. Users shall be able to comment on the upcomimg titles.
* 1.1.4.9. Users shall be able to like or dislike title post and comments.
* 1.1.4.10. Users shall be able to cite and comment on the other comments.
* 1.1.4.11. Users shall be able to edit their comments.

</blockquote></details>

<details><summary>1.1.5. Forum </summary>

* 1.1.5.1. Guests and users shall be able to visit the forum.
* 1.1.5.2. Users shall be able to open a thread.
* 1.1.5.3. Users shall be able to cite and comment to post.
* 1.1.5.4. Users shall be able to mention other users in the forum.
* 1.1.5.5. Users shall be able to like or dislike posts and comments.
* 1.1.5.6. Users shall be able to cite and comment on the other comments.
* 1.1.5.7. Users shall be able to edit their comments.
* 1.1.5.8. Users shall be able to delete their comment on the post.
* 1.1.5.9. The post owners shall be able to edit their posts.
* 1.1.5.10. The post owners shall be able to tag their threads.
* 1.1.5.11. Users should be able to screen image links.

</details>

<details><summary>1.1.6. Events </summary><blockquote>

* 1.1.6.1. Users shall be able to view events.
* 1.1.6.2. Users shall be able to create online or offline events.
* 1.1.6.3. Organizers shall be able to have a title for their events.
* 1.1.6.4. Organizers shall be able to write a description of their events. 
* 1.1.6.5. Organizers shall be able to edit their description of their events.
* 1.1.6.6. Organizers shall be able to determine a date for an event.
* 1.1.6.7. Organizers shall be able to edit the date for the event they organized.
* 1.1.6.8. Organizers shall be able to cancel an event.
* 1.1.6.9. Organizers shall be able to determine a place for an offline event via geotagging.
* 1.1.6.10. Organizers shall be able to determine a communication channel for the online event.
* 1.1.6.11. Organizers shall be able to determine an attendee limit.
* 1.1.6.12. Users shall be able to join an event if the limit is not passed.
* 1.1.6.13. Users shall be able to leave an event that they joined.
* 1.1.6.14. Organizers shall be able to exclude users from the event.
* 1.1.6.15. Organizers should be able to tag events with either discussion or gaming, and game name.
* 1.1.6.16. Users shall be able to comment on events.
* 1.1.6.17. Users shall be able to comment on others’ comments.
* 1.1.6.18. Users shall be able to upvote or downvote the comments of the event. 
* 1.1.6.19. Users shall be able to semantically search events.
* 1.1.6.20. Users shall be able to filter events by date, location, tag and meeting types which are online and offline.
* 1.1.6.21. Users should be able to sort events alphabetically, by date, number of attendee limit, number of attendees, number of comments ascending or descending.

</blockquote></details>

<details><summary>1.1.7.  Group</summary><blockquote>

* 1.1.7.1. Users shall be able to create a group.
* 1.1.7.2. Group administrators shall be able to add a title for the group.
* 1.1.7.3. Group administrators shall be able to specify the number of members of the group.
* 1.1.7.4. Group administrators shall be able to add description to their groups.
* 1.1.7.5. Group administrators shall be able to specify the game on their groups.
* 1.1.7.6. Group administrators shall be able to discard a group member.
* 1.1.7.7. Group administrators shall be able to add members to their groups.
* 1.1.7.8. Group administrators shall be able to make other members group administrators.
* 1.1.7.9. Group administrators shall be able to leave the group administrator role if there is another group administrator.
* 1.1.7.10. Users shall be able to display the members of the group.
* 1.1.7.11. Users shall be able to filter the groups according to games, tags, and names.
* 1.1.7.12. Users shall be able to sort the groups alphabetically, by number of users, number of empty slots ascending or descending.
* 1.1.7.13. Users shall be able to participate in the group unless it is full.
* 1.1.7.14. Users shall be able to leave the group.
* 1.1.7.15. Users should be able to chat with other group members.

</details>

<details><summary>1.1.8.  Administration</summary><blockquote>

* 1.1.8.1. Admins shall be able to ban the users from posting, commenting, due to illegal behavior.
* 1.1.8.2. Admins shall be able to unban the banned users.
* 1.1.8.3. Admins shall be able to delete a user account due to illegal behavior.
* 1.1.8.4. Admins shall be able to delete a thread and a post.
* 1.1.8.5. Admins shall be able to lock or unlock a thread if the problem is resolved.
* 1.1.8.6. Admins should be able to control the content before it becomes visible to users.

</details>

</blockquote>