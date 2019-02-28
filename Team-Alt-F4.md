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

## Requirement Ideas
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
   
 