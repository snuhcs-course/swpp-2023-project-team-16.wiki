# Design Documents final

Rev. 2023/12/10 ver 1.5

- Update System Architecture (by Sunwoo Hong)
- Update Frontend Class Diagram, Components & Algorithm, View (by Hyunjae Roh)
- Update Frontend Testing Plan (by Hyunjae Roh)
- Update Backend Testing Plan (by Siyeon Kim)
- Update API List (by Siyeon Kim)
- Update Functions for ML (by Sunwoo Hong)
- Update ML Accuracy (by Sunwoo Hong)

Rev. 2023/12/03 23:00 ver 1.4 (By Jaewon Kim)

- Update Backend Class Diagram, Models
- Revise GPS API
- ‘Add Number of People Function into Implementation Details

Rev. 2023/11/19 23:00 ver 1.3 (By Sunwoo Hong)

- Update System Architecture
- Update Frontend Class Diagram, Components & Algorithm, View
- Update Backend Class Diagram, Models
- Implementation Details
- Update Testing Plan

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
  ![Untitled](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/5cac3fd5-9896-420f-acf5-7da994240d5a)

## 2. Class Diagrams and Data Models

## 2.1. Class Diagrams

### 2.1.1 Frontend

1. Frontend Class Diagrams
  ![ClassDiagram drawio](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/9dd431dc-10af-41e4-9ef9-2d60a5028661)

    
