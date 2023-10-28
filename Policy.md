# 10/28/2023 version_0

**Go-class** - team 17

10/28/2023, version_0 - initial document <br/>

# Attendance Policy

## 1. Attendance check time starts (e.g. 10 min before class)
    1. GPS: 위치 정보 트래킹 시작
    2. BLE: 무조건 신호 _번 보내서 확인 (_번 보내는 이유는  한 번만 보내서 실패한 경우를 대비하기 위해)
        1. BLE 신호로 강의실에 있는 것이 확인 된 경우
            - in_class = true
                - 4번 실행
        2. BLE 신호로 강의실에 있는 것이 확인 되지 못한 경우
            - 신호가 잡할 때까지 주기적으로 (_ times per _ minutes) 신호 확인
## 2. Class start ~ Late time
    1. in_class = true가 아닐 경우
        1.  위치가 강의실 근처일 경우 (_ meters within)
            - 신호가 잡할 때까지 주기적으로 (a times per b minutes)* BLE 신호 확인
        2. 위치가 강의실 근처가 아닐 경우
            - 신호가 잡할 때까지 주기적으로 (c times per d minutes)* BLE 신호 확인
            
            * b ≤ d (i.e. 강의실 근처일 경우 블루투스 신호를 더 자주 보낸다)
            
        3. Late time e분 전
            - 신호가 잡힐 때까지 빈도수를 높여가며 BLE 신호 확인
    2. in_class = true인 상태일 경우
        1. 4번 실행
## 3. Late time ~ absent time
    1. in_class = true가 아닐 경우
        1.  위치가 강의실 근처일 경우 (_ meters within)
            - 신호가 잡할 때까지 주기적으로 (f times per g minutes)** BLE 신호 확인
        2. 위치가 강의실 근처가 아닐 경우
            - 신호가 잡할 때까지 주기적으로 (h times per i minutes)** BLE 신호 확인
            
            ** g ≤ i (i.e. 강의실 근처일 경우 블루투스 신호를 더 자주 보낸다)
            
        3. absent time j분 전
            - 신호가 잡힐 때까지 빈도수를 높여가며 BLE 신호 확인
    2. in_class = true인 상태일 경우
        1. 4번 실행
## 4.  in_class = true
    1. GPS: 계속 트래킹
        1. GPS 정보가 강의실 위치를 (_ meter 이상) 벗어나면 _분간 신호가 잡힐 때까지 주기적으로 (_ times per _ minutes) 신호 확인 (신호 확인 빈도를 높인다)
            - n번 연속 신호가 안잡힐 경우
                - 수업 이탈 판정
                - 10분 간격으로 BLE 신호 확인
                    - 신호가 다시 잡히면 수업 복귀(?) 판정
                        - in_class = true, 4번 실행
            - 다시 신호가 잡힐 경우
                - in_class = true
                - 4번 실행 (신호 확인 빈도를 원래대로)
    2. BLE: 15분 간격으로 BLE 신호 확인
        1. n번 연속 신호가 안잡힐 경우
            - 수업 이탈 판정
            - 10분 간격으로 BLE 신호 확인
            - 신호가 다시 잡히면 수업 복귀(?) 판정
                - in_class = true, 4번 실행
        2. 다시 신호가 잡힐 경우
            - in_class = true
            - 4번 실행 (신호 확인 빈도를 원래대로)