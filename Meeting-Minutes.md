# Mar 28th

### Minutes
1. Attendance - everyone is here
2. Talked about what everyone did
     1. Kai - dependency injection, refactory
     2. Brett - QR code scan activity and geolocation
     3. Jessica - Comments
     4. Yas - User rep fragment and scanning QR code fragment
     5. Jap - worked on same stuff as Brett.
     6. Nicholas - rank search and other player profile
3. What are we going to do
     1. Kai is going to merge stuff and do refactoring
     2. Brett is going to do tests and support others and finish storyboard/UI
     3. Yas and Jessica doing UML
     4. Nicholas will Connect player profile with scanned by list, write tests etc.
     5. Jap is doing image compression and connect with database





# Mar 21st

### Minutes
1. Attendance - everyone but Jessica, and Yas (at dance) are here
2. Talked about everyone did
     1. Kai is working on fixing tests due to registration activity faults. He is also making mock database
     2. Brett worked on colour scheme (changed colours, themes)
     3. Nicholas worked on RankActivity search and user rank feature. Close to finishing. Will do so today/tmrw.
     4. Jap got markers to show up on map and clicking on markers gets you to QR fragment.
3. What we are going to do next.
     1. Kai is going to finish what he was working on (tests/refactoring)
     2. Nicholas finishes up his stuff and makes player profile activity/fragment
     3. Jap going to test map and work on scanning pop-up fragment stuff
     4. Brett going to work on scanning pop-up stuff
4. Stephen Notes
     1. 100 kB around for image storing (compress images into smaller resolution/size (eg 480p), store as bitmap in database or svg)



# Mar 14th

### Minutes
1. Attendance - Everyone is here
2. Talked about what everyone did
     1. Nicholas did most of Rank Activity and UML
     2. Jap made map not buggy 
     3. Jessica finished registration and profile stuff
     4. Brett set up Github Actions and did lots of documentation and testing
     5. Kai worked on QR List fragment and integrating all changes. Lots of everything.
     6. Yas worked on Visual Rep (Monster visual) and QR Info/Pop-up fragment, and started comments/scanned by features.
3. What we are going to work on
     1. Nicholas is going to do searching in rank activity and getting own user rank to pop up.
     2. Jap is going to put markers on and get QR fragments to pop up when clicked
     3. Brett is going to do colour scheme and testing
     4. Kai is going to work on app architecture/organization/refactoring, and adding tests
     5. Yas is going to finish QRCode visual rep activity (scanned by, lat/long stuff)
     6. Jessica is going to finish comments.
4. Other issues we discussed
     1. Database and user will be global (keep in container inside App object)
     2. Had architecture discussion
     3. TDD is what we are doing now! Mandatory!
5. Demo with Stephen UML Notes
     1. Less Messy UML
     2. Fixed Dashed Line
     3. Empty Classes need changing
     4. Change Standard procedure line




# Mar 7th

###Minutes
1. Attendance - everyone is here.
2. Stephen wants everyone to update completed tasks on discord so that merging and tests can be completed
3. Stephen also said to make list of user stories (half has to be done!)
4. Talked about what was done:
   1. Nicholas finished scanning QR code and is in pull request. 
   2. Jap worked on Map, working partially but a bit buggy.
   3. Kai implemented Database queries.
   4. Brett worked on QR code object itself and did score, name methods for that.
   5. Jessica worked on the user profile page, including registration and login. 
   6. Yasmin working on QR code fragment, and visual representation and will help Jap with the Map. 
5. Tasks for next Week Deadline (Sprint 4)
   1. UML updating - **Nicholas** (on Saturday)
   2. Backlog updating - everyone continue to do this
   3. Github Actions and Testing set up - **Brett**
   4. Map - **Jap and Yas**
   5. Documentation (Javadocs) - **everyone on weekend**
   6. Refactor so that everything is clean - everyone as we go
   7. Rank List - **Nicholas**
   8. QR code Fragment will visual representation - **Yas**
   9. Finish registration/login page - **Jessica** 
  10. TESTING - **EVERYONE**



