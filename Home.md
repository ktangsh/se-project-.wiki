Welcome to the se-project- wiki!

Project-for-2015(**Requirement Change**)
(Redirected from Project)
Contents [hide] 
1 Criteria
2 Project Scope
3 Project Deadline
4 Project Process
5 Presentation Requirements
5.1 PM Review (Week 7, In-Class)
5.2 User Acceptance Test (UAT) (Week 12, In-Class)
5.3 Final Presentation (Week 14, In-Class)
6 Meeting with Supervisors
7 Requirements Overview
7.1 Functionality Overview
8 Understanding Terms and Data
8.1 Glossary Of Terms
8.1.1 MAC_Address
8.1.2 app_id
8.1.3 location_id
8.1.4 Semantic Place
8.1.5 Duration of interest/Processing window
8.2 Understanding the app usage data
8.3 Understanding the location data
8.4 Display of the results
8.5 Parsing CSV files
9 Detailed Logic Specification
9.1 Login (Blue)
9.2 Bootstrap (Blue)
9.2.1 Bootstrap with app usage & demographics data
9.2.2 Common Validations for all data files
9.2.3 Validation Definitions
9.2.4 File-specific Validations
9.2.4.1 demographics.csv
9.2.4.2 app-lookup.csv
9.2.4.3 app.csv
9.2.5 Upload additional app usage & demographics data
9.3 Basic App Usage Report (Blue)
9.3.1 Breakdown by usage time category
9.3.2 Breakdown by usage time category and demographics
9.3.3 Breakdown by app category
9.3.4 Diurnal pattern of app usage time
9.4 Top-k App Usage Report (Blue)
9.4.1 Top-k most used apps (given a school)
9.4.2 Top-k students with most app usage (given an app category)
9.4.3 Top-k schools with most app usage (given an app category)
9.5 Smartphone Overuse Report (Blue)
9.6 Dual Interfaces (Web UI and Web Services) (Blue)
9.7 Loading Location Data (Green)
9.7.1 Bootstrap with location data
9.7.1.1 location.csv
9.7.1.2 location-lookup.csv
9.7.2 Upload additional location data
9.8 Deletion of location data (Green)
9.9 Smartphone Usage Heatmap (Green)
9.10 Social Activeness Report (Green)
9.11 Advanced Smartphone Overuse Report (Red)
9.12 Graphical UIs (Heatmap and Chart) (Red)
9.13 Use of framework (Black)
9.14 Fast execution of queries (Black)
10 Web Service Requirements
10.1 Overview
10.2 JSON Basics
10.2.1 JSON Values
10.2.2 Ordering
10.2.3 Whitespace
10.3 Common Validations for JSON requests
10.4 General Input Definitions
10.5 General Output Definitions
10.6 Function-Specific Input/Output and Validations
10.6.1 Authenticate
10.6.2 Bootstrap with app usage & demographics data
10.6.3 Upload additional app usage & demographics data
10.6.4 Basic App Usage Report
10.6.4.1 Breakdown by usage time category
10.6.4.2 Breakdown by usage time category and demographics
10.6.4.3 Breakdown by app category
10.6.4.4 Diurnal pattern of app usage time
10.6.5 Top-k App Usage Report
10.6.5.1 Top-k most used apps
10.6.5.2 Top-k students with most app usage
10.6.5.3 Top-k schools with most app usage
10.6.6 Smartphone Overuse Report
10.6.7 Bootstrap with location data
10.6.8 Deletion of location data
10.6.8.1 location-delete.csv
10.6.8.2 Using web service
10.6.9 Smartphone Usage Heatmap
10.6.10 Social Activeness Report
10.6.11 Advanced Smartphone Overuse Report
11 Changes To Project Requirements (OH NO!!!)
11.1 Change to demographics.csv & Breakdown by usage time category and demographics Report
11.2 Handling of columns in the bootstrap files
11.3 Performance Requirements
11.4 Location delete
12 Other Tips
12.1 Using Libraries and External Code
12.2 Sample Data
12.3 Piracy
12.4 Presentation Guidelines
12.5 GIT
12.6 Project Guidelines & Feedback from PM Review Presentation
12.7 Questions
Criteria[edit]
Criteria	Score
Documentation	10
Technical documents (By week 7: 4 Oct 11.59pm)
Your team will need to create and update the following technical documents. The latest version of all documents must be updated in GIT repository in pdf format.
Use case diagrams for all functions (one or two sentences for each use case).
Sequence diagrams (SD) for key functions (login, basic app usage report, and top-k app usage report).
Class diagram(s) for your design (major components).
Logical diagram (with physical data types). [ sample ]
Meeting minutes
Upon a team meeting (internally or with supervisor), one of your team members will need to write minutes; the minutes taker role should be rotated.
All minutes need to be uploaded to your team’s GIT repository in an easily identifiable manner, within 24 hours after the meeting ends.
Minutes need to be specific (with agenda, assignment of tasks and due date). Download a template here.
Put the supervisor & internal meeting minutes in different folders.
Put the date of the meeting in the minutes file name (minutes-N-DD-MM-YYYY.docx), where N is the meeting number.
Test plan and test cases
You must have a test plan and test cases.
The test plan and test cases must be updated every iteration to match the functionalities produced during that iteration.
Each of your test cases should be linked to one or more requirement IDs.
Up-to-date test plan and test cases needs to be in the GIT repository, and updated regularly in Git (in the correct subdirectory) whenever the updates are done
Test cases must cover everything (UI, input validation, logic, data integrity in the database, etc.)
At the end of every iteration, you must re-run all previous test cases (i.e. do regression testing). Evidence of testing should be committed to Git
Metrics documents
You must track schedule and bug metrics and take corresponding action if required.
The metric numbers and actions taken need to be updated in the corresponding documents. Actions should be as specific as possible. The up-to-date documents need to be in GIT repository.
Code comments
Include program comments in your code.
Write Javadoc comments for all classes. Generate the Javadoc API in the Javadocs folder.
Project Management	55
Pair programming
Any changes to your app directory must be pair programmed. This includes the building of user interfaces.
Pair rotation is a MUST!
In your schedule (in pplog), you will need to keep the following fields (date & time, pair assigned, tasks assigned, and venue).
It is okay to change the pairs (with proper reasons), but make sure to update the schedule as early as possible.
We might drop by!
Continuous, consistent and correct usage of GIT (Refer to slides)
Prevent GIT audit errors (provided by the pplog tool).
It is expected that you can make a few mistakes at the beginning of the project, but errors at later iterations will cause serious impact.
Good directory structure in GIT throughout the term
Refer to the suggested directory structure presented later in this document
Fair job allocation
Everyone does a bit of everything is the Optimal case. We like it!
Everyone must have an opportunity to be a PM during a graded week, which include 3 supervisor meetings (week 5/6, 9, 11), PM review (week 7), UAT (week 12), and final presentation (week 14)
Schedule
Create a schedule before the start of any project work, and scheduled all the way to the end of the project.
The schedule should be iterative, with iterations usually not more than 2-weeks
Track your schedule, and adjust when you are behind (or early). The schedule metric given in the lecture video/slides must be used.
Update your progress on a routine basis
Anything that is needed specifically for your project should be scheduled. E.g. internal meetings, testing, debugging, coaching. Omit team bonding, lunch, dinner, etc.
If your team would like to add functionalities, or if there is a need to drop any functionality, you should inform your supervisor as early as possible.
Metrics tracking
Your team will need to continuously track schedule metrics and bug metrics (introduced in the lecture video on ‘metrics’ and corresponding slides). pp metrics can be tracked optionally.
Know why you are tracking these metrics.
The pplog tool calculates the schedule metrics (along with other useful metric to improve your schedule). It is important that you still need to monitor those metrics and take necessary actions.
Bug metrics should be calculated on your own based on your test cases.
Supervisor meeting
Attending supervisor meetings is compulsory.
Latecomers will be penalized.
Good team dynamics
Cohesive
Equal share of work
Peer learning
Ability to resolve conflict. If it is not possible to do it within the team, the team should raise the issue with the supervisor EARLY. Note that you do not get penalized if you raise valid concerns. It is how you manage conflicts!
Peer evaluation (Week 8 & 14).
It is a must to complete peer eval and provide constructive feedback to your team members. Consolidated scores of mid-evaluation will be returned to the team.
Iterative & Incremental development
Plan your project schedule with multiple iterations.
Integrate, deploy, and test your app at every iteration.
Meet the milestones.
Use the deployment servers
Your app needs to be deployed and tested on deployment servers (The base deployment platform will be OpenShift)
Your application should be running from Openshift with this URL: http://se-2015is203gXtY.rhcloud.com where X is the section name and Y is the team name.
Everyone in the team needs to know how to deploy.
In-class UAT and final UAT will be done with the deployed app.
Presentations (All done in-class)	15
Week 7 (In class): Interim Review (also known as PM Review) Presentation
Week 12 (In class): User Acceptance Test
Week 14 (in class): Final Presentation
The following applies for the above presentations:
Late submission into GIT or late deployment results in 0 mark (The deadline is strictly applied, so do not submit at the last moment!).
If slides being presented are not the one in SVN, 0 mark.
3
4
8





Application	20
Application fulfills the requirements given
Intuitive and easy-to-use user interface
Project Scope[edit]
Your team will need to provide a set of functionalities. Every functionality described in the later section is part of the full project scope. However, your team is advised to do the suggested feature set only (as denoted by the colour of your group). Your team can always do more if your team can confidently handle more features.
The suggested functionalities are what the customer has explicitly requested for. Therefore, please make sure that the suggested functionalities are finished and tested before progressing to additional functionalities.
Additional features/functionalities cannot replace suggested features. Having broken suggested features is really bad project management. Also, dropping suggested functionalities, and providing additional functionalities is a definite NO-NO. Please don’t do that!
In case your team needs to drop suggested features, please make sure your project supervisor is informed.
You can also go beyond the suggested features. But, make sure that your team can still manage the scope confidently, and inform your supervisor.
Some design/scope rules you should follow are:
Having working code is more important than beautiful design.
Ease of use is more important than nice aesthetics.
A key part of the SE experience is understanding how to manage your schedule. As discussed in class, we want every team to have a sustainable pace where every team member still has adequate time for the other modules they need to do during the semester. In essence, SE should not be consuming all your time.
Remember that the most important grading criteria in SE is your project management. Thus, please do not try to do more than your team can achieve as that will impact your PM. However, all things being equal (in terms of project management), teams that satisfy more of the project scope will do better.
After understanding the project scope, the team’s technical competency, and schedule availability, your team may decide that it is not possible to finish all the suggested project requirements by the deadline. In such cases, you are allowed to drop functionalities to ensure that your team can maintain a sustainable pace during the semester. However, if you do plan to drop any functionalities (including the recommended features to your team), you must do the following
You will need to convince your supervisor, at the earliest reasonable time, that dropping the functionality(s) is necessary for your team to maintain a sustainable pace for the rest of the semester. Note: it is very hard to convince a supervisor that a functionality is too hard to implement if your team has not started implementing any functionalities yet.
If your supervisor agrees, you can go ahead and drop the functionality and adjust your schedule appropriately.
We will not penalize your team (PM-grading wise) for dropping functionalities if you do it for the right reasons, with the full knowledge and blessings of your supervisor, and early in the semester.
Project Deadline[edit]
The project deadline is 15 November 11.59pm (The deadline is also specified in the week-1 slides). This is a hard deadline, and teams should not push anything to the GIT repo after the deadline.
Project Process[edit]
For the success of software projects and produce quality software, it is essential to have and follow a good process throughout the project. For this SE project, your team is required to adopt combination of an iterative process and an agile process that includes the following practices.

Iterative Process
Your team will need to plan your project with multiple iterations.
Your team will need to appropriately break down the functional (non-functional) requirements into iterations to meet the important project milestones.
Pair Programming
Pair programming is a software development technique whereby two programmers work together using the same laptop. One types in the code while the other reviews each line of code as it is typed in. The person typing is called the driver while the person reviewing the code is called the observer or navigator.
The two programmers switch roles frequently (possibly every 30 minutes or less).
Auditing your Pair Programming
Pair programming logs should be updated before and after each pair programming session. Before the session starts, it should contain the pair (member names), venue (where you are coding), and the task(s) that you are working on for that session. Within 2 hours of completion, it should be updated to reflect the status of the tasks that were worked on.
We will be using an automated checker to verify your pair programming log against GIT logs. The audit results will be shown in the pplog tool. If none of the pair programmers does not commit any code during a schedule pair programming session, or if anyone commits to the app folder without scheduling a pp session, the audit results will indicate a violation. We will take such violations seriously, especially for the ones made late (closer to the project ends).
Collective Code Ownership
Collective code ownership means that everyone is responsible for all the code. Pair programming contributes to this practice: by working in different pairs, all the programmers get to see all the parts of the code. A major advantage claimed for collective ownership is that it speeds up the development process, because if an error occurs in the code any programmer may fix it.
Use Case Driven Development
Coding Standards
Mandatory Use of GIT
GIT must be used consistently and correctly by all team members.
We use commit logs as a sign of individual project activity.
So don’t share GIT accounts and passwords!
Role Rotation
Roles (PM and pair programmers) should be regularly rotated unless you can defend why not.
Every team member should be a PM at least for one iteration which include an important project milestone (one of the PM review, UAT, final presentation, supervisor meetings)
Continuous Integration
Your team is expected to integrate (and possibly test) all your software components frequently. Your codes should be uploaded to GIT after integration. A working copy of your application should be running on Openshift.
Tracking of Two Metrics – schedule metric and bug metric (PP metric is optional)
Presentation Requirements[edit]
PM Review (Week 7, In-Class)[edit]
Your presentation will need to include the following:

