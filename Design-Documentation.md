# Design Documents
 
> v1.0 Init (10.08 00:00)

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
![Untitled](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/9980c643-457e-4ea5-8b6b-293936f1847b)


2. ClassDiagram for Views(controllers)
![Untitled 1](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/381accea-3266-4884-acdb-46502ef98169)

[https://programmers-sosin.tistory.com/entry/Django-Django-클래스형-뷰-Class-Based-Views-1](https://programmers-sosin.tistory.com/entry/Django-Django-%ED%81%B4%EB%9E%98%EC%8A%A4%ED%98%95-%EB%B7%B0-Class-Based-Views-1)

- 장고에서 클래스형 뷰 사용




## 2.2. Data Models(Back)

[https://dbdiagram.io/d/erd-651fd098ffbf5169f02a9e16](https://dbdiagram.io/d/erd-651fd098ffbf5169f02a9e16)

![Untitled 2](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/5c535a70-4438-4592-9392-114e4ca819ff)


## 2.3. View(Front)

1. Navigation Bar
    - 화면 하단에 고정되어 있다
    - 사용자들은 Navigation Bar의 버튼을 클릭해 화면의 콘텐츠를 바꾼다
    - Button “SNU Station Shuttle”
        - 클릭하면 *onClickSNUStationShuttle()*을 call하고 “SNU Station Shuttle” View를 띄운다
    - Button “Circular Shuttle”
        - 클릭하면 *onClickCircularShuttle()*을 call하고 “Circular Shuttle” View를 띄운다
    - Button “Lost and Found”
        - 클릭하면 *onClickLostandFound()*를 call하고 “Lost and Found” View를 띄운다
    - Button “Time Table”
        - 클릭하면 *onClickTimeTable()*을 call하고 “Time Table” View를 띄운다
2. SNU Station Shuttle
    - 사용자가 앱을 실행하면 가장 먼저 보게 된다
    - 서울대입구행 셔틀버스의 줄의 혼잡도를 다음 세 가지 지표로 보여준다
        - 줄에 서 있는 사람의 수
        - 셔틀버스 탑승까지 걸리는 예상시간
        - 셔틀버스 탑승까지 보내야 하는 버스의 수
    - 혼잡도의 마지막 업데이트 시각과 업데이트 방법을 TextView로 보여준다
    - 사용자가 새로고침 버튼을 클릭하면 업데이트된 혼잡도 데이터를 받아오고 “SNU Station Shuttle” View를 Refresh한다
    - Button “Chart”
        - 클릭하면 *onClickChart()*를 call하고 “SNU Station Shuttle Chart” View를 팝업으로 띄운다
    - Button “Info”
        - 클릭하면 *onClickInfo()*를 call하고 “Info” View를 팝업으로 띄운다
3. SNU Station Shuttle Chart
    - 이전의 데이터로부터 예상 혼잡도의 그래프를 보여준다
        - 그래프 레퍼런스
            ![%EC%A0%9C%EB%AA%A9_%EC%97%86%EC%9D%8C](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/87081ba6-3b7f-4fbd-ad5c-081b80b9bb0a)


        - 그래프의 데이터는 주기적으로 업데이트된다

4. Circular Shuttle
    - 현재 셔틀버스의 대략적인 위치를 교내 지도 위에 보여준다
    - 사용자가 새로고침 버튼을 클릭하면 업데이트된 셔틀버스의 위치를 받아오고 “Circular Shuttle” View를 Refresh한다
    - 사용자들은 이미지 안에 적혀있는 정류장 간 소요시간을 보고 셔틀도착 시간을 예상할 수 있다
    - Button “Info”
        - 클릭하면 *onClickInfo()*를 call하고 “Info” View를 팝업으로 띄운다
5. Lost and Found
    - 분실물의 목록을 보여준다
    - EditText “Search Keyword”
        - 사용자가 검색하고 싶은 단어를 입력할 수 있다
    - Button “Search”
        - 클릭하면 *onClickSearch()*를 call하고 “Search Keyword” EditText에 입력한 Text를 포함하고 있는 분실물 목록을 보여준다
    - Button “Info”
        - 클릭하면 *onClickInfo()*를 call하고 “Info” View를 팝업으로 띄운다
6. Time Table
    - Image “SNU Shuttle Time Table”
        - 서울대입구행 셔틀버스 시간표를 보여준다
    - Image “Circular Shuttle Time Table”
        - 순환 셔틀버스 시간표를 보여준다
7. Info
    - 캠퍼스 관리과, 관악캠퍼스 분실물센터의 위치와 연락처를 보여준다

## 3. Implementation Details

- Implementation Details
    - Explain the **APIs** mentioned in the “System Architecture.”
    - Specify any **external libraries** you're using.
    - If you have anything else you wish to clarify about your system (e.g.:
        
        specific scheduling algorithm to reduce response latency, specific design
        
        choices...), add them here.
        
![Untitled 3](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/43f00106-0f37-4d97-a43b-f22ea94d6bbb)

### Functions for ML

Yolov8(pytorch) 모델로 object detection task 수행 (Django 내부에서 실행)

파이토치 + 장고 깃헙: [https://github.com/stefanbschneider/pytorch-django](https://github.com/stefanbschneider/pytorch-django)

Yolov8 깃헙: [https://github.com/ultralytics/ultralytics](https://github.com/ultralytics/ultralytics)

파이토치 사용법: [https://stefanbschneider.github.io/blog/pytorch-django](https://stefanbschneider.github.io/blog/pytorch-django)

### API for GPS

Android Location API를 사용해 순화셔틀 기사님의 GPS 정보를 가져옴.

실습과 동일하게 getLastLocation(), requestLocationUpdates() 함수를 이용

# Testing Plan

## 1. Unit Test

- Coverage Goal: 90%
- Framework
    - Android Java: Junit
    - Django: python.unittest

## 2. Integration Test

- Framework

## 3. Acceptance Test

모든 Use Case(성공, 예외) 및 User Story 테스트
***
