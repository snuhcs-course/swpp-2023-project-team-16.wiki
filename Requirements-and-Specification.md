# Requirements & Specifications final

Rev. 2023/12/10 ver 1.5 (By Hyunjae Roh)

- update Use Cases
- update UI Requirements

Rev. 2023/12/03 ver 1.4 (By Jaewon Kim)

- Remove Customer content related with Congestion analysis

Rev. 2023/11/19 23:00 ver 1.3 (By Sunwoo Hong)

- Update User Story
- Update User Interface Requirements

Rev. 2023/11/05 23:00 ver 1.2 (By Hyunjae Roh)

- Delete contents associated with ‘Lost&Found’
- Update Use Cases, User Story
- Update UI Requirements

Rev. 2023/10/22 18:00 ver 1.1 (By Siyeon Kim)

- Update GPS update latency

# 1. Project Abstract

The “샤틀버스” app improves the quality of SNU shuttle bus users, by providing waiting time estimates for drop-off shuttle, providing locations of each circular shuttle buses, and by providing list of lost items. 

# 2. Customer

- General Audience: SNU shuttle bus user
- Specific Customer:
    - Student who lost an item on the shuttle
    - Student seeking the shuttle timetable
    - Student with inquiries about the shuttle service
    - Student with inquiries regarding lost and found items

# 3. Competitive Landscape

|  | Map App | SNU App | Ours |
| --- | --- | --- | --- |
| Queue of Shuttle Bus | X | X | O |
| Estimated Waiting Time | O | X | O |
| Timetable of Shuttle Bus | △ | O | O |

# 4. Functional Requirements

## 4.1 Use Cases

### 4.1.1 ****Drop-off**** Shuttle

- **Goal 1: Check Real-time Queue Status of Drop-off Shuttle**
    
    
    | Goal | Check Real-time Queue Status of SNU Entrance Shuttle |
    | --- | --- |
    | Primary Actor | Drop-off Shuttle User |
    | Precondition | All pop-ups are closed |
    | Success End | Switch to drop-off shuttle page, displaying the following data: number of people in queue, estimated waiting time, number of buses to pass |
    | Trigger | Clicking the Drop-off Shuttle button on the navigation bar |
    | Success Scenario | 1. User clicks the Drop-off Shuttle button. |
    |  | 2. Screen transitions to the Drop-off Shuttle page. |
    |  | 3. System loads queue-related data from the server. |
    |  | 4. Displays loaded data on screen and updates the text at the bottom of the screen to the latest update time. Show “Update Completed” in a toast notification. |
    | Exceptions | 3a. User's internet problem or server issue prevents data from loading properly. → In step 4, do not update the data but display a toast notification about that. |
    |  | 3b. It is not the operating time of the Drop-off Shuttle. → In step 4, do not update the data but display a toast notification about that. |
- **Goal 2: Update Drop-off Shuttle Queue Data**
    
    
    | Goal | Update Drop-off Shuttle queue data |
    | --- | --- |
    | Primary Actor | Drop-off Shuttle User |
    | Precondition | on Drop-off Shuttle Page |
    | Success End | Drop-off Shuttle queue data successfully updated |
    | Trigger | Clicking the refresh button / Passing a certain time (30 seconds) on the page |
    | Success Scenario | 1. User presses the update button / A certain time passes on the page. |
    |  | 2. System loads queue-related data from the server. |
    |  | 3. Displays loaded data on the screen and updates the bottom text to the latest update time. Show “Update Completed” in a toast notification. |
    | Exceptions | 2a. User's internet or server issue prevents proper data loading. → In step 3, do not update data but display a toast notification about that. |
    |  | 2b. It is not the operating time of the Drop-off Shuttle. → In step 4, do not update the data but display a toast notification about that. |

### 4.1.2 Circular Shuttle

- **Goal 1: Check Real-time Location of Circular Shuttle**
    
    
    | Goal | Check real-time location of Circular Shuttle |
    | --- | --- |
    | Primary Actor | Circular Shuttle User |
    | Precondition | All pop-ups are closed |
    | Success End | Switch to Circular Shuttle page, displaying current location on the route map |
    | Trigger | Clicking the Circular Shuttle button on the navigation bar |
    | Success Scenario | 1. User clicks the Circular Shuttle button. |
    |  | 2. Screen transitions to the Circular Shuttle page. |
    |  | 3. System loads current location data of the Circular Shuttle from the server. |
    |  | 4. Displays loaded data on the route map and updates the bottom text to the latest update time. Show “Update Completed” in a toast notification. |
    | Exceptions | 3a. User's internet or server issue prevents proper data loading. → In step 4, do not update data but display a toast notification about that. |
    |  | 4a. No shuttle is in operation. → Display a toast notification about that |
