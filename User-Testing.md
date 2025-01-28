# Testing Protocol

For testing ChaosPass we decided on a task based user-testing approach were we time and observe our users, as well as relying on post task SEQ´s and a short interview at the end. With the feedback that we gather as well as the task - times and observations we will try to improve the usability of our application.



The testing will be done as followed:
The intervieweer leads the user through the tasks, while the observer takes notes and times the user. After each task the interviewer asks the user to answer the SEQ and if the user had any problems/concerns/comments while completing the task, then th next task will be started. After all tasks are complete the interviewer asks our three questions for the interview.

# Hypothesis/Questions

* How easily can users create, edit, and delete entries in the app?
* Do users notice and utilize advanced features, such as the password generator or clipboard copy?
* Are users overwhelmed by the app's interface or the number of steps required for tasks?
* How do users react to Chaos Mode features? Are they engaging or frustrating?
* Are there design elements or interactions that users find unclear or unintuitive?


# Methods of Data Collection
* think-aloud method: Think-aloud data reveals the user's thought process
and perceptions, helping identify misunderstandings or confusion about
specific features.
* time: Time data will be used to measure the efficiency of Spotify’s interface.
Shorter times suggest an intuitive, user-friendly design, while longer times
indicate potential usability issues.
* interview:  Interview data offers insights into users' overall impressions and
satisfaction with Spotify’s features.
* SEQ:  SEQ data provides immediate feedback that can show how easy
users found the task to be.
* observation:  Observational data adds context to user interactions,
providing insights into hesitations, frustrations, or ease of use.

# Tasks
These are our tasks for the user testing. Each of the tasks will be done in the normal mode and then also in the ChaosMode.

## Task 1:
Create a new entry containing the following entries:
* Your favourite platform
* Your Username
* Create either a self-made password or a generated password
* Save the entry


## Task 2:

Please complete the following tasks:
* Open your newly created entry and change the information
* Save the entry
* (only in normal mode: Copy the password to the clip board)

## Task 3:
Please complete the following tasks
* Create another entry with the same steps as in Task 1 (only in normal mode: but paste the saved password and save the entry)
* Search for one of your two entries in the search bar
* (Only in ChaosMode: Try to) Delete one of the entries

# Interview Questions


* Can you describe your experience navigating through the app? Were there any features or sections that you found difficult to use or understand?
* Which feature of the app did you find the most interesting, and why? Is there a feature you wish worked differently?
* How did using the app make you feel? Were there moments where you felt frustrated, satisfied, or surprised?


# Demographics

We had 9 participants, 5 of which were in person and four over the online form. The participants were between 20 and 36 years old, with an average age of  23. Of our 5 in-person users 4 were male, 1 was female. All of the online form respondents were male. Due to the differences in the testing procedures, eg. no timing or observing for online respondents, we decided to evaluate the groups seperately. 


# Qualitative Data Analysis - In-Person Testing
## User 1
* > Upon testing ChaosPass the User was slightly annyoed that in the edit view, the all the text fields looked clickable/ editable.
* > Therefore we made a slight change, by making it possible to save the username to the clipboard as well as making the input fields look more neutral.
* > The ChaosMode was, as intended, a very frustrating but also a fun feature, that the user enjoyed.
* > This User was especially annoyed of the non existing possibility to delete entries in the ChaosMode.

## User 2
* > User 2 thought, that the normal mode of the application was very understandable and easy to handle.
* > However, the user found the search bar not so clear, since his first interaction was to search for an entry, instead of creating one. 
* > To change this issue, we changed the text in the search bar from "Search by Site Name" to "Search Entry by Site Name", in order to make it more clear what the user is supposed to use the search bar for. 
* > In ChaosMode the user did not find any satisfaction but a lot of anger and surprises (In a good way).

## User 3
* > The third user did not have any problem with editing his entry, but thought that the "save to clipboard" feature was not so easy to find.
* > To solve that problem, we added a clipboard icon to show the user, that he can click the icon, in order to save the password/ user to the clipboard. We also made it more clear to the user, that it is possible to only swipe the entry to the right by adding a small but visible text that says "Swipe right to copy the password >>>".
* > The user also mentioned, that the add button might be too small, since he also searched for something in the search bar, therefore we made the add button more visible. 
* > The same as the first and second user, the third user was also frustrated and amazed by the ChaosMode.

## User 4
* > User 4 appreciated the simpleness of the app.
* > Regarding the ChaosMode, the user appreciated the fact, that being a "rebel" and do the exact opposite of what the application wants you to do, gives you a good advantage in using the ChaosMode.
* > The Minigames are a nice way to gamify a "boring" password manager. 

## User 5
* > The fifth user had no problems in navigating through the app. Even if she firstly clicked on the wrong buttons, she quickly adapted and chose the right procedures.
* >  She thought of the design that it was straightforward and easy to understand
* > During the ChaosMode there were some overwhelming moments for the user but in the end she described it as a satisfaction upon completing the minigames, in order to get to the password.

# Quantitative Data Analysis - In-Person Testing

## SEQ Scores and Time
For the in person testing we had the opportunity to time the participants and use the Task Completion Times for our research. 
We used the average times and scores for these graphs, to affirm our assumption that the ChaosMode would receive lower SEQ scores and it would take users longer to complete the tasks. 

![RplotTCT](https://github.com/user-attachments/assets/223a517b-d2e0-42fe-aa66-2b5e46d4ae94)

![Average SEQ Scores CN](https://github.com/user-attachments/assets/ca7879d9-8510-473b-8de7-01a5eab4d5ce)

For us, these results were expected and the feedback of users was needed to set the results into context, since under normal circumstances lower scores and longer times would point to areas where ease of use could be improved. But the feedback we got from the participants was mostly positive. 
Therefore we could confirm that the ChaosMode was challenging but not frustrating to a degree that was offputting for users. 

# User Feedback - Online Form

We also had the chance to add our working .apk to the spreadsheet provided by the lecturer, for the portuguese students to test. We got feedback from them on our google form, where we asked them to perform the same tasks as for the in-person testing as well as answer the interview questions. 
We had 4 people who tested our application and then gave feedback over our google form. 

We once again compared the SEQ Score for both of the modes. The average score over all three tasks for the normal mode tasks was 4,3 and for the ChaosMode tasks 2,1. So it seems for the users the first batch of tasks was actually easier, which could be explained by the fact that all of them were tried consecutevly, meaning the user had more experience with the layout of the application the second time arround. In the Feedback section we got helpful information about how we yould improve the application further. 
One of the users mentioned, that nowhere in the app it is written how the application works (e.g. where is the data stored?),so he does not feel like this application is secure enough for passwords. We also got asked what the icon in the top corners is for. 

To account for both of these we decided to add an information field when clicking the top icon to get more information about our application and account for the issue with the unclickable icon. 