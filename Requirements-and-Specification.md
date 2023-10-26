# Requirements & Specifications

Rev. 2023/10/22 18:00 ver 1.1 (By Siyeon Kim)

- Update GPS update latency

Rev. 2023/10/08 23:00 ver 1.0 (By Hyunjae Roh)

- init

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

- **Goal 1: 설입 셔틀 대기열의 실시간 혼잡도 확인**
    
    
    | Goal | 설입 셔틀 대기열의 실시간 혼잡도 확인 |
    | --- | --- |
    | Primary Actor | 설입 셔틀 이용자 |
    | Precondition | 모든 팝업이 닫혀 있는 상태 |
    | Success End | 설입 셔틀 페이지로 전환, 다음 데이터가 표시됨: 설입 셔틀 대기열 인원, 예상 대기시간, 지나쳐야 하는 버스 대수 |
    | Trigger | 네비게이션 바의 설입 셔틀 버튼 클릭 |
    | Success Scenario | 1. 사용자가 설입 셔틀 버튼을 클릭한다. |
    |  | 2. 화면이 설입 셔틀 페이지로 전환된다. |
    |  | 3. 시스템이 서버로부터 대기열 관련 데이터를 로드한다. |
    |  | 4. 화면에 로드한 데이터를 표시하고 하단 텍스트를 최신 업데이트 시각으로 전환한다. |
    |  | 5. 일정 시간마다 데이터는 자동으로 업데이트되며, 업데이트 시각이 최신화된다. |
    | Exceptions | 3a. 사용자의 인터넷 문제, 또는 서버 문제로 데이터가 정상적으로 업데이트되지 않는다. → 화면 하단에 업데이트 시각 대신 [데이터를 불러오지 못했습니다, 잠시 후 다시 시도하세요] 표시 |
    |  | 5a. 사용자의 인터넷 문제, 또는 서버 문제로 데이터가 정상적으로 로드되지 않는다. → 업데이트 시각을 최신화하지 않음 |
- **Goal 2: 설입 셔틀 대기열 데이터를 수동으로 업데이트**
    
    
    | Goal | 설입 셔틀 대기열 데이터를 수동으로 업데이트 |
    | --- | --- |
    | Primary Actor | 설입 셔틀 이용자 |
    | Precondition | 설입 셔틀 페이지 화면 |
    | Success End | 설입 셔틀 대기열 관련 데이터가 성공적으로 업데이트됨 |
    | Trigger | 새로고침 버튼 클릭 |
    | Success Scenario | 1. 사용자가 업데이트 버튼을 누른다. |
    |  | 2. 업데이트 중… Toast를 띄워 준다. |
    |  | 3. 시스템이 서버로부터 대기열 관련 데이터를 로드한다. |
    |  | 4. 화면에 로드한 데이터를 표시하고 하단 텍스트를 최신 업데이트 시각으로 전환한다. |
    | Exceptions | 3a. 사용자의 인터넷 문제, 또는 서버 문제로 데이터가 정상적으로 로드되지 않는다. → 화면 하단에 업데이트 시각 대신 [데이터를 불러오지 못했습니다, 잠시 후 다시 시도하세요] 표시 |
- **Goal 3: 설입 셔틀 대기열의 시간별 혼잡도 차트 확인 #TODO**
    
    
    | Goal | 설입 셔틀 대기열의 시간별 혼잡도 차트 확인 |
    | --- | --- |
    | Primary Actor | 설입 셔틀 이용자 |
    | Precondition | 설입 셔틀 페이지 화면 |
    | Success End | 혼잡도 차트가 나와있는 팝업이 열림 |
    | Trigger | 화면 우측 하단의 차트 버튼 클릭 |
    | Success Scenario | 1. 사용자가 차트 버튼을 클릭한다. |
    |  | 2. 차트가 그려져 있는 팝업이 열린다. |
    |  | 3. 시스템이 서버로부터 시간별 혼잡도 데이터를 로드한다. |
    |  | 4. 차트에 로드한 데이터를 표시한다. |
    | Exceptions | 3a. 사용자의 인터넷 문제, 또는 서버 문제로 데이터가 정상적으로 로드되지 않는다. → 빈 차트 위에 [데이터를 불러오지 못했습니다, 잠시 후 다시 시도하세요] 표시 |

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
    |  | 4. 화면 노선도 위에 로드한 데이터를 표시하고 화면 최하단 텍스트를 최신 업데이트 시각으로 전환한다. |
    |  | 5. 일정 시간마다 데이터는 자동으로 업데이트되며, 업데이트 시각이 최신화된다. |
    | Exceptions | 3a. 사용자의 인터넷 문제, 또는 서버 문제로 데이터가 정상적으로 로드되지 않는다. → 화면 하단에 업데이트 시각 대신 [데이터를 불러오지 못했습니다, 잠시 후 다시 시도하세요] 표시 |
    |  | 5a. 사용자의 인터넷 문제, 또는 서버 문제로 데이터가 정상적으로 로드되지 않는다. → 업데이트 시각을 최신화하지 않음 |
