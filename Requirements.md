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

<details><summary>1.1.1.  Account</summary><blockquote>

<details><summary>1.1.1.1. Register</summary>

* 1.1.1.1.1. Guests shall be able to register to the platform.
* 1.1.1.1.2. Guests should be able to register with their other social media accounts which are, Facebook, Google.
* 1.1.1.1.3. Users should verify their accounts via e-mails, which proves mail address belongs to user.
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

<details><summary>1.1.1.3. Account Management</summary><blockquote>

* 1.1.1.3.1. Users shall be able to delete their accounts.


</blockquote>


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

<details><summary>1.1.2.8. Events</summary>

* 1.1.2.8.1. Users should be able to display the events they attended.
* 1.1.2.8.2. Users should be able to display the events they organized.



</details>

<details><summary>1.1.2.9. Forum </summary>

* 1.1.2.9.1. Users should be able to display previews for posts which they created on their profiles.
* 1.1.2.9.2. Users shall be able to display their comments on other users’ posts.

</details>


<details><summary>1.1.2.10. Games</summary>

* 1.1.2.10.1. Users shall be able to display their reviews of the games.
* 1.1.2.10.2. Developers shall be able to display their upcoming titles on their profile page.


</details>

<details><summary>1.1.2.11. Actions </summary>

* 1.1.2.11.1. Users shall be able to view the other user’s profiles.
* 1.1.2.11.2. Users should be able to follow the other users.
* 1.1.2.11.3. Users should be able to unfollow the other users.
* 1.1.2.11.4. Users should be able to block some users.
* 1.1.2.11.5. Users should be able to unblock some users which they blocked.


</blockquote></details>

<details><summary>1.1.3. Game</summary><blockquote>

* 1.1.3.1. Users shall be able to create a page for a game.
* 1.1.3.1. Users and guests shall be able to view game profiles, reviews, average rating, and events of the game.
* 1.1.3.2. Users shall be able to rate a game out of 5.
* 1.1.3.3. Users shall be able to write reviews for the game.
* 1.1.3.4. Users shall be able to edit their reviews.
* 1.1.3.5. Users shall be able to like or dislike the other reviews.
* 1.1.3.6. Users shall be able to share their rating on their reviews. 
* 1.1.3.7. Users shall be able to delete their reviews.
* 1.1.3.8. Users should be able to follow the game page.
* 1.1.3.9. Users shall be able to see the number of the followers of the game.
* 1.1.3.10. Users should be able to see the system requirements of the game.
* 1.1.3.11. Users should be able to see if his/her computer can run the game or not.
* 1.1.3.12. Users should be able to add his/her game completion duration. 
* 1.1.3.13. Users should be able to see average completion duration of the game.
* 1.1.3.14. Users should be able to see predecessors and succesors of the game if it has.
* 1.1.3.15. Users should be able to add and modify a guide for the game.
* 1.1.3.16. Users should be able to see the platforms that the game is downloadable.
* 1.1.3.17. Users should be able to see the age restrictions (PEGI).
* 1.1.3.18. Users shall be able to add tag or tags to a game.

<details><summary>1.1.3.19. Entity Page</summary><blockquote>

* 1.1.3.19.1. Users shall be able to create a page for game entities.
* 1.1.3.19.2  Users and guests shall be able to view game entities.
* 1.1.3.19.3. Game entities are characters, packages, items, and environments.
* 1.1.3.19.4. Users shall be able to reach the entity pages from game pages.

</blockquote></details>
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

<details><summary>1.1.5. Forum</summary><blockquote>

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

</blockquote></details>

<details><summary>1.1.6. Events</summary><blockquote>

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

### 1.2.  System Requirements

<details><summary>1.2.1.  Forum/Review </summary><blockquote>

* 1.2.1.1. System should censor inappropriate words.
* 1.2.1.2. System shall include a timestamp for each forum and review entry.
* 1.2.1.3. System should direct to user owner of the content’s name should direct to that user’s profile page.
* 1.2.1.4. System shall calculate the average rating of the game.


</blockquote></details>

<details><summary>1.2.2. Search </summary><blockquote>