Functionalities
Introduce your team colour and required functionalities.
Do you plan to drop/add any functionalities?
Do you plan to use any frameworks, or stick with MVC or JSP Model 1 or JSP only?
There is no need to show any domain diagram, sequence diagrams, class diagrams or use cases.
Schedule
Tell us your schedule. Do not show us the raw schedule on pplog. Summarize it but give us sufficient details to have a bird’s-eye view of your project.
What are your planned iterations and what are the tasks in each iteration?
When is each iteration starting and ending?
Who is doing what?
What are your milestones?
How much buffer time do you have?
Show us your critical path.
Metrics (Schedule & Bug)
What is the current value for each metric & did you have to take any action according to your mitigation plan?
Roles & responsibilities
Who is doing what (Project Manager, coder, etc.)?
What is the rotation plan? List specifically the PM is in charge of which milestone?
What are the pair programming teams and the rotation plan for the teams?
Video on presentation tips: http://www.youtube.com/watch?v=lpvgfmEU2Ck
Notes:
Please present in this sequence.
You will have 10 minutes for your presentation. Decide wisely on how much time you want to allocate on each section. Make sure to do several dry runs so that you know how long your presentation actually takes.
Not everyone in the team needs to present but whole team must be present during the presentation.
Everyone is expected to answer questions.
Questions can be directed to the team in general or any particular member of the team.
The order of the presentation will be random.
The presentation time will start whether or not all team members are present.
No formal attire required.
Participation will be judged based on the quality of the questions asked during the Q&A sessions.
Read the additional slides (in eLearn) for additional information about presentation.
User Acceptance Test (UAT) (Week 12, In-Class)[edit]
For UAT, your team needs to deploy your application to OpenShift (under official url) before 11:00pm, 4th November! Do not redeploy your app after this deadline until there is further instruction to do so.
We will test if your developed application will pass a set of usage tests. All functional aspects of the system can be tested.
UAT will be done in two different ways: (1) a manual UAT during the week-12 class, and an automated UAT in the same week after the class. Manual UAT will be done through your web UI, and automated UAT will be performed using the JSON API. So, make sure that your JSON API works as well!
For automated UAT, we will use the admin account to test your JSON web services.
Application must be integrated and running from the deployment server(s). No points will be awarded if the application is not running from Openshift.
Do not redeploy your app until the automated UAT is over (we will let you know when you can start re-deploying).
Critiques of the functionality and the user interface (by instructors and other teams in your section) will be provided. You can use these comments to fix all the bugs for your final submission of the application.
The list of user-specified tests will be provided after we complete all the UATs.
Bring your own Ethernet cable to avoid wireless LAN issues
Important Note: We will only test submissions that are deployed at the correct URL for your team. Hint: the correct does not have anything after .com =
Final Presentation (Week 14, In-Class)[edit]
You will be given 10 minutes for your final presentation followed by 10-minutes Q&A. Your presentation will need to include the following:

Schedule (Do not show us your MS Project file)
Visual representation of Actual Versus Planned Schedule in 2 or less readable slides. A timeline representation is sufficient here.
Did you drop any functionalities, implement any additional functionalities, and/or use any frameworks or external libraries? If so what.
Show us your breakdown of work. Separate the programming tasks from the non-programming tasks. For programming tasks, show us the task allocation as well as the hours spent by each team member. Explain why your work allocation was fair. Show us absolute numbers as well as percentages.
Tell us about the problems you faced tracking your schedule and how you overcame them.
Schedule and Bug Metrics
Show us a visual representation for each metric that shows the values of each metric over time.
Tell us how you used the metrics to fix problems identified.
Give us examples of concrete follow-on actions you took to fix the most severe problems identified by these metrics.
What were some of the challenges faced (and how you overcame them) when collecting and using the metrics?
Use of GIT
Demonstrate to us that you used GIT consistently, correctly, and evenly (across your entire team). You should use data (in nice graphical forms) from your commit logs, commit histories, and the audit result("not logged" under metrics tab) from the pplog system to substantiate your claims.
Others
Tell us what are the main takeaways you have gained from doing the project?
Any team conflicts/issues/problems and how your team resolved it. Be sensitive. This is not a finger pointing session.
Something particularly interesting about your team members that you did not know before SE.
Some notes about final presentation:
Presentation slides must be committed to GIT before the the project deadline.
You must use the slides committed during presentation.
Everybody has to be present and punctual, and have to stay for the entire presentation slot
You are allowed to choose your presenters. However, all team members are strongly encouraged to present.
Final Presentation Schedule
18th Nov (Wed)

0900 - 1130	[G1, SR3.1]	
1300 - 1530	[G4, SR2.3]	[G7, SR2.4]
1600 - 1830	[G6, SR2.3]	[G3, SR3.4]
19th Nov (Thu)

0900 - 1130	[G2, SR3.1]
1300 - 1530	[G5, SR3.3]
Meeting with Supervisors[edit]
Your team will meet up with your supervisor for one 30 minute meeting every two weeks. These meetings will allow us to review your team’s progress from week to week, provide feedback, identify and track problems to help the team stay on track. The supervisor meetings will be scheduled as below (We will provide detailed dates and time once we identify teams’ possible meeting slots).
Supervisor meeting 1: week 6
Supervisor meeting 2: week 9
Supervisor meeting 3: week 11
For week 7/8, your supervisor will provide feedback through the PM review presentation.
Meeting times are available at https://docs.google.com/spreadsheets/d/1hNEvfenfjgj1gdtm8rXBdcKqwnydkalnH7cLIeKZTuU/edit#gid=753987708.
All members must attend every supervisor meeting.
Your team must have a prepared agenda for each meeting (slides are useful for this) and must be prepared to discuss. Your current PM should lead the meeting. However, everyone should know what is going on and be ready to answer questions if asked.
Progress for the past two weeks.
Any deviation from the planned schedule? Be specific! Tell us the number of days you are ahead/behind schedule. Not some vague answers ("somewhat behind schedule").
Goal(s) for the coming two weeks and immediate milestone.
Any problems (existing or potential) that threaten the successful, on-time completion of your project.
Who did what? Make sure you have your latest build on the deployment server and ready to demo. Source code checked out to your laptop and be ready to explain your codes.
What is the current status of all three metrics? Show evidence of tracking. Note: the pplog software only computes the metric numbers for your schedule metrics. You still need to show us evidence of tracking and using (i.e., you looked at the number and did the right mitigation) the metric values. You also need to show us your tracking, and actions taken for your bug metric
You are expected to be on time for your meetings. Do not waste everyone’s time by being late or unprepared.
Requirements Overview[edit]
Project scenarios: Various SMU organizations would like to understand online and physical behaviour of SMU students to better support students’ life at SMU campus; for example, IITS would like to understand what types of apps students use and where they use those apps for proper bandwidth allocation of Campus WiFi or installations of new access points. Moreover, building managers may need to find out where the students are located and how they move around on campus for better utilization of limited spaces. Besides SMU organizations, individual students may want to quantify and trace their own smartphone usage to understand if they are overusing smartphones and reduce the phone use time if necessary.

It is well known that SIS students are good at designing and building web applications, so the university requested your team to build an SMU Analytics application (we call it SMUA, hereinafter). SMUA is a web application that can be used by any valid users to obtain useful statistics on the smartphone app usage and locations of SMU students. Users are allowed to select the type of analytics services (e.g., the most popular smartphone app used by SIS students, highly utilized spaces in SIS building, etc.), and SMUA will show the corresponding information in return in a user-friendly manner.

In the remaining of this section, we will first provide the summary list of features that SMUA requires followed by a detailed description of each feature. Note: each feature will be listed along with one of four colours {Blue, Green, Red, Black}. Each team will be provided a colour which lists the suggested feature set that your team should aim to develop. As stated earlier, this is just a recommendation. You can aim to do more (or even less), but please clear this with your supervisor first.

The table below describes which functionalities are recommended for different team colours.

Team Colour	Suggested Functionalities
Blue	Blue
Cyan	Blue + Green
White	Blue + Green + Red
Black	Blue + Green + Red + Black
Functionality Overview[edit]
Login (Blue)
A user is able to log in with their email ID and password.
All the reports are only accessible after logging in.
Bootstrap (Blue)
The administrator can bootstrap the SMUA system with app usage and demographics data.
The administrator can add additional data.
Basic App Usage Report (Blue)
A user can see the following app usage stats for any given duration:
Breakdown by usage time category (e.g., High/Medium/Low)
Breakdown by usage time category and demographics
Breakdown by app category
Diurnal pattern of app usage time
Top-k App Usage Report (Blue)
A user can see the top-k users/apps for any given duration:
Top-k most used apps (given a school)
Top-k students with most app usage (given an app category)
Top-k schools with most app usage (given an app category)
Smartphone Overuse Report (Blue)
A user can see a smartphone overuse index (based on smartphone usage time, gaming time, and frequency of checking smartphones) for themselves for self-feedback and potential behaviour changes.
Dual Interfaces (Web UI and Web Services) (Blue)
Web UI: Provide a user-friendly web UI for all features that your team needs to implement. The basic UI requirement is showing results in nicely formatted tables, text, etc.
Web Services: Provide JSON APIs that allow all functionalities to be queried programmatically by other machines.
Loading Location Data (Green)
The administrator can bootstrap the SMUA system with location data of students.
The administrator can add new location data.
Deletion of Data (Green)
While loading location data for bootstrapping, the app may be required to delete a subset of data which could cause undesirable bias to the analysis.
Also, the administrator is able to delete a subset of data (for a certain user over a certain period), using a web UI.
All the subsequent queries after the deletion must return the results without including the deleted data.
Smartphone Usage Heatmap (Green)
A user can see the density of people using smartphones for a specified floor in the SIS building, given a particular date and time. (Output does not need to be in graphical form.)
Social Activeness Report (Green)
A user can calculate their own social activeness (based on social communication app usage and physical grouping).
Advanced Smartphone Overuse Report (Red)
A user can see an improved overuse index that considers inappropriate use of smartphones under certain contexts: usage in seminar rooms and while in small groups.
Graphical UIs (Heatmap and Chart) (Red)
The heatmap is graphically shown on SIS floor maps.
The basic app usage reports and top-k app usage reports are graphically presented using charts.
Use of framework (Black)
Your team is required to use a web framework (e.g., Struts, Stripes, Hibernate, Play) for the app development.
All the team members will need to understand how to use the framework.
Among various features of frameworks, you are required to use the MVC template provided by the framework along with the persistence layer. Use of other features is optional.
Fast execution of queries (Black)
Bootstrap of the given location data need to be finished in a designated time.
All queries need to be finished in a designated time.
Understanding Terms and Data[edit]
Glossary Of Terms[edit]
We below provide several definitions that will be useful to know when reading the rest of the sections.

MAC_Address[edit]
This is the hardware address of any Wi-Fi capable device (laptop, phone, etc.). A MAC address refers to one and only one unique device. Thus, you can consider a MAC address as the identifier to know which device reports the location.

The format for the MAC_Address field in location.csv is different from the normal MAC address format. This is because the data used for this project has been anonymised to hide the identities of the devices. In particular, the standard MAC address format of XX:XX:XX:XX:XX:XX (where each of the 6 XX values can be any hexadecimal number from 00 to FF) has been converted to a SHA-1 hashed value. SHA-1 is a cryptographic function that ensures that you cannot identify the original value of the data that is hashed. You will learn more about it in IST.

All references to MAC address below refer to the hashed MAC addresses. Unhashed MAC addresses are not used at all in this app. Additionally, as the SHA-1 hash is rendered as a 40-digit hexadecimal number, it is case insensitive. (“1234567890abcdef1234567890abcdef12345678” is equivalent to “1234567890ABCDEF1234567890ABcdeF12345678”.)

app_id[edit]
This is a unique number assigned to individual applications. This can be used as an identifier of a specific application.

location_id[edit]
This is a specific spot in the SIS building for which location data is being reported. Refer to the maps provided to identify exactly where each location_id is found in the SIS building. You can assume that every device is always located at the exact center of the location_id it is reported to be at. You do not have to consider that the device might be a few meters away from the location_id.

Semantic Place[edit]
A semantic place is a human understandable location such as GSR 2.1, SIS Seminar Room 2.4, etc. Each semantic place is composed of 1 or more location_ids. Refer to the location-lookup.csv file for the list of location_ids that make up each semantic location.

For many of the functions below, you will need to consider all the location_ids that make up a particular semantic location to determine the final analytics value. For example, to determine how many people are in the SIS Seminar Room 8.8 (which is made up of 8 location_ids for example), you will need to add the number of people at each of the 8 location_ids that make up SIS Seminar Room 8.8. That total value is the final count of the number of people in the seminar room.