# Mar 5th

### Minutes (Review and Mini-Meeting)
1. Brett, Nicholas, and Kai discussed what each person had done, and next steps.
   1. Brett did Scoring system.
   2. Nicholas close to finishing ZXing scanning (Kai helped)
   3. Kai continued implementing database in app and other misc. things.
2. Next Steps:
   1. Brett doing Hashing given the string from Nicholas' scanning set up.
   2. Nicholas finish scanning and work on rank activity.


# Feb 28th

### Minutes
1. Took attendance
2. Discussed what each person accomplished:
   1. Brett continued with setup of the project
   2. Kai implemented the database design into the app
   3. Nicholas started looking into the Zebra Crossings library
   4. Jap got the swipe navigation between the three primary activities
   5. Jessica got started with the swipe navigation, but Jap finished it first
   6. Yas was absent, but also helped implement the database design into the app
3. Discussed with TA about the necessity of having all parts completed. We will be given a 0 if we are missing any deliverables for part 3.
4. Discussed how to handle QR codes that are identical, but scanned in multiple places.  We will have to talk with the client to get clearer specifications.

### Tasks for Sprint 3
1. Begin working on the in-app map - **Jap**
2. Continue working on the database, getting add/deletes for QR codes set up - **Kai**
3. Finish looking at Zebra Crossings, and start implementing the QR code scanning into the app - **Nicholas, Brett**
4. Begin work on the rankings screen - **Nicholas**
5. Rework the QR code class to calculate scores, names, etc. based on a hash - **Brett**
6. Create the login page, and player profile class - **Jessica**

###

# Feb 21st

### Minutes
1. Took attendance (everyone here)
2. Discussed what each person accomplished: 
   1. Brett setup android studio project, going to continue working on that this week
   2. Kai came up with database design, starting to put it into app
   3. Nicholas did UML 
   4. Jap helped set up android studio project
   5. Jessica helped with UML
   6. Yas came up with database design as well with Kai
3) Talked about GitHub board, decided to continue with what we are currently doing in the projects tab
4) Nicholas walked through UML
5) Discussed Yas and Kai's database design


### Tasks for Sprint 2
1. Draw Database diagram and Link/Implement Database with Android Studio - **Kai, Yas**
2. Write code for add, view in list, and remove - **Jap, Brett**
3. Look into write code for Camera and QR scanning libraries, such that they can be linked with basic functionality next week -- **Nicholas**
4. Create files for the 3 main activities and create swipe bar that goes between them - **Jessica**

###

# Feb 14th

### Minutes
1. Took attendance
2. Discussed what each person accomplished for part 2 (scrum stand up)
3. Discussed with TA about what parts to prioritize for part 3 (finalize database schema as soon as possible) and other misc. questions
4. TA recommends OpenStreetMap instead of google maps (authentication issues etc.); android emulator should also have virtual camera

### Tasks for Sprint 1
1. Design Database Schema (needs QR Codes, Users, Scans etc.) - **Kai, Yas**
2. Create UML - **Nicholas, Jessica**
3. Create Android Studio Project and Add QR code basic functionality (no scanning, but be able to add, view in list, and remove) - **Brett, Jap**
# Feb. 8th

### Minutes
1. Took attendance
2. Described meeting format
3. Discussed project part 2 tasks
4. Assigned roles
5. Set story points and risk level for user stories
6. Discussed vision for how the app will work
7. Scheduled virtual meeting for Thurs. Feb. 9th


### Tasks and Roles
* Team Leader - Kai
* Backlog - Kai
* ~~UML - Nick~~ (Edit: Not needed for part 2)
* Interface Mockup - Jessica
* CRC Cards - Japkirat
* GitHub Wiki - Yasmin

Note: Roles only denote responsibility, not workload. The role assignments are tentative and subject to change.