![ERD](https://github.com/user-attachments/assets/49c947a2-3917-448b-8ff9-a4d6a59e9a02)


## ERD설계를 마쳤다.
엔티티 코드도 다 짜서 푸쉬완료했고, 오랜만에 잡은 프로젝트라서 다시 차근차근짚어보고있었는데... 리액트 폴더가 어디있었는지 너무 늦게 발견해버려서.. 리액트 연동 테스트는 끝내지 못했다(미련하게 포스트맨으로 일일히 다 확인했는데ㅠ)
학교에선 빅데이터 프로젝트에 들어간다고한다. 응급실알리미 프로젝트와 같이 진행하려면 많이 힘들긴하겠지만, 힘내봐야겠다.

### 테이블과 컬럼별 설명

### 1. Users 테이블 : 사용자 계정을 관리하는 테이블.
* id: 사용자 고유 식별자 (Primary Key).
* username: 사용자 이름, 유일해야 함.
* password: 암호화된 비밀번호.
* email: 사용자의 이메일 주소, 유일해야 함.
* role: 사용자 권한 (USER, ADMIN, MASTER).
* status: 계정 상태 (ACTIVE, WITHDRAWN).
* created_at: 계정 생성일.
* updated_at: 계정 정보 마지막 수정일.

### 2. Hospitals 테이블 : 병원 정보를 저장하는 테이블.
* id: 병원 고유 식별자 (Primary Key).
* name: 병원 이름.
* address: 병원 주소.
* phone_number: 병원 전화번호.
* region: 병원이 위치한 지역.
* congestion_level: 병원의 혼잡도 (LOW, MEDIUM, HIGH).
* created_at: 병원 정보 생성일.
* updated_at: 병원 정보 마지막 수정일.
* sync_status: 병원 정보 동기화 상태 (MANUAL, SYNCED).

### 3. Appointments 테이블 : 병원 상담 예약 정보를 저장하는 테이블.
* id: 상담 예약 고유 식별자 (Primary Key).
* user_id: 예약한 사용자 ID (Users 테이블 참조).
* hospital_id: 상담 예약된 병원 ID (Hospitals 테이블 참조).
* status: 예약 상태 (PENDING, CONFIRMED, COMPLETED).
* date: 상담 예약 날짜.
* time: 상담 예약 시간.
* details: 예약 상세 내용.
* created_at: 예약 생성일.
* updated_at: 예약 정보 마지막 수정일.

### 4. Password_Resets 테이블 : 비밀번호 재설정 요청을 관리하는 테이블.
* id: 비밀번호 재설정 요청 고유 식별자 (Primary Key).
* user_id: 요청한 사용자 ID (Users 테이블 참조).
* reset_token: 비밀번호 재설정을 위한 고유 토큰.
* created_at: 요청 생성일.
* expires_at: 토큰 만료 시간.

### 5. Role_Change_Requests 테이블 : 권한 변경 요청을 관리하는 테이블.
* id: 권한 변경 요청 고유 식별자 (Primary Key).
* user_id: 요청한 사용자 ID (Users 테이블 참조).
* status: 요청 상태 (PENDING, APPROVED, REJECTED).
* reason: 권한 변경 요청 사유.
* reviewed_by: 요청을 검토한 관리자 ID (Users 테이블 참조).
* review_comment: 관리자가 작성한 검토 의견.
* created_at: 요청 생성일.

### 6. Activity_Logs 테이블 : 병원 데이터 수정 기록을 저장하는 테이블.
* id: 수정 기록 고유 식별자 (Primary Key).
* user_id: 데이터를 수정한 사용자 ID (Users 테이블 참조).
* hospital_id: 수정된 병원 ID (Hospitals 테이블 참조).
* action: 수정된 내용에 대한 설명.
* timestamp: 수정된 시간.

### 7. Withdrawn_Users 테이블 : 탈퇴한 사용자 정보를 관리하는 테이블.
* id: 탈퇴 기록 고유 식별자 (Primary Key).
* user_id: 탈퇴한 사용자 ID (Users 테이블 참조).
* reason: 탈퇴 사유.
* created_at: 탈퇴일.

### 8. Sync_Logs 테이블 : 병원 데이터 동기화 기록을 저장하는 테이블.
* id: 동기화 기록 고유 식별자 (Primary Key).
* hospital_id: 동기화된 병원 ID (Hospitals 테이블 참조).
* action: 동기화된 내용.
* timestamp: 동기화된 시간.