- **Goal 2: 순환셔틀의 위치 데이터를 수동으로 업데이트**
    
    
    | Goal | 순환셔틀의 위치 데이터를 수동으로 업데이트 |
    | --- | --- |
    | Primary Actor | 순환셔틀 이용자 |
    | Precondition | 순환셔틀 페이지 화면 |
    | Success End | 순환셔틀 위치 데이터가 성공적으로 업데이트 됨 |
    | Trigger | 새로고침 버튼 클릭 |
    | Success Scenario | 1. 사용자가 새로고침 버튼을 누른다. |
    |  | 2. 업데이트 중… Toast를 띄운다. |
    |  | 3. 시스템이 서버로부터 위치 데이터를 로드한다. |
    |  | 4. 화면 노선도 위에 로드한 데이터를 표시하고 화면 최하단 텍스트를 최신 업데이트 시각으로 전환한다. |
    | Exceptions | 3a. 사용자의 인터넷 문제, 또는 서버 문제로 데이터가 정상적으로 로드되지 않는다. → 화면 하단에 업데이트 시각 대신 [데이터를 불러오지 못했습니다, 잠시 후 다시 시도하세요] 표시 |

### 4.1.3 Lost & Found

- **Goal 1: 분실물 목록 확인**
    
    
    | Goal | 분실물 목록 확인 |
    | --- | --- |
    | Primary Actor | 잃어버린 물건을 찾으려는 학생 |
    | Precondition | 모든 팝업이 닫혀 있는 상태 |
    | Success End | 분실물 페이지로 전환, 분실물들이 화면에 표시됨 |
    | Trigger | 네비게이션 바의 분실물 버튼 클릭 |
    | Success Scenario | 1. 사용자가 분실물 버튼을 클릭한다. |
    |  | 2. 화면이 분실물 페이지로 전환된다. |
    |  | 3. 시스템이 서버로부터 분실물 목록 데이터를 로드한다. |
    |  | 4. 물품 데이터를 화면에 표시한다. 사용자는 물품의 사진, 종류, 습득 장소 및 시간에 대한 정보를 알 수 있다. |
    |  | 5. 전체 물품이 화면 상에 표시할 수 있는 것 보다 많은 경우, 사용자는 화면을 아래로 스크롤하여 더 많은 물품을 확인할 수 있다. |
    | Exceptions | 3a. 사용자의 인터넷 문제, 또는 서버 문제로 데이터가 정상적으로 로드되지 않는다.  → 화면 중앙에 [데이터를 불러오지 못했습니다, 잠시 후 다시 시도하세요] 표시 |
    |  | 4a. 분실물 목록이 존재하지 않는다. → 화면 중앙에 [현재 등록된 물품이 존재하지 않습니다] 표시 |
- **Goal 2: 분실물 검색**
    
    
    | Goal | 분실물 검색 |
    | --- | --- |
    | Primary Actor | 잃어버린 물건을 찾으려는 학생 |
    | Precondition | 분실물 페이지 화면, 적절한 검색어가 입력되어 있음 |
    | Success End | 해당 검색어가 포함된 분실물들만 화면에 표시 |
    | Trigger | 검색 버튼 클릭 |
    | Success Scenario | 1. 사용자가 찾으려는 물품의 정보를 검색창에 입력한다. |
    |  | 2. 검색 버튼을 누른다. |
    |  | 3. 시스템이 서버로부터 해당 검색어가 포함된 물품 목록 데이터를 로드한다. |
    |  | 4. 로드한 데이터를 화면에 표시한다. |
    | Exceptions | 2a. 사용자가 검색어 없이/스페이스만 누르고 검색 버튼을 누른다 → 모든 물품 데이터를 보여준다 |
    |  | 3a. 사용자의 인터넷 문제, 또는 서버 문제로 데이터가 정상적으로 로드되지 않는다. → 화면 중앙에 [데이터를 불러오지 못했습니다, 잠시 후 다시 시도하세요] 표시 |
    |  | 4a. 해당 검색어가 포함된 물품이 존재하지 않는다. → 화면 중앙에 [해당 검색어가 포함된 물품이 존재하지 않습니다] 표시 |

