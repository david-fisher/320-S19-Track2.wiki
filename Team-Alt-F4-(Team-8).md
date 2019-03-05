# Team Details 

| Position            | Name           | Email                  | Github ID  |
| ------------------- | -------------- | ---------------------- | ---------- |
| Team Leader         | Aashish Kumar  | aashishkumar@umass.edu | aashish7k5 |
| Integration Liaison | Phat Tu (Kevin)| ptu@umass.edu          | kevTu      |
| Customer Liaison    | Zach Polwrek   | zpolwrek@umass.edu     | zPolwrek   |
| Secretary           | Jack Mei       | zhuofengmei@umass.edu  | jm48       |

# User Stories 

[Template](https://github.com/zpolwrek/Alt-F4) ---
[Bootstrap Docs](https://getbootstrap.com/docs/4.1/components/alerts/)

<details>
<summary><b>Member</b></summary>

* Member logs into account
  1. Member greeted with log in page.
  2. Member asked to enter valid username and password.
  3. Member clicks "Log In" button to enter account.

* Member invites nonmember
  1. Logged-in member goes to Invite section (clicks on a top bar section)
  2. Member types in an email address for the nonmember they wish to invite (system checks for valid email address)
  3. Member's invitation gets sent by email to the given email address, which contains a link to join Members Only. 

* Member's invited nonmember accepts their invitation to join Members Only
  1. Member gets a notification that their invited nonmember has joined Members Only. 
  2. Member gets another notification stating that their points have been incremented. 
  3. Members get an option to follow them immediately or not. 

* Member's invited nonmember rejects their invitation to join Members Only
  1. Member gets a notification that their invited nonmember has refused to join Members Only. 
  2. Member gets another notification stating that their points have been decremented.

* Member use photo filters
  1. Member presented with various filter options (e.g black & white, warm, gray-scaled, etc.);
  2. Member asked to apply or cancel chosen filter option.
     * If canceled, member prompted again to choose another filter option.
     * If applied, member clicks "Apply" button.
</details>

<details>
<summary><b>Idol</b></summary>

* Idol joins via invitation from owner.
  1. Idol receives a special invite link from the owner
  2. Idol is brought to a sign up page
  3. Idol signs up with their credentials. 


* Idol invites a nonmember.
  1. Idol member goes to Invite section (clicks on a top bar section).
  2. Idol types in an email address for the nonmember they wish to invite (system checks for valid email address).
  3. Idol's invitation gets sent by email to the given email address, which contains a link to join Members Only. 
  

### Incoming Member signs up for Members Only
John has a friend Jack, who’s a Member of Members Only. John expresses to Jack that he wants to join the platform, and thus John receives an email with an invitation link for Members Only from Jack. John, excited about the new platform, clicks the link which takes him to the Members Only webpage. Here, he is asked for his personal, account and credit card details, including full name, pronouns, date of birth, and preferred password, along with his credit card details. After filling these out, John submits the form, upon which he soon notices a small charge on the credit card he inputted. 

### Member verifies CC charge
To verify his credit card for Members Only, John goes to his credit card’s bank account and navigates to the relevant charge placed on it by Members Only. He accepts the charge from the Stripe payment processing system and navigates back to the Members Only form as previously instructed. 

### Member accepts TOS 
When John navigates back to the Members Only form, he notices the credit card authorization section has been approved (with a green tick next to the header), and he now has to accept the Terms of Service. John reads through the TOS properly, which detail liability limits and service provisions of Members Only, and clicks Accept at the end. Once he does, Jack, the Member who invited him, gets 10 points. If he clicks Decline instead, Jack gets 10 points reduced, and John gets redirected back to the start of the form.


### Member logs into their account
John goes to the Members Only homepage, having either logged out previously or never having logged in. He navigates to the username and password text fields, inputs them and clicks a “Login” button. The username and password combination is sent to the server which authenticates it, and if it is a valid match, logs John into his account and opens Members Only’s main page for logged-in users. Otherwise, if the inputted combination is authenticated as invalid, John will be redirected to the same page, with a prompt underneath the text fields explaining that the previous combination was invalid, and offering a Forgot Password link to reset it. 

### Member updates profile
John navigates to his Profile in Members Only after logging in, where he wishes to add a few details about himself or change some, such as mistyped age or name, and add a good-looking profile picture. To do so, John clicks the Update button next to each of these items in the Profile section, rewriting the text, and to add a profile photo, John uploads a photo from his computer using the “Upload Photo” button that opens the File Manager of the system. At the end of the process, John clicks on the Save Changes button at the bottom to confirm his changes. 

### Member posts status 
To celebrate joining Members Only and begin interacting with the community, John’s first socially outward action on the platform will be to post a status. To do so, John navigates to the Post Status text box near the top of the page, inputs the text and emojis he wants for his Status, and clicks on the “Update” button to post it. This adds the Status to John’s account in Members Only. 

### Member posts a comment. 
Bob is scrolling through his feed and decides he wants to post a comment on another post. Bob clicks on the textbox to type in his comment. Bob then posts the comment by clicking on the “Post” comment button. Any links that Bob post will be parsed and shortened through the . Bob then gains 5 points.


### Member invites nonmember
Bob wants to invite his friend, Max, into Members Only. Bob has enough points to send an invitation to Max. Bob navigates to the send invites section of the webpage. Bob types in Max’s email address to send the invitation by spending 10 of his points. If the email entered is detected as invalid, then the invitation will not go through and no points will be spent. The invitation will last a certain amount of time or it will be automatically rejected. If Max receives the email, he can decide to accept or reject the invitation. 

### Invited nonmember accepts their invitation to join Members Only.
Max accepts the invitation by clicking on the acceptance link in the email, and completes the form as described in User Stories (1-3). Once those steps are completed, Bob receives a notification that Max has accepted his invitation. Bob then regains his spent points, and gains 10 additional points. 

### Member's invited nonmember rejects their invitation to join Members Only.
Max rejects the invitation from the email link by not replying to the invitation within the specified timeframe of 7 days. Bob receives a notification that Max has rejected his invitation. Bob then loses his 10 points spent on the invitation.
 
### Member apply photo filters/sponsored items to photos
Susan wants to apply a photo filter to one of her photo to make it more aesthetically pleasing. She locates her photo and selects the edit button. Susan will then be presented with a pop-up page containing various filter options, for example black and white, warm, gray-scaled, etc. She will also see filters related to sponsored items, such as those from Gatorade, Pepsi, etc that represent icons she can drag, drop into and scale in her photo. She browses through the various options and selects her favorite one. Her selection provides her with a preview of the filter being applied next to the original, and she may accept or reject it. Since she likes it, Susan accepts her selection by clicking the “Apply” button to confirm the photo filter.


### Member modify photo filters/sponsored items in photos
Susan wants to modify the current filter in one of her photo because she no longer likes it. Susan locates her photo and clicks on the edit button. A pop-up page with various photo filters, including regular and sponsored-related filters, will appear before Susan. She chooses her new desired filter and confirms the change by clicking the “Apply” button.

### Member remove photo filters/sponsored items from photos
Susan wants to remove the current filter in one of her photo because she would like to revert back to her original photo. Susan locates her photo and selects the edit button. She is greeted with a pop-up page containing both regular and sponsored-related filters. Instead of selecting a photo filter, Susan will choose the default filter in the page. She confirms the change by clicking the “Apply” button.

### Member modifies visibility of other Member in Feed
John finds Mark’s posts about data privacy very annoying and doesn’t wish to see them on his feed any longer. To make this happen, John navigates to Mark’s Members Only profile by clicking on the profile link on any one of his status updates on his Feed, and clicks the button that says “Unfollow”. Since Mark didn’t invite John, nor did John invite Mark, this option was available to both for each other. Now, when John goes back to his Feed, he no longer sees posts from Mark. 

### Admin logs in.
Admin Ashley wants to login to Members Only to start her days work Administrating the site. Ashley navigates to the Members Only domain in her web browser which displays the login page. She enters in two text boxes her credentials, the email and password for her associated with her account, and submits these details to the login server by clicking the login button. If her details are valid she is signed in as an admin account an is redirected to the admin version of the member. If her details are invalid a message in red text is displayed notifying her.

 

### Admin adds a filter.
Admin Ashley finds and image posted by a member John that she wants to add a filter to. Ashley clicks on the image and selects the edit button as if it was her own image. She is brought to the image editing options where she selects a filter to apply. Upon applying and saving the new image, it is marked as edited by and admin so when John looks at his old post, it looks the same as he originally posted it. When other members like Ashley look at the post, she sees her edit.     

### Admin removes a filter.
Admin Ashley finds a heavily filtered image by member John that she would like to revert to its original form. Ashley navigates to the image and clicks the edit button just as if it was her own image. She is brought to the image editing options where she selects the remove filters button. Upon saving, the original uploaded image is set as the image to be view by other members and is flagged as admin edited so John will still see his edited version of the post.

### Admin removes a member.
Admin Ashley finds a post by member John that violates the Terms of Service of Members Only and warrants John being banned. Ashley clicks on the options dropdown next to John’s name where she clicks Ban User. Upon click the button and confirming, John’s account is flagged as banned in the database (a boolean flag) which prevents John from logging in.  

### Admin flags a bad or inappropriate photo or post.
Admin Ashley finds a post by member John which violates the Terms of Service of Members Only and would like to remove it. Ashley clicks on the options dropdown icon in the corner of the post and clicks the remove post/photo option. Upon confirming, the post is flagged as removed which will stop the post from being displayed to users while keeping the data for later use. 

### Admin Inserting hashtags/URLS
Admin Ashley want to add a link and hashtag advertising tickets to an upcoming event to member John’s post. Ashley clicks on the options dropdown icon in the corner of the post and clicks the insert URL/Hashtag option. On Ashley’s screen appears an editing window where she can type hashtags and URLs. Upon clicking save, the post is modified in the server to include the new hashtags and URLs.

</details>

<details>
<summary><b>Admin</b></summary>

* Admin logs in. 
  1. Admin goes to login page
  2. Admin enters credentials (Email/Password?)
  3. The server verifies the credentials/flags them as an Admin account
  4. The server redirects the Admin to the Admin member page (Modified member page?)

* Admin adds a filter.
  1. Admin finds an image to change
  2. Admin clicks on the edit button (same as original poster)
  3. Admin edits and saves the photo
  4. The server saves the new photo and marks it as Admin edited (So the original photo can be shown to the original poster)

* Admin removes a filter.
  1. Admin finds an image to change
  2. Admin clicks on the edit button (same as original poster)
  3. Admin selects remove filter and saves the photo
  4. The server saves the new photo and marks it as admin edited (So the original photo can be shown to the original poster)

* Admin removes a member.
  1. Admin finds a member violating the TOS (Member flagged by server?
  2. Admin selects their profile 
  3. Admin clicks on an admin only drop down
  4. Admin selects remove account
  5. The server flags the user as removed

* Admin flags a bad or inappropriate photo.
  1. The Admin finds a post against the TOS (or… Report system, automated flag system with human verification)
  2. The Admin clicks on an admin only drop down on the post
  3. The Admin click flag/ban/remove
  4. The server marks the image as banned (does it still appear in the original posters feed?)
</details>

## Requirement Ideas
<details>
<summary>
Click to expand
</summary>

* Front-end
  * Bootstrap -> CSS
  * AngularJS
  * ReactJS
  * JS
* Back-end
  * Node.js
  * PHP
* Web hosting
  * GoDaddy
  * Bluehost
  * HostGator
* Web server
  * Apache HTTP Server
* Database
  * mySQL
  * mongoDB
* Payment Processing
  * Stripe
    * (+) Reoccurring payments
    * (+) Test payments
    * (-) $0.30 base charge (but offers other pricing models, need to check) 
* Image Processing
</details>

## Model 2
<details>
<summary>
Click to expand
</summary>

* Log in (need email address, password)
* Log out
* Credit card processing activities (e.g. monthly charging)
* Registration
* Uploading photos
* Status/ comment postings
</details>
   
 