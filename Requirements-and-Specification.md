# Requirements & Specifications v5

Rev. 2023/12/03 23:00 ver 1.4 (By Jaewon Kim)

- Remove Customer contents related with Congestion Data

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

- General Audience: 서울대학교 셔틀버스 이용자
- Specific Customer:
    - 셔틀에서 분실물을 잃어버린 학생
    - 셔틀의 시간표를 알려는 학생
    - 설입 셔틀 대기열의 혼잡도를 시간별로 알려는 학생
    - 셔틀 관련 문의사항이 있는 학생
    - 분실물 관련 문의사항이 있는 학생

# 3. Competitive Landscape

|  | 지도 어플 | 서울대 어플 | Ours |
| --- | --- | --- | --- |
| 버스 대기열 | X | X | O |
| 예상 대기시간 | O | X | O |
| 셔틀 시간표 | △ | O | O |

# 4. Functional Requirements

## 4.1 Use Cases

### 4.1.1 SNU Station Shuttle

- **Goal 1: 설입 셔틀 실시간 대기열 현황 확인**
    
    
    | Goal | 설입 셔틀 실시간 대기열 현황 확인 |
    | --- | --- |
    | Primary Actor | 설입 셔틀 이용자 |
    | Precondition | 모든 팝업이 닫혀 있는 상태 |
    | Success End | 설입 셔틀 페이지로 전환, 다음 데이터가 표시됨: 설입 셔틀 대기열 인원, 예상 대기시간, 지나쳐야 하는 버스 대수 |
    | Trigger | 네비게이션 바의 설입 셔틀 버튼 클릭 |
    | Success Scenario | 1. 사용자가 설입 셔틀 버튼을 클릭한다. |
    |  | 2. 화면이 설입 셔틀 페이지로 전환된다. |
    |  | 3. 시스템이 서버로부터 대기열 관련 데이터를 로드한다. |
    |  | 4. 화면에 로드한 데이터를 표시하고 하단 텍스트를 최신 업데이트 시각으로 전환한다. |
    | Exceptions | 3a. 사용자의 인터넷 문제, 또는 서버 문제로 데이터가 정상적으로 로드되지 않는다. → 4에서 데이터를 최신화하지 않고 화면 하단에 해당사항 Toast 로 표시 |
    |  | 3b. 설입 셔틀 운행 시간이 아니다. → 4 에서 데이터를 최신화하지 않고 화면 하단에 해당사항 Toast 로 표시 |
- **Goal 2: 설입 셔틀 대기열 데이터 업데이트**
    
    
    | Goal | 설입 셔틀 대기열 데이터를 수동으로 업데이트 |
    | --- | --- |
    | Primary Actor | 설입 셔틀 이용자 |
    | Precondition | 설입 셔틀 페이지 화면 |
    | Success End | 설입 셔틀 대기열 관련 데이터가 성공적으로 업데이트됨 |
    | Trigger | 새로고침 버튼 클릭 / 해당 화면에서 일정 시간 (30초) 경과 |
    | Success Scenario | 1. 사용자가 업데이트 버튼을 누른다. / 해당 화면에서 일정 시간이 경과된다. |
    |  | 2. 시스템이 서버로부터 대기열 관련 데이터를 로드한다. |
    |  | 3. 화면에 로드한 데이터를 표시하고 하단 텍스트를 최신 업데이트 시각으로 전환한다. |
    | Exceptions | 2a. 사용자의 인터넷 문제, 또는 서버 문제로 데이터가 정상적으로 로드되지 않는다. → 3 에서 데이터를 최신화하지 않고 화면 하단에 해당사항 Toast 로 표시 |
    |  | 2b. 설입 셔틀 운행 시간이 아니다. → 3 에서 데이터를 최신화하지 않고 화면 하단에 해당사항 Toast 로 표시 |

### 4.1.2 Circular Shuttle

- **Goal 1: 순환셔틀의 실시간 위치 확인**
    
    
    | Goal | 순환셔틀의 실시간 위치 확인 |
    | --- | --- |
    | Primary Actor | 순환셔틀 이용자 |
    | Precondition | 모든 팝업이 닫혀 있는 상태 |
    | Success End | 순환셔틀 페이지로 전환, 화면에 순환셔틀의 현재 위치가 노선도 위에 표시됨 |
    | Trigger | 네비게이션 바의 순환셔틀 버튼 클릭 |
    | Success Scenario | 1. 사용자가 순환셔틀 버튼을 클릭한다. |
    |  | 2. 화면이 순환셔틀 페이지로 전환된다. |
    |  | 3. 시스템이 서버로부터 순환셔틀의 현재 위치 데이터를 로드한다. |
    |  | 4. 화면 노선도 위에 로드한 데이터를 표시하고 화면 하단 텍스트를 최신 업데이트 시각으로 전환한다. |
    | Exceptions | 3a. 사용자의 인터넷 문제, 또는 서버 문제로 데이터가 정상적으로 로드되지 않는다. → 4 에서 데이터를 최신화하지 않고 화면 하단에 해당사항 Toast 로 표시 |
    |  | 4a. 운행중인 셔틀이 존재하지 않는다 → 화면 하단에 해당사항 Toast 로 표시 |