### 4.1.4 Timetable

- **Goal 1: 셔틀 시간표 확인**
    
    
    | Goal | 셔틀 시간표 확인 |
    | --- | --- |
    | Primary Actor | 서울대 셔틀 이용자 |
    | Precondition | 모든 팝업이 닫혀 있는 상태 |
    | Success End | 시간표 페이지로 전환, 셔틀 시간표 표시 |
    | Trigger | 네비게이션 바의 시간표 버튼 클릭 |
    | Success Scenario | 1. 사용자가 시간표 버튼을 클릭한다. |
    |  | 2. 화면이 시간표 페이지로 전환된다. |
    |  | 3. 화면에 셔틀 시간표 정보를 표시한다. |

### 4.1.5 Info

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
        - When: 사용자가 시간 정보 우측 상단의 작은 새로고침 버튼을 누를 때
        - Then: 초 단위로 계속 대기열 데이터가 업데이트됨
    - Scenario 2: 사용자가 시간별 예상 혼잡도 차트를 확인한다.
        - Given: 설입 셔틀 페이지
        - When: a user clicks information button and then click the congestion tab
        - Then: 시간별로 분석된 대기열 혼잡도 확인 가능

### 4.2.2 Story 2: Where the bus stop should I go?

- As a: 사용자/순환셔틀을 이용하려는 학생
- I can: 순환셔틀 위치정보 얻기
- So that: 어느 정류장에 가는 게 더 좋은지, 뛰어가야 하는지 판단 가능
- Acceptance Criteria
    - Scenario: 사용자가 다음 수업이 있는 건물에 갈 준비를 하며 셔틀 위치를 계속 업데이트한다.
        - Given: 순환셔틀 페이지
        - When: 사용자가 화면을 위로 스와이프 할 때마다
        - Then: 초 단위로 계속 위치 데이터가 업데이트됨

### 4.2.3 Story 3: How can I find my lost item?

- As a: 사용자/물건을 잃어버린 학생
- I can: 분실물 목록 확인 및 검색
- So that: 분실물을 셔틀에서 잃어버린 게 맞는지, 분실물 목록에 등록되어 있는지 확인 가능, 새로 사야 하는 지 판단 가능
- Acceptance Criteria
    - Scenario 1: 사용자가 분실물들을 하나하나 확인한다.
        - Given: 분실물 페이지
        - When: 화면 상의 물품 정보를 하나씩 확인하면서 아래로 스크롤
        - Then: 화면 상에서 등록된 물품에 대한 정보를 확인 가능
    - Scenario 2: 사용자가 분실물 목록에서 특정 단어가 포함된 물품을 검색한다.
        - Given: 분실물 페이지
        - When: 사용자가 원하는 검색어를 입력 후 검색
        - Then: 화면 상에서 해당 검색어가 포함된 물품만 확인 가능

### 4.2.4 Story 4: I want to see the timetable of shuttles

- As a: 사용자/셔틀버스의 시간표가 궁금한 학생
- I can: 시간표 확인
- So that: 어느 시간에 셔틀을 타는 게 효율적인지 판단 가능, 오늘 학교에서 밤을 샌다면 내일 몇 시부터 셔틀을 이용할 수 있는지 확인 가능
- Acceptance Criteria
    - Scenario: 사용자가 시간표를 확인한다.
        - Given: A user is in app
        - When: a user clicks on timetable tab
        - Then: the app displays time table for the corresponding bus.

### 4.2.5 Story 5: I need help. Where should I contact?

- As a: 사용자/셔틀버스나 분실물과 관련된 문의사항이 있는 학생
- I can: Info 확인
- So that: 분실물을 찾으러 갈 때 가야할 곳 및 연락해야 하는 번호 확인 가능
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

<img width="1717" alt="Shattle_UI_Wireframe" src="https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/6fe0df08-6612-40bd-90a6-9383da08370b">