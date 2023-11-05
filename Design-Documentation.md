# Design Documents v3

Rev. 2023/11/05 23:00 ver 1.2 (By Hyunjae Roh)

- Update Frontend Class Diagram, Components & Algorithm, View
- Update Backend Class Diagram, Models
- Update Testing Plan

Rev. 2023/10/22 18:30 ver 1.1 (By Siyeon Kim)

- Update Google Maps position in System Architecture
- Update Frontend Class Diagram
- Update Frontend Components & Algorithm
- Update Backend Class Diagram (models / views)
- Update Front View (naming)
- Remove redundant APIs
- Update ML & GPS implementation details
- Update test coverage goal

# System Design

## 1. System Architecture
![KakaoTalk_20231030_223102053](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/cf79d658-20ba-4eec-b722-6b8afa3bcfe7)

## 2. Class Diagrams and Data Models

## 2.1. Class Diagrams

### 2.1.1 Frontend

1. Frontend Class Diagrams
    
![Class_Diagram_v2](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/05c61681-fc86-4f84-bc75-40dea62cac1b)

    
2. Frontend Components & Algorithm
    - **MainActivity**
        - setupWithNavController(): Station, Circular, Lostnfound, Timetable  Fragment 를 각각 최상단 Fragment 로 설정하고 해당 뷰에 대한 네비게이션을 설정 (startDestination = Station, defaultNavHost = false)
        - showInfo(): InfoFragment 를 Dialog 형태로 엶
    - **DropoffFragment**
        - **DataSource**
            - sharedPreference 에 currentLine, currentLine_prev 저장. currentLine_prev 는 currentLine 의 값이 유효하지 않을 때 화면에 표시하기 위한 리소스
        - **Repository**
            - refreshCurrentLine(): 서버 call GET ‘/dropoff/waiting-time’ 을 수행하고 DataSource 에 저장. call 이 유효하지 않은 경우 ERROR-VALUE 를 저장
        - **UseCase**
            - refreshData(): Repository 의 refreshCurrentLine() 호출
            - getCurrentLine(): DataSource 의 currentLine 반환
            - getCurrentLine_prev(): DataSource 의 currentLine_prev 반환
            - isValidResponse(): DataSource 의 currentLine 이 유효한 값인지 확인 (서버 호출이 실패해서 Error-Value -3/-4/-5 가 저장되어있는지 확인 )
            - isNoShuttle(): DataSource 의 currentLine 이 유효한 값인지 확인 (셔틀이 운행 종료되어서 Error-Value  -1 이 저장되어있는지 확인)
        - **ViewModel**
            - getUIState(): uiState 반환
            - getData(): DataSource 의 CurrentLine 데이터가 유효한 값인지 확인. 유효하다면 데이터를 UIState 에 저장. 유효하지 않다면 이전 데이터 (CurrentLine_prev, 화면에 표시할 수 있는 데이터) 를 저장하고 유효하지 않은 이유에 대해 showToastMessage() 호출
            - notifyRefresh(): UseCase 의 refreshData() 호출
            - getToastMessage(): toastMessage 반환
            - showToastMessage(): toastMessage 의 value 설정
        - **UI**
            - updateUI(): changeTextView(), changeVisualView, changeUpdatedTime() 호출
            - changeTextView(): UIState 에 저장되어 있는 값들로 화면 text 변경 (숫자 bold)
            - changeVisualView(): ConstraintLayout 위에 imgv_man 의 bias 설정. numPeople 을 기반으로 화면의 사람 이미지가 좌우로 이동
            - changeUpdatedTime(): 새로고침 버튼 하단의 업데이트 시간 변경
        - **Handler**: 일정 시간 마다 자동으로 데이터를 업데이트하기 위한 component. 30초마다 ViewModel 의 notifyRefresh(), getData() 호출
        - **bt_refresh.setOnClickListener()**: 새로고침 버튼이 눌러질 때 데이터를 업데이트. ViewModel 의 notifyRefresh(), getData() 호출
    - **CircularFragment**
        - **DataSource**
            - sharedPreference 에 runningBuses, runningBuses_prev 저장. runningBuses_prev 는 runningBuses 의 값이 유효하지 않을 때 화면에 표시하기 위한 리소스
        - **Repository**
            - refreshRunningBuses(): 서버 call GET ‘/circular/location’ 을 수행하고 DataSource 에 저장. call 이 유효하지 않은 경우 numBusesRunning 에 ERROR-VALUE 를 저장
        - **UseCase**
            - refreshData(): Repository 의 refreshRunningBuses() 호출
            - getRunningBuses(): DataSource 의 runningBuses 반환
            - getRunningBuses_prev(): DataSource 의 runningBuses_prev 반환
            - getErrorId(): DataSource 의 runningBuses 의 numBusesRunning 반환. (서버 호출이 실패했다면  Error-Value -3/-4/-5 가 반환됨)
        - **ViewModel**
            - setGoogleMap(): _googleMap 의 value 설정
            - getUIState(): uiState 반환
            - getData(): DataSource 의 RunningBuses 데이터가 유효한 값인지 확인. 유효하다면 데이터를 UIState 에 저장. 만약 현재 운행중인 셔틀이 없어서 numBusesRunning 가 0 이라면 해당사항에 대해 showToastMessage() 호출. 데이터가 유효하지 않다면 이전 데이터 (runningBuses_prev, 화면에 표시할 수 있는 데이터) 를 저장하고 유효하지 않은 이유에 대해 showToastMessage() 호출.
            - notifyRefresh(): UseCase 의 refreshData() 호출
            - getToastMessage(): toastMessage 반환
            - showToastMessage(): toastMessage 의 value 설정
        
        - **UI**
            - updateUI(): showCurrentLocationsOfBus(), changeUpdatedDateTime() 호출
            - showCurrentLocationsOfBus(): 현재  UIState 값에 저장되어있는 버스들의 위치를 GoogleMap 에 Marker 로 표시
            - changeUpdatedTime(): 새로고침 버튼 하단의 업데이트 시간 변경
            - customizeGoogleMap(): GoogleMap 의 시작 화면 (위치, zoomLevel) 설정. showBusStopLocations(), showRoute() 호출
            - showBusStopLocations(): 버스 정류장들의 위치를 GoogleMap 에 Marker 로 표시
            - showRoute(): 셔틀버스의 경로를 GoogleMap 에 PolyLine 으로 표시
        - **Handler**: 일정 시간 마다 자동으로 데이터를 업데이트하기 위한 component. 30초마다 ViewModel 의 notifyRefresh(), getData() 호출
        - **bt_refresh.setOnClickListener()**: 새로고침 버튼이 눌러질 때 데이터를 업데이트. ViewModel 의 notifyRefresh(), getData() 호출
    - **TimetableFragment**
    - **InfoDialog**
        - **closeButton**: Dialog 를 닫기 위한 버튼

### 2.1.2 Backend

1. ClassDiagram for Models
![Untitled](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/0055c256-0aec-49d1-91ad-dca0c83e6399)


2. ClassDiagram for Views(controllers)
![Untitled 1](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/d46dd2b7-d522-4217-a0aa-dc4340beb5b3)

## 2.2. Data Models(Back)
![Untitled 2](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/cac29bf7-57ac-4607-9f14-52d2098b7232)

## 2.3. View (Front)

1. Navigation Bar
    - 화면 하단에 고정되어 있다.
    - 사용자들은 Navigation Bar의 버튼을 클릭해 화면의 콘텐츠를 바꾼다.
    - Button “Dropoff Shuttle”
        - 클릭하면 “서울대입구” 화면으로 전환된다.
    - Button “Circular Shuttle”
        - 클릭하면 “순환셔틀” 화면으로 전환된다.
    - Button “Time Table”
        - 클릭하면 “시간표” 화면으로 전환된다.
2. 서울대입구
    - 사용자가 앱을 실행하면 가장 먼저 보게 된다.
    - 서울대입구행 셔틀버스의 줄의 혼잡도를 다음 세 가지 지표로 보여준다.
        - 셔틀버스 탑승까지 걸리는 예상시간
        - 셔틀버스 탑승까지 보내야 하는 버스의 수
        - 대기열에 서 있는 사람의 대략적인 인원
    - 또한, 화면에 대기열을 시각적으로 표현해서 사용자는 자신이 어디쯤에 줄을 서게 될 지 직관적으로 알 수 있다.
    - 사용자가 새로고침 버튼을 클릭하거나, 일정 시간이 지날 때마다 대기열 데이터를 다시 받아오고 화면에 표시되는 정보를 새로고침한다.
