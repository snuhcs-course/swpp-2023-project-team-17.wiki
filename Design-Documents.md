# 10/07/2023 version_0

**Go-class** - team 17

10/07/2023, version_0 - initial document

## System Architecture
### High-level Architecture
![Class diagrams-High-level Architecture drawio](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/69378301/f3f3ebd1-b905-4032-b65c-eb72dd020bf5)

### MVC
![Class diagrams-MVC drawio](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/69378301/df43e111-299a-4938-9532-ae98cc53a39c)

## Class Diagram & Data Models
### front-end class diagram
![Class diagrams-Front-end Class Diagram drawio](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/69378301/bdc122a2-5b93-4f8c-b6a0-38ff7ca6946e)

### DB model
![Class diagrams-DB Model drawio](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/69378301/b564b6e4-49d0-4125-8773-c99136798b06)

## Implementation Details

### API
![API]("https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/69378301/a7e00b7d-7452-4a24-9f04-194b02680871")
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