2. Frontend Components & Algorithm
    - **MainActivity**
        - **`setupWithNavController()`**: Set Dropoff, Circular, Timetable Fragment as top fragments and set up their navigation (startDestination = Dropoff, defaultNavHost = false).
        - **`showInfo()`**: Opens the InfoDialog
    - **Dropoff**
        - **DropoffDataSource**
            - Saves `currentLine` and `currentLine_prev` in SharedPreference. `currentLine_prev` is a resource to display on the screen when the value of `currentLine` is not valid.
        - **DropoffRepository**
            - **`refreshCurrentLine()`**: Performs a server call `GET '/dropoff/waiting-time'` and saves it in DataSource. If the call is not valid, saves ERROR-VALUE. Calls `callback.onComplete()` or `callback.onFailure()` to notify the ViewModel when the call ends.
        - **DropoffUseCase**
            - **`refreshData()`**: Calls Repository’s `refreshCurrentLine()`.
            - **`getCurrentLine()`**: Returns `currentLine` from DataSource.
            - **`getCurrentLine_prev()`**: Returns `currentLine_prev` from DataSource.
            - **`isValidResponse()`**: Checks if `currentLine` in DataSource is a valid value (checks if Error-Value -3/-4/-5 is saved due to server call failure).
            - **`isNoShuttle()`**: Checks if `currentLine` in DataSource is a valid value (checks if Error-Value -1 is saved indicating shuttle service ended).
        - **DropoffViewModel**
            - **`getUIState()`**: Returns `uiState`.
            - **`getNetworkRequestStatus()`***:* Returns `networkRequestStatus`.
            - **`getToastMessage()`**: Returns `toastMessage`**.**
            - **`notifyRefresh()`**: Calls UseCase’s `refreshData()`.
            - **`getData()`**: Checks if CurrentLine data from DataSource is valid. If valid, saves data in UIState. If not, saves previous data (`CurrentLine_prev`, data that can be displayed on screen) and calls `showToastMessage()` to explain the reason for invalidity.
            - **`showToastMessage()`**: Sets the value of `toastMessage`.
        - **DropoffUI**
            - **`updateUI()`**: Calls `changeTextView()`, `changeVisualView`, `changeUpdatedTime()`.
            - **`changeTextView()`**: Changes screen text using values stored in UIState (use `SpannableStringBuilder`).
            - **`changeVisualView()`**:
                - Sets bias of person image on ConstraintLayout based on `numPeople`. Moves the image of people on the screen based on the number of people.
                - Sets animation for the person image (blinking).
                - Changes the color of the bus images based on the number of remaining buses.
            - **`changeUpdatedTime()`**: Changes the update time below the refresh button. (the time button was clicked)
        - **DropoffFragment**
            - **`Handler, refreshRunnable`**: Component for auto-updating data at regular intervals. Calls ViewModel’s `notifyRefresh()` every 30 seconds.
            - **`bt_refresh.setOnClickListener()`**: Updates data when refresh button is pressed. Calls ViewModel’s `notifyRefresh()`.
    - **Circular**
        - **CircularDataSource**
            - Saves `runningBuses` and `runningBuses_prev` in sharedPreference. `runningBuses_prev` is a resource for display when `runningBuses` value is not valid.
        - **CircularRepository**
            - **`refreshRunningBuses()`**: Performs server call `GET '/circular/location'` and saves it in DataSource. If the call is not valid, saves ERROR-VALUE in `numBusesRunning`. Calls `callback.onComplete()` or `callback.onFailure()` to notify ViewModel when the call ends.
        - **CircularUseCase**
            - **`refreshData()`**: Calls Repository’s `refreshRunningBuses()`.
            - **`getRunningBuses()`**: Returns `runningBuses` from DataSource.
            - **`getRunningBuses_prev()`**: Returns `runningBuses_prev` from DataSource.
            - **`getErrorId()`**: Returns `numBusesRunning` from `runningBuses` in DataSource. (Returns Error-Value -3/-4/-5 if server call fails)
        - **CircularViewModel**
            - **`getUIState()`**: Returns `uiState`.
            - **`getNetworkRequestStatus()`***:* Returns `networkRequestStatus`.
            - **`getGpsTrackingStatus()`***:* Returns `gpsTrackingStatus`.
            - **`getToastMessage()`**: Returns `toastMessage`.
            - **`getData()`**: Checks if RunningBuses data from DataSource is valid. If valid, saves data in UIState. If `numBusesRunning` is 0 indicating no shuttles running, calls `showToastMessage()`. If data is not valid, saves previous data (`runningBuses_prev`, displayable data) and calls `showToastMessage()` to explain the reason for invalidity.
            - **`notifyRefresh()`**: Calls UseCase’s `refreshData()`.
            - **`showToastMessage()`**: Sets the value of `toastMessage`
        - **CircularUI**
            - **`updateUI()`**: Calls `drawCurrentLocationsOfBus()`, `changeUpdatedDateTime()`.
            - **`drawCurrentLocationsOfBus()`**: Displays the current locations of buses stored in UIState on GoogleMap.
            - **`changeUpdatedTime()`**: Changes the update time below the refresh button.
            - **`drawUserLocation()`**: Displays the user's current location on GoogleMap.
            - **`customizeGoogleMap()`**: Sets GoogleMap’s initial screen (location, zoom level, bounds). Displays bus routes and bus stops.
        - **CircularFragment**
            - **`Handler, refreshRunnable`**: Component for auto-updating data at regular intervals. Calls ViewModel’s `notifyRefresh()` every 30 seconds.
            - **`bt_refresh.setOnClickListener()`**: Updates data when refresh button is pressed. Calls ViewModel’s `notifyRefresh()`.
            - **`bt_gps.setOnClickListener()`**: Calls `toggleUserLocationTracking()`.
            - **`toggleUserLocationTracking()`:** Calls `stopLocationTracking()` if currently tracking user location, otherwise calls `startLocationTracking()`.
            - **`startLocationTracking()`**: Starts locationRequest and calls UI’s `drawUserLocation()` for the locationResult.
    - **TimetableFragment**
    - **InfoDialog.closeButton**: Button to close the Dialog.
    - **Algorithm on main(Dropoff/Circular) Fragment:**
        - If user clicks refresh button or 30 seconds was passed, call `ViewModel.notifyRefresh()`
        - `ViewModel.notifyRefresh()` → `UseCase.refreshData()` → `Repository.refreshXXData()` (server call)→ `DataSource.storeXXData()`
        - If all sequences are finished, the value of `ViewModel.networkRequestStatus` is changed to true.
        - If `networkRequestStatus` is changed to true, call `ViewModel.getData()`. Change the value of `ViewModel.UIState`
        - If `UIState` is changed, call `updateUI()` for each Fragment. Now the user can see view with updated data.

### 2.1.2 Backend

1. ClassDiagram for Models

    ![Untitled 1](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/ba8b1b16-c2a8-4a4e-81b7-61cd67a14001)


2. ClassDiagram for Views(controllers)

    ![Untitled 2](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/648dab70-8149-4b58-836b-0cda07909a08)

## 2.2. Data Models(Back)

    
    ![Untitled 3](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/684a9cc7-45ee-4847-83da-104d67862dd7)


## 2.3. View (Frontend)

1. Navigation Bar
    - It is fixed at the bottom of the screen.
    - Users change the content of the screen by clicking the buttons on the Navigation Bar.
    - Button “Drop-off Shuttle”
        - Clicking it switches to the “Seoul National University Entrance” page.
    - Button “Circular Shuttle”
        - Clicking it switches to the “Circular Shuttle” page.
    - Button “Timetable”
        - Clicking it switches to the “Timetable” page.
2. Drop-off Shuttle page
    - This is the first screen users see when they launch the app.
    - It shows the congestion of the queue for the shuttle bus heading to SNU station using the following three indicators:
        - Approximate number of people standing in the queue
        - Estimated time to board the shuttle bus
        - Number of buses to wait before boarding
    - Additionally, the queue is visually represented on the screen, so users can intuitively know their approximate position in the line.
    - When the user clicks the refresh button or after a certain period, the queue data is retrieved again, and the information displayed on the screen is refreshed.
