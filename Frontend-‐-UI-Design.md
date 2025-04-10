# Frontend UI

A basic design of the frontend UI, with some really simple design guides, is as follows:

![ukol-basic-ui](https://github.com/user-attachments/assets/2e4ec979-2a20-48dd-b884-51d15781706a)

# Components

1. A page-width Header, including
  - App name, left-aligned
  - Login/Profile, right-aligned
2. A page-width nav bar, including
  - link to "Tasks", i.e. homepage of app at `/` route.
  - link to "Priorities", i.e. `/manage/priorities` route.
3. page content, taking full height of page.
4. A footer, containing just a byline of:
  > "This page is created with React and the Tanstack UI toolkit. Deployed to AWS with Terraform. Source code on Github.
  - The text for "react", "tanstack", "terraform", and "github" should all be links to the relevant websites.