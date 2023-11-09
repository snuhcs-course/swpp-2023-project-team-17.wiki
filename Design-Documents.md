# 10/07/2023 version_0

**Go-class** - team 17

10/07/2023, version_0 - initial document <br/>
10/20/2023, version_1 - update DB model and API <br/>
11/03/2023, version_2 - update API <br/>
11/05/2023, version_3 - add app architecture picture <br/>
11/09/2023, version_4 - update DB model and API <br/>

## System Architecture
### High-level Architecture
![Class diagrams-High-level Architecture drawio](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/69378301/f3f3ebd1-b905-4032-b65c-eb72dd020bf5)

### MVC
![Class diagrams-MVC drawio](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/69378301/df43e111-299a-4938-9532-ae98cc53a39c)

## Class Diagram & Data Models
### front-end class diagram
![Class diagrams-Front-end Class Diagram drawio](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/69378301/bdc122a2-5b93-4f8c-b6a0-38ff7ca6946e)
![app_architecture](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/115715245/e1b6a507-33ee-4dd0-90f2-212bcb5737af)

### DB model
![Class diagrams-DB Model drawio](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/93501719/77a22744-bed3-45e3-8454-44dfeaf84dde)


## Implementation Details

### API
| Model | URI | GET | POST | PUT | DELETE |
| --- | --- | --- | --- | --- | --- |
| User | /login/:email |  | user sign up or log in given email using google login and get user information |  |  |
|  | /users/:id | gets user name and user type given userId |  | edit user name and user type given user_id with userName, userType |  |
|  | /users/classes | get user’s class list with userId, userType |  |  |  |
|  | /users/attendance/:date | get all student’s attendance list given attendance_date with userId, userType |  |  |  |
|  | /users/attendance | get date list of attendances with userId |  |  |  |
| Class | /class/create |  | create new class with className, classCode, professorId, classTime, building_number, room_number |  |  |
|  | /class/join/:user_id |  | join class given user_id, with className, classCode |  |  |
|  | /class/:id | get specific class given class_id |  |  | delete class given class_id |
|  | /class/:id/attendance/:user_id | get student’s attendance information list given class_id, user_id |  |  |  |
| Chat channel | /chat_channel/:class_id | get message list in chatting channel given class_id | send new message given class_id, with content, sender_id |  |  |
| | /chat_channel/:class_id/comment/:id| get comment list in chatting channel given class_id, comment_id | send new comment given class_id, comment_id with content, sender_id |  |  |
| Attendance | /attendance/:id | get attendance information given attendance_id |  | edit is_sent to sent given attendance_id | delete attendance information given attendance_id |
|  | /attendance/:user_id |  | add student’s attendance information given user_id, with attendanceStatus, attendaceDuration, classId |  |  |![](https://drive.google.com/file/d/10dssEug87gyJ1Z59AwbWb7PK-_7IJ0ia/view?usp=drive_link)

### External libraries

* android.location
  * we can find our location by using android location library
* android.bluetooth
  * We intend to use iBeacon(using bluetooth) to check our location
* com.google.android.gms.auth.api.signin
  * We intend to use social log-in with a Google account
* openai.ChatCompletion.create
  * ChatGPT can answer instead of Professor in Q&A channel

## Testing Plan
### Unit test & Integration test
Testing will be performed automatically using the following frameworks: 
For unit testing, JUnit will be used. The purpose of unit testing is to verify that separate, independent functions work correctly. 

For integration testing, Espresso will be used. The purpose of integration testing is to ensure that the combination of features works well together.

### User Stories for User Acceptance Test
1. 
```rust
As a student who often forgets to check in for attendance,
I can allow the application to verify and store my location during class
so that I can obtain a record of my class participation
```
2. 
```rust
As a student who would like to ask questions whenever, 
I can ask a question to ChatGPT on the Q&A channel and get correction from the professor,
so that I may get a swift and accurate answer to my questions. 
```
3. 
```rust
As a professor who wishes to engage with students during class,
I can utilize a chatting channel to receive questions,
so that I can address students’ concerns in real-time
```
4. 
```rust
As a professor who wishes to make new announcements or sudden changes,
I can utilize a chat channel to notify at any time,
so that students are always updated and informed promptly.
```
5. 
```rust
As a professor who wishes to rest during my off-hours,
I can let chatGPT answer students' questions in those hours,
so that students may receive the answers to their questions even when I am not available.
```