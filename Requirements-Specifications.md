## Task Basics
#### US 01.01.01: As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested. US 01.01.02: As a task requester, I want the maximum length of the task title to be at least 30 characters. US 01.01.03: As a task requester, I want the maximum length of the task description to be at least 300 characters.

Use Case 1: Add Task

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester | 
| **Goal**   | Add a task to list of tasks |   
| **Trigger** | Task requester would like to post a task they would like done by task providers |  
| **Pre-Condition** | Task requester can provide a title (max. 30 characters) and description (max. 300 characters) for the specific task |  
| **Post-Condition**| Task is added to user's list of tasks  | 
| **Basic Flow** | <ol><li>User indicates they would like to add a new task. </li><li>System prompts for task title and brief description.</li><li>User enters the task details and confirms the posting.</li><li>System adds the new task to user's list of tasks.</li></ol>|
| **Exceptions** | &nbsp; &nbsp; 3. User does not fill out a title or description <br> &nbsp; &nbsp; &nbsp; &nbsp; 3.1 System indicates the error and prompts the user again. <br> &nbsp; &nbsp; &nbsp; &nbsp; 3.2 User enters the task details and confirms.<br> &nbsp; &nbsp; &nbsp; &nbsp; 3.3 System adds the new task. <br> &nbsp; &nbsp; 4. System is unable to add task. <br> &nbsp; &nbsp; &nbsp; &nbsp; 4.1 System presents an error to the user. |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | |  


#### US 01.02.01: As a task requester, I want to view a list of my tasks, with their titles and statuses.

Use Case 2: View Task List

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester| 
| **Goal**   | Display the list of tasks posted by the user to the user |   
| **Trigger** | Task requester would like to view their own task list  |  
| **Pre-Condition** | Task requester has tasks posted |  
| **Post-Condition**| System displays a list of the user's tasks with their titles and statuses | 
| **Basic Flow** |<ol><li>User indicates they would like to view a list of their tasks.</li><li>System fetches information from database.</li><li>System displays a list of the user's task postings with their titles and statuses.</li></ol>| 
| **Exceptions** | &nbsp; &nbsp; 3. User has no task postings. <br> &nbsp; &nbsp; &nbsp; &nbsp; 3.1 No tasks are displayed.|    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 01.03.01: As a task requester, I want to edit the details for any one of my tasks.

Use Case 3: Edit Task

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester| 
| **Goal**   | Modify the details of a specific task |   
| **Trigger** | Task requester would like to modify a task detail |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 01.04.01: As a task requester, I want to delete a task of mine.

Use Case 4: Delete Task

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester| 
| **Goal**   | Remove a task from the task list |   
| **Trigger** | Task requester would like to delete a task |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

## Task Details

#### US 02.01.01: As a task requester or provider, I want to view all the details for a given task, including its title, description, status, and lowest bid so far (if any).

Use Case 5: View Task Details

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester | 
| **Goal**   | Display the details of a single task to the user |   
| **Trigger** | User would like to view the details of a specific task |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 02.02.01: As a task requester or provider, I want a task to have a status to be one of: requested, bidded, assigned, or done.

Use Case 6: Task Status

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | User (Task Requester or Provider) | 
| **Goal**   | Tasks will indicate their status based on completion progress |   
| **Trigger** | Task requester creates a new task |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

## User Profile

#### US 03.01.01: As a user, I want a profile with a unique username and my contact information.

Use Case 7: Unique Profile

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | User | 
| **Goal**   | Each user will have a unique profile |   
| **Trigger** | User creates an account for the app |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 03.02.01: As a user, I want to edit the contact information in my profile.

Use Case 8: Edit Profile

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | User | 
| **Goal**   | Modify the information in user’s profile |   
| **Trigger** | User would like to modify the contact information in their profile |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 03.03.01: As a user, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.

Use Case 9: View Profile

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | User | 
| **Goal**   | Display another user’s contact information to the user |   
| **Trigger** | User would like to view another user’s profile |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

## Searching

#### US 04.01.01: As a task provider, I want to specify a set of keywords, and search for all tasks, with status: requested or bidded, whose description contains all the keywords.

Use Case 10: SearchTasks

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Provider | 
| **Goal**   | Provide a list of tasks relevant to the keywords entered by the task provider |   
| **Trigger** | Task provider clicks the search button |  
| **Pre-Condition** | None |  
| **Post-Condition**| On click, all relevant tasks are displayed to the task provider that have status requested or bidded | 
| **Basic Flow** | <ol><li>Task provider enters keywords into search bar.</li><li>Task provider clicks the search button.</li><li>System searches through all tasks creating a returnable list of relevant tasks that have status requested or bidded.</li><li>System displays this list of tasks to the user, displaying the tasks in a readable format.</li></ol>|
| **Exceptions** | &nbsp; &nbsp; 1. User leaves the search field empty. <br> &nbsp; &nbsp; &nbsp; &nbsp; 1.1 System displays all tasks in a determined order. <br> &nbsp; &nbsp; 2. Keywords provided return no relevant tasks. <br> &nbsp; &nbsp; &nbsp; &nbsp; 2.1 System displays "no results found" on the search result page. |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | |

#### US 04.02.01: As a task provider, I want search results to show each task with its task requester username, title, status, lowest bid so far (if any).

Use Case 11: SearchResultInfo

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Provider | 
| **Goal**   | Task search results display information for each result, including username, title, status, and lowest bid (if any) |   
| **Trigger** | Task provider clicked the search button |  
| **Pre-Condition** | The keywords return a non-empty list of results, username, title, status are not empty for a task |  
| **Post-Condition**| On click, all specified information is displayed for each search result in the list of all results. | 
| **Basic Flow** | <ol><li>Task provider enters keywords into search bar.</li><li>Task provider clicks the search button.</li><li>System searches through all tasks creating a returnable list of relevant tasks that have status requested or bidded.</li><li>System displays this list of tasks to the user, displaying the tasks in a readable format.</li><li>System displays the specified information on the search result page</li></ol>|
| **Exceptions** | N/A |    
| **Includes** | |  
| **Extends** | SearchTasks |  
| **Related Artifacts** | |

## Task Bidding

#### US 05.01.01: As a task provider, I want to make a bid on a given task with status: requested or bidded, using a monetary amount.

Use Case 12: MakeABid

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Provider | 
| **Goal**   | Make a bid on a given task and update the server data |   
| **Trigger** | Task provider clicks 'Make Bid' on a given task |  
| **Pre-Condition** | Task provider has selected a task that has status, requested or bidded |  
| **Post-Condition**| On click, the bid is made and the screen is updated to reflect the new bid. | 
| **Basic Flow** | <ol><li>Task provider selects a task that has status, requested or bidded.</li><li>Task provider enters a monetary amount into the field available.</li><li>Task provider clicks the 'Make Bid' button.</li><li>System contacts the server and updates the server information with the new bid.</li><li>Activity reloads task data reflecting the new bid that has been made.</li></ol>|
| **Exceptions** | <ol><li>User enters an invalid monetary amount.<ol><li>System sends an error message that the amount was invalid.</li></ol></li><li>The task provider is unable to connect to the server.<ol><li>System displays error that it could not contact the server and to try again later.</li><li>Provide option to send once application can contact the server. (To be decided)</li></ol></li></ol> |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | |

#### US 05.02.01: As a task provider, I want to view a list of tasks that I have bidded on, each with its task requester username, title, status, lowest bid so far, and my bid.

Use Case 13:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | | 
| **Goal**   | |   
| **Trigger** | |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 05.03.01: As a task requester, I want to be notified of a bid on my tasks.

Use Case 14:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | | 
| **Goal**   | |   
| **Trigger** | |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 05.04.01: As a task requester, I want to view a list of my tasks with status bidded, each having one or more bids.

Use Case 15:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | | 
| **Goal**   | |   
| **Trigger** | |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 05.05.01: As a task requester, I want to view the bids on one of my tasks.

Use Case 16:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | | 
| **Goal**   | |   
| **Trigger** | |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 05.06.01: As a task requester, I want to accept a bid on one of my tasks, setting its status to assigned, and clearing any other bids on that task.

Use Case 17:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | | 
| **Goal**   | |   
| **Trigger** | |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 05.07.01: As a task requester, I want to decline a bid on one of my tasks.

Use Case 18:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | | 
| **Goal **   | |   
| **Trigger** | |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

## Task Assigned

#### US 06.01.01: As a task provider, I want to view a list of tasks I am assigned, each task with its task requester username, title, status, and my accepted bid.

Use Case 19:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | | 
| **Goal**   | |   
| **Trigger** | |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 06.02.01: As a task requester, I want to view a list of my tasks with status: assigned, each task with its task provider username, title, status, and accepted bid.

Use Case 20:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | | 
| **Goal**   | |   
| **Trigger** | |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

## Task Done

#### US 07.01.01: As a task requester, I want to set a task with status: assigned to have status: done, when it is completed.

Use Case 21:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester| 
| **Goal**   |Task Requester able to change the status of a task from “Assigned” to “Done” |   
| **Trigger** | N/A|  
| **Pre-Condition** |Task Requester confirms that their task has been completed |  
| **Post-Condition**|On success, Task Requester pays the Task Provider and the task remains in the Task Requester’s “Tasks Requested” history and in the Task Provider’s “Tasks Provided” history | 
| **Basic Flow** |1.	Task Requester goes to the page of a task they requested
2.	Task Requester changes the status of the task from “Assigned” to “Done”
 | 
| **Exceptions** |N/A |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 07.02.01: As a task requester, I want to set a task with status: assigned to have status: requested, when it is not completed.

Use Case 22:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Task Requester| 
| **Goal**   |Task Requester able to change the status of a task from “Assigned” to “Requested”|   
| **Trigger** |N/A|  
| **Pre-Condition** |Task Requester confirms that their task has not been completed |  
| **Post-Condition**|1.	Task Requester goes to the page of a task they requested
2.	Task Requester changes the status of the task from “Assigned” to “Requested”
 | 
| **Basic Flow** |N/A| 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** |TaskStatusCompleted| 

## Offline Behaviour

#### US 08.01.01: As a task requester, I want to add or edit tasks while off the network, and have these changes synchronized once I regain connectivity.

Use Case 23:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Task Requester | 
| **Goal**   |Task Requester able to add or edit tasks without a network connection and then having them synchronize later when a network connection is established |   
| **Trigger** |A network connection being established |  
| **Pre-Condition** |Task Requester has edits to make to a task, or wants to add a new task and doesn’t have a network connectivity |  
| **Post-Condition**|Either a task is edited, or a new task is added | 
| **Basic Flow** |1.	Task Requester goes to the page of a task they want to edit, while offline
2.	Task Requester edits the task 
3.	When a network connection is established on the device, the edits on the task are synchronized

1.  Task Requester goes to the “New Task” page, while offline
2.	Task Requester adds a new task
3.	When a network connection is established on the device, the new task is synchronized
 | 
| **Exceptions** |1.	If the task is already accepted, before an edit made by the Task Requester is synchronized to the app, then display an error |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

## Photographs

#### US 09.01.01: As a task requester, I want to optionally attach one or more photographs as further viewable details to a task of mine.

Use Case 24:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Task Requester | 
| **Goal**   |Task Requester able to attach one or more photos to a task  |   
| **Trigger** |Task Requester clicks the “Add Photo” button on the “Edit Task” or “New Task” page |  
| **Pre-Condition** |Task Requester has a photo they want to post or wants to take a picture with the camera on their device |  
| **Post-Condition**|On success, the task will now have a photo or multiple photos | 
| **Basic Flow** |1.	Task Requester goes to the “Edit Task” or “New Task” page of a task they requested
2.	Task Requester presses the “Add Photo” button 
3.	Task Requester either takes a photo with their camera or selects a photo they already have on their device
4.	The selected photo or photos are posted on the “Task Details” page
 | 
| **Exceptions** |N/A |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 09.02.01: As a task requester or provider, I want to view any attached photograph for a task.

Use Case 25:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Task Requester and Task Provider | 
| **Goal**   |Task Requester and Task Provider can view any attached photos for a task |   
| **Trigger** |N/A |  
| **Pre-Condition** |Task Requester and Task Provider are on the “Task Details” page |  
| **Post-Condition**|On success, Task Requester and Task Provider can see the photos on the “Task Details” page | 
| **Basic Flow** |1.	Task Requester and Task Provider are on the “Task Details” page
2.	Photos are viewable to the Task Requester and Task Provider
 | 
| **Exceptions** |N/A |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** |PostPhoto | 

#### US 09.03.01: As a sys admin, I want each photograph to be under 65536 bytes in size.

Use Case 26:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Sys Admin | 
| **Goal**   |Sys Admin can ensure each photo is under 65536 bytes in size  |   
| **Trigger** |Task Requester or Task Provider attempt to post a task or profile |  
| **Pre-Condition** |Task Requester or Task Provider have a picture they want to post either via the camera on their device or from a photo they have stored on their device |  
| **Post-Condition**|On success, all photos that are posted within the app will be less than or equal to 65536 bytes  | 
| **Basic Flow** |1.	Task Requester or Task Provider attempts to post a task photo or profile photo
2.	Sys Admin checks if posted photo meets size requirements
 | 
| **Exceptions** |1.	If a photo is above 65536 bytes, the Sys Admin will not allow the user to post the photo |    
| **Includes** |PostPhoto |  
| **Extends** | |  
| **Related Artifacts** | | 

## Geolocation and Maps

#### US 10.01.01: As a task requester, I want to specify a geo location on a map as further viewable details to a task of mine.

Use Case 27:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | | 
| **Goal **   | |   
| **Trigger** | |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 10.02.01: As a task requester or provider, I want to view any geo location for a task, on a map.

Use Case 28:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | | 
| **Goal **   | |   
| **Trigger** | |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 

#### US 10.03.01: As a task provider, I want to see a map of all tasks (that have locations), with status: requested or bidded, that are within 5 km of my current location.

Use Case 29:

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | | 
| **Goal**   | |   
| **Trigger** | |  
| **Pre-Condition** | |  
| **Post-Condition**| | 
| **Basic Flow** | | 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | | 