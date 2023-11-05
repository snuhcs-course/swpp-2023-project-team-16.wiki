# Requirements & Specifications v3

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

- As a: 사용자/설입 셔틀을 이용하려는 학생
- I can: 설입 셔틀 페이지에서 대기열에 관한 다양한 정보 얻기
- So that: 하교 수단으로 설입 셔틀을 이용할 지 말 지, 또는 언제 이용할 지 선택 가능
- Acceptance Criteria
    - Scenario 1: 사용자가 하교 준비를 하며 대기열 현황을 계속 업데이트한다.
        - Given: 설입 셔틀 페이지
        - When: 사용자가 화면 하단의 새로고침 버튼을 누를 때마다
        - Then: 짧은 간격마다 계속 대기열 데이터가 업데이트됨

### 4.2.2 Story 2: Where the bus stop should I go?

- As a: 사용자/순환셔틀을 이용하려는 학생
- I can: 순환셔틀 위치정보 얻기
- So that: 어느 정류장에 가는 게 더 좋은지, 뛰어가야 하는지 판단 가능
- Acceptance Criteria
    - Scenario: 사용자가 다음 수업이 있는 건물에 갈 준비를 하며 셔틀 위치를 계속 업데이트한다.
        - Given: 순환셔틀 페이지
        - When: 사용자가 화면 하단의 새로고침 버튼을 누를 때마다
        - Then: 초 단위로 계속 위치 데이터가 업데이트됨

### 4.2.3 Story 3: I want to see the timetable of shuttles

- As a: 사용자/셔틀버스의 시간표가 궁금한 학생
- I can: 시간표 확인
- So that: 어느 시간에 셔틀을 타는 게 효율적인지 판단 가능, 오늘 학교에서 밤을 샌다면 내일 몇 시부터 셔틀을 이용할 수 있는지 확인 가능
- Acceptance Criteria
    - Scenario: 사용자가 시간표를 확인한다.
        - Given: A user is in app
        - When: a user clicks on timetable tab
        - Then: the app displays time table for the corresponding bus.

### 4.2.4 Story 4: I need help. Where should I contact?

- As a: 사용자/셔틀버스나 분실물과 관련된 문의사항이 있는 학생
- I can: Info 확인
- So that: 분실물을 찾으러 갈 때 가야하는 곳 및 연락해야 하는 번호 확인 가능
- Acceptance Criteria
    - Scenario: 사용자가 Info 를 확인한다.
        - Given: A user is in app.
        - When: a user clicks information button,
        - Then: the app displays contact information for the lost center.

# 5. Non-functional Requirements

- Congestion Update Latency: 셔틀버스 줄의 변동을 실시간으로 반영하기 위해 30초 이내로 업데이트 한다.
- GPS Update Latency: 순환 셔틀의 위치는 10초 이내로 업데이트를 한다.
- Scalability: 교내 셔틀의 사용자 수를 고려해 1000명의 동시 접속을 수용할 수 있는 서버를 사용해야한다.
- Handling Out of Scope Problem: 교내 순환 셔틀이 루트를 벗어났을 때 앱에 표기되지 않도록 한다.

# 6. User Interface Requirements
<img width="1312" alt="Shattle_UI_Wireframe" src="https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/c3896591-3965-49e4-9ffe-a33fb95a4224">
