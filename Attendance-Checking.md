# Attendance Checking

## Abstract
Using Bluetooth Low Energy(BLE) signals. <br/>

The existing attendance system utilizes BLE beacons, and we employ a method where, in addition to those signals, the professor's device also advertises a BLE signal. Consequently, student devices scan for both types of signals. After the class concludes, student devices compile attendance data and transmit it to the database

## Operational Workflow
### step 1.
Post-class creation by the professor, the device starts advertising a BLE signal for the designated class duration.

### step 2.
Upon joining the class, students' devices begin scanning for BLE signals throughout the class period.

### step 3.
The scanning filter on the students' devices is configured to detect both the professor's advertising signal and the in-class beacon signal. If both are found within a minute, the app confirms the student's presence in class at that time.

### step 4.
The verification process from step 3 is repeated every minute until the class is over.

### step 5.
At the conclusion of the class, the application assesses attendance status as present, late or absent based on the collected data and sends a detailed attendance record to the database every minute.

## Attendance Determination Criteria
The criteria follow the current practice: 
- Success in attendance checking before 10 minutes marks present
- Success in attendance checking during 10-30 minutes marks late
- Failure to detect both signals at any point or post-30 minutes marks absent

## Attendance detail
For more accurate attendance records, attendance details determining in-class or out-of-class status are collected every minute. This data is used to provide a percentage of class time attended and to generate attendance detail charts.

## Accuracy
While classroom beacons attached to walls may be detected slightly outside the classroom, typically within a range of about 10 meters, employing both the beacon and the professor's BLE advertising signal for attendance checks significantly boosts accuracy. BLE signals generally do not penetrate barriers effectively, ensuring that detection happens primarily inside the classroom, where the professor's device is located. It is notable that the professor's signal is typically not detected beyond 2~3 meters from the classroom door, with the exception of areas immediately outside glass doors. This dual-signal approach ensures that attendance verification is less likely to occur in adjacent spaces such as hardware labs(310-2) or restrooms.

## Testing
### Scenario 1
full attend to class
![KakaoTalk_Photo_2023-12-10-21-52-50 002png](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/69378301/80c6f253-1f98-4dc3-9432-173301179813){: width="100" height="100"}
![KakaoTalk_Photo_2023-12-10-21-52-49 001png](https://github.com/snuhcs-course/swpp-2023-project-team-17/assets/69378301/dddadd45-f15a-4c9b-9976-3fc0630fc302){: width="100" height="100"}

