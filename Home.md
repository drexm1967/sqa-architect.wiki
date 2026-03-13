# About the application under test (AUT)
 
The AUT is a fully functional Express.js CRUD app. I used Claude to generate the base application.  I expected what Claude created to be defect laden and it most definitely was.  The Playwright and Selenium (Java) UI scripts I wrote after that were a fairly simple matter. Unfortunately, the app was too simplistic and rather easy to write scripts for.  The test were passing but that wasn't helping me, so, I upped the ante.  

You see, if I was giving a hiring manager or tech lead a walk through of my setup and all they saw were passing test, of course, there be some serious skepticism.  So knowing this, I need my repo to tell a story.  It had to show issues and problems that were solved, mistakes made and corrected, tests that broke and were fixed.  You get the idea.  I'm sure I'll still run into a few skeptics in the hiring process, but that's not something you really worry about if you can back it up.

So, I created a React frontend for the app which I knew would break my initial scripts and give me some real work!  I see why UI developers love React as it was pretty simple to get set up.  I didn't use Claude at all in the creation of the UI. The reason for that is simple.  How would I know what Claude got right or wrong if I didn't know what I was looking at?  So, I learned enough React to get the app functional.  I am by no means a UI developer, but I think the end result looked pretty good and was more than enough for what I needed.  After adding the React UI and some CSS styling, this is what I ended up with:

**The Login Page:**

![Login Page](https://github.com/user-attachments/assets/b048f629-78fb-4e3f-8226-8cf06e6dcac2)

**The User Registration Page**

![Registration](https://github.com/user-attachments/assets/123b9619-bc88-4524-a365-867bf33fc4fa)

**User Dashboard Page**

![User Dashboard](https://github.com/user-attachments/assets/2f290824-805b-4477-9647-20295e60eb6f)

**Products Page:**

![Products Page](https://github.com/user-attachments/assets/fcfb4b33-4fb0-49f3-9270-21838c30ec26)

**Products Detail Page:**

![Product_Detail](https://github.com/user-attachments/assets/2d3260dc-7194-4e34-8b3d-52ce43583b4b)

**Orders Page**

![OrdersPage](https://github.com/user-attachments/assets/9cf2e98b-b8dc-4072-867a-966b7c24dab9)


I have plans to expand the app further but, for now, this will give me plenty to work on.


 