- **Goal 2: 순환셔틀의 위치 데이터 업데이트**
    
    
    | Goal | 순환셔틀의 위치 데이터를 수동으로 업데이트 |
    | --- | --- |
    | Primary Actor | 순환셔틀 이용자 |
    | Precondition | 순환셔틀 페이지 화면 |
    | Success End | 순환셔틀 위치 데이터가 성공적으로 업데이트 됨 |
    | Trigger | 새로고침 버튼 클릭 / 해당 화면에서 일정 시간 (30초) 경과 |
    | Success Scenario | 1. 사용자가 새로고침 버튼을 누른다. / 해당 화면에서 일정 시간이 경과된다. |
    |  | 2. 시스템이 서버로부터 위치 데이터를 로드한다. |
    |  | 3. 화면 노선도 위에 로드한 데이터를 표시하고 화면 하단 텍스트를 최신 업데이트 시각으로 전환한다. |
    | Exceptions | 2a. 사용자의 인터넷 문제, 또는 서버 문제로 데이터가 정상적으로 로드되지 않는다. → 3 에서 데이터를 최신화하지 않고 화면 하단에 해당사항 Toast 로 표시 |
    |  | 3a. 운행중인 셔틀이 존재하지 않는다 → 화면 하단에 해당사항 Toast 로 표시 |

### 4.1.3 Timetable

- **Goal 1: 셔틀 시간표 확인**
    
    
    | Goal | 셔틀 시간표 확인 |
    | --- | --- |
    | Primary Actor | 서울대 셔틀 이용자 |
    | Precondition | 모든 팝업이 닫혀 있는 상태 |
    | Success End | 시간표 페이지로 전환, 셔틀 시간표 표시 |
    | Trigger | 네비게이션 바의 시간표 버튼 클릭 |
    | Success Scenario | 1. 사용자가 시간표 버튼을 클릭한다. |
    |  | 2. 화면이 시간표 페이지로 전환된다. |

### 4.1.4 Info

- **Goal 1: 셔틀 또는 분실물 관련 문의**
    
    
    | Goal | 셔틀 또는 분실물 관련 문의 |
    | --- | --- |
    | Primary Actor | 셔틀버스나 분실물과 관련 문의사항이 있는 학생 |
    | Precondition | 모든 팝업이 닫혀 있는 상태 |
    | Success End | 관련 시설 정보가 화면에 표시되어 있는 Info 팝업이 열림 |
    | Trigger | 각 페이지 우측 상단의 Info 버튼 클릭 |
    | Success Scenario | 1. 사용자가 Info 버튼을 클릭한다. |
    |  | 2. 관련 시설 정보가 표시되어 있는 Info 팝업이 열린다. |

## 4.2 User Stories

### 4.2.1 Story 1: Which bus should I take to go home?

- As a: Student intending to use the drop-off shuttle
- I can: Obtain various information about the waiting queue on the drop-off shuttle page
- So that: I can decide whether to use the late-night shuttle as my means of returning home, and when to use it.
- Acceptance Criteria
    - Scenario 1: The user continuously updates the waiting queue status while preparing to return home.
        - Given: Drop-off shuttle page.
        - When: The user clicks the refresh button at the bottom of the screen.
        - Then: The updated waiting queue data is displayed on the screen.

### 4.2.2 Story 2: Where the bus stop should I go?

- As a: A student intending to use the circular shuttle service
- I can: Obtain information on the circular shuttle's current location and my own location
- So that: I can determine which station to go to catch the shuttle and assess if I need to rush based on the bus's location.
- Acceptance Criteria
    - Scenario: The user prepares to go to the building for the next class and continuously updates the shuttle's location.
        - Given: The shuttle tracking page.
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

- Congestion Update Latency: 셔틀버스 줄의 변동을 실시간으로 반영하기 위해 30초 이내로 업데이트 한다.
- GPS Update Latency: 순환 셔틀의 위치는 10초 이내로 업데이트를 한다.
- Scalability: 교내 셔틀의 사용자 수를 고려해 1000명의 동시 접속을 수용할 수 있는 서버를 사용해야한다.
- Handling Out of Scope Problem: 교내 순환 셔틀이 루트를 벗어났을 때 앱에 표기되지 않도록 한다.

# 6. User Interface Requirements
<img width="1312" alt="Shattle_UI_Wireframe" src="https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/90681024/54564461-e99c-4593-96ee-85861ae37178">