Duration of interest/Processing window[edit]
For most of the functionalities, they will require as user input either (1) a start date and end date, or (2) a specific date and time. This affects the range of app usage updates or location updates that you will use to compute the result.

For (1), use updates that are within the start date and end date, both inclusive. E.g. if 2 Aug and 4 Aug are specified, use updates where 2015-08-02 <= date <= 2015-08-04.

For (2), use updates that are from 15 minutes before (inclusive) to the specified date and time (exclusive). E.g. if 2 Aug 12:00:00 pm is specified, use updates where 2015-08-02 11:45:00 <= timestamp < 2015-08-02 12:00:00.

Some functionalities are defined to process data on an hourly basis. This means that for each hour during the specified day(s), you should consider only the app usage or location updates during that hour. For example, if there are app usage updates at 11:59:30 and at 12:00:05, even though they are <= 120 sec apart, both are considered to be 10 sec of app usage since the two hours are considered separately. Additionally, when interpreting the "effective" period of each update (defined separately below for app usage data and location data), you must limit it to within the hour. For example, if a user's last location update for the hour is at hh:57:00, the user is taken to be only present for 3 min (hh:57:00 <= timestamp < hh+1:00:00) instead of the customary 5 minutes.

Similarly, when processing data on a daily basis, for each day during the specified day(s), you should consider only the updates during that day, and limit each update to within the day.

Understanding the app usage data[edit]
To implement app usage-based features of the SMUA system, it is very necessary to understand the characteristics of the provided app usage data and several relevant assumptions.

The app usage traces are real traces that have been anonymised. Thus they have all the characteristics of real-world data -- for better or worse!
The app usage of every user is updated whenever the user interacted with applications (e.g., click the button, scroll the page, texting, etc) with a timestamp. Also, it captures other system events occurred in mobile OSes such as receiving notifications, etc.
Every app usage update is associated with identifiable users and their demographic information. You can assume that there will always only be one MAC address for each user.
The app usage time is calculated as the time difference between any app usage update and the subsequent app usage update. When there is no subsequent update within 2 minutes (<=120 sec), assume that the user has continued using the app for 10 more seconds from the last app usage update. Let’s assume the app usage updates for a specific user is as follows:
t=1 (second), WhatsApp
t=7, WhatsApp
t=21, WhatsApp
t=30, Facebook
t=520, GoogleMap
t=640, Calendar
For the above example, usage duration of WhatsApp is 30 - 1 = 29 sec, as the updates are all within 2 minutes of each other, until Facebook is used at t=30 (Note that it is not 21 - 1 = 20!) The usage duration of Facebook and Calendar is 10 sec as there is no subsequent update within 2 minutes. For GoogleMap, as the subsequent update is within 2 minutes, the usage duration is the time difference between that update and the subsequent update, i.e. 640 - 520 = 120 sec.
Note that the usage period/duration is limited to the end of the duration of interest. If the date period is 2015-08-02 to 2015-08-02, and the final update is at 2015-08-02 23:59:55, instead of 10 seconds of usage, there is 5 seconds of usage (2015-08-02 23:59:55 <= timestamp < 2015-08-03 00:00:00).
A user's smartphone access frequency is defined as the number of ‘phone use sessions’ per hour, averaged over the duration of interest. A phone use session is a group of continuous interactions with apps where the interactions are within 2 minutes apart (<=120 sec). In the above example, there are three phone use sessions: The first session is (WhatsApp at t=1, WhatsApp at t=7, WhatsApp at t=21, Facebook at t=30), the second is (GoogleMap at t=520) and the third session is (Calendar at t=970).
For smartphone access frequency, data is processed on an hourly basis, as defined in the "Duration of interest/Processing window" section. For example, if a user has app usage at 11:05:00, 11:06:30, 11:58:30 and 12:00:05, there are two phone use sessions for 11am-12pm and one phone use session for 12pm-1pm.
Understanding the location data[edit]
To implement location-based features of the SMUA system, it is very important to understand the characteristics of the provided location data and several relevant assumptions

Note: The location data is only required for implementing some of the green, red, and black functionalities. It is not required for implementing blue functionalities.

The location traces are real traces that have been anonymised. Similar to app usage data, they have all the characteristics of real-world data! Especially, the locations provided may not be 100% accurate due to the errors in underlying location tracking technology. This means that you might sometimes see wrong location updates. Expect that some location updates may not make sense physically. However, assume that all location updates are accurate when you process the data to answer the user queries!
The location of every user is updated every several minutes (usually every 2-3 minutes, but sometimes it takes more) and only when they are within the SIS building. Note: The update rate varies for different users, and even for the same user, the update rate may not be constant. Again, this is often the case for real-world location data.
Assume that a user stays at a particular location until a new update says otherwise. For example, when a user is reported to be at location_id = 211 at time = 11:40:30 and at location_id = 213, at time = 11:43:27 (the next update for that user in the dataset), you can assume that the user has stayed at location 211 between 11:40:30 and 11:43:26 (both inclusive). If there is no subsequent update within 5 minutes (<=300 sec), the user is assumed to stay there for 5 minutes, and then is not present in the SIS building after that. Also, assume that a user is outside of the SIS building when their location is not available at all.
Note that the period/duration that a user is present at a location is limited to the end of the duration of interest. If the date period is 2015-08-02 to 2015-08-02, and the final location update is at 2015-08-02 23:57:00, the user was present for 3 min (2015-08-02 23:57:00 <= timestamp < 2015-08-03 00:00:00).
Different from app usage data, a large portion of location updates are not associated with identifiable users and their demographic information. Only a partial set of detected MAC addresses have matching demographic information in demographics.csv. You can assume that there will always only be one MAC address for each user.
Display of the results[edit]
For all the reports, percentage numbers need to be rounded to the nearest integer value, with any midpoint value (0.5, 1.5, etc.) rounded up.
For all the reports, durations need to be shown in seconds, rounded to the nearest integer value, with ties rounding up. (It is okay to provide minutes or hours to be more user friendly, but make sure you have the number in seconds as well.)
For smartphone access frequency, round to nearest 2 decimal places, with ties rounding up.
Parsing CSV files[edit]
The CSV files for the bootstrap / upload additional data functions will follow the RFC 4180 section 2 format, with a few notes:

While point 3 says that header line is optional in CSV format, the project requirements state that "[you] may assume [...] the header row is correct with all the necessary fields", and that still stands.
While point 4 says not to ignore surrounding whitespace that's part of the field, that's part of the CSV format when parsing it into individual fields, and the project's requirement to trim whitespace from fields before validation still stands.
Note especially point 5 on quoting. As quotes are optional, 2048 and "2048" should be treated the same, and the field regarded as a string of length 4. If it is meant to be a string of length 6 surrounded by double quotes, it would have been """2048""" in the file instead.

Detailed Logic Specification[edit]
Login (Blue)[edit]
A valid user (as provided in demographics.csv) is allowed to log in with their email ID and password. All other functions are only accessible after logging in. Moreover, some functions can only be accessed when logged in as the administrator.

Email ID refers to the part before the @ sign of the email (<email ID>@<sch>.smu.edu.sg). There is no need to provide any form of user management (creation, deletion, change password etc.).

As only SMU students are users of SMUA at this point, we use the terms ‘students’ and ‘users’ interchangeably throughout this document.


Bootstrap (Blue)[edit]
You need to build an admin page to bootstrap the system, i.e. to initialize the SMUA system with the necessary historical app usage and demographics data for analysis. The admin page is only accessible by the administrator (username: admin) at the URL http://<host>/admin. The admin page need not be pretty but it has to be user friendly without the need for the administrator to understand JSON-formatted messages.

Admin does not need to be able to access various reports - just need to be able to bootstrap, load additional data, and delete the data (depending on your scope).
You need to inform us of the following details:

admin password to login to you web admin console to boostrap or add new data.
OpenShift username@host (so that we can login via winscp to check your war file timestamp).
The admin page provides two functions: (1) bootstrap and (2) upload additional data. In both cases, the system will show the list of errors (with filename, row number, and error message), as well as the number of records successfully loaded from each file. If there are multiple errors per row, all errors must be reported, in the specified order.

See the "Sample Data" section for a sample dataset.

Bootstrap with app usage & demographics data[edit]
Bootstrap involves clearing all existing data in the database and replacing them with values supplied in the data file. The bootstrap data file is a ZIP file containing the following three CSV files:

demographics.csv
app-lookup.csv
app.csv
Note: Any other files not needed by your application are ignored (e.g. .~/MACOSX_Demographics.csv or location.csv for blue teams).

For each of the files, process them in order from the first row to the last. The header row is considered row 1, and the first data row is row 2. You may assume that the above three files will all be present, the header row is correct with all the necessary fields, and each row has the same number of fields as the header row.

Upon processing, each row is run through the common validations. If there are no errors, then it is run through the file-specific validations. If there are still no errors, then the data is added to the database. Errors are reported with the filename, row number, and error message(s). If a single row has multiple errors, output all the errors in the order specified.

Additionally, if there is any whitespace at the start or end of each field, it must be removed before starting the common validations. For example if the email is “apple.hsu “ (one or more whitespace characters at the end), the whitespace must be removed before storing it into the database.

Common Validations for all data files[edit]
For all the fields, you need to check if the field is blank. An error message "blank [field]" is produced for each blank field, and output in the left-to-right order of the CSV fields. A row is discarded, with no need to do further file-specific validation listed below, if any of the fields is blank.

Validation Definitions[edit]
These definitions apply across all bootstrap and upload additional data functionalities, and are not fully expanded in each file's validation list for brevity.

Timestamps are validated against the format "YYYY-MM-DD HH:MM:SS", and must also be a valid timestamp. The format implies that the timestamp string must be 19 char long and including all leading zeros, like "2015-01-02 03:04:05". Date components like "2015-02-29" and "2015-13-32" are invalid, and time components like "24:60" are invalid.

Mac addresses are case-insensitive, and should always be a valid 40-digit hexadecimal number.

Email, gender, app category are case-insensitive, i.e. "m" and "M" gender are treated the same.

Student name, password, app name, semantic place name are case-sensitive, and must be loaded and later retrieved in exactly the same case.

File-specific Validations[edit]
If one or more fields fail the file-specific validations, the row is discarded, but all the errors are returned. Errors are output in the order they are listed in the tables below.

demographics.csv[edit]
This file stores the list of students who can log into SMUA along with their demographic information.

Field	Description
mac-address	the (hashed) MAC address indicating the unique id of a user's device
name	the full name of the student
password	the password of the student
email	the email address of the student (case-insensitive)
gender	the gender of the student (male/female)
List of validations for demographics.csv

Field	Description
"invalid mac address"	if the value is not a SHA-1 hash value (a hexadecimal number, 40 digits long)
"invalid password"	if the length of the password is less than 8 characters or it includes whitespace
"invalid email"	if email is not of the format xxx.<year>@<school>.smu.edu.sg where school is either business, accountancy, sis, economics, law, or socsc, and year is between 2011 to 2015 (both inclusive). xxx should contains only letters (a-z or A-Z), numbers or dots.
"invalid gender"	if gender is not either "M" or "F" (case-insensitive)
app-lookup.csv[edit]
This file maps the app ids (e.g., 1, 2, …) used in app.csv with application name and category. For instance, an app id 1 is mapped to (Facebook, Social) and an app id 2 is mapped to (AngryBird, Game).

Field	Description
app-id	the unique identifier of the app
app-name	the name of the app
app-category	the category of the app
List of validations for app-lookup.csv

Field	Description
"invalid app id"	if the app-id is not a positive non-zero integer value
“invalid app category”	if app category is not one of “Books”, “Social” , “Education”, “Entertainment”, “Information”, “Library”, “Local”, “Tools”, “Fitness”, “Games”, “Others” (case-insensitive)
app.csv[edit]
This file provides the app usage history of users who have agreed to report their usage data.

Field	Description
timestamp	the time of that a user accessed the app. It is in the following format: YYYY-MM-DD HH:MM:SS
mac-address	the hashed MAC address indicating the unique id of the traced device (case-insensitive)
app-id	the unique identifier of the app
List of validations for app.csv

Field	Description
"invalid app"	if the app-id is not one of the app-id in app-lookup.csv
"invalid mac address"	if the value is not a SHA-1 hash value (a hexadecimal number, 40 digits long)
“no matching mac address”	if the value is a SHA-1 hash value, but there is no corresponding MAC address in demographics.csv
"invalid timestamp"	if the date & time is not of the correct format: YYYY-MM-DD HH:MM:SS
"duplicate row"	if there is already an existing valid record with the same values: <timestamp>, <mac-address>, the latest row (i.e. having the largest row number) will be loaded into the database and the previous row(s) will be discarded with this error message
Upload additional app usage & demographics data[edit]
In addition to the bootstrap capabilities listed above, the admin page should have the functionality to read additional app.csv and/or demographics.csv files. The system should accept a zip file that contains one or both of the csv files. This operation adds the data in the files to the database, without clearing the database first. The new data should then be immediately available for queries.

These files are of the same format as the app.csv and demographics.csv files used for bootstrapping. Use the same validations listed for these data file(s).

For the additional app.csv's "duplicate row" handling:

If there are row(s) in the file that are duplicates with an existing valid record in the database, then all the duplicate row(s) in the file are discarded.
If there are row(s) in the file that duplicate with each other, and are not duplicates with any existing valid record in the database, then the bootstrap rules are followed: all earlier rows are discarded, and the final row is loaded into the database.
In both cases, when discarding a row, use the same error message ("duplicate row"). Note that existing valid records in the database are never discarded, so the rows discarded always belong to the app.csv file in the just-uploaded zip file!
You can assume unique records for the additional demographics.csv, i.e. unique both within the just-uploaded demographics.csv file, as well as with the existing valid records in the database.

Basic App Usage Report (Blue)[edit]
This functionality will allow a user to see four different app usage time reports for a given duration. The following subsections describe the request, response, and logic of each report in more detail. In all reports, you will need to consider all users who reported a valid data at least once during the given period.

Breakdown by usage time category[edit]
Given a start date and end date (both inclusive), process data on a daily basis to show the number of users that have an average daily smartphone usage time belonging to each of three categories: Intense User (5 hours <= daily usage time), Normal User (1 <= average daily usage time < 5 hours), and Mild User (daily usage time < 1 hour). For each category, show also the percentage of the total.

Daily smartphone usage time is the total time duration that the user used any app for the day. If multiple days are specified, the daily value should be averaged across the days.

If there are no users in any of the three time categories (as defined above), it is still displayed with 0 users.

Breakdown by usage time category and demographics[edit]
A more advanced version of the above report allows the user to show the further breakdown of the number of students in each usage time category by a combination of one or more of (year/gender/school) attributes, in that order, given a start date and end date. For example, a user can query to generate the above report that shows the further breakdown by gender first, then year, then school. For each number of students per demographic attributes and time category, show also the percentage of the grand total (across all demographic attributes).

If there are no users in a specific demographic combination, it is still displayed with 0 users. All possible values of the selected attribute (as defined in demographics.csv file validation) are displayed.

Example 1: If year is selected, 2011, 2012, 2013, 2014 and 2015 are all displayed, regardless of whether there are any users with app usage during the selected time period. The below is an example output:

2011: 20(20%) --> Intense User: 5(5%), Normal User: 10(10%), Mild User: 5(5%)
2012: 20(20%) --> Intense User: 5(5%), Normal User: 7(7%), Mild User: 8(8%)
2013: 20(20%) --> Intense User: 5(5%), Normal User: 15(15%), Mild User: 0(0%)
2014: 40(40%) --> Intense User: 0(0%), Normal User: 0(0%), Mild User: 20(20%)
2015: 0(0%) --> Intense User: 0(0%), Normal User: 0(0%), Mild User: 0(0%)
Example 2: If gender and year is selected, an example output will look like below:

Male: 50(50%):
2011: 10(10%) --> Intense User: 5(5%), Normal User: 2(2%), Mild User: 3(3%)
2012: 10(10%) --> Intense User: 0(0%), Normal User: 0(0%), Mild User: 10(10%)
2013: 10(10%) --> Intense User: 1(1%), Normal User: 1(1%), Mild User: 8(8%)
2014: 10(10%) --> Intense User: 2(2%), Normal User: 2(2%), Mild User: 6(6%)
2015: 10(10%) --> Intense User: 0(0%), Normal User: 0(0%), Mild User: 10(10%)
Female: 50(50%)
2011: 5(5%) --> Intense User: 0(0%), Normal User: 1(1%), Mild User: 4(4%)
2012: 10(10%) --> Intense User: 0(0%), Normal User: 0(0%), Mild User: 10(10%)
2013: 10(10%) --> Intense User: 1(1%), Normal User: 1(1%), Mild User: 8(8%)
2014: 10(10%) --> Intense User: 2(2%), Normal User: 2(2%), Mild User: 6(6%)
2015: 15(15%) --> Intense User: 0(0%), Normal User: 5(5%), Mild User: 10(10%)
Breakdown by app category[edit]
Given a start date and end date (both inclusive), process data on a daily basis to calculate average daily app usage time per app category (Books/Social/Education/Entertainment/…). For each app category, show the average daily usage duration as well as the percentage of the total (i.e., compare the average duration per category with the sum of the average duration across all categories).

If there is no usage in an app category (as defined in app-lookup.csv file validation), it is still displayed with 0 duration.

Diurnal pattern of app usage time[edit]
Given a specific date, process data on a hourly basis to calculate the diurnal pattern of average app usage time given a specific day. Also, a user can (but does not has to) narrow down the target users by providing one or more demographics filtering conditions (year/gender/school). The user can only pick at most one option for each filter (e.g. only sis for school, not sis and socsc). If filter(s) are specified, consider all users who match the filtering conditions and report app usage data at least once during the specified day. If no filter is specified, simply consider all users who reported app usage data at least once during the specified day.

For those users, process app usage data on an hourly basis to compute app usage time per hour, averaged across all the target users, and output the average app usage time per user (in seconds) for every hour. The output should looks something like: 12 AM (inclusive) ~ 1AM (exclusive): 300 seconds, 1AM~2AM: 60 seconds, …. 5PM~6PM: 1200 seconds, 11PM~12AM: 1260 seconds.

If there is no usage in a hourly window, it is still displayed with 0 duration.

Top-k App Usage Report (Blue)[edit]
A user can request various top-k reports for the durations of interest. ‘Top-k’ is just a formal way of saying (for example, when k=4) "Give me the Top 4 entries in the list", when the list is ranked in a certain way. In every case where top-k is used, k can range from 1 to 10 (both inclusive, in integer increments). So your software must be able to return the top 1 to the top 10 entries for all functions using top-k.

The ‘ranks’ are the various entries that make up the lists used for reporting the top-k values. In all cases, sort the ranks and the top rank (the one with the most entries) is the 1st entry, the next rank is the second entry etc. Note: It is possible for ranks to have more than one entry in cases of ties. If two entries have the same value, assign them the same rank. In such cases, you should "skip" the following ranks depending on the number of ties. The below tale shows an example (with fake application names):

Rank (for most popular apps)	App names
1	Facebook, WhatsApp
3	Chrome
4	Google Maps, Photos, SBS Transit
7	Dropbox
8	Calendar
If you were asked to return the top-3 (top-k where k = 3) most popular app names, you would output ranks 1 (with two tied entries) and 3 from this table. Within each rank, the entries' app name/student name/school need to be sorted in ascending order.

If you were asked to return the top-5, you would output the rank 1, 3, and 4 (with every tied entry). Note that in the above example, a total of six apps (from Facebook to SBS Transit) will be returned as all tied entries must be returned for the 4th rank.

There is no need to return the result with 0 entries. For instance, in the above example, you don’t need to include empty results for rank 2 as it is skipped due to the ties in rank 1. If the user asked for top-10 in the above example, you also don’t need to include empty results for rank 9 and 10.

For the below three top-k app usage reports, the user must select a single school/app category for filtering. In other words, there is no 'all schools' or 'all app categories' option.

Also, for all three reports below, data is processsed on a daily basis. App usage time to be used for ranking and display is the sum of all the days, it is not necessary to average it.

Top-k most used apps (given a school)[edit]
Given a certain school, start date and end date (both inclusive) as user input, show the top-k apps with most app usage time by students in that school. Display the rank, app name, and app usage time.

Top-k students with most app usage (given an app category)[edit]
Given an app category, start date and end date (both inclusive) as user input, show the top-k students with most app usage time in the specified app category. Display the rank, student name, mac address and app usage time.

Top-k schools with most app usage (given an app category)[edit]
Given an app category, start date and end date (both inclusive) as user input, show the top-k schools with most app usage time in the specified app category. Display the rank, school, and app usage time.

Smartphone Overuse Report (Blue)[edit]
Given a start date and end date (both inclusive), process data on a daily basis to generate personalized reports to allow a user to understand if they are unnecessarily overusing the smartphone. This report is generated based on the logged-in user’s data only. The user can use this quantified information to determine if behavioural changes are necessary.

Whether or not the user is overusing the smartphone is determined by combination of three different metrics: (1) average daily smartphone usage duration, (2) average daily gaming duration, and (3) smartphone access frequency. For (1) and (2), these durations are processed on a daily basis and averaged across the days. For (3), use the definition in the "Understanding the app usage data" section earlier.

The report first needs to calculate and show the above three metrics. Smartphone usage duration is time spent using any apps. Daily gaming duration is time spent using apps in the "Games" app category. Smartphone access frequency is defined earlier.

Also, the report calculates and outputs a combined overuse index based on the following table:

Severe	Moderate	Light
Average daily smartphone usage duration	>= 5 hours	>=3 hours and < 5 hours	< 3 hours
Average daily gaming duration	>= 2 hours	>=1 hours and < 2 hours	< 1 hours
Smartphone access frequency	>= 5	>= 3 and < 5	< 3
The overuse index is set to ‘Overusing’ if one or more metrics fall in ‘Severe’ category.
The index is set to ‘Normal’ only when all three metrics are in ‘Light’ category.
The index is set to ‘ToBeCautious’ for all other cases.
As the final output, report the the overuse index value (i.e., one of {Overusing, Normal, ToBeCautious}) along with both the actual numerical value and category (i.e., one of {Severe, Moderate, Light}) for the three metrics.

Dual Interfaces (Web UI and Web Services) (Blue)[edit]
Your application needs to provide not only web UI (to allow a user to query your SMUA system) but also web services interfaces, i.e., JSON APIs (to allow other machines/third party app to query your SMUA system).

Web UI needs to be easy to use and intuitive. The basic UI requirement is to show the results in nicely formatted tables, etc. Project will be tested using the latest version of Chrome with a display resolution of 1920 x 1080 (1080p FullHD).

Since the resolution is quite high, we expect your team to use appropriately sized fonts (we don't like squinting) and minimise the use of scrollbars.
You will also need to provide JSON APIs that allow all functionalities to be queried programmatically by other machines. Refer to a separate section later for the full JSON API requirements.

Loading Location Data (Green)[edit]
Now, your team is required to enhance SMUA to provide location-based analytics in combination with app usage stats. As a first step to do this, the administrator should be able to bootstrap the SMUA system with location data. Similar to the app usage data, the administrator should also be able to add new location data.

Bootstrap with location data[edit]
The overall bootstrap process is the same as the bootstrap of app usage data. Now, the data file uploaded to bootstrap with location data will include two additional csv files (location-lookup.csv and location.csv) in addition to the three files (demographics.csv, app.csv, app-lookup.csv) used previously. So, there will be two cases for bootstrap where (1) the data file includes the three csv files for the basic bootstrap and (2) the data file includes five csv files with location data. In both cases, all existing data in the database need to be cleared before bootstrapping starts. Assume that there are no other cases (e.g., missing location-lookup.csv), and the header row of the location data is correct with all necessary fields.

The appropriate errors should be reported as necessary. All the common data validations are applied similarly for the location data.

location.csv[edit]
This file provides the location data of user in the SIS building. (More specifically, of the devices connected to SMU WiFi within SIS building).

Note: location.csv can and will contain location updates for many MAC addresses that do not appear in demographics.csv. This is normal and expected and you should still use these "unknown" users location updates in statistics that do not require specific demographics.

Field	Description
timestamp	the time of the location update in the following format: YYYY-MM-DD HH:MM:SS
mac-address	the hashed MAC address indicating the unique id of the traced device (case-insensitive)
location-id	the unique identifier for the location; location-id is not an (x,y) coordinate. We will provide a floor map that shows the mapping between location ids and actual locations on the map
List of validations for location.csv

Field	Description
"invalid location"	if the location-id is not one of the valid location-id in the location-lookup file
"invalid mac address"	if the value is not a SHA-1 hash value (a hexadecimal number, 40 digits long)
"invalid timestamp"	if the date & time is not of the correct format: YYYY-MM-DD HH:MM:SS
"duplicate row"	if there is already an existing record with values: <timestamp>, <mac-address>. The latest row (i.e having the largest row number) will be loaded into the database and the previous row(s) will be discarded with this error message
location-lookup.csv[edit]
This file maps the location ids (e.g., 211, 212) used in location.csv to semantic places (e.g., SIS seminar room 1). For instance, a location id 213 is mapped to a semantic place (SIS seminar_room 2). Multiple location ids can be mapped to the same semantic place: for instance location ids 213, 214, 214 are mapped to the same "SIS seminar_room 2".

Field	Description
location-id	the unique identifier for a location
semantic-place	the name of the semantic place in SIS-building. Should be of format "SMUSISL<level number><specific location>" or "SMUSISB<level number><specific location>", where level number is a single digit positive non-zero integer, and specific location is a string of length >= 1 (case-insensitive)
List of validations for the location-lookup.csv A row is discarded if any of the fields is invalid but all the errors will be returned.

Field	Description
"invalid location id"	if the location-id is not a valid positive non-zero integer value.
“invalid semantic place”	if the semantic place is not in the format specified above.
Upload additional location data[edit]
Similar to app usage data, location data can be added to the application, without removing the existing location data. The new data should then be immediately available for queries. The same format and validations for location.csv are used. Duplicate row handling for location.csv is as outlined for app.csv earlier.


Deletion of location data (Green)[edit]
The app may be required to delete a subset of location data (for a certain user or a certain day) which cause undesirable bias to the analysis. Only the administrator is allowed to delete the data.

The data deletion can be done in two different ways.

Using a location-delete.csv file that includes all the entries to be deleted: This file may be included in the zip file uploaded to bootstrap or upload additional data functionalities, resulting in up to 6 files for bootstrap. You will need to iterate through all the records in the location-delete.csv file, which follows the same format as location.csv. If the record is found in the database, you should delete that record from the database. If not, you can simply move on to the next record without producing an error. At the end, your app should show how many records are valid and actually deleted, and how many records are valid but not found in the database. Subsequent queries after the deletion must return results without including the deleted data.
Some records in the location-delete.csv may have timestamp and mac-address only (with empty location-id). As (timestamp, mac-address) is already unique identifier, the matching record in the database needs to be deleted.
Before starting the deletion, common validations and file-specific validations (same as for location.csv) need to be applied over location-delete.csv.
You can safely assume that there is no duplicate rows in location-delete.csv.
Using a web UI that accepts user input of the deletion condition (user’s MAC address, start date, and end date): All the data of the specified user between the start date and the end date (both inclusive) should be deleted from the database. Again, the subsequent queries need to be performed without including the data deleted.
Smartphone Usage Heatmap (Green)[edit]
A user can see the density of people using smartphones for all semantic places on a specified floor in the SIS building, given a particular date and time; use the location data reported for 15 minutes prior to the specified date and time – For example, if the input is 3PM for September 1st, use the data reported between 2:45PM (inclusive) to 3PM (exclusive) on the date. The crowd density should be shown in a user-friendly way.

The crowd density is an integer between 0 and 5 (both inclusive). It is calculated by counting the number of people using smartphones in each semantic place. Use the following threshold for crowd density:
Density	Number of people using smartphones (for all location_ids in the semantic place)
0	0
1	1 to 3
2	4 to 7
3	8 to 13
4	14 to 20
5	21 and more
Density should be aggregated per semantic place (e.g., a seminar_room1), not per location_id (e.g., 211).
When there exist more than two location updates for the same device during the 15-minute processing window, consider that the user is at the most recent location for the whole duration. (For this report, ignore the earlier specification that users leave the building 5 minutes after their last location update.)
When a user reported app usage at least once during the 15-minute processing window, consider that the user has used smartphones.

Social Activeness Report (Green)[edit]
Given a specific date, process data on a daily basis to show the social activeness of the logged-in user for a specific day. We use online social communication and physical grouping as proxies to monitor social activeness.

Using online social communication activities: The report shows the total usage time of the apps in “Social” category. Also, show the breakdown of individual app usage time as percentages of the total.
Using physical grouping: The report shows the total time the logged-in user spent in the SIS building, and the percentages of that time spent in groups versus time spent alone while in the SIS building.
Users are collocated when they are both in the same semantic place at a particular point in time.
It is considered that the logged-in user spent time in a group when they are collocated with one or more other users for >= 5 minutes continuously. They do not have to be in one semantic place throughout the period, as long as they remain continuously collocated.
Any time that is not spent in groups is considered to be time spent alone.
Note: A user is considered "socially active" only when the user is collocated with the same friend for more than 5 minutes continuously. When the user was collocated with a friend A for 2 minutes only and then collocated with another friend B for 3 minutes only, the user is *not* socially active for the 5-minute duration.
Another example: Assume the user was collocated with a friend A between 3:00PM and 3:06PM (continuously), and with a friend B between 3:03PM and 3:10PM (continuously). In this case, the user is considered socially active from 3:00PM to 3:10PM!
In the following example, where user = 1 is the logged-in user and there are no location updates before or after, the logged-in user spent 360 sec in groups, and 60 sec alone. This is possible as both users changed their semantic place at the exact same moment, so they remained collocated for >= 5 minutes continuously.
t=15:00:00, user = 1, semantic place = A
t=15:00:00, user = 2, semantic place = A
t=15:01:00, user = 1, semantic place = B
t=15:01:00, user = 2, semantic place = B
t=15:02:00, user = 1, semantic place = B
Advanced Smartphone Overuse Report (Red)[edit]
Given a start date and end date (both inclusive), process data on a daily basis to show the smartphone overuse of the logged-in user in more sophisticated ways, by considering the situations of smartphone use. In the basic overuse report, your team simply considered the duration and frequency of smartphone usage. In this advanced report, your team will consider the fact that the overuse is more serious when the user uses non-productive apps during classes, or when they are in a small group.

The logic first identifies the time periods when the user was in classes or was in a small group:

Consider that the user was in a class when the user was located inside the same seminar room for >= one hour continuously. Seminar rooms are semantic places which have names of the format "SMUSISL<level number>SR<specific location>". You may assume that there are no seminar rooms in the B1 floor.
Consider that the user was in a small group when the user was collocated with less than three other users (i.e., 1 or 2) at the same semantic place for >= five minutes continuously. Users are collocated when they are both in the same semantic place at a particular point in time. They do not have to be in one semantic place throughout the period, as long as they remain continuously collocated.
The periods that the user is in classes and is in small groups may overlap.
Then, it identifies the time periods when the user used non-productive apps during the entire specified period. Non-productive apps are defined as apps that are not in "Information" or "Education" app category.

Finally, it identifies the overlaps between non-productive app usage time periods, and the class/small group time periods. (The latter is defined as time periods in which the user is in class and/or in a small group.) This is used to compute the percentage of class/small group time that is spent on non-productive app usage, which determines the overuse index value:

The index value is set to ‘Overusing’ if the user spent more than 15% of class/small-group time on non-productive app usage,
The index value is set to “Normal” if the percentage is less than 5%,
Otherwise, the index value is set to ‘ToBeCautious’.
Output (1) the average daily duration in classes, (2) average daily duration in small groups, (3) average daily non-productive app usage duration, (4) overuse index.

As the periods of class time and small group time may overlap, if non-productive app usage occurs during the overlap, do not double count it. For example:

Assumptions:
specified date period is for one day
user is in class from 11:30:00 (inclusive) to 12:45:00 (exclusive)
user is in small group from 12:20:00 (inclusive) to 13:05:00 (exclusive)
non-productive app usage occurs from 12:25:00 to 12:30:00
Calculations
average daily duration in classes is 4500 sec (not 3000 sec)
average daily duration in small groups is 2700 sec (not 1200 sec)
average daily non-productive app usage duration is 300 sec (not 600 sec)
percentage of class/small group time that is spent on non-productive app usage is 300 / 5700 * 100% = 5.26% = 5% (after rounding)
overuse index value is set to 'ToBeCautious'
Graphical UIs (Heatmap and Chart) (Red)[edit]
Now, your team will need to improve SMUA’s UI using graphical interfaces.

The heatmap needs to be graphically shown on SIS floor plans. See the section titled "Sample Data" for SIS floor plans as well as graphics libraries that can help you display the crowd density (and other features) in nice ways (e.g., overlaying the information on a floor map). For the purposes of display on web UI, assume that the mapping between the semantic places and location_ids is fixed. Also we will not add any new location ids or semantic places on the map. When the JSON APIs are tested, semantic place to location id mapping may change, and there may be new location ids or semantic place.
The basic app usage report and top-k app usage reports need to be graphically presented using charts.
Use of framework (Black)[edit]
Your team will use a web application framework (e.g., Struts, Stripes, Play, etc.) along with a persistence layer framework (Hibernate, Play, etc.) to develop SMUA. Using a framework will involve a learning curve at the beginning, but once you are familiar with it, it will actually save lots of time that would be spent on tedious work, and help you manage a clean and structured application architecture.

Among many features provided by a framework, your team is required to use the MVC template provided by the framework along with properly using a persistence layer. Note that all the team members need to understand how to use the framework.

Fast execution of queries (Black)[edit]
Users would like to have a faster application, which means that the application needs to return query results within a given time. Also, bootstrap of the large dataset needs to be finished in a designated time. Please try to use various techniques (indexing, batching, algorithm optimization, etc) to improve the latency of bootstrap and query processing! We will clarify the time requirements later.

Web Service Requirements[edit]
Overview[edit]
SMUA provides an API using the JSON format. All API responses are an JSON object, and include a 'status' value. The two possible status values are success and error.

Requests use a simple REST-style HTTP GET/POST. The format of a request is as follows:

http://<host>/json/<service>?token=tokenValue&paramA=valueA&paramB=valueB
The request query parameters may vary across different services. For this project, all requests (except for the authenticate service) require the sending of the token obtained via the authenticate service.

Note that as defined in the HTTP specification, in any GET or POST request, the order of parameters in query string or request body is unimportant. Therefore, '?date=2014-03-29&time=12:30:00' and '?time=12:30:00&date=2014-03-29' are equivalent.

JSON Basics[edit]
Below are some clarification about the JSON language. When in doubt, refer to the JSON Specification. If still unsure, test it out with the json checker provided: JSON Checker.

JSON Values[edit]
A JSON values can be a/an

number (integer or floating point). To indicate a floating number, always put a decimal place. For example, 12.0 instead of 12.
string (in double quotes)
Boolean (true or false)
array (in square brackets). array values are ordered.
object (in curly brackets)
null
Note that strings are case-sensitive.

Ordering[edit]
An array is an ordered collection of values.
An object is an unordered set of name/value pairs.
Whitespace[edit]
JSON generally ignores any whitespace around or between syntactic elements (values and punctuation), but not within a string value.
Common Validations for JSON requests[edit]
For all the input fields, you need to check

if the mandatory field is missing
if the field is blank
if the token is invalid
Valid Request:

http://<host>/json/usage-heatmap?token=[tokenValue]&floor=2&date=2014-03-29&time=12:30:00
Invalid request:

http://<host>/json/usage-heatmap?token=HappyHappyJoyJoy&date=&time=
The returned response should be:

{
  "status": "error",
  "messages": [ "blank date", "blank time", "invalid token", "missing floor" ]
}
For every JSON web service (except authenticate), you need to verify that the token is valid: the JWTUtility.verify() method must return a non-null string and not throw any exceptions. Furthermore, for Bootstrap/Upload additional data/Deletion of location data web services, this token must fulfil the above requirement, and also be obtained by the administrator (username=admin). Otherwise, it is considered an "invalid token".

Note:

The error messages are "blank [field]", "invalid [field]" or "missing [field]", where the field name is as specified below in each function.
If there are any common validation errors (missing/blank fields or invalid token), you must return the error and should not perform any other field validity checks, any other logical validations, or any other processing.
All missing/blank field or invalid token errors must be returned.
Sort all common validation error messages in ascending order.
For fields marked "(optional)", it is not necessary to check if they are missing. However, if they are present and blank, then the "blank [field]" error is still triggered as usual.
General Input Definitions[edit]
Dates are validated with the rule "a proper date format(YYYY-MM-DD) and a valid date". The format implies that the date string must be 10 char long and including all leading zeros, like "2015-05-01". Also, dates like "2015-02-29" and "2015-13-32" are invalid.

Times are validated with the rule "a proper time format(HH:MM:SS) and a valid time". The format implies that the time string must be 8 char long and including all leading zeros, like "08:03:05". Also, times like "24:60" are invalid.

Valid years/genders/schools are those as defined in the validation for demographics.csv.

Valid app categories are those as defined in the validation for app-lookup.csv.

Mac address is valid only if it is a SHA-1 hash value (40 digit hexadecimal number) and is found inside demographics.csv.

'order' parameter only allows the values 'year', 'gender' and 'school' separated by a single comma, and each of these values may only appear at most once. For instance, "year,year" and "year,,gender" are invalid.

Note: For all input parameters (except token), you must accept the parameters in a case-insensitive way! For instance, both "m" and "M" must be accepted for gender without error and return the same results.

General Output Definitions[edit]
For all output, the case sensitivity is as defined here:

Name: same case as given in demographics.csv
Gender: capital "M" or "F"
School: all lowercase
MAC Address: all lowercase
appcategory: all lowercase
semantic-place: all uppercase
As JSON strings are case-sensitive, your web services' output must exactly match these rules.

Sorting order for arrays is defined with each function. When strings are specified to be sorted in ascending order, they should be sorted in ascending lexicographic ordering, based on each character's Unicode value.

See also the earlier section, "Display of the results".

Function-Specific Input/Output and Validations[edit]
If there are any function-specific validation errors, you must return the errors without performing any other processing. Function-specific error messages must be returned in the order as defined in the tables, unless otherwise specified in the function.

Authenticate[edit]
Request:

http://<host>/json/authenticate
Request POST Parameters and Possible Errors:

field	description	error message
username	the user's username should match a record in the database	"invalid username/password"
password	the user's password should match this particular user's record	"invalid username/password"
Note that validation for this service is special: if both username and password fail validation, the error message "invalid username/password" is only included once in the response!

Response:

If authentication is successful, a JSON web token is returned:

{
    "status": "success",
    "token": "eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0MDk3MTIxNTMsImlhdCI6MTQwOTcwODU1M30.h66rOPHh992gpEPtErfqBP3Hrfkh_nNxYwPG0gcAuCc"
}
Use the API (updated 8 Oct 2014). You will need the following jar files is203-jwt-v2.jar, json-smart-1.2.jar, nimbus-jose-jwt-2.26.1.jar. The process is as follows:

After checking that the username and password pair is valid, generate a token using the JWTUtility.sign() method. The sharedSecret parameter is a string of length 16 that you choose, and will need to share with the teaching team.
Ensure that your sharedSecret is not easily guessable: otherwise other people will be able to generate their own username=admin token and randomly bootstrap your system while you are testing it!
Bootstrap with app usage & demographics data[edit]
Request:

http://<host>/json/bootstrap
Bootstrapping is done by sending a HTTP multipart/form-data POST request (http://www.faqs.org/rfcs/rfc1867.html) to the server. You can assume that the request is sent with these fields:

Request POST Parameters:

field	description
token	a valid token
bootstrap-file	a zip file
While you may assume that the bootstrap-file is present, can be unzipped, etc., the common validations must still be applied for token: missing token, blank token, invalid token. As usual, if any of these common validations fail, return those error messages and no further processing is required.

You can simulate the above POST parameters by using this HTML snippet:

<form action="http://<host>/json/bootstrap"  method="post" enctype="multipart/form-data">
  File:
  <input type="file" name="bootstrap-file" /><br />
  <input type='text' name='token' value='eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0MDk3MTIxNTMsImlhdCI6MTQwOTcwODU1M30.h66rOPHh992gpEPtErfqBP3Hrfkh_nNxYwPG0gcAuCc' />
  <!-- substitute the above value with a valid token -->
  <input type="submit" value="Bootstrap" />
</form>
Response:

If the bootstrapping is successful, the following response is returned.

{
  "status": "success",
  "num-record-loaded": [
    { "app-lookup.csv": 270 },
    { "app.csv": 22578 },
    { "demographics.csv": 539 }
  ]
}
The num-record-loaded array is sorted by filename (ascending order). num-record-loaded indicates, for each file, the number of records successfully loaded/processed with no errors into the system.

If the bootstrap is unsuccessful, the following response is returned.

{
  "status": "error",
  "num-record-loaded": [
    { "app-lookup.csv": 270 },
    { "app.csv": 22578 },
    { "demographics.csv": 539 }
   ],
  "error": [
    {
      "file": "app-lookup.csv",
      "line": 153,
      "message": ["invalid app id"]
    },
    {
      "file": "app-lookup.csv",
      "line": 155,
      "message": ["blank app-id", "blank app-name", "blank app-category"]
    },
    {
      "file": "app.csv",
      "line": 5,
      "message": ["invalid app", "no matching mac address", "invalid timestamp"]
    },
    {
      "file": "demographics.csv",
      "line": 452,
      "message": ["invalid email"]
    }
  ]
}
Compared to the successful case, an additional error array is included. The error array is sorted by filename (ascending order), then by line number (ascending). For each file, line numbers start from 1 for the header row, and 2 for the first row of data. Within each message array, the messages are ordered as follows:

For missing field validations, follow the left-to-right order of the CSV field list specified for each file.
For other validations, follow the order specified in the file-specific validation lists provided above.
Upload additional app usage & demographics data[edit]
Request:

http://<host>/json/update
Request and response formats are similar to Bootstrap, as defined above, and following the rules specified in the Detailed Logic Specification section.

Basic App Usage Report[edit]
Breakdown by usage time category[edit]
Request:

http://<host>/json/basic-usetime-report?token=[tokenValue]
Request Parameters and Possible Errors:

field	description	error message
startdate	the startdate should be in a proper date format(YYYY-MM-DD) and a valid date. the startdate must be the same or before enddate.	"invalid startdate"
enddate	the enddate should be in a proper date format(YYYY-MM-DD) and a valid date.	"invalid enddate"
Response: If the breakdown is calculated successfully, the following response is returned:

For an example request below,

http://<host>/json/basic-usetime-report?startdate=2015-01-01&enddate=2015-01-03&token=[tokenValue]
an output will look like below:

{
    "status": "success",
    "breakdown": [
        {
            "intense-count": 100,
            "intense-percent": 10
        },
        {
            "normal-count": 700,
            "normal-percent": 70
        },
        {
            "mild-count": 200,
            "mild-percent": 20
        }
    ]
}
The breakdown array is sorted in this order: intense, normal, then mild category data.

Breakdown by usage time category and demographics[edit]
Request:

http://<host>/json/basic-usetime-demographics-report?startdate=[startDate]&enddate=[enddate]&order=[order]&token=[tokenValue]
Request Parameters and Possible Errors:

field	description	error message
startdate	the startdate should be in a proper date format(YYYY-MM-DD) and a valid date. the startdate must be the same or before enddate.	"invalid startdate"
enddate	the enddate should be in a proper date format(YYYY-MM-DD) and a valid date.	"invalid enddate"
order	the order must be a comma-separated list that specify the order of the fields entered (year, gender, school). Only the values year, gender and school are allowed. Each value may only appear at most once.	"invalid order"
Response:

If the breakdown is calculated successfully, the following response is returned:

For an example request below:

http://<host>/json/basic-usetime-demographics-report?startdate=2015-01-01&enddate=2015-01-03&order=year&token=[tokenValue]
An example output will be returned as below:

{
  "status": "success",
  "breakdown": [
    {
      "year": 2011,
      "count": 20,
      "percent": 20,
      "breakdown": [
        {
          "intense-count": 5,
          "intense-percent": 5
        },
        {
          "normal-count": 10,
          "normal-percent": 10
        },
        {
          "mild-count": 5,
          "mild-percent": 5
        }
      ]
    },
    {
      "year": 2012,
      "count": 20,
      "percent": 20,
      "breakdown": [
        {
          "intense-count": 5,
          "intense-percent": 5
        },
        {
          "normal-count": 7,
          "normal-percent": 7
        },
        {
          "mild-count": 8,
          "mild-percent": 8
        }
      ]
    },
    {
      "year": 2013,
      "count": 20,
      "percent": 20,
      "breakdown": [
        {
          "intense-count": 5,
          "intense-percent": 5
        },
        {
          "normal-count": 15,
          "normal-percent": 15
        },
        {
          "mild-count": 0,
          "mild-percent": 0
        }
      ]
    },
    {
      "year": 2014,
      "count": 40,
      "percent": 40,
      "breakdown": [
        {
          "intense-count": 0,
          "intense-percent": 0
        },
        {
          "normal-count": 0,
          "normal-percent": 0
        },
        {
          "mild-count": 40,
          "mild-percent": 40
        }
      ]
    },
    {
      "year": 2015,
      "count": 0,
      "percent": 0,
      "breakdown": [
        {
          "intense-count": 0,
          "intense-percent": 0
        },
        {
          "normal-count": 0,
          "normal-percent": 0
        },
        {
          "mild-count": 0,
          "mild-percent": 0
        }
      ]
    }
  ]
}
For another example request:

http://<host>/json/basic-usetime-report?startdate=2015-01-05&enddate=2015-01-05&order=gender,year&token=[tokenValue]
An example output will be as below:

{
  "status": "success",
  "breakdown": [
    {
      "gender": "F",
      "count": 50,
      "percent": 50,
      "breakdown": [
        {
          "year": 2011,
          "count": 10,
          "percent": 10,
          "breakdown": [
            {
              "intense-count": 5,
              "intense-percent": 5
            },
            {
              "normal-count": 2,
              "normal-percent": 2
            },
            {
              "mild-count": 3,
              "mild-percent": 3
            }
          ]
        },
        {
          "year": 2012,
          "count": 10,
          "percent": 10,
          "breakdown": [
            {
              "intense-count": 0,
              "intense-percent": 0
            },
            {
              "normal-count": 0,
              "normal-percent": 0
            },
            {
              "mild-count": 10,
              "mild-percent": 10
            }
          ]
        },
        {
          "year": 2013,
          "count": 10,
          "percent": 10,
          "breakdown": [
            {
              "intense-count": 1,
              "intense-percent": 1
            },
            {
              "normal-count": 1,
              "normal-percent": 1
            },
            {
              "mild-count": 8,
              "mild-percent": 8
            }
          ]
        },
        {
          "year": 2014,
          "count": 10,
          "percent": 10,
          "breakdown": [
            {
              "intense-count": 2,
              "intense-percent": 2
            },
            {
              "normal-count": 2,
              "normal-percent": 2
            },
            {
              "mild-count": 6,
              "mild-percent": 6
            }
          ]
        },
        {
          "year": 2015,
          "count": 10,
          "percent": 10,
          "breakdown": [
            {
              "intense-count": 0,
              "intense-percent": 0
            },
            {
              "normal-count": 0,
              "normal-percent": 0
            },
            {
              "mild-count": 10,
              "mild-percent": 10
            }
          ]
        }
      ]
    },
    {
      "gender": "M",
      "count": 50,
      "percent": 50,
      "breakdown": [
        {
          "year": 2011,
          "count": 5,
          "percent": 5,
          "breakdown": [
            {
              "intense-count": 0,
              "intense-percent": 0
            },
            {
              "normal-count": 1,
              "normal-percent": 1
            },
            {
              "mild-count": 4,
              "mild-percent": 4
            }
          ]
        },
        {
          "year": 2012,
          "count": 10,
          "percent": 10,
          "breakdown": [
            {
              "intense-count": 0,
              "intense-percent": 0
            },
            {
              "normal-count": 0,
              "normal-percent": 0
            },
            {
              "mild-count": 10,
              "mild-percent": 10
            }
          ]
        },
        {
          "year": 2013,
          "count": 10,
          "percent": 10,
          "breakdown": [
            {
              "intense-count": 1,
              "intense-percent": 1
            },
            {
              "normal-count": 1,
              "normal-percent": 1
            },
            {
              "mild-count": 8,
              "mild-percent": 8
            }
          ]
        },
        {
          "year": 2014,
          "count": 10,
          "percent": 10,
          "breakdown": [
            {
              "intense-count": 2,
              "intense-percent": 2
            },
            {
              "normal-count": 2,
              "normal-percent": 2
            },
            {
              "mild-count": 6,
              "mild-percent": 6
            }
          ]
        },
        {
          "year": 2015,
          "count": 15,
          "percent": 15,
          "breakdown": [
            {
              "intense-count": 0,
              "intense-percent": 0
            },
            {
              "normal-count": 5,
              "normal-percent": 5
            },
            {
              "mild-count": 10,
              "mild-percent": 10
            }
          ]
        }
      ]
    }
  ]
}
The outer breakdown array is sorted in ascending order (year) or ascending order (gender/school). The innermost breakdown array is sorted in this order: intense, normal, then mild category data.

Breakdown by app category[edit]
Request:

http://<host>/json/basic-appcategory-report?startdate=[startdate]&enddate=[enddate]&token=[tokenValue]
Request Parameters and Possible Errors

field	description	error message
startdate	the startdate should be in a proper date format(YYYY-MM-DD) and a valid date. the startdate must be the same or before enddate.	"invalid startdate"
enddate	the enddate should be in a proper date format(YYYY-MM-DD) and a valid date.	"invalid enddate"
Response:

If the breakdown is calculated successfully, the following response is returned:

For an example request:

http://<host>/json/basic-appcategory-report?startdate=2015-01-01&enddate=2015-01-03&token=[tokenValue]
An example output will be as below:

{
  "status": "success",
  "breakdown": [
    {
      "category-name": "books",
      "category-duration": 10,
      "category-percent": 2
    },
    {
      "category-name": "social",
      "category-duration": 100,
      "category-percent": 20
    },
    {
      "category-name": "education",
      "category-duration": 50,
      "category-percent": 10
    },
    ...
  ]
}
The breakdown array is sorted by category name ascending.

Diurnal pattern of app usage time[edit]
Request:

http://<host>/json/basic-diurnalpattern-report?date=[date]&yearfilter=[yearfilter]&genderfilter=[genderfilter]&schoolfilter=[schoolfilter]&token=[tokenValue]
Request Parameters and Possible Errors

field	description	error message
date	the date should be in a proper date format(YYYY-MM-DD) and a valid date.	"invalid date"
yearfilter	the value is not one of valid years or NA, where NA means no filter specified.	"invalid year filter"
genderfilter	the value is not one of valid genders or NA, where NA means no filter specified.	"invalid gender filter"
schoolfilter	the value is not one of valid schools or NA, where NA means no filter specified.	"invalid school filter"
Response:

If the breakdown is calculated successfully, the following response is returned:

For an example request:

http://<host>/json/basic-diurnalpattern-report?date=2015-01-05&yearfilter=2015&genderfilter=NA&schoolfilter=NA&token=[tokenValue]
An example output will be as below:

{
  "status": "success",
  "breakdown": [
    {
      "period": "00:00-01:00",
      "duration": 300
    },
    {
      "period": "01:00-02:00",
      "duration": 60
    },
    {
      "period": "02:00-03:00",
      "duration": 0
    },
    ...
    {
      "period": "23:00-00:00",
      "duration": 0
    }
  ]
}
The breakdown array is sorted by period ascending, i.e. "00:00-01:00" is first and "23:00-00:00" is last.

Top-k App Usage Report[edit]
Top-k most used apps[edit]
Request:

http://<host>/json/top-k-most-used-apps?startdate=[startdate]&enddate=[enddate]&school=[school]&token=[tokenValue]
Request Parameters and Possible Errors:

k (optional)	an integer range from 1 to 10 (both inclusive) with a default value of 3 (i.e., if not specified, k should be 3).	"invalid k"
startdate (required)	the startdate should be in a proper date format(YYYY-MM-DD) and a valid date. the startdate must be the same or before enddate.	"invalid startdate"
enddate (required)	the enddate should be in a proper date format(YYYY-MM-DD) and a valid date.	"invalid enddate"
school (required)	the school should be one of the valid schools.	"invalid school"
Response:

If the top-k most used apps are calculated successfully, the following response is returned:

For an example request:

http://<host>/json/top-k-most-used-apps?token=[tokenValue]&k=3&startdate=2015-09-27&enddate=2015-10-03&school=sis
An example output will be returned as below:

{
  "status": "success",
  "results": [
    {
      "rank": 1,
      "app-name": "Facebook",
      "duration": 70
    },
    {
      "rank": 1,
      "app-name": "WhatsApp",
      "duration": 70
    },
    {
      "rank": 3,
      "app-name": "Chrome",
      "duration": 40
    },
    {
      "rank": 3,
      "app-name": "Telegram",
      "duration": 40
    }
  ]
}
The results array is sorted by rank ascending, app name ascending.

Top-k students with most app usage[edit]
Request:

http://<host>/json/top-k-most-used-students?token=[tokenValue]&startdate=[startdate]&enddate=[enddate]&appcategory=[appcategory]
Request Parameters and Possible Errors:

k (optional)	an integer range from 1 to 10 (both inclusive) with a default value of 3 (i.e., if not specified, k should be 3).	"invalid k"
startdate (required)	the startdate should be in a proper date format(YYYY-MM-DD) and a valid date. the startdate must be the same or before enddate.	"invalid startdate"
enddate (required)	the enddate should be in a proper date format(YYYY-MM-DD) and a valid date.	"invalid enddate"
appcategory (required)	the appcategory should be one of the valid application categories.	"invalid app category"
Response:

If the top-k most used students are calculated successfully, the following response is returned:

For the example request below,

http://<host>/json/top-k-most-used-students?token=[tokenValue]&k=2&startdate=2015-09-27&enddate=2015-09-27&appcategory=social
An example output will be returned as below:

{
  "status": "success",
  "results": [
    {
      "rank": 1,
      "name": "Brandon TAN",
      "mac-adddress": "0bcaef7b08dd8539205383b2918df6e9446746f0",
      "duration": 70
    },
    {
      "rank": 2,
      "name": "Jason TAN",
      "mac-address": "124b2e06a5789138a77e307e607ac57057251bea",
      "duration": 40
    }
  ]
}
The results array is sorted by rank ascending, and student name ascending.

Top-k schools with most app usage[edit]
Request:

http://<host>/json/top-k-most-used-schools?token=[tokenValue]&startdate=[startdate]&enddate=[enddate]&appcategory=[appcategory]
Request Parameters and Possible Errors:

k (optional)	an integer range from 1 to 10 (both inclusive) with a default value of 3 (i.e., if not specified, k should be 3).	"invalid k"
startdate (required)	the startdate should be in a proper date format(YYYY-MM-DD) and a valid date. the startdate must be the same or before enddate.	"invalid startdate"
enddate (required)	the enddate should be in a proper date format(YYYY-MM-DD) and a valid date.	"invalid enddate"
appcategory (required)	the appcategory should be one of the valid application categories.	"invalid app category"
Response: If the top-k most used students are calculated successfully, the following response is returned:

For the example request below:

http://<host>/json/top-k-most-used-schools?token=[tokenValue]&k=2&startdate=2015-09-27&enddate=2015-09-28&appcategory=books
An example output will be returned as below:

{
  "status": "success",
  "results": [
    {
      "rank": 1,
      "school": "sis",
      "duration": 41
    },
    {
      "rank": 2,
      "school": "socsc",
      "duration": 38
    }
  ]
}
The results array is sorted by rank ascending, school ascending.

Smartphone Overuse Report[edit]
Request:

http://<host>/json/overuse-report?token=[tokenValue]&startdate=[startdate]&enddate=[enddate]&macaddress=[macaddress]
Request Parameters and Possible Errors:

startdate	the startdate should be in a proper date format(YYYY-MM-DD) and a valid date. the startdate must be the same or before enddate.	"invalid startdate"
enddate	the enddate should be in a proper date format(YYYY-MM-DD) and a valid date.	"invalid enddate"
macaddress	the mac address. should be a proper mac-address(SHA-1 value), 40 characters long, and is found inside demographics.csv	"invalid macaddress"
Response:

If the overuse report are calculated successfully, the following response is returned:

For example, for the request as below:

http://<host>/json/overuse-report?token=[tokenValue]&startdate=2015-09-27&enddate=2015-10-03&macaddress=0bcaef7b08dd8539205383b2918df6e9446746f0
An example output will be returned as follows:

{
  "status": "success",
  "results": {
    "overuse-index": "Overusing",
    "metrics": [
      {
        "usage-category": "Severe",
        "usage-duration": 57
      },
      {
        "gaming-category": "Moderate",
        "gaming-duration": 17
      },
      {
        "accessfrequency-category": "Moderate",
        "accessfrequency": 4.23
      }
    ]
  }
}
The metrics array is sorted in this order: usage, gaming, then access frequency.

Bootstrap with location data[edit]
Request:

http://<host>/json/location-upload
The expected request and response will be similar to bootstrap.

Deletion of location data[edit]
location-delete.csv[edit]
When location-delete.csv is included in the zip file to location-upload web service, the output should be of this format:

{
  "status": "success",
  "num-record-loaded": [
    { "app-lookup.csv": 270 },
    { "app.csv": 22578 },
    { "demographics.csv": 539 }
  ],
  "num-record-deleted": 529,
  "num-record-not-found": 32
}
Using web service[edit]
It is also possible to delete data using user's MAC address, start date, and end date, similar to the web UI function.

Request:

http://<host>/json/location-delete
Request parameters and possible errors for the Web UI-based deletion:

startdate (required)	the startdate should be in a proper date format(YYYY-MM-DD) and a valid date. the startdate must be the same or before enddate.	"invalid startdate"
enddate (required)	the enddate should be in a proper date format(YYYY-MM-DD) and a valid date.	"invalid enddate"
macaddress (required)	the mac address of the logged-in user. should be a proper mac-address(SHA-1 value), 40 characters long, and is found inside demographics.csv	"invalid macaddress"
For the example request below:

http://<host>/json/location-delete?startdate=2015-01-01&enddate=2015-01-03&macaddress=0402776b27cd132d65d97f567af6ad12e455f36d&token=[tokenValue]
When successful with deletion, output will be as follows:

{  
   "status":"success",
   "num-record-deleted":2,
   "rows-deleted":[  
      {  		
         "location-id":1010100006,
         "mac-address":"0402776b27cd132d65d97f567af6ad12e455f36d",
         "timestamp":"2015-04-06 15:04:00"
      },
      {  
         "location-id":1010100006,
         "mac-address":"0402776b27cd132d65d97f567af6ad12e455f36d",
         "timestamp":"2015-04-06 15:08:00"
      }
   ],
   "num-record-not-found":1,
   "rows-not-found":[  
      {  		
         "location-id":1010100007,
         "mac-address":"0402776b27cd132d65d97f567af6ad12e455f36d",
         "timestamp":"2015-04-06 15:14:00"
      }
   ]
}
The output will be sorted by timestamp ascending followed by location-id ascending.

Smartphone Usage Heatmap[edit]
Request:

http://<host>/json/usage-heatmap?token=[tokenValue]&floor=[floor]&date=[date]&time=[time]
Request Parameters and Possible Errors:

field	description	error message
floor	the floor should be a number between 0 (inclusive) to 5 (inclusive). 0 means basement.	"invalid floor"
date	the date should be in a proper date format(YYYY-MM-DD) and a valid date.	"invalid date"
time	the time is should be in a proper time format(HH:MM:SS) and a valid time.	"invalid time"
Response:

If the heatmap is calculated successfully, the following response is returned:

For example, for the request below:

http://<host>/json/usage-heatmap?token=[tokenValue]&floor=2&date=2014-03-29&time=12:30:00
An example output will be returned as follows:

{
  "status": "success",
  "heatmap": [
    {
      "semantic-place": "SMUSISL2LOBBY",
      "num-people-using-phone": 10,
      "crowd-density": 3
    },
    {
      "semantic-place": "SMUSISL2SR2-1",
      "num-people-using-phone": 1,
      "crowd-density": 1
    },
    {
      "semantic-place": "SMUSISL2SR2-2",
      "num-people-using-phone": 8,
      "crowd-density": 2
    },
    {
      "semantic-place": "SMUSISL2SR2-3",
      "num-people-using-phone": 14,
      "crowd-density": 4
    },
    {
      "semantic-place": "SMUSISL2SR2-4",
      "num-people-using-phone": 0,
      "crowd-density": 0
    },
    {
      "semantic-places": "SMUSISL2STUDYAREA1",
      "num-people-using-phone": 7,
      "crowd-density": 2
    },
    {
      "semantic-place": "SMUSISL2STUDYAREA2",
      "num-people-using-phone": 21,
      "crowd-density": 5
    }
  ]
}
The heatmap array is sorted by semantic-place ascending.

Social Activeness Report[edit]
Request:

http://<host>/json/social-activeness-report?token=[tokenValue]&date=[date]&macaddress=[macaddress]
Request Parameters and Possible Errors:

date	the date should be in a proper date format(YYYY-MM-DD) and a valid date.	"invalid date"
macaddress	the mac address of the logged-in user. should be a proper mac-address(SHA-1 value), 40 characters long, and is found inside demographics.csv	"invalid macaddress"
Response:

If the social activeness report are calculated successfully, the following response is returned:

For example, for the request as below:

http://<host>/json/social-activeness-report?token=[tokenValue]&date=2015-09-27&macaddress=0bcaef7b08dd8539205383b2918df6e9446746f0
An example output will be returned as follows:

{
  "status": "success",
  "results": {
    "total-social-app-usage-duration": 310,
    "individual-social-app-usage": [
      {
        "app-name": "FaceBook",
        "percent": 20
      },
      {
        "app-name": "Twitter",
        "percent": 10
      },
      {
        "app-name": "WhatsApp",
        "percent": 70
      }
    ],
    "total-time-spent-in-sis": 500,
    "group-percent": 60,
    "solo-percent": 40
  }
}
The individual-socialapp-usetime array is sorted by appname ascending.

Advanced Smartphone Overuse Report[edit]
Request:

http://<host>/json/advanced-overuse-report?token=[tokenValue]&startdate=[startdate]&enddate=[enddate]&macaddress=[macaddress]
Request Parameters and Possible Errors:

startdate	the date should be in a proper date format (YYYY-MM-DD) and a valid date. the startdate must be the same or before enddate.	"invalid startdate"
enddate	the date should be in a proper date format (YYYY-MM-DD) and a valid date.	"invalid enddate"
macaddress	the mac address of the logged-in user. should be a proper mac-address(SHA-1 value), 40 characters long, and is found inside demographics.csv	"invalid macaddress"
Response:

If the advanced overuse report is calculated successfully, the following response is returned:

For example, for the request as below:

http://<host>/json/advanced-overuse-report?token=[tokenValue]&startdate=2015-09-27&enddate=2015-10-03&macaddress=0bcaef7b08dd8539205383b2918df6e9446746f0
An example output will be returned as follows:

{
  "status": "success",
  "results": {
    "overuse-index": "Overusing",
    "total-class-duration": 60,
    "total-small-group-duration": 30,
    "non-productive-app-duration": 15
  }
}
Changes To Project Requirements (OH NO!!!)[edit]
Dear Developers,

One of our SMU users, the Center for Responsibility & Accounting Practices, has requested for the following CHANGES to the project specification. After much deliberation, we have agreed to these changes and they are now part of the official project requirements.

Note: All changes are part of the final project requirements and WILL BE tested during the upcoming UAT and after your final submission.

The changes are:

Change to demographics.csv & Breakdown by usage time category and demographics Report[edit]
A new column, called CCA, will be added to demographics.csv. This column can take any string value of up to length 63. You need to allow users to also sort by CCA in the breakdown by usage time category and demographics report (i.e., sort by year, gender, school, and CCA).

For validation of CCA column, you should report a “cca record too long” error if the length is > 63.

Note: this change also applies to the JSON UI. You need to handle an extra CCA column and an extra input option to the breakdown by usage time category and demographics web service's order field called “cca”. The output for CCA data (with the % values sorted according to the requirements etc.) in the JSON UI should have a label of “cca”. The JSON UI should return the same errors as stated above. Valid CCAs for input are CCAs that are found inside demographics.csv.

Handling of columns in the bootstrap files[edit]
Our users have let us know that ordering the bootstrap files with a pre-determined fixed order is quite hard to do (e.g. column 1 in demographics.csv is always MAC-ADDRESS while column 2 is always NAME). Hence, moving forward, the ordering of the bootstrap files will be determined by the value of the header column.

For example, in demographics.csv, the column with the header value of “cca” is the column with all the CCA data.

The header values that we will use are (you should not assume any specific case but you can assume the spelling will be the same. You should also eliminate any extra spaces before or after the header value).

demographics.csv: mac-address, name, password, gender, email, cca
app-lookup.csv: app-id, app-name, app-category
app.csv: timestamp, mac-address, app-id
location.csv: timestamp, mac-address, location-id
location-lookup.csv: location-id, semantic-place
Note: You can assume that all the csv files will have all the required columns (for that csv file as stated above) specified (in some order) once and only once. In addition, this change to the ordering of the CSV files also applies to the JSON UI.

Performance Requirements[edit]
The clients have all converged on the following performance requirements for the bootstrap

Suggested team scope:

Blue: <= 40s to successfully bootstrap data-v2.zip (excluding location data)

Cyan: <= 2 min 30s to successfully bootstrap data-v2.zip

White: <= 1 min 40s to successfully bootstrap data-v2.zip

Black: <= 1 min 20s to successfully bootstrap data-v2.zip and you must also bootstrap data-v3.zip in under 5 m 30 s

Hint: http://stackoverflow.com/questions/6984299/jsp-timingout-when-doing-long-job

Location delete[edit]
For the location delete functionality (both JSON and web), it is now possible to delete data by specify a combination of the following:
User's MAC address
start date and time (previously start date only)
end date and time (previously end date only)
Location ID 
Semantic Place

The start date/time and end date/time are both inclusive.

Note that only startdate parameter is mandatory. The rest of the parameters are optional. If more than one parameters are specified, all conditions must be satisfied for the location record to be deleted.

Request:

http://<host>/json/location-delete
Request parameters and possible errors for the Web UI-based deletion:

startdate (mandatory)	the start date and time should be in a proper date format(YYYY-MM-DD) and a valid date. the startdate must be the same or before enddate.	"invalid startdate"
starttime (optional)	the end date and time should be in a proper date format(HH:MM:SS) and a valid time. the startdate & start time must be before enddate and endtime. If starttime is not specified, assume "00:00:00".	"invalid starttime"
enddate (optional)	the end date and time should be in a proper date format(YYYY-MM-DD) and a valid date. If enddate is not specified, assume same as start date.	"invalid enddate"
endtime (optional)	the end date and time should be in a proper time format(HH:MM:SS) and a valid time. the endtime must be accompanied by the enddate parameter. If endtime is not specified, assume "23:59:59"	"invalid endtime"
macaddress (optional)	the mac address. should be a proper mac-address(SHA-1 value), 40 characters long, and is found inside demographics.csv	"invalid macaddress"
location-id (optional)	the unique identifier for the location; location-id is not an (x,y) coordinate. If semantic place is provided, this must be one of the location-id associated with that semantic-place.	“invalid location-id”
semantic-place (optional)	the name of the semantic place in SIS-building. Should be of format "SMUSISL<level number><specific location>" or "SMUSISB<level number><specific location>", where level number is a single digit positive non-zero integer, and specific location is a string of length >= 1 (case-insensitive)	“invalid semantic place”
For the example request below:

http://<host>/json/location-delete?startdate=2015-01-01&enddate=2015-01-03&macaddress=0402776b27cd132d65d97f567af6ad12e455f36d&token=[tokenValue]
This request basically means that you need to delete all location records that is between 2015-01-01 00:00:00 hrs(inclusive) and 2015-01-03 23:59:59 hrs (inclusive) and with mac address value "0402776b27cd132d65d97f567af6ad12e455f36d".

When successful with deletion, output will be as follows:

{  
   "status":"success",
   "num-record-deleted":2,
   "rows-deleted":[  
      {  		
         "location-id":1010100006,
         "mac-address":"0402776b27cd132d65d97f567af6ad12e455f36d",
         "timestamp":"2015-04-06 15:04:00"
      },
      {  
         "location-id":1010100006,
         "mac-address":"0402776b27cd132d65d97f567af6ad12e455f36d",
         "timestamp":"2015-04-06 15:08:00"
      }
   ]
}
The output will be sorted by timestamp ascending, location-id ascending followed by mac-address ascending.

Other Tips[edit]
Using Libraries and External Code[edit]
You are welcome to use open source code libraries where it makes sense. But you must make it clear what you have used and why. When in doubt, check with your project supervisor.
Some libraries that you might find useful are
OpenCSV (http://opencsv.sourceforge.net/): For easy importing of CSV files
UploadBean (http://www.javazoom.net/jzservlets/servlets.html): For easy uploading of zip files to the deployment server
D3 (http://dciarletta.github.io/d3-floorplan/): For heat map
NVD3 (http://nvd3.org): Re-usable charts for D3
Sample Data[edit]
These are Google Drive links, login with your SMU Google Account! Requests for access are automatically filtered to junk mail.

data-v1.zip
This dataset is 3 hours worth of data. Your team may want to start with a small subset of data to facilitate testing of your application.
data-v2.zip
Same 3 hours of data in v1, except with the fixed newline inside the quoted app-name in app-lookup.csv.
data-v3.zip
24 hours of data. You should find a way to reduce the data set size instead of spending hours trying to bootstrap this (e.g. select several hours, or select 10% of updates every hour).
data-v4.zip
3 hours of data. More overlap between app usage and location data.
data-v5.zip
24 hours of data. More overlap between app usage and location data.
data-v6.zip
5 days of data. Note: 2.8 million rows of location data. You should not try to load so much data!!
SIS floor plans including location IDs
Note: If you want to properly test your application's logic, you should be constructing your own test data set based on your test cases. This ensures that you will test all the edge cases/boundary conditions in your logic. Don't expect the sample data set, which is drawn from real data, to trigger all those edges.

Piracy[edit]
Use only licensed software
Don’t upload non-project related materials or materials that you do not own the copyrights for to your subversion repository
Presentation Guidelines[edit]
You need to make sure your slides are consistent, even if they are prepared by various members of the team.
Test it on a seminar room projector (and even better the projectors of the room your presentation is going to be in). Certain colour combinations are bad for contrast. For example, white fonts on light blue background. Certain colours (such as yellow) might also appear differently when projected.
Use legible fonts. Some teams used font sizes 14 or below. These sizes are really meant to be read off your laptop screen -- they are incredibly small when projected. Please make sure of the entire slide as well. You don't need to leave lots of white space on it. Use the space to make things larger and more legible.
For all presentations, our guideline is simple. We will not grade (i.e., you get 0 for that part) anything we cannot read on the projector screen. We will also be sitting at the back of the classroom.
Note: we will also not provide any additional presentation time. We will not grade any portion that has not been presented after your allocated time has expired.
Do not show raw data and/or your Git and/or PPlog portal, excel, word, or other project documents. Some teams even go to the extent of pasting excel or project screen shots (which are stretched out of proportion and completely unreadable). You have to summarize your raw data into presentable forms that we can understand easily. Graphs, figures, and animations work really well for this (as long as the presentation points required for that presentation are followed properly).
Please try to present the required items in the order that they are specified in the milestone requirements section above. For example, if the PM review asks you to present your schedule and then your metrics, please do it in that order.
The PM is responsible for ensuring a well-run presentation -- i.e., the slides are well done and the presentation has been practiced. We expect the PM to be able to answer any questions related to the slides shown during the presentation. However, we can ask any team member specific questions (on any project related topic including coding, and project management) if we feel it is necessary.
GIT[edit]
You have two GIT repositories created for you:

http://green.smu.edu.sg/is203-scratch/is203-scratch_gXtY
This repository is for you to "play around" and learn how to use GIT. It will be removed after 20 Sep.
http://green.smu.edu.sg/is203/is203_gXtY
This repository is the actual repository for you to place your project artifacts. This is the only official repository for SE. All artifacts produced for the course needs to be in this repository. Any submission on any other unofficial repositories will not be considered. You will need to have a standard directory structure (as stated below). These are the necessary directories; you can have more sub-folders if you choose to.
Make sure to have the following directory structure. Otherwise, we might not find the right materials to mark even though you have properly committed on time.

|- documents        // all other documentations
|- metrics
  |- sm.docx (or xlxs) (for feature boxing teams) *OR* tm.docx (or xlxs) (for time boxing teams)
  |- bm.docx (or xlxs)
  |- ppm.docx (or xlxs) // optional
|- presentations    // all presentation slides must be stored here
|- testing          // test plan, test cases, test results
|- minutes
  |- internal
  |- supervisor
|-app               // your app related sources & files
  |--javadocs
  |--sql
  |--src
  |--web
    |--WEB-INF
      |--lib

<Git repo>/app/sql/ contains

SQL scripts to create your database objects - tables, indices, views, stored procedures, etc. To export the SQL script from phMyAdmin:
Pre-requisite: the tables have been created in your MySQL.
Go to phpMyAdmin.
Select the database to export.
Go to tab "Export".
Select "Custom - ..." for "Export Method".
Under "Format-specific options:", select radio button "structure".
Under "Object creation options", check "Add DROP TABLE / VIEW / PROCEDURE / FUNCTION / EVENT statement".
Click button "Go".
A file named "<database name>.sql" is downloaded to your computer where <database name> is the name of the database exported. This is the SQL script required.
SQL scripts to insert mandatory data to database tables before the application can work. E.g. POSTAL_CODE table needs to have postal codes, a USER_LOGIN table needs a default account to login, etc. To export the SQL script from phMyAdmin:
Pre-requisite: the tables have been inserted with the mandatory data.
Go to phpMyAdmin.
Select the database to export.
Go to tab "Export".
Select "Custom - ..." for "Export Method".
Under "Format-specific options:", select radio button "data".
Click button "Go".
A file named "<table name>.sql" is downloaded to your computer where <table name> is the name of the database exported. This is the SQL script required.

Project Guidelines & Feedback from PM Review Presentation[edit]
Use of SE tools (PPLog, Git)
You can edit your tasks during iteration if you have a valid reason.
Input your schedule all the way to the last milestone (final presentation) of your project.
shared learning
use of all classes/libraries/frameworks (able to instantiate classes/frameworks, use the methods and the return values). For frameworks, you would need to know how to set it up as well as to edit the configuration files (or annotation used).
data flow in your application (how is the data retrieved, stored and processed)
For each functionality built, you need to know
what is a valid input.
what is a valid output.
how to transform the valid input into a valid output. You do not need to know the code level but know the steps that needs to be taken to process the inputs.
How to include CSS & javascript codes/library/framework in your project and the purpose of using it. If given a piece of HTML from your project, you should be able to explain how a particular tag/code affects the final display.
the above applied to the functions that you did not code. You should know implementation details for the codes you have written.
Work allocation: fair distribution of programming work in two aspects
complexity
Everyone should code on at least one feature that involves substantial logic.
No one should code only the DAOs (or the JSPs).
No one should specialize only on testing/deployment/debugging tasks.
time
Everyone should have a fair distribution of non-programming hours.
Everyone should have a fair distribution of programming hours. Between the highest and lowest, it should not deviate more than 10% of the average programming hours. Any exceptions should be cleared by your supervisor.
Everyone should have about the same hours for different work tasks (coding versus testing/deployment/debugging) across the semester.
During week 8, if your PM does not code, his/her time might be far behind of the team average. Your team may end up with uneven distribution of pair programming hours. In fact, it is okay for the PM to code in any iteration as long as pair programming rules are observed.
team members are going overseas. Same issue as (c).
Schedule
all tasks should be planned (final presentations)
Plan all pair programming sessions just right the start of the iteration (before you click start)
non-programming tasks should be assigned to the in-charge and not all members
all tasks should consider resource dependencies. For example, for a 5-man team, you can’t have more than 2 programming tasks that start on the same date
show a proper critical path (for the current iteration) for the next supervisor meeting at week 9
Presentation-related (repeating again!)
Use 4:3 aspect ratio (instead of 16:9/16:10)
Use 1024 x 768 (our projectors only support this resolution)
Too small fonts
Poor contrast (white on cyan/yellow)
Screenshots (of your metrics etc). It is even worse when you stretch them unproportionally
Taking too little / too much time
Use your time wisely to convey your message. There is really no need to rush through the slides and end up with 5/6 minutes left. On the other hand, do not elaborate on unnecessary stuff (like explaining metric mitigation plans that were given you) and ended up going overtime.
Schedule metrics
Measure using days (NOT hours) on a per iteration basis
It is the duration you take to finish the tasks on the critical path (not the total days you took for all tasks)
Bug metric
Bug metric != bug log.
Bug log is the list of bugs identified
Bug metric is the score you collect at the end of the iteration
Bug metric is the total score of all bugs entered in your bug log for that iteration, after doing the testing usually near the end of the iteration. So, there should really be only one score for each iteration. So, if you have 6 iterations, you will have 6 numbers one for each of your iteration.
Any bugs found in “Integrating & testing with earlier functionalities” should be logged
Regression testing should be done for all iterations on Openshift. You need to go through the test cases from the previous iterations. Evidence of regression testing needs to be inside your testing folder Git.
Git
Supervisor meeting slides should be uploaded to Git also
Questions[edit]
All questions should be posted on LION, tagged with IS203.
Do not email the instructors unless absolutely necessary.
Navigation menu
Shtang.2014TalkPreferencesWatchlistContributionsLog outPageDiscussionReadEditView historyWatch

Search
Go
Tooling
Project
PP Log
FAQ
Tools
What links here
Related changes
Upload file
Special pages
Printable version
Permanent link
Page information
This page was last modified on 15 November 2015, at 17:24.
This page has been accessed 34,670 times.
Privacy policyAbout Software EngineeringDisclaimersPowered by MediaWiki