3. 순환셔틀
    - 현재 셔틀버스의 위치를 지도 위에 보여준다. 지도에는 정류장과 노선도가 표시되어 있다.
    - 사용자가 새로고침 버튼을 클릭하거나, 일정 시간이 지날 때마다 셔틀버스의 위치 정보를 다시 받아오고 화면에 표시되는 현재 셔틀버스의 위치를 업데이트한다.
    - 사용자들은 지도 안에 적혀있는 정류장 간 소요시간을 보고 셔틀버스의 도착 시간을 예상할 수 있다.
4. 시간표
    - 학교에서 운영하는 셔틀 버스에 대한 시간표를 보여준다.
5. Info (Dialog)
    - 캠퍼스 관리과, 관악캠퍼스 분실물센터의 위치와 연락처를 보여준다.

## 3. Implementation Details

### API List

![스크린샷 2023-11-05 190520.png](Design%20Documents%20v3%207dd03792f9b748e0a1b855916deb7129/%25EC%258A%25A4%25ED%2581%25AC%25EB%25A6%25B0%25EC%2583%25B7_2023-11-05_190520.png)

### Functions for ML

Detr, Yolov8 중 성능이 좋은 모델을 선택

Yolov8(pytorch) 모델로 object detection task 수행 (외부 ML 서버 사용하여 inference 수행)

전체 queue를 하나로 인식하는 annotation을 가진 데이터 셋 구축 후, 이에 대응하는 사람 수와 labeling하여 training을 진행

### ML Reference

파이토치 + 장고 깃헙: [https://github.com/stefanbschneider/pytorch-django](https://github.com/stefanbschneider/pytorch-django)

Yolov8 깃헙: [https://github.com/ultralytics/ultralytics](https://github.com/ultralytics/ultralytics)

파이토치 사용법: [https://stefanbschneider.github.io/blog/pytorch-django](https://stefanbschneider.github.io/blog/pytorch-django)

Detr 깃헙: [https://github.com/facebookresearch/detr](https://github.com/facebookresearch/detr)

Detr custom dataset 제작: [https://blog.roboflow.com/train-detr-on-custom-dataset/](https://blog.roboflow.com/train-detr-on-custom-dataset/)

### API for GPS

Google Maps API를 사용해 순환셔틀 기사님의 GPS 정보를 가져옴.

# Testing Plan

## 1. Unit Test

- Frontend: junit, mockito 이용
    - DataSource: get, sotre 함수 테스트
    - DataRepository: refreshData 함수 테스트, response 에 따라 DataSource 에 저장되는 값 테스트
    - UseCase: refresh, get 함수 테스트, 데이터가 에러값인지 확인하는 함수 테스트
    - ViewModel: LiveData 인 UIState 테스트
- Backend: Django: django.test 의 TestCase, Client 이용 → coverage로 test/report
    - `RetrieveWaitingTimeTest`, `RetrieveCircularBusesLocationTest`, `RetrieveCircularBusTest`, `UpdateCircularBusLocationTest`
    - `coverage run [manage.py](http://manage.py/) test` 로 test 실행
    - `coverage report` 를 통해 coverage 확인

## 2. UI Test

- espresso 이용
- MainActivity
    - 바텀네비게이션 테스트 (화면전환)
    - 팝업 로직 테스트
- Dropoff, Circular
    - Fragment, UI 테스트
        - 처음 화면전환 후 데이터 초기화
        - 데이터 업데이트
        - toast 메세지

## 3. Acceptance Test

- 모든 Use Case(성공, 예외) 및 User Story 테스트