* 1.2.2.1. System shall allow users to search for forum thread, subforum, forum comment, upcoming titles, gaming communities-groups, users, games and events.
* 1.2.2.2. System shall allow the user to filter the search for the users, games, events and tags.
* 1.2.2.3. System shall allow users to use sorting features ascending or descending.
* 1.2.2.4. System shall allow users to sort the threads, alphabetically, by first post date, by last post date,by number of comments in threads.
* 1.2.2.5. System shall allow users to sort the comments by date, number of replies and difference of upvotes and downvotes for the comment.
* 1.2.2.6. System shall allow users to sort upcoming titles by post date or launch date.
* 1.2.2.7. System shall allow users to sort events by date or number of participants.

 </blockquote></details>

<details><summary>1.2.3.  Notifications </summary><blockquote>

* 1.2.3.1. System shall notify the user when another user likes or comments on the user's post.
* 1.2.3.2. System shall notify the user when another user likes or comments the user's comment.
* 1.2.3.3. System shall notify the user when another user follows the user.
* 1.2.3.4. System shall send notifications to the user about other users' posts for which the user has previously turned on notifications.
* 1.2.3.5. System shall send notification to user for update in game profile which user has followed.

</blockquote></details>

<details><summary>1.2.4.  Annotations  </summary><blockquote>

* 1.2.4.1. System shall allow users to annotate content on the platform with text or images.
* 1.2.4.2. Annotations can be a URI that should act as a hyperlink, or semantic resources that provide detailed information about the resource.
* 1.2.4.3. Annotations shall be compliant with the W3C Web Annotation Data Model and checked to follow W3C standards.

</blockquote>
</details>
 
<details><summary>1.2.5.Recommendations </summary><blockquote>

* 1.2.5.1. System shall recommend the posts or events according to the user's preferences.
* 1.2.5.2. System shall recommend other users according to the user's preferences.
* 1.2.5.3. System shall recommend games for users.

</blockquote>
</details>

<details><summary>1.2.6. User Data</summary><blockquote>

* 1.1.1.3.2. The data and content about the deleted accounts should be deleted from the system.

</blockquote>
</details>

</details>

## 2. Non-Functional Requirements

<details><summary>2.1. Performance & Reliability </summary><blockquote>

* 2.1.1. The platform should strive to have a Largest Contentful Paint (LCP) of 2.5 seconds or less, excluding external image and video sources, for at least 75% of page visits for both mobile application and web page.
* 2.1.2. The platform should strive to have a First Input Delay (FID) of 100 milliseconds or less, except external image and video sources, for at least 75% of page visits for both mobile application and web page.
* 2.1.3.  The platform should strive to have a Cumulative Layout Shift (CLS) score of 0.1 or less, except external image and video sources, for at least 75% of page visits for both mobile application and web page.
* 2.1.4.  The platform should strive to have a First Contentful Paint (FCP) of 1.8 seconds or less, except external image and video sources, for at least 75% of page visits for both mobile application and web page.
* 2.1.5. The platform should strive to have an Interaction to Next Paint (INP) of 200 milliseconds or less, except external image and video sources, for at least 75% of page visits for both mobile application and web page.
* 2.1.6. The platform should strive to have a Time to First Byte (TTFB) of 0.8 seconds or less, except external image and video sources, for at least 75% of page visits for both mobile application and web page.
* 2.1.7. The platform should meet these 1-6 requirements for at most 10000 users at the same time.
* 2.1.8. The platform shall have basic response time at most 4 seconds with more than 10000 users at the same time.
* 2.1.9. The platform shall back up content every day.



</details>

<details><summary>2.2.  Privacy</summary><blockquote>

* 2.2.1. The rules defined by GDPR/KVKK shall be followed.
* 2.2.2. Personal information and contact information shall be protected according to GDPR.
* 2.2.3. Privacy policy shall be accepted by the user to be registered.
* 2.2.4. All information about users should be encrypted.
* 2.2.5. Emails shall be unique and valid.

</details>

<details><summary>2.3.   Security</summary><blockquote>

* 2.3.1. Bot accounts should be eliminated.
* 2.3.2. Passwords shall contain at least one number and one capital letter.
* 2.3.3. Verification code should be sent when logging in from a different device.
* 2.3.4. Users should be able to enable two-factor authentication for security concerns.
* 2.3.5. Users who disturb other users or violate the rules shall be banned for a period or permanently.
* 2.3.6. Annotations should be scanned to avoid any malware.

 
</details>

<details><summary>2.4.  Compatibility </summary><blockquote>

* 2.4.1. The mobile application of the platform shall run on Android 7.93.4 and above.
* 2.4.2. The web site shall support at least one of the following browsers: Edge, Safari, Chrome, Firefox, any browser based on Webkit / Chromium engines and Tor network.

</details>

<details><summary>2.5. Availability and Accessibility </summary><blockquote>

* 2.5.1. The platform shall support the English language.
* 2.5.2. The platform shall support UTF-8 character encoding.
* 2.5.3. The platform shall be accessible at least %98 of the day.

</details>



<details><summary><h1> Appendix</h1></summary>
<details><summary><h2> Glossary </h2></summary>

* 1. _**Guest:**_ Someone who has not registered or logged in to the platform.
* 2. _**User:**_ Someone who has registered and logged in to the platform.
* 3. _**Verified Account:**_ An account which confirms user's real identity.
* 4. _**Developer:**_ A user type for a spesific users who aims to publish and advertise their games on the platform. 
* 5. _**E-sports Player:**_ Tag for a spesific users who have been a member of a professional e-sports team. 
* 6. _**Post:**_ A forum content of a user to start a discussion about something. 
* 7. _**Experience:**_ Contribution of and membership duration of a user on the platform.
* 8. _**Last Activity:**_ An information which shows a user is online or when logged out lastly if the user is offline. 
* 9. _**Event:**_ A planned meeting of users to do something together. 
* 10. _**Forum Comment:**_ A reply of user to a post or another comment to the post 
* 11. _**Review:**_ A criticism of a user about a game on a game page. 
* 12. _**Entity:**_ Some fundamental features in games such as characters, items, packages and environments.
* 13. _**Character:**_ A virtual representation of a living creature within a video game, embodying various roles such as those you can control, interact with, or challenge in the game's world to advance the storyline and player involvement.
* 14. _**Item:**_ Object with specific attributes or functions, within a video game, that players can interact with, collect, use, or manipulate as part of the gameplay experience.
* 15. _**Environment:**_ Virtual and interactive space in which a video game or other gaming experience takes place.
* 16. _**Package:**_ A bundle or collection of items related to a video game, which can include various components designed to enhance the gaming experience.
* 17. _**Thread:**_ A discussion contains both a post and comments on the post. 
* 18. _**Like:**_ A user facility for supporting and showing interest on content of another user to enable content to be seen by more users. 
* 19. _**Dislike:**_ A user facility for not supporting and showing disinterest on content of another user to disable content from being seen by more users.
* 20. _**Subforum:**_ A part of the forum, which consists of various threads on same topic. 
* 21. _**Cite:**_ To refer an another entry on the forum. 
* 22. _**Advertisement:**_ A notice or announcement in a public medium promoting a game. 
* 23. _**Promoting Games:**_ Advertisement of a game, which includes features of the game, launching date and more information developer wants to share, by its developer. 
* 24. _**Gamer:**_ A user type for spesific users who like playing games. 
* 25. _**Launching date:**_ When the game published officially for everyone. 
* 26. _**Demo Version:**_ The version of a game which has less and more limited content than the official game. 
* 27. _**Online Event:**_ A planned meeting of users to do something together online. 
* 28. _**Offline Event:**_ A planned meeting of users to do something together face to face. 
* 29. _**Organizer:**_ A creator of an event. 
* 30. _**Upvote:**_ A user facility for supporting and showing interest on content of another user to enable content to be seen by more users. 
* 31. _**Downvote:**_ A user facility for not supporting and showing disinterest on content of another user to disable content from being seen by more users.
* 32. _**Group Administrator:**_ Someone who has more authority than the other group members. The default group administrator of a group is who constitutes the group. 
* 33. _**Entry:**_ A text of a user to reach everyone who uses the platform. Each review, post, comment is an entry. 

</details>
</details>
