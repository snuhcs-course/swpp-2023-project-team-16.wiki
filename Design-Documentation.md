# Design Documents

Rev. 2023/10/22 18:30 ver 1.1 (By Siyeon Kim)
- Update Google Maps position in System Architecture
- Update Frontend Class Diagram
- Update Frontend Components & Algorithm
- Update Backend Class Diagram (models / views)
- Update Front View (naming)
- Remove redundant APIs
- Update ML & GPS implementation details
- Update test coverage goal

Rev. 2023/10/08 23:00 ver 1.0 (By Hyunjae Roh)
- init

# System Design

## 1. System Architecture
![system_architecture](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/76062959/43155a93-ae5c-43e9-981a-97d9d2077809)

## 2. Class Diagrams and Data Models

## 2.1. Class Diagrams

### 2.1.1 Frontend
1. Frontend Class Diagrams
![components](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/76062959/c1b6b8eb-2ab6-4b9c-963f-ab28f9141ae8)
    
2. Frontend Components & Algorithm
    1. MainActivity
        - setupWithNavController(): Station, Circular, Lostnfound, Timetable  Fragment 를 각각 최상단 Fragment 로 설정하고 해당 뷰에 대한 네비게이션을 설정 (startDestination = Station, defaultNavHost = false)
        - showInfo(): InfoFragment 를 Dialog 형태로 엶
    2. StationFragment
        - refreshData(): stationData 에서 refreshWaitingTimeData() 호출
        - StationData.refreshWaitingTimeData(): `GET ‘/dropoff/waiting-time’` 을 call 하고 대기열 관련 데이터를 numberOfPeopleWaitingLine, numberOfNeededBus, waitingTimeInMin 에 저장,  *call 이 실패했다면 null 저장*
        - showWaitingData(): 대기열 관련 데이터 정보를 현재 화면 visualView 와 textView 에 적용 (데이터가 유효하지 않은 경우 에러 Toast 출력)
        - refreshVeiw(): refreshData() 와 showWaitingData() 를 수행 (refreshButton 이 클릭되었을 때, 또는 10초마다)
        - showCart(): CongestionGraphFragment 를 Dialog 형태로 엶
    3. Circular Shuttle
        - customizeGoogleMap(): googleMap 시작 카메라 설정, showBusStopLocations(), showRoute() 호출
        - showBusStopLocations(): googleMap 에 버스 정류장 위치 마커로 표시
        - showRoute(): googleMap 에 순환셔틀 경로 polyline 으로 표시
        - refreshData(): circularData 에서 refreshCurrentBusLocation() 호출
        - CircularData.refreshCurrentBusLocation(): `GET ‘/circular/location’` 를 call하고 현재 순환셔틀버스들의 새 위치 보여줌
        - showCurrentLocationsOfBus(): currentBusLocations 에 저장되어 있는 버스들의 위치를 googleMap 에 마커로 표시
        - refreshView(): refreshData(), showCurrentLocationsOfBus() 호출 (refreshButton 이 클릭되었을 때, 또는 10초마다)
    4. Lost and Found
        - onClickSearch(*keyword: string*) - `GET ‘/lost-item?keyword=*keyword*’`를 call하고 “Lost items” ListView를 업데이트한다
    5. SNU Station Shuttle Chart
        - getPredictedCongestionData() - `GET ‘/dropoff/congestion-data’`를 call하고 “predicted congestion” ChartView를 업데이트한다

   
### 2.1.2 Backend

1. ClassDiagram for Models

![Model ClassDiagram](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/76062959/f977ae88-33a5-43d5-97b0-963e8cbecc09)


2. ClassDiagram for Views(controllers)
- 장고에서 클래스형 뷰 사용
![View ClassDiagram](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/76062959/0210a8e4-7dd8-44c4-9b76-6bc2ba5371c3)



## 2.2. Data Models(Backend)
![ERD](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/76062959/1356262c-1798-495f-b2e8-f3a0f2143324)


## 2.3. View(Front)

1. Navigation Bar
    - 화면 하단에 고정되어 있다
    - 사용자들은 Navigation Bar의 버튼을 클릭해 화면의 콘텐츠를 바꾼다.
    - Button “SNU Station Shuttle”
        - 클릭하면 “서울대입구” 화면으로 전환된다.
    - Button “Circular Shuttle”
        - 클릭하면 “순환셔틀” 화면으로 전환된다.
    - Button “Lost and Found”
        - 클릭하면 “분실물센터” 화면으로 전환된다.
    - Button “Time Table”
        - 클릭하면 “시간표” 화면으로 전환된다.
2. 서울대입구
    - 사용자가 앱을 실행하면 가장 먼저 보게 된다.
    - 서울대입구행 셔틀버스의 줄의 혼잡도를 다음 세 가지 지표로 보여준다.
        - 셔틀버스 탑승까지 걸리는 예상시간
        - 셔틀버스 탑승까지 보내야 하는 버스의 수
        - 대기열에 서 있는 사람의 대략적인 인원
    - 사용자가 새로고침 버튼을 클릭하거나, 일정 시간이 지날 때마다 대기열 데이터를 다시 받아오고 화면에 표시되는 정보를 새로고침한다.
    - Button “Chart”
        - 클릭하면 “Congestion Graph” 를 Dialog 로 띄운다.
3. 혼잡도 그래프 (Dialog)
    - 이전의 데이터로부터 예상 혼잡도의 그래프를 보여준다
        - 그래프 레퍼런스
            ![%EC%A0%9C%EB%AA%A9_%EC%97%86%EC%9D%8C](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/87081ba6-3b7f-4fbd-ad5c-081b80b9bb0a)


        - 그래프의 데이터는 주기적으로 업데이트된다

4. 순환셔틀
    - 현재 셔틀버스의 위치를 지도 위에 보여준다. 지도에는 정류장과 노선도가 표시되어 있다.
    - 사용자가 새로고침 버튼을 클릭하거나, 일정 시간이 지날 때마다 셔틀버스의 위치 정보를 다시 받아오고 화면에 표시되는 현재 셔틀버스의 위치를 업데이트한다.
    - 사용자들은 지도 안에 적혀있는 정류장 간 소요시간을 보고 셔틀버스의 도착 시간을 예상할 수 있다.
5. 분실물센터
    - 분실물의 목록을 보여준다
    - EditText “Search Keyword”
        - 사용자가 검색하고 싶은 단어를 입력할 수 있다
    - Button “Search”
        - 클릭하면 *onClickSearch()*를 call하고 “Search Keyword” EditText에 입력한 Text를 포함하고 있는 분실물 목록을 보여준다
6. 시간표
    - Image “Shuttle Bus Time Table”
        - 학교에서 운영하는 셔틀 버스에 대한 시간표를 보여준다 
7. Info (Dialog)
    - 캠퍼스 관리과, 관악캠퍼스 분실물센터의 위치와 연락처를 보여준다.


## 3. Implementation Details

### API List
        
![APIlist](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/76062959/080bc66e-49fb-4124-b51d-81a8cb3d381b)

### Functions for ML

- Detr, Yolov8 중 성능이 좋은 모델을 선택
- Yolov8(pytorch) 모델로 object detection task 수행 (외부 ML 서버 사용하여 inference 수행)
- 전체 queue를 하나로 인식하는 annotation을 가진 데이터 셋 구축 후, 이에 대응하는 사람 수와 labeling하여 training을 진행

### ML Reference
- 파이토치 + 장고 깃헙: https://github.com/stefanbschneider/pytorch-django
- Yolov8 깃헙: https://github.com/ultralytics/ultralytics
- 파이토치 사용법: https://stefanbschneider.github.io/blog/pytorch-django
- Detr 깃헙: https://github.com/facebookresearch/detr
- Detr custom dataset 제작: https://blog.roboflow.com/train-detr-on-custom-dataset/


### API for GPS

- Google Maps API를 사용해 순환셔틀 기사님의 GPS 정보를 가져옴


# Testing Plan

## 1. Unit Test

- Coverage Goal: 80%
- Framework
    - Android Java: junit, mockito
    - Django: python.unittest

## 2. Integration Test

- 시스템의 모든 컴포넌트가 잘 동작하는지 테스트

## 3. Acceptance Test

- 모든 Use Case(성공, 예외) 및 User Story 테스트
***
