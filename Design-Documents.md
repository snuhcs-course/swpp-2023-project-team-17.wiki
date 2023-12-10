# 12/10/2023, version_6

**Go-class** - team 17

10/07/2023, version_0 - initial document <br/>
10/20/2023, version_1 - update DB model and API <br/>
11/03/2023, version_2 - update API <br/>
11/05/2023, version_3 - add app architecture picture <br/>
11/09/2023, version_4 - update DB model, API and User story <br/>
11/09/2023, version_5 - update Implementation details <br/>
12/10/2023, version_6 - finalize document update <br/>

## System Architecture
### High-level Architecture
![Class diagrams-High-level Architecture drawio](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/69378301/01aa4b9b-b5cf-412c-bc62-965ae80362b9)

### MVC
![Class diagrams-MVC drawio](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/69378301/23235e1a-2114-4799-b137-2735000c8ecd)

## Class Diagram & DB Model
### front-end class diagram
![Class diagrams drawio (1)](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/93501719/de8e1350-b61a-4e1e-9410-9ef470a911fa)


### front-end architecture
![Front-end architecture drawio](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/93501719/32ef8319-477c-4c66-9f69-5b2109331fad)

### DB model
![db_model](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/93501719/fff43f46-b5d3-4e00-8ec4-f0d23fdd48d0)


## Implementation Details

### API
| Model | URI | GET | POST | PUT | DELETE |
| --- | --- | --- | --- | --- | --- |
| User | /login/:email |  | Sign up or log in using your email with Google login and get user information |  |  |
|  | /users/:id | Get the user name and user type using the provided user id |  | Edit the user name and user type using the provided user id |  |
|  | /users/classes | Get the class information list for the user using the provided user id and user type |  |  |  |
|  | /users/attendance/:date | Get the attendance information list for all students using the provided attendance date and class id |  |  |  |
|  | /users/attendance | Get the attendance date list for the user using the provided class id |  |  |  |
| Class | /class/create |  | Create a new class using the provided class name, class code, professor id, class time, building number, and room number |  |  |
|  | /class/join/:user_id |  | Join the class using the provided user id, class name, and class code |  |  |
|  | /class/:id | Get the class information using the provided class id |  |  | Delete the class information using the provided class id |
|  | /class/:id/attendance/:user_id | Get the attendance information list for the user using the provided class id and user id |  |  |  |
| Chat channel | /chat_channel/:class_id | Get the message information list in chat channel using the provided class id | Send a new message using the provided class id, content, and sender id | Edit the message information using the provided class id, message id, and content |  |
| | /chat_channel/:class_id/comment/:id| Get the comment information list in chat channel using the provided class id and comment id | Send a new comment using the provided class id, comment id, content, and sender id | Edit the comment information using the provided class id, comment id, message id, and content |  |
| Attendance | /attendance/:id | Get the attendance information using the provided attendance id |  | Edit the attendance information status to ‘sent’ using the provided attendance id | Delete the attendance information using the provided attendance id |
|  | /attendance/:user_id |  | Add the attendance information of the user using the provided user id, class id, attendance status, attendance duration, and attendance detail |  |  |![](https://drive.google.com/file/d/10dssEug87gyJ1Z59AwbWb7PK-_7IJ0ia/view?usp=drive_link)

### External libraries

* android.bluetooth
  * We intend to use iBeacon(using bluetooth) to check our location
* com.google.android.gms.auth.api.signin
  * We intend to use social log-in with a Google account

## Testing Plan
### Unit Test & Integration Test

#### Objective
- The purpose of unit testing is to verify that separate, independent functions work correctly. 
- The purpose of integration testing is to ensure that the combination of features works well together.

#### Framework
- Frontend Unit Test: JUnit4
- Backend Unit Test: Mocha
- Integration test: Espresso


### Frontend Unit Test
The unit tests were conducted for all components and modules.

<img width="800" alt="스크린샷 2023-12-10 오후 4 30 25" src="https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/93501719/a16cb2a8-f46e-4d71-901b-c7ab91dfbae9">
<img width="800" alt="스크린샷 2023-12-10 오후 4 30 25" src="https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/93501719/b92d3bc3-b590-4fd7-9cce-f11e7b252fca">
<img width="800" alt="스크린샷 2023-12-10 오후 4 30 25" src="https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/93501719/9be12b4e-db45-4907-8a85-8292372cafb1">
<img width="800" alt="스크린샷 2023-12-10 오후 4 30 25" src="https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/93501719/334e9d0c-4d37-4a60-8ad4-fcf69069ab76">


### Backend Unit Test
Test coverage exceeding 91% in total.

<img width="800" alt="스크린샷 2023-12-10 오후 4 30 25" src="https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/93501719/2b9ab319-17e3-46ea-b2bd-b6a238028a72">

### Integration Test
All user stories should be covered.

<img width="800" alt="스크린샷 2023-12-10 오후 2 45 21" src="https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/93501719/37019ec5-d5ca-4474-ba44-408ac09f5b9d">


### Selected 5 User Stories for User Acceptance Test
1. 
```rust
As a student prone to forgetting attendance check,
I want the app to verify and record my location during classes automatically,
so that I can obtain a record of my class participation
```
2. 
```rust
As a curious and academic student, 
I can post questions on a chat feed
so that I can receive comments from my professor and ensure I get accurate and authoritative answers. 
```
3. 
```rust
As a professor who wishes to evaluate students’ attendances,
I can check sent attendance list,
So that I can quickly and accurately assess student attendance.
```
4. 
```rust
As a professor who wishes to make new announcements or sudden changes,
I can utilize a chat feed channel,
So that students are always updated and informed promptly.
```
5. 
```rust
As a professor aiming to engage with students academically,
I can comment on the students’ chat feed, 
so that students can receive informed responses to their questions.
```