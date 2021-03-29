**User Stories**

## Demo User

As a **first-time user who just wants to demo McFlicc**, I want to **be able to
try out the site with a demo user login via a single button click on the login
and signup form**, so that I can **access McFlicc without having to go through
the trouble of creating a new account**.

###Photos
- What routes should we use?
    - We will use demo user button via the `/` route
    - We will login via a POST request at the `/account` route
- Will the demo user have limited access to the website?
    - Yes
- Will the demo user be prompted to setup an account?
    - Yes, when a demo user attempts an action that requires a full account
- How will the demo user login?
    - Using the demo button on the Home page.
- Will the demo user have preset preferences?
    - Yes, but demo user will have option to change preferences

### Acceptance Criteria
1. **Given** that I'm a demo user and
    - **When** I'm on the `/` route
    - **Then** there will be a list of ques
1. **Given** that I'm not a demo user and
    - **When** I'm on the `/` route
    - **Then** I should see the login form
1. **Given** that I'm a demo user
    - **Then** I should not be able to make persistent changes to the database
1. **Given** that I'm a demo user and
    - **When** I attempt an action that requires a full account
    - **Then** I should be prompted to setup an account
1. **Given** that I'm not a demo user
    - **Then** I should be able to login as a demo user with a button
1. **When** I login as a demo user
    - **Then** my preferences will be predefined

---

## Logout

As a **logged-in user**, I want to **logout via a button on the navigation
bar**, so that I can **hide my account information to the rest of the users
on this device**.

### Questions
- What routes should we use?
    - User will be redirected to `/` route
- Will the user be logged out after a period of inactivity?
    - No
- Will the user be prompted to confirm logging out?
    - No
### Acceptance Criteria
1. **Given** that I'm a logged-in user
    - **Then** I should see a logout button
1. - **When** I press logout button
    - **Then** I should be redirected to the `/` route

---

## Upload a Mcflicc (Photo)
​
As a **logged-in user**, I want to **upload a photo via a button in the navbar of the landing page**, so that I can **tell others my current thoughts**.
### Questions
- What will the photo fields be (e.g. title, category, comment, etc..)?
- What route does the photo post to?
- Once started, can the user delete a photo after uploading?

​
⚠️ Still in Progress ⚠️ 