- **Goal 2: Update Circular Shuttle Location Data**
    
    
    | Goal | Update Circular Shuttle Location Data |
    | --- | --- |
    | Primary Actor | Circular Shuttle User |
    | Precondition | on Circular Shuttle page |
    | Success End | Circular Shuttle location data successfully updated |
    | Trigger | Clicking the refresh button / Passing a certain time (30 seconds) on the page |
    | Success Scenario | 1. User presses the refresh button / A certain time passes on the page. |
    |  | 2. System loads location data from the server. |
    |  | 3. Displays loaded data on the route map and updates the bottom text to the latest update time.  Show “Update Completed” in a toast notification. |
    | Exceptions | 2a. User's internet or server issue prevents proper data loading. → In step 3, do not update data but display a toast notification about that. |
    |  | 3a. No shuttle is in operation. → Display a toast notification about that |

### 4.1.3 Timetable

- **Goal 1: Check Shuttle Timetable**
    
    
    | Goal | Check shuttle timetable |
    | --- | --- |
    | Primary Actor | SNU Shuttle User |
    | Precondition | All pop-ups are closed |
    | Success End | Switch to Timetable page, displaying the shuttle timetable |
    | Trigger | Clicking the Timetable button on the navigation bar |
    | Success Scenario | 1. User clicks the Timetable button. |
    |  | 2. Screen transitions to the Timetable page. |

### 4.1.4 Info

- **Goal 1: Inquiries about Shuttle or Lost and Found**
    
    
    | Goal | Inquiries about Shuttle or Lost and Found |
    | --- | --- |
    | Primary Actor | Student with inquiries about the shuttle bus or lost and found items |
    | Precondition | All pop-ups are closed |
    | Success End | An Info pop-up displaying related facility information opens |
    | Trigger | Clicking the Info button at the top right of each page |
    | Success Scenario | 1. User clicks the Info button. |
    |  | 2. An Info pop-up with related facility information opens. |

## 4.2 User Stories

### 4.2.1 Story 1: Which bus should I take to go home?

- As a: Student intending to use the drop-off shuttle
- I can: Obtain various information about the waiting queue on the drop-off shuttle page
- So that: I can decide whether to use the late-night shuttle as my means of returning home, and when to use it.
- Acceptance Criteria
    - Scenario 1: The user continuously updates the waiting queue status while preparing to return home.
        - Given: Drop-off Shuttle page.
        - When: The user clicks the refresh button at the bottom of the screen.
        - Then: The updated waiting queue data is displayed on the screen.

### 4.2.2 Story 2: Where the bus stop should I go?

- As a: A student intending to use the circular shuttle service
- I can: Obtain information on the circular shuttle's current location and my own location
- So that: I can determine which station to go to catch the shuttle and assess if I need to rush based on the bus's location.
- Acceptance Criteria
    - Scenario: The user prepares to go to the building for the next class and continuously updates the shuttle's location.
        - Given: Circular Shuttle page.
        - When: The user clicks the refresh button at the bottom of the screen.
        - Then: The updated data on the shuttle's location is displayed on the app.

### 4.2.3 Story 3: I want to see the timetable of shuttles

- As a: Student curious about the shuttle bus timetable
- I can: Check the timetable
- So that: I can judge when it is efficient to take the shuttle, and if I stay late at school today, I can check when the shuttle will be available starting tomorrow.
- Acceptance Criteria
    - Scenario: The user checks the timetable.
        - Given: A user is in app
        - When: a user clicks on timetable tab
        - Then: the app displays time table for the shuttle.

### 4.2.4 Story 4: I need a help. Where should I contact?

- As a: Student with inquiries about shuttle buses and lost items
- I can: Check information
- So that: I can find contact numbers for shuttle-related inquiries, the lost and found center's location, and the lost and found center's phone number.
- Acceptance Criteria
    - Scenario: The user checks information.
        - Given: A user is in app.
        - When: A user clicks information button.
        - Then: The app displays contact information for the shuttle and the lost and found center.

# 5. Non-functional Requirements

- Congestion Update Latency: To reflect changes in the shuttle bus queue in real-time, updates are made within 30 seconds.
- GPS Update Latency: The location of the circular shuttle is updated within 5 seconds.
- Scalability: Considering the number of users of the campus shuttle, a server capable of accommodating 1,000 simultaneous connections should be used.

# 6. User Interface Requirements

<img width="1312" alt="Shattle_UI_Wireframe" src="https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/42d6770e-e9ca-40ef-8c47-211d6afefc23">

