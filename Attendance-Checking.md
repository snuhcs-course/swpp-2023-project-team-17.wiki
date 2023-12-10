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
While classroom beacons attached to walls may be detected slightly outside the classroom(about 5~10m out of classroom), using both the beacon and the professor's BLE advertising signal for checks enhances accuracy. Typically, BLE signals do not transmit well through obstructions, and professor's device is usually obviously located inside of classroom, ensuring that both signals are unlikely to be detected in adjacent areas like hardware labs(310-2) or restrooms, except right outside glass doors.