3. Circular Shuttle page
    - Shows the current location of the shuttle bus on a map, which includes bus stops and routes.
    - When the user clicks the refresh button or after a certain period, the shuttle bus location information is retrieved again, and the current location of the shuttle bus displayed on the screen is updated.
4. Timetable page
    - Displays the timetable for the shuttles operated by the university.
5. Info (Dialog)
    - Shows the location and contact information of the Campus Management Office and the Gwanak Campus Lost and Found Center.

## 3. Implementation Details

### 3.1 API List

    <img width="1319" alt="Untitled 4" src="https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/a39957d7-d049-4105-b1fc-ee7825d4c39f">

### 3.2 Functions for ML

- Utilized YOLOv8 for object detection due to its shorter inference time compared to DETR, even though there was not a significant difference in confidence scores after training.
- Performed an object detection task using the YOLOv8 (PyTorch) model, with inference conducted through an external machine learning server.
- Established a dataset with annotations recognizing the entire queue as a single entity, then labeled the corresponding number of people for training.
- Built a dataset with 4320 images using data augmentation.
- Identified instances where the queue was bent and labeled them as 'queue2,' conducting separate detection and adjusting the number of people accordingly.

### 3.3 ML Reference

- Pytorch-Django Github: [https://github.com/stefanbschneider/pytorch-django](https://github.com/stefanbschneider/pytorch-django)
- Yolov8 Github: [https://github.com/ultralytics/ultralytics](https://github.com/ultralytics/ultralytics)
- How to use Pytorch: [https://stefanbschneider.github.io/blog/pytorch-django](https://stefanbschneider.github.io/blog/pytorch-django)
- Detr Github: [https://github.com/facebookresearch/detr](https://github.com/facebookresearch/detr)
- How to train custom dataset: [https://blog.roboflow.com/train-detr-on-custom-dataset/](https://blog.roboflow.com/train-detr-on-custom-dataset/)
- Yolo inference: [https://docs.ultralytics.com/modes/predict/](https://docs.ultralytics.com/modes/predict/)

### 3.4 API for GPS

- Using the  Location API to obtain the GPS information of the Circular Shuttle driver.

### 3.5 Number of People Function

- Curve fitting the number of people waiting based on the diagonal length of the Queue's Bounding Box.
    
 
  ![fitting](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/66c9b5db-68b6-453a-8a08-4fbecb31595d)
    
- Fitting Function
    - y = a*x^2 + b*x + c (a=0.0001, b=0.0856, c=-12.808010
    - R^2 = 0.9378
- To conservatively estimate the number of people waiting, a factor of 1.1 times is applied to the function value.

# Testing Plan

## 1. Unit Test

- Frontend: use MockitoJUnit
    - DataSource: test get/sotre method
    - DataRepository: test refreshData method, test the values stored in the DataSource based on the response.
    - UseCase: test refresh/get method, test the function that checks if data is an error value.
    - ViewModel: test LiveData in UIState.
    - Utils: test SpannableStringBuilder in DropoffUtils, test bearingBetweenLocations()  in CircularUtils
    
    
    ![Untitled 5](https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/2516cd11-818c-4e19-81e6-cd884a407d69)

    
- Backend: use TestCase and Client in django.test → test and report by coverage
    - TestCases: `RetrieveWaitingTimeTest`, `UpdateWaitingPeopleTest`, `RetrieveCircularBusesLocationTest`, `RetrieveCircularBusTest`, `UpdateCircularBusLocationTest`, `UpdateCircularBusIsRunningTest`
    - test with `coverage run [manage.py](http://manage.py/) test`
    - check the coverage with `coverage report` → Total 91%
    
    
    - <img width="712" alt="Untitled 6" src="https://github.com/snuhcs-course/swpp-2023-project-team-16/assets/107918576/997137e3-1edc-441a-a686-f162311564cd">

    
## 2. Integration Test

- Use AndroidJUnit and Espresso
- MainActivity
    - Test the bottom navigation (screen transitions)
    - Test the pop-up logic (check if it opens/closes properly, and whether navigation is disabled when open)
    - Test on the Dropoff/Circular View if the data is correctly fetched after clicking the refresh button and if the UI updates properly

## 3. Acceptance Test

- Test every Use Cases(success, exceptions) and User Stories

## 4. ML Accuracy

- The model detects 97% of the queue with a confidence score of 0.7 or higher.
- The model effectively detects the number of people within a 7% margin of error.
- Used CCTV data from  23/10/19, 23/10/23, 23/10/24, and 23/10/26 as the training dataset, and 23/10/25 and 23/11/06 were designated as the test dataset.