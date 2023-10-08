# Design Documents

> v1.0 Init (10.08 00:00)

# System Design

## 1. System Architecture

![system architecture.PNG](Design%20Documents%20d6e883bbb6804987b0a0061022e7cd9f/system_architecture.png)

## 2. Class Diagrams and Data Models

## 2.1. Class Diagrams

### 2.1.1 Frontend

1. Frontend Components
    
    ![components.png](Design%20Documents%20d6e883bbb6804987b0a0061022e7cd9f/components.png)
    
2. Frontend Class Diagrams
    
    ![Class Diagram.png](Design%20Documents%20d6e883bbb6804987b0a0061022e7cd9f/Class_Diagram.png)
    
3. Frontend Algorithm
    1. Navigation Bar
        - onClickSNUStation() - “SNU Station Shuttle” View를 redirect한다
        - onClickCircular() - “Circular Shuttle” View를 redirect한다
        - onClickLostandFound() - “Lost and Found” View를 redirect한다
        - onClickTimeTable() - “Time Table” View를 redirect한다
    2. SNU Station Shuttle
        - getCongestion() - GET ‘/dropoff/waiting-time’을 call하고 “congestion”, “time-to-wait”, “bus-to-wait” TextView를 업데이트한다
        - onClickChart() - “SNU Station Shuttle Chart” View를 팝업 형태로 띄운다
        - onClickInfo() - “Info” View를 팝업 형태로 띄운다
        - onClickRefresh() - getCongestionSNUStation()을 call하고 “update time” TextView를 현재 시각으로 업데이트한다
    3. Circular Shuttle
        - getShuttleGPS() - PUT ‘/circular/buses’를 call하고 “shuttle icon” Image의 화면 상의 위치를 업데이트한다
        - onClickInfo() - “Info” View를 팝업 형태로 띄운다
        - onClickRefresh() - getShuttleGPS()를 call하고 “update time” TextView를 현재 시각으로 업데이트한다
    4. Lost and Found
        - onClickSearch(*keyword: string*) - GET ‘/lost-item?keyword=*keyword*’를 call하고 “Lost items” ListView를 업데이트한다
        - onClickInfo() - “Info” View를 팝업 형태로 띄운다
    5. SNU Station Shuttle Chart
        - getPredictedCongestionData() - GET ‘/dropoff/congestion-data’를 call하고 “predicted congestion” ChartView를 업데이트한다

### 2.1.2 Backend



1. ClassDiagram for Models
![Untitled](Design%20Documents%20d6e883bbb6804987b0a0061022e7cd9f/Untitled.png)

2. ClassDiagram for Views(controllers)

[https://programmers-sosin.tistory.com/entry/Django-Django-클래스형-뷰-Class-Based-Views-1](https://programmers-sosin.tistory.com/entry/Django-Django-%ED%81%B4%EB%9E%98%EC%8A%A4%ED%98%95-%EB%B7%B0-Class-Based-Views-1)

- 장고에서 클래스형 뷰 사용

![Untitled](Design%20Documents%20d6e883bbb6804987b0a0061022e7cd9f/Untitled%201.png)

## 2.2. Data Models(Back)

[https://dbdiagram.io/d/erd-651fd098ffbf5169f02a9e16](https://dbdiagram.io/d/erd-651fd098ffbf5169f02a9e16)

![Untitled](Design%20Documents%20d6e883bbb6804987b0a0061022e7cd9f/Untitled%202.png)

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
            
            ![제목 없음.png](Design%20Documents%20d6e883bbb6804987b0a0061022e7cd9f/%25EC%25A0%259C%25EB%25AA%25A9_%25EC%2597%2586%25EC%259D%258C.png)
            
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
        

![Untitled](Design%20Documents%20d6e883bbb6804987b0a0061022e7cd9f/Untitled%203.png)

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