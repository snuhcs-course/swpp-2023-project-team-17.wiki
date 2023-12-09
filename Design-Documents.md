# 10/07/2023 version_0

**Go-class** - team 17

10/07/2023, version_0 - initial document <br/>
10/20/2023, version_1 - update DB model and API <br/>
11/03/2023, version_2 - update API <br/>
11/05/2023, version_3 - add app architecture picture <br/>
11/09/2023, version_4 - update DB model, API and User story <br/>
11/09/2023, version_5 - update Implementation details <br/>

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