# Task Basics
#### US 01.01.01: As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested. US 01.01.02: As a task requester, I want the maximum length of the task title to be at least 30 characters. US 01.01.03: As a task requester, I want the maximum length of the task description to be at least 300 characters.

Use Case 1: AddTask

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester | 
| **Goal**   | Add a task to list of tasks |   
| **Trigger** | Task requester would like to post a task they would like done by task providers |  
| **Pre-Condition** | Task requester can provide a title (max. 30 characters) and description (max. 300 characters) for the specific task |  
| **Post-Condition**| Task is added to user's list of tasks  | 
| **Basic Flow** | <ol><li>User indicates they would like to add a new task. </li><li>System prompts for task title and brief description.</li><li>User enters the task details and confirms the posting.</li><li>System adds the new task to user's list of tasks.</li></ol>|
| **Exceptions** | &nbsp; &nbsp; 3. User does not fill out a title or description OR character limit exceeded.<br> &nbsp; &nbsp; &nbsp; &nbsp; 3.1 System indicates the error and prompts the user again. <br> &nbsp; &nbsp; &nbsp; &nbsp; 3.2 User enters the task details and confirms.<br> &nbsp; &nbsp; &nbsp; &nbsp; 3.3 System adds the new task. <br> &nbsp; &nbsp; 4. System is unable to add task. <br> &nbsp; &nbsp; &nbsp; &nbsp; 4.1 System presents an error to the user. |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 01.01.01](../wiki/User-Stories#us-010101), [US 01.01.02](../wiki/User-Stories#us-010102), [US 01.01.03](../wiki/User-Stories#us-010103) |  


#### US 01.02.01: As a task requester, I want to view a list of my tasks, with their titles and statuses.

Use Case 2: ViewTaskList

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester| 
| **Goal**   | Display the list of tasks posted by the user to the user |   
| **Trigger** | Task requester would like to view their own task list  |  
| **Pre-Condition** | Task requester has tasks posted |  
| **Post-Condition**| System displays a list of the user's tasks with their titles and statuses | 
| **Basic Flow** |<ol><li>User indicates they would like to view a list of their tasks.</li><li>System fetches information from database.</li><li>System displays a list of the user's task postings with their titles and statuses.</li></ol>| 
| **Exceptions** | &nbsp; &nbsp; 3. User has no task postings. <br> &nbsp; &nbsp; &nbsp; &nbsp; 3.1 No tasks are displayed.|    
| **Includes** | ViewMyTasks (US 05.04.01)<br>ViewAssignedTasks (US 06.02.01) |  
| **Extends** | |  
| **Related Artifacts** | [US 01.02.01](../wiki/User-Stories#us-010201) |

#### US 01.03.01: As a task requester, I want to edit the details for any one of my tasks.

Use Case 3: EditTask

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester| 
| **Goal**   | Modify the details of a specific task |   
| **Trigger** | Task requester would like to modify a task detail |  
| **Pre-Condition** | Task requester has at least one task to edit |  
| **Post-Condition**| Task details are updated to reflect user changes | 
| **Basic Flow** | <ol><li>User selects a task to edit.</li><li>System prompts for task title and brief description.</li><li>System prompts the user to edit the details.</li><li>User modifies the details and confirms changes.</li><li>System updates the changes made to task details.</li></ol>|
| **Exceptions** | &nbsp; &nbsp; 2. User cancels modification. <br> &nbsp; &nbsp; &nbsp; &nbsp; 2.1 System closes prompt and makes no changes to the task. <br> &nbsp; &nbsp; 4. System fails to update profile changes. <br> &nbsp; &nbsp; &nbsp; &nbsp; 4.1 System presents an error to the user. |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 01.03.01](../wiki/User-Stories#us-010301) |

#### US 01.04.01: As a task requester, I want to delete a task of mine.

Use Case 4: DeleteTask

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester| 
| **Goal**   | Remove a task from the task list |   
| **Trigger** | Task requester would like to delete a task |  
| **Pre-Condition** | Task requester has at least one task to remove |  
| **Post-Condition**| Specific task is removed from user’s list of tasks | 
| **Basic Flow** | <ol><li>User selects a task to delete.</li><li>System asks user to confirm deletion.</li><li>User confirms.</li><li>System removes task from user task list.</li></ol>|
| **Exceptions** | &nbsp; &nbsp; 2. User cancels task deletion. <br> &nbsp; &nbsp; &nbsp; &nbsp; 2.1 System closes prompt and makes no changes to task list. |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 01.04.01](../wiki/User-Stories#us-010401) |

## Task Details

#### US 02.01.01: As a task requester or provider, I want to view all the details for a given task, including its title, description, status, and lowest bid so far (if any).

Use Case 5: ViewTaskDetails

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester | 
| **Goal**   | Display the details of a single task to the user |   
| **Trigger** | User would like to view the details of a specific task |  
| **Pre-Condition** | User knows which task they would like to view |  
| **Post-Condition**| System displays the taks details to the user | 
| **Basic Flow** | <ol><li>User selects a task to view.</li><li>System fetches information from database.</li><li>System displays details of the task including title, description, status and lowest bid.</li></ol>|
| **Exceptions** | &nbsp; &nbsp; 2. System fails to fetch information. <br> &nbsp; &nbsp; &nbsp; &nbsp; 2.1 Error is presented to the user. |    
| **Includes** | ViewTaskBids (US 05.05.01) <br>|  
| **Extends** | |  
| **Related Artifacts** | [US 02.01.01](../wiki/User-Stories#us-020101) |

#### US 02.02.01: As a task requester or provider, I want a task to have a status to be one of: requested, bidded, assigned, or done.

Use Case 6: TaskStatus

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester or Provider | 
| **Goal**   | Tasks will indicate their status based on completion progress |   
| **Trigger** | Task requester creates a new task |  
| **Pre-Condition** | There is at least one task |  
| **Post-Condition**| Tasks will show their status of completion | 
| **Basic Flow** | <ol><li>Task requester posts a task.</li><li>System creates a task with status: requested.</li><li>Task provider bids on the task.</li><li>Task status changes to bidded.</li><li>Task requester accepts a bid on the task.</li><li>Task status changes to assigned.</li><li>Task provider indicates they completed the task.</li><li>Task status changes to done.</li></ol>|
| **Exceptions** | &nbsp; &nbsp; No exceptions. |    
| **Includes** | TaskStatusCompleted (US 07.01.01) <br>TaskStatusUncompleted (US 07.02.01) |  
| **Extends** | |  
| **Related Artifacts** | [US 02.02.01](../wiki/User-Stories#us-020201) |

## User Profile

#### US 03.01.01: As a user, I want a profile with a unique username and my contact information.

Use Case 7: UniqueProfile

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester or Provider | 
| **Goal**   | Each user will have a unique profile |   
| **Trigger** | User creates an account for the app |  
| **Pre-Condition** | N/A |  
| **Post-Condition**| User will have a unique profile | 
| **Basic Flow** | <ol><li>User creates an account.</li><li>System prompts user for contact information.</li><li>User enters contact information and confirms.</li><li>System creates user profile.</li></ol>|
| **Exceptions** | &nbsp; &nbsp; 4. System fails to save information. <br> &nbsp; &nbsp; &nbsp; &nbsp; 4.1 Error is presented to the user. |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | Use Case 8: EditProfile ([US 03.02.01](../wiki/User-Stories#us-030201)), [US 03.01.01](../wiki/User-Stories#us-030101) | 

#### US 03.02.01: As a user, I want to edit the contact information in my profile.

Use Case 8: EditProfile

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester or Provider | 
| **Goal**   | Modify the information in user’s profile |   
| **Trigger** | User would like to modify the contact information in their profile |  
| **Pre-Condition** | N/A |  
| **Post-Condition**| User profile is updated to reflect changes made by the user | 
| **Basic Flow** | <ol><li>User indicates they want to modify details in their profile.</li><li>System prompts user to edit details.</li><li>User modifies their contact information and confirms changes.</li><li>System updates user profile to reflect changes made.</li></ol>|
| **Exceptions** | &nbsp; &nbsp; 2. User cancels modification. <br> &nbsp; &nbsp; &nbsp; &nbsp; 2.1 System closes prompt and makes no changes to user profile. |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 03.02.01](../wiki/User-Stories#us-030201) | 

#### US 03.03.01: As a user, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.

Use Case 9: ViewProfile

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester or Provider | 
| **Goal**   | Display another user’s contact information to the user |   
| **Trigger** | User would like to view another user’s profile |  
| **Pre-Condition** | Username is shown and profile is accessible by the user |  
| **Post-Condition**| System displays another user’s contact information to the user | 
| **Basic Flow** | <ol><li>User indicates they want to view the profile of a username.</li><li>System fetches information from database.</li><li>System displays that user’s contact information to the user.</li></ol>|
| **Exceptions** | &nbsp; &nbsp; 4. System fails to retrieve information. <br> &nbsp; &nbsp; &nbsp; &nbsp; 4.1 Error is presented to the user. |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 03.03.01](../wiki/User-Stories#us-030301) | 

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
| **Related Artifacts** | [US 04.01.01](../wiki/User-Stories#us-040101) |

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
| **Related Artifacts** | [US 04.02.01](../wiki/User-Stories#us-040201) |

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
| **Exceptions** | &nbsp; &nbsp; 1. User enters an invalid monetary amount.<br> &nbsp; &nbsp; &nbsp; &nbsp; 1.1 System sends an error message that the amount was invalid.<br> &nbsp; &nbsp; 2. The task provider is unable to connect to the server.<br> &nbsp; &nbsp; &nbsp; &nbsp; 2.1 System displays error that it could not contact the server and to try again later.<br> &nbsp; &nbsp; &nbsp; &nbsp; 2.2 Provide option to send once application can contact the server. (To be decided) |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 05.01.01](../wiki/User-Stories#us-050101) |

#### US 05.02.01: As a task provider, I want to view a list of tasks that I have bidded on, each with its task requester username, title, status, lowest bid so far, and my bid.

Use Case 13: ViewMyBids

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Provider | 
| **Goal**   | View all tasks that a task provider has bid on previously with standard information about the task |   
| **Trigger** | Task provider clicks on My Bids |  
| **Pre-Condition** | The server is accessible or a cached version of My Bids. |  
| **Post-Condition**| All tasks that a task provider has bid on are displayed with their standard information. | 
| **Basic Flow** | <ol><li>Task provider selects My Bids.</li><li>System tries to access server and retrieve all tasks they have bid on.</li><li>System updates local cache with the server data or loads tasks from the cache.</li><li>System displays this list of tasks to the task provider, displaying their standard information.</li></ol>|
| **Exceptions** | &nbsp; &nbsp; 1. The task provider has not bid on any tasks.<br> &nbsp; &nbsp; &nbsp; &nbsp; 1.1 Display a message on the My Bids page, saying 'No Tasks'.<br> &nbsp; &nbsp; 2. The server is inaccessible and the cache does not exist.<br> &nbsp; &nbsp; &nbsp; &nbsp; 2.1 Display 'No Tasks' on My Bids page along with a message that the server could not be contacted. |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 05.02.01](../wiki/User-Stories#us-050201)  |

#### US 05.03.01: As a task requester, I want to be notified of a bid on my tasks.

Use Case 14: BidNotification

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester, Task Provider | 
| **Goal**   | Send a notification to the device when there is a new bid on the requester's tasks |   
| **Trigger** | A task provider has bid on a task requester's task |  
| **Pre-Condition** | A bid has been placed on a task. |  
| **Post-Condition**| The task requester's device has a notification that a bid has been placed. | 
| **Basic Flow** | <ol><li>A task provider places a bid on a given task.</li><li>The system pushes this data to the task requester's device</li><li>The task requester's device displays a notification upon this data being received</li></ol> | 
| **Exceptions** | &nbsp; &nbsp; 1. The server cannot access the task requester's device.<br> &nbsp; &nbsp; &nbsp; &nbsp; 1.1 The server attempts to send the data at a timed interval until received.<br> &nbsp; &nbsp; 2. Notifications are turned off by the requester.<br> &nbsp; &nbsp; &nbsp; &nbsp; 2.1 The app places a red dot on their profile so the requester can see that they have received a bid when they open the app. |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 05.03.01](../wiki/User-Stories#us-050301)  | 

#### US 05.04.01: As a task requester, I want to view a list of my tasks with status bidded, each having one or more bids.

Use Case 15: ViewMyTasks

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester | 
| **Goal**   | Display all tasks that have status bidded |   
| **Trigger** | The task requester clicks on 'My Tasks' |  
| **Pre-Condition** | The server is accessible or a cached version of My Tasks. |  
| **Post-Condition**| All tasks by the task requester that have status bidded are displayed. | 
| **Basic Flow** | <ol><li>Task provider selects My Tasks.</li><li>System tries to access server and retrieve all tasks that have been bid on.</li><li>System updates local cache with the server data or loads tasks from the cache.</li><li>System displays this list of tasks to the task requester.</li></ol>|
| **Exceptions** | &nbsp; &nbsp; 1. The task requester has no valid tasks.<br> &nbsp; &nbsp; &nbsp; &nbsp; 1.1 Display a message on the My Tasks page, saying 'No Tasks'.<br> &nbsp; &nbsp; 2. The server is inaccessible and the cache does not exist.<br> &nbsp; &nbsp; &nbsp; &nbsp; 2.1 Display 'No Tasks' on My Tasks page along with a message that the server could not be contacted. |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 05.04.01](../wiki/User-Stories#us-050401)  |

#### US 05.05.01: As a task requester, I want to view the bids on one of my tasks.

Use Case 16: ViewTaskBids

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester | 
| **Goal**   | Display all tasks on a given task requester's task |   
| **Trigger** | The task requester selects a task from the My Tasks page. |  
| **Pre-Condition** | The task has a bid. |  
| **Post-Condition**| All bids are displayed. | 
| **Basic Flow** | <ol><li>Task requester selects a task from the My Tasks list</li><li>System loads data for that task.</li><li>System displays that task with a list of all bids.</li></ol> | 
| **Exceptions** | &nbsp; &nbsp; 1. The task has status requested.<br> &nbsp; &nbsp; &nbsp; &nbsp; 1.1 Displays an empty list under bidding history.<br> &nbsp; &nbsp; 2. System cannot load data from server or cache on task with status bidded.<br> &nbsp; &nbsp; &nbsp; &nbsp; 2.1 Display error message that data cannot be found.<br> &nbsp; &nbsp; &nbsp; &nbsp; 2.2 Update local data once server is reachable |
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 05.05.01](../wiki/User-Stories#us-050501)  | 

#### US 05.06.01: As a task requester, I want to accept a bid on one of my tasks, setting its status to assigned, and clearing any other bids on that task.

Use Case 17: TaskBidAccept

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester | 
| **Goal**   | Accept a bid, changing a tasks status to assigned and clearing the other bids |   
| **Trigger** | The task requester selects accept bid on a certain bid |  
| **Pre-Condition** | There is at least one valid bid on the given task. |  
| **Post-Condition**| The task status is changed to assigned and the other bids are cleared. | 
| **Basic Flow** | <ol><li>The task requester selects a bid.</li><li>The system prompts the task requester if they wish to accept or decline the bid.</li><li>The task requester clicks 'Accept Bid'.</li><li>The system updates the tasks status to assigned and deletes the other bids.</li><li>The task page is updated to reflect the task changes.</li></ol> | 
| **Exceptions** | &nbsp; &nbsp; 1. The server cannot be contacted.<br> &nbsp; &nbsp; &nbsp; &nbsp; 1.1 An error message saying, 'No network, try again later' is displayed.<br> &nbsp; &nbsp; &nbsp; &nbsp; 1.2 The page remains the same as the bid cannot be accepted currently. |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 05.06.01](../wiki/User-Stories#us-050601)  | 

#### US 05.07.01: As a task requester, I want to decline a bid on one of my tasks.

Use Case 18: TaskBidDecline

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester | 
| **Goal**   | Decline a bid, deleting that bid from the bid list |   
| **Trigger** | The task requester selects decline bid on a certain bid |  
| **Pre-Condition** | There is at least one valid bid on the given task. |  
| **Post-Condition**| The declined bid is removed from the bid list. | 
| **Basic Flow** | <ol><li>The task requester selects a bid.</li><li>The system prompts the task requester if they wish to accept or decline the bid.</li><li>The task requester clicks 'Decline Bid'.</li><li>The system updates bid list by removing that bid.</li><li>The task page is updated to reflect the task changes.</li></ol> | 
| **Exceptions** | &nbsp; &nbsp; 1. The server cannot be contacted.<br> &nbsp; &nbsp; &nbsp; &nbsp; 1.1 An error message saying, 'No network, try again later' is displayed.<br> &nbsp; &nbsp; &nbsp; &nbsp; 1.2 The page remains the same as the bid cannot be declined currently.<br> &nbsp; &nbsp; 2. There is only one bid.<br> &nbsp; &nbsp; &nbsp; &nbsp; 2.1 The task status is set back to requested. |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 05.07.01](../wiki/User-Stories#us-050701)  | 

## Task Assigned

#### US 06.01.01: As a task provider, I want to view a list of tasks I am assigned, each task with its task requester username, title, status, and my accepted bid.

Use Case 19: ViewAssignedBids

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Provider | 
| **Goal**   | View all tasks that a task provider has been assigned with standard information displayed |   
| **Trigger** | Task provider filters My Bids to show assigned tasks |  
| **Pre-Condition** | The server is accessible or a cached version of My Bids. |  
| **Post-Condition**| All tasks that a task provider has been assigned are displayed with their standard information. | 
| **Basic Flow** | <ol><li>Task provider selects My Bids.</li><li>Task provider selects 'Assigned'</li><li>System tries to access server and retrieve all tasks they have been assigned.</li><li>System updates local cache with the server data or loads tasks from the cache.</li><li>System displays this list of tasks to the task provider, displaying their standard information.</li></ol>|
| **Exceptions** | &nbsp; &nbsp; 1. The task provider has not been assigned any tasks.<br> &nbsp; &nbsp; &nbsp; &nbsp; 1.1 Display a message on the My Bids page, saying 'No Tasks'.<br> &nbsp; &nbsp; 2. The server is inaccessible and the cache does not exist.<br> &nbsp; &nbsp; &nbsp; &nbsp; 2.1 Display 'No Tasks' on My Bids page along with a message that the server could not be contacted. |    
| **Includes** | |  
| **Extends** | ViewMyBids (US 05.02.01) |  
| **Related Artifacts** | [US 06.01.01](../wiki/User-Stories#us-060101)  |

#### US 06.02.01: As a task requester, I want to view a list of my tasks with status: assigned, each task with its task provider username, title, status, and accepted bid.

Use Case 20: ViewAssignedTasks

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester | 
| **Goal**   | Display all tasks that have status assigned |   
| **Trigger** | The task requester filters 'My Tasks' to show assigned |  
| **Pre-Condition** | The server is accessible or a cached version of My Tasks. |  
| **Post-Condition**| All tasks by the task requester that have status assigned are displayed. | 
| **Basic Flow** | <ol><li>Task provider selects My Tasks.</li><li>Task provider selects filter assigned.</li><li>System tries to access server and retrieve all tasks that have been assigned.</li><li>System updates local cache with the server data or loads tasks from the cache.</li><li>System displays this list of tasks to the task requester.</li></ol>|
| **Exceptions** | &nbsp; &nbsp; 1. The task requester has no valid tasks.<br> &nbsp; &nbsp; &nbsp; &nbsp; 1.1 Display a message on the My Tasks page, saying 'No Tasks'.<br> &nbsp; &nbsp; 2. The server is inaccessible and the cache does not exist.<br> &nbsp; &nbsp; &nbsp; &nbsp; 2.1 Display 'No Tasks' on My Tasks page along with a message that the server could not be contacted. |    
| **Includes** | |  
| **Extends** | ViewMyTasks |  
| **Related Artifacts** | [US 06.02.01](../wiki/User-Stories#us-060201)  |

## Task Done

#### US 07.01.01: As a task requester, I want to set a task with status: assigned to have status: done, when it is completed.

Use Case 21: TaskStatusCompleted

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     | Task Requester| 
| **Goal**   |Task Requester able to change the status of a task from “Assigned” to “Done” |   
| **Trigger** |Task Requester confirms that their task has been completed|  
| **Pre-Condition** |N/A|  
| **Post-Condition**|On success, Task Requester pays the Task Provider and the task remains in the Task Requester’s “Tasks Requested” history and in the Task Provider’s “Tasks Provided” history | 
| **Basic Flow** |<ol><li>Task Requester goes to the page of a task they requested</li><li>Task Requester changes the status of the task from “Assigned” to “Done”</li></ol>| 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 07.01.01](../wiki/User-Stories#us-070101)  | 

#### US 07.02.01: As a task requester, I want to set a task with status: assigned to have status: requested, when it is not completed.

Use Case 22: TaskStatusUncompleted

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Task Requester| 
| **Goal**   |Task Requester able to change the status of a task from “Assigned” to “Requested”|   
| **Trigger** |Task Requester confirms that their task has not been completed |  
| **Pre-Condition** |N/A |
| **Post-Condition** |On success, the task will now be available to be bid on again| 
| **Basic Flow**|<ol><li>Task Requester goes to the page of a task they requested</li><li>Task Requester changes the status of the task from “Assigned” to “Requested”</li></ol>| 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** |Use Case 21: TaskStatusCompleted ([US 07.01.01](../wiki/User-Stories#us-070101)), [US 07.02.01](../wiki/User-Stories#us-070201) | 

## Offline Behaviour

#### US 08.01.01: As a task requester, I want to add or edit tasks while off the network, and have these changes synchronized once I regain connectivity.

Use Case 23: WorkingOffline

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Task Requester | 
| **Goal**   |Task Requester able to add or edit tasks without a network connection and then having them synchronize later when a network connection is established |   
| **Trigger** |A network connection being established |  
| **Pre-Condition** |Task Requester has edits to make to a task, or wants to add a new task and doesn’t have a network connectivity |  
| **Post-Condition**|Either a task is edited, or a new task is added | 
| **Basic Flow** |<ol><li>Task Requester goes to the page of a task they want to edit, while offline</li><li>Task Requester edits the task </li><li>When a network connection is established on the device, the edits on the task are synchronized</li></ol><br></br><ol><li>Task Requester goes to the “New Task” page, while offline</li><li>Task Requester adds a new task</li><li>When a network connection is established on the device, the new task is synchronized</li></ol>| 
| **Exceptions** |1. If the task is already accepted, before an edit made by the Task Requester is synchronized to the app, then display an error |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 08.01.01](../wiki/User-Stories#us-080101) | 

## Photographs

#### US 09.01.01: As a task requester, I want to optionally attach one or more photographs as further viewable details to a task of mine.

Use Case 24: PostPhoto

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Task Requester | 
| **Goal**   |Task Requester able to attach one or more photos to a task  |   
| **Trigger** |Task Requester clicks the “Add Photo” button on the “Edit Task” or “New Task” page |  
| **Pre-Condition** |Task Requester has a photo they want to post or wants to take a picture with the camera on their device |  
| **Post-Condition**|On success, the task will now have a photo or multiple photos | 
| **Basic Flow** |<ol><li>Task Requester goes to the “Edit Task” or “New Task” page of a task they requested</li><li>Task Requester presses the “Add Photo” button</li><li>Task Requester either takes a photo with their camera or selects a photo they already have on their device</li><li>The selected photo or photos are posted on the “Task Details” page</li></ol>| 
| **Exceptions** ||    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 09.01.01](../wiki/User-Stories#us-090101)  | 

#### US 09.02.01: As a task requester or provider, I want to view any attached photograph for a task.

Use Case 25: ViewPhoto

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Task Requester and Task Provider | 
| **Goal**   |Task Requester and Task Provider can view any attached photos for a task |   
| **Trigger** |Task Requester and Task Provider click on the “Task Details” page |  
| **Pre-Condition** |N/A |  
| **Post-Condition**|On success, Task Requester and Task Provider can see the photos on the “Task Details” page | 
| **Basic Flow** |<ol><li>Task Requester and Task Provider are on the “Task Details” page</li><li>Photos are viewable to the Task Requester and Task Provider</li></ol>| 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | Use Case 24: PostPhoto ([US 09.01.01](../wiki/User-Stories#us-090101)), [US 09.02.01](../wiki/User-Stories#us-090201) | 

#### US 09.03.01: As a sys admin, I want each photograph to be under 65536 bytes in size.

Use Case 26: ManagePhoto

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Sys Admin | 
| **Goal**   |Sys Admin can ensure each photo is under 65536 bytes in size  |   
| **Trigger** |Task Requester or Task Provider attempt to post a task or profile |  
| **Pre-Condition** |Task Requester or Task Provider have a picture they want to post either via the camera on their device or from a photo they have stored on their device |  
| **Post-Condition**|On success, all photos that are posted within the app will be less than or equal to 65536 bytes  | 
| **Basic Flow** |<ol><li>Task Requester or Task Provider attempts to post a task photo or profile photo</li><li>Sys Admin checks if posted photo meets size requirements</li></ol>| 
| **Exceptions** |1. If a photo is above 65536 bytes, the Sys Admin will not allow the user to post the photo |    
| **Includes** |PostPhoto (US 09.01.01)|  
| **Extends** | |  
| **Related Artifacts** | [US 09.03.01](../wiki/User-Stories#us-090301)  | 

## Geolocation and Maps

#### US 10.01.01: As a task requester, I want to specify a geo location on a map as further viewable details to a task of mine.

Use Case 27: PostGeoLocation

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Task Requester | 
| **Goal**   |Task Requester able to specify a geographical location on a map related to said task |   
| **Trigger** |Task Requester or Task Provider click on the “Location” button on the “Task Details” page |  
| **Pre-Condition** |Task Requester has a geographical location that is related to said task |  
| **Post-Condition**|On success, Task Requester or Task Provider can view a geographical location of task on a map | 
| **Basic Flow** |<ol><li>Task Requester clicks on a said task to view its “Task Details” page</li><li>Task Requester clicks on the “Add Photos” button on the “Task Details” page</li><li>Task Requester specifies a geographical location on a map to displayed to other users</li></ol>| 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | [US 10.01.01](../wiki/User-Stories#us-100101)  | 

#### US 10.02.01: As a task requester or provider, I want to view any geo location for a task, on a map.

Use Case 28: ViewGeoLocation

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Task Requester or Task Provider | 
| **Goal**   |Task Requester or Task Provider able to view a geographical location on a map related to said task |   
| **Trigger** |Task Requester and Task Provider click on the “Task Details” page|  
| **Pre-Condition** |N/A |  
| **Post-Condition**|On success, Task Requester and Task Provider can see a map of geographical location on the “Task Details” page | 
| **Basic Flow** |<ol><li>Task Requester and Task Provider are on the “Task Details” page</li><li>Map of geographical location is viewable to the Task Requester and Task Provider</li></ol>| 
| **Exceptions** | |    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | Use Case 27: PostGeoLocation ([US 10.01.01](../wiki/User-Stories#us-100101)), [US 10.02.01](../wiki/User-Stories#us-100201)  | 

#### US 10.03.01: As a task provider, I want to see a map of all tasks (that have locations), with status: requested or bidded, that are within 5 km of my current location.

Use Case 29: TasksNearMe

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Task Provider | 
| **Goal**   |See a map of tasks that are not completed within a 5km radius of the Task Provider |   
| **Trigger** |Task Provider clicks the “Map” button on the home screen  |  
| **Pre-Condition** |Task Provider’s device must allow the app to track their current location |  
| **Post-Condition**|On success, a map of tasks in a 5km radius of the Task Provider will be displayed | 
| **Basic Flow** |<ol><li>Task Provider clicks the “Map” button on the home screen</li><li>App displays the Task Provider’s current location</li><li>A map of tasks in a 5km radius of the Task Provider will be displayed</li></ol>| 
| **Exceptions** |1. If the Task Provider’s device does not allow the app to track their location, either ask the Task Provider to grant the app that right or display an error |    
| **Includes** | |  
| **Extends** | Use Case 27: PostGeoLocation ([US 10.01.01](../wiki/User-Stories#us-100101)), [US 10.03.01](../wiki/User-Stories#us-100301)  |  
| **Related Artifacts** | |

## "Wow" Factor

#### US 11.01.01: Every task created by a task requester will have a “Category” attribute.

Use Case 30: CreateNewCategory

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Task Requester | 
| **Goal**   |Task Requester will create every task with a “Category” attribute|   
| **Trigger** |Task Requester is on the “New Task” page  |  
| **Pre-Condition** |Task Requester is creating a new task |  
| **Post-Condition**|On success, every task on the app will have a “Category” attribute | 
| **Basic Flow** |<ol><li>Task Requester is creating a new task</li><li>Task Requester selects a category from the “Category” list provided on the “New Task” page</li></ol>| 
| **Exceptions** |1. If a current category does not exist, the Task Requester can select the “Other” category request a new category|    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | Use Case 1: AddTask ([US 01.01.01](../wiki/User-Stories#us-010101) )| 

#### US 11.01.02: Every task provider can browse a task by Category. 

Use Case 31: BrowseCategory

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Task Provider | 
| **Goal**   |Task Provider can browse tasks by category|   
| **Trigger** |Task Provider clicks the “Browse Categories” button on the home screen  |  
| **Pre-Condition** |Task Provider has a category they want to browse |  
| **Post-Condition**|On success, a Task Provider can browse through various categories and find related tasks | 
| **Basic Flow** |<ol><li>Task Provider clicks the “Browse Categories” button on the home screen</li><li>Task Provider selects the category they want to browse through from the “View Categories” page</li><li>Task Provider views a list of tasks related to that category</li></ol>| 
| **Exceptions** ||    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | Use Case 30: CreateNewCategory (US 11.01.01) | 

#### US 11.01.03: Every task created by a task requester will have a maximum bid associated with it.

Use Case 32: MaxBidOnTask

| **Category** | **Description** |
| ------------- |:-------------| 
| **Participating Actors**     |Task Requester | 
| **Goal**   |Task Requester sets every task to have a maximum bid amount that they would be willing to pay|   
| **Trigger** |Task Requester is on the “New Task” page   |  
| **Pre-Condition** |Task Requester is creating a new task |  
| **Post-Condition**|On success, every task on the app will have a maximum bid amount | 
| **Basic Flow** |<ol><li>Task Requester is on the “New Task” page </li><li>Task Requester types in a maximum bid amount that they’d be willing to pay for this task to be performed in the “Maximum Bid” text field</li></ol>| 
| **Exceptions** ||    
| **Includes** | |  
| **Extends** | |  
| **Related Artifacts** | Use Case 1: AddTask ([US 01.01.01](../wiki/User-Stories#us-010101) )| 