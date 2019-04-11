# Team Members 

| Position                       | Name            | Github ID       |
| ------------------------------ | --------------- | --------------- |
| Team Manager                   | Katie Caruso    | katiecaruso     |
| Team Leader                    | Steven Omeis    | Steveo539       |
| Secretary                      | Janja Kovacevic | janjakovacevic  |
| Integration Liaison            | Jackson Weber   | JacksonWeber    |
| Customer Liaison               | William Hammond | wkhammond       |
| The Most Important Team Member | Mina Bruso      | minaalexendra96 |

# Glossary

| Term| Definition|
| ------------------| ----------------------------------------------------------------------------------- |
| Home Page         | The index page of Members Only where the most recent members' activity is displayed.|
| Landing Page      | A single web page of Members Only that appears in response to clicking on a search result or an online advertisement. |
| Payment Page      | The second page of the registration process, following the Registration Page, where a potential member adds payment info.| 
| Registration Page | The first page a potential user sees after clicking an invitation link. Where all personal info is entered.|

# Architecture Diagram 

https://docs.google.com/drawings/d/1r8tXmrPb9B0ixq3GdAl3n4Fz26DM9N3pHodoWpZvzVM/edit

# User Stories

<details>
<summary><b>Members</b></summary>

**1. MEMBER INVITES A NEW MEMBER**
* Alex is a member of Members Only. Alex has collected enough points (1000) and now wants to invite his friend Larry to join Members Only. Alex is at the top of the home page of Members Only website. He goes to his profile (story #9). He selects 'invite a new member' button that allows him to send an email to Larry with an invitation link. He types in Larry's email and selects 'send an invitation'. Larry receives an invitation. 2 scenarios are possible once Larry receives an invitation:
  * Larry chooses to accept the invitation. Once he registers (story #2), his friend Alex receives 50 points. Larry will always be able to see Alex’s profile and posts.
  * Larry chooses to decline the invitation by simply not responding to it within 4 days which causes the invitation to expire. His friend Alex loses 100 points.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes to Alex’s account
  * PostgreSQL database for storing Larry’s information and Alex’s number of points

**2. NEW MEMBER REGISTERS**
* Larry has a friend Alex who is a member of Members Only and has sent him an invitation to join the community. Larry decides to accept the invitation, so he selects the link he got in his email that takes him to the website registration page. He then enters all the information - first name, last name, date of birth, address, phone number, email and password before accepting terms of service (story #3). Then he is taken to payment page where he enters the credit card information which then he needs to verify (story #4) before officially becoming a member of Members Only.
* Nonfunctional requirements: 
  * Gunicorn server for processing Larry’s requests
  * PostgreSQL database for storing Larry’s information
  * Stripe for credit card processing
  * Built-in Django feature for user authentication 

**3. MEMBER ACCEPTS TOS**
* Larry recently received an invite to Members Only by an existing member. Larry then accepted the invite request via email and is prompted to the registration page. After entering all fields on the registration page, Alex notices a section at the bottom of the registration page about the ‘Terms of Service’ agreement. Embedded in the headline of the ‘Terms of Service’ area is a hyperlink to the full Terms of Service document. Underneath the hyperlink is a check box field besides the text ‘I accept the Terms of Service.’ Larry selects this button on the registration page and then selects the ‘Proceed to Payment’ button on the lower right side of the page to proceed with his registration.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes
  * PostgreSQL database for storing Alex’s personal information
  * Built-in Django feature for user authentication 
  * Stripe for credit card processing

**4. MEMBER VERIFIES CREDIT CARD CHARGE**
* Alex has recently completed the first (personal information and accepting TOS) and second (credit card information) step of registration. After filling out all of his credit card information, selecting ‘verify credit card’ and system verifying the credit card is valid - Alex was then displayed the message ‘Card charged (story #29), please verify the amount billed’ next to a text field. Alex then closes/minimizes the Members Only page on his device and opens up his bank account. After noticing a (e.g.) $0.25 charge on his latest card, Alex then returns to the Members Only registration session and enters ‘0.25’ into the text field and selects ‘verify’. The Members Only registration software then confirms the amount charged to Alex’s credit card matches the amount entered. Alex has now completed the Members Only registration process. 
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes
  * PostgreSQL database for storing Alex’s personal information
  * Built-in Django feature for user authentication 
  * Stripe for credit card processing

**5. MEMBER SIGNS IN**
* Alex wants to log in to Members Only so he can stalk the employees he invited. Alex navigates to the Members Only login page on his web browser. Alex enters in his email address into the ‘email address’ and his password into the ‘password’ box. Alex selects ‘log in’. Server verifies user information.
  * If information is correct:
    * Alex is logged in and directed to the home page
  * If information is incorrect:
    * Alex is either told that his information is invalid (story #6) OR
    * Alex is taken to the payment verification screen (in case Alex’s account is ‘not in good standing’ due to credit card previously being declined)
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes
  * PostgreSQL database for storing Alex’s personal information
  * Built-in Django feature for user authentication 

**6. MEMBER FORGETS THEIR LOGIN CREDENTIALS**
* Alex is a member of Members Only. Alex enters incorrect login information in the sign in fields. Alex navigates to the ‘Forgot your Password’ link providing him with instructions for recovering his account's password. Alex can then choose to ask the system to send a new password to his email account. The system sends a newly created password to the email address linked to Alex’s account. The system must also update Alex’s password value in the database entry linked to his account. Alex can then return to the Members Only sign in page and enter his new login information to access his account. Alex is also free to change this password to a new one he likes better after he is logged back in. Note that Alex does not need to enter his password incorrectly for the ‘Forgot your Password’ link to appear.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes
  * PostgreSQL database for storing Alex’s new information
  * Built-in Django feature for user authentication 

**7. MEMBER SIGNS OUT**
* Member Alex wants to log out of Members Only so his girlfriend can use the computer. Alex is logged in, and on the home page. Alex selects the ‘logout’ button. Server logs out the user and disables any cookies. Alex is returned to login page and lets his girlfriend use the computer.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes

**8. MEMBER VIEWS MAIN FEED**
* Alex is a member of Members Only. Alex wants to view the main feed with all the posts. Alex selects the ‘Homepage’ tab. Alex’s main feed is loaded up.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes

**9. MEMBER VIEWS THEIR OWN PROFILE**
* Alex wants to view his profile. Alex either selects the ‘profile’ tab or his name. This brings him to a page displaying his name, address, birthdate, phone number, the point counter, ‘add new photo’ button and the ‘invite a new member’ button along with the ‘Settings’ button.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes

**10. MEMBER VIEWS OTHER PROFILES**
* Alex and Larry are both members of Members Only and their profiles are public. Alex is scrolling through the homepage and comes across Larry's post. Alex wants to view Larry's profile. Alex selects Larry's name on the post. The link takes Alex to Larry's profile. Larry's profile displays his name, address, phone number, birthdate along with the ‘block this member’ button (story #19). Now Alex can stalk Larry while he sleeps.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes
  * PostgreSQL database for storing the information on Alex’s ‘visit’

**11. MEMBER POSTS A SHORTENED URL/LINK**
* Alex is a member of Members Only. Alex wants to post a link within a text-based post. Alex posts a link to a valid URL within his post or comment. The system must recognize this link and send it to be shortened with our URL shortener. Alex’s post or comment appears with the properly shortened link. 
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes and URL shortening 
  * PostgreSQL database for storing the new post

**12. MEMBER POSTS STATUS**
* Member Alex wants to post a status so that other people can see his controversial opinions. Alex navigates to the Members Only site in his browser and logs in, bringing him to the home page. Alex sees text box for posting a status and selects it. Alex writes status containing his controversial opinion. Alex can also include any hashtags he wants as well as URLs. Alex selects ‘post’ button. By posting a status Alex has earned 5 points towards his Members Only account. The server saves post and adds it to the list of posts from that user, and Alex’s status is posted.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes to Alex’s account
  * PostgreSQL for storing Alex’s post and his number of points

**13. MEMBER POSTS COMMENT ON A STATUS**
* Alex is a member of Members Only. One day while browsing through the Members Only homepage, Alex notices Larry’s status about not feeling great that day. Alex wants to know what is wrong with Larry. He selects ‘Comment’ button that opens up a keyboard prompt for him to enter his question. Alex then types his question in the text field and selects ‘Comment’ or presses ‘Enter’ on his keyboard. By posting a comment Alex has earned 20 points towards his Members Only account. Alex can also include any hashtags or URLs he wants. Alex’s question is then displayed in text underneath the status to be displayed to the author, as well as all of his followers of the Members Only community. The contents of Alex’s question are now permanently displayed in the comments section underneath Larry’s status.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes to the post
  * PostgreSQL database for storing the post, Alex’s comment and his number of points

**14. MEMBER POSTS A PHOTO**
* Alex is a member of Members Only. He is at the top of the home page of Members Only website. He goes to his profile by selecting his name. Then he selects ‘add new photo’ button. He chooses a photo he wants to post and filters he wants on it. Alex writes caption for his photo. He selects ‘post’ button. By posting a photo Alex has earned 10 points towards his Members Only account. Alex’s photo is now saved on the servers, added to the list of photos Alex has posted and is (by default) visible to all other Members Only members.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes to Alex’s account
  * PostgreSQL database for storing Alex’s photo and his number of points
  * Cloudinary for any image filtering Alex performs

**15. MEMBER INSERTS SPONSORED ITEM INTO PHOTO**
* Alex is a fan of the popular soda beverage Barry’s Red Cola, as well as a member of Members Only. Alex recently posted a photo of his latest beach trip to the Members Only home page. Alex notices something, what would really make this picture awesome is some Barry’s Red Cola. Alex decides to use the ‘Add Content’ button on his beach photo to insert a picture of a can of Barry’s Red Cola next to him in the original photo. Alex then selects the ‘Save’ option in the location where the ‘Add Content’ button once was. Alex’s original photo is now displayed on the Members Only home page with the can of Barry’s Red Cola in the location he selected. Note that this can also be done by admins (story #21).
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes to Alex’s photo/account
  * PostgreSQL database for storing Alex’s photo and his number of points
  * Cloudinary for any image filtering Alex performs

**16. MEMBER REMOVES/REVERSES FILTER/SPONSORED ITEM**
* Alex is a member of Members Only. Alex recently posted a photo of his latest vacation with a filter/sponsored item he really liked. Days later, Alex decides he no longer likes the photo, so he uses the ‘Remove Filter’ or ‘Remove Content’ option under the photo to remove the filter/sponsored item from the photo. From now on, the original post of Alex’s vacation will no longer have the original filter/item and only the updated one will be visible to him and all members of Members Only.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes to Alex’s account/photo
  * PostgreSQL database for storing Alex’s photo
  * Cloudinary for any image filtering Alex performs

**17. MEMBER POSTS COMMENT ON PHOTO**
* Alex is a member of Members Only. One day while browsing through the Members Only homepage, Alex notices a photo of a beautiful landscape. Interested to find the location of this landscape, Alex decides to ask the author of this post where the photo was shot. Alex uses the ‘Comment’ button that opens up a keyboard prompt for him to enter his question. Alex then types his question in the text field and selects ‘Comment’ or presses ‘Enter’ on his keyboard. Alex can also include any hashtags or URLs he wants. By posting a comment Alex has earned 20 points towards his Members Only account. Alex’s question is then displayed in text underneath the photo to be displayed to the author, as well as all of his followers of the Members Only community. The contents of Alex’s question are now permanently displayed in the comments section underneath the photo.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes to the post
  * PostgreSQL database for storing the photo, Alex’s comment and his number of points

**18. MEMBER UPDATES PROFILE**
* Member Alex wants to edit his profile so that it stays up-to-date. Alex navigates to Members Only and logs in. Alex selects his name. Alex is taken to his profile. Alex selects ‘update profile’ after selecting the ‘settings’ button. Alex alters details of his profile (address, phone number, credit card, password). In  case Alex updates his credit card, he will also need to verify the initial charge (story #4). Alex selects the ‘save changes’ button. Server commits changes to member’s profile. Alex is taken to home page with his profile updated.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes to Alex’s profile
  * PostgreSQL database for storing Alex’s updated personal information
  * Stripe for credit card processing if a credit card was updated

**19. MEMBER UNFOLLOWS A MEMBER THEY DIDN’T INVITE**
* Member Alex doesn’t want his ex to see his profile, because he is sick of being stalked by her (whom he did not invite to Members Only). Alex navigates to Members Only and logs in. Alex navigates to his ex’s profile. Alex selects the ‘block this member’ button. Alex is prompted with an ‘Are you sure you want to block this person?’ pop-up. After he selects ‘yes’, Alex will be returned to the home page. His ex will no longer be able to see Alex’s profile nor posts on Members Only.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes
  * PostgreSQL database for storing Alex’s personal preferences

**20. POTENTIAL MEMBER CAN VIEW THE ADVERTISEMENT PAGE**
* Larry has heard of Members Only. We call him a potential member. Larry wants to view the landing page of Members Only in order to gain more knowledge on it. He navigates using his web browser to the landing page that provides the website's name, an option to log in, and informs them that they must be invited by a member to create an account. 
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes
  * PostgreSQL database for storing the information on our new visitor

</details>

<details>
<summary><b>Admins</b></summary>

**21. ADMIN ADDS SPONSORED CONTENT**
* Dave is an admin of Members Only. Dave wants to add sponsored content to a photo that member Alex posted. Dave selects ‘Add Content’ button under Alex’s photo to insert desired sponsored content. Dave then selects the ‘Save’ option in the location where the ‘Add Content’ button once was. Now everyone can see the new photo on their homepage. Alex can still only see the original photo.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes to Alex’s photo
  * PostgreSQL database for storing the new photo
  * Cloudinary for any image filtering performed

**22. ADMIN COMMENTS ON USER’S STATUS**
* Dave is an admin of Members Only. Dave sees a recent status a member Alex has posted about how great the new Eminem song is. Dave decided to leave a comment to Alex’s post that includes a hashtag #eminem and/or a URL to the video to the Eminem song in question. Dave selects the ‘Comment’ button on Alex’s status where he enters his comment and then selects ‘Comment’ or presses ‘Enter’ on his keyboard. The contents of Dave’s comment are now permanently displayed in the comments section underneath Alex’s status and are visible to everyone but Alex.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes
  * PostgreSQL database for storing changes to the Alex’s post

**23. ADMIN ADDS/REVERSES/REMOVES FILTER FROM A USER’S PHOTO**
* Dave is an admin of Members Only. Alex is a member of Members Only. Alex recently posted a photo of his latest vacation with a filter he really liked. Dave sees the photo and decides he doesn't like it so he adds/reverses/removes a filter Alex originally posted in a same way a member would (stories #14 and #16). Dave likes the photo better this way. Alex can still only see the original image while all other members can see the updated post.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes to Alex’s photo
  * PostgreSQL database for storing the new version of Alex’s photo
  * Cloudinary for any image filtering performed

**24. ADMIN REMOVES BAD POST**
* Dave is an admin of Members Only. Dave notices Alex, a member of Members Only, has posted a photo/post he deemed inappropriate and even illegal. Dave then uses the ‘remove photo’ (‘remove post’) option on Alex’s photo/post to remove it from the Members Only website. Alex’s photo/post is no longer on Members Only website. We also record in the database Alex made a bad post that got removed. 
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes to Alex’s account
  * PostgreSQL database to store the photo/post in question

**25. ADMIN REMOVES MEMBER**
* Dave is an admin of Members Only. Dave notices an account of a member of Members Only named Alex has been flagged due to 5 removed posts that were deemed inappropriate (story #24). Dave then uses the ‘Remove Member’ option on Alex’s profile to remove him from the Members Only community. Alex receives an email notifying him he has been removed from Members Only. From now on, Alex may no longer log on to the Members Only platform.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes to Alex’s account
  * PostgreSQL database for storing Alex’s information

</details>

<details>
<summary><b>Owners</b></summary>

**26. OWNER INVITES IDOLS (IDOLS ARE PAID)**
* Nick is one of the owners of Members Only. He decides he wants Eminem to be one of the idols of Members Only. He gets in touch with Eminem, and after they have agreed on a price, he sends him an invitation link. Eminem accepts the invitation and registers (story #2). Now Nick can go to the settings and mark Eminem as an 'idol', ensuring Eminem is never getting charged, has unlimited points for invitations, his private information (address, phone number, birthdate) is not visible to the members and that he cannot block (story #19) any of the members.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes to Eminem’s account
  * PostgreSQL database for storing the information on Eminem

**27. OWNER CREATES ADMIN**
* Nick is the owner of Members Only. Nick wants to add a new admin - Dave. Nick logs into owner account. Nick creates new account the same way Members do, but can bypass any step such as address and credit card input. Nick sets the account to ‘admin account’ on a later step (other option is ‘idol’ for idols only) - this gives Dave’s account more privileges than Members but less than the owner account. Dave now has an admin account with no credit card, address or phone number attached and is not visible to neither idols nor members.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes
  * PostgreSQL database for storing admin Dave’s information
  * Built-in Django feature for user authentication 

**28. OWNER DELETES DATA**
* Nick is the owner of Members Only. Nick logs into their owner account. Every item/entity has a ‘delete’ button (photos, posts, comments, accounts). Nick sees a post that offends him and hits the ‘delete’ button on this post. When button is selected, there’s no going back - the data is permanently deleted from the site and removed from Nick’s page view. The data, however, remains in the database.
* Nonfunctional requirements: 
  * Gunicorn server for committing the changes
  * PostgreSQL database for the targeted data to be marked as no longer on the website
  * Built-in Django feature for user authentication 

</details>

<details>
<summary><b>Other</b></summary>

**29. SYSTEM CHARGES CREDIT CARD AN AMOUNT**
* The system charges member Alex’s card because it has been a month since his last transaction. System randomly determines amount to charge (between $0.20 and $0.45). Payment processor charges card and reports whether or not it was approved.
  * If the payment is approved:
    * Server notes date, time, and amount of transaction into user history (to potentially verify later: every 2-3 months)
  * If the payment is denied:
    * Server marks account as ‘not in good standing’ (member needs to update their credit card and until they do so their account is blocked)
* Nonfunctional requirements: 
  * Gunicorn server for noting the transaction details
  * Built-in Django feature for user authentication 
  * Stripe for credit card processing

</details>

# Class Diagram 

https://docs.google.com/drawings/d/1iMNo5b8HWAfPFby2h1ZlJ5zOA4G-OeVERdbmjsZUzxY/edit