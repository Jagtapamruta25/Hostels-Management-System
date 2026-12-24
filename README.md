# Hostels-Management-System

## 1. Project Overview
The hostel management system is a software application use to manage hostel activities such as hostel student record, room allocation, fee payment, complaints and other hostel-related information.

## 2. Stackholders

| Sr. No. | Stakeholder | Responsibility |
|---|---|---|
| 1 | Admin | Manages the entire hostel system, student records and room allocation. |
| 2 | Student | Register, login, view room details and submit complaints. |
| 3 | Hostel Warden | Monitors hostel activities, student discipline and daily operations. |
| 4 | Accountant | Manages hostel fees, payment records and pending dues. |
| 5 | Maintenance Staff | Handles hostel maintenance requests and repairs. |
| 6 | System | Updates and maintains the hostel management system. |

## 3. User Stories and Acceptance Criteria

### US01 - User Registration
**As a** Student,
**I want** to register in the hostel system,
**So that** I can access hostel services.

**Acceptance Criteria:**
Given the student is on the registration page.
When the student enters valid details and clicks Register.
Then the system should creat a new account.
And display a registration success message.

### US02 - User Login
**As a** Registered Student,
**I want** to log in using my email and password,
**So that** I can access my hostel accoount.

**Acceptance Criteria:**
Given the user has a registered account.
When the user enters valid details and clicks Register.
And clicks the Login button.
Then the system should open the user dashboard.

### US03 - Room Allocation
**As a** Admin,
**I want** to allocate rooms to student,
**So that** student can get hostel accommodation.

**Acceptance Criteria:**
Given the admin is logged into the system.
When the admin selects a student and an available rooms.
Then the system should allocate the room to the student.
And display a room allocation success message.

### US04 - Room Availability
**As a** Student,
**I want** to check available hostel rooms,
**So that** I can know which rooms are vacant.

**Acceptance Criteria:**
Given the student is logged into the system.
When the student opens the room availability page.
Then the system should display available rooms.
And show the room details.

### US05 - Fee Payment
**As a** Student,
**I want** to pay my hostel fees,
**So that** my payment records are maintained.

**Acceptance Criteria:**
Given the student has pending hostel fees.
When the student completes the payment.
Then the system should update the payment status.
And display a payment success message.

### US06 - Student Details Management
**As a** Admin,
**I want** to add, update and delete student details,
**So that** student records remain uodated.

**Acceptance Criteria:**
Given the admin is logged into the system.
When the admin adds, updates or deletes student details.
Then the system should save the changes.
And display the updated student records.

### US07 - Complaint Management
**as a** Student,
**I want** to submit complaints,
**So that** hostel problems can be solved.

**Acceptance Criteria:**
Given the student is logged into the system.
When the student enters complaint details and clicks Submit.
Then the system should save the complaint.
And display a complaint submission success message.

### US08 - Hostel Monitoring
**As a** Hostel Warden,
**I want** to monitor hostel activities,
**So that** discipline and proper management are maintained.

**Acceptance Criteria:**
Given the warden is logged into the system.
When the warden opens the hostel monitoring page.
Then the system should display student and hostel information.
And allow the warden to monitor hostel activities.

### US09 - Fee Records Management
**As a** Accountant,
**I want** to maintain hostel fee records,
**So that** pain and pending fees can be tracked.

**Acceptance Criteria:**
Given the accountant is logged into the system.
When the accountant opens the fee management page.
Then the system should display student fee records.
And show paid and pending fee details.

### US10 - Complaint Status
**As a** Student,
**I want** to check my complaint status,
**So that** I can know whether my complaint is resolved.

**Acceptance Criteria:**
Given the student has submitted a complaint.
When the student opens the complaint status page.
Then the system should display the complaint status.
And show whether the complaint is pending or resolved.

Scenario: Room Not Available
Given all hostel rooms are occuppied
When the student checks room availability
Then the system should display a Room Not Available message

## Definition of Ready(DoR)
1. The user story is clearly written and understandable.
2. Requirements are properly defined.
3. Acceptance criteria are clearly mentioned.
4. All required information is available.
5. Dependencies are identified.

## Definition of Done(DoD)
1. Coding is completed successfully.
2. All acceptance criteria are fulfilled.
3. Unit testing is completed.
4. No major bugs or errors are present.
5. Documentation is completed
6. The feature is tested successfully.
