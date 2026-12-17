# ER Diagram Workshop – Submission Template

## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

## Purpose
Gain hands-on experience in designing ER diagrams that represent database structure including entities, relationships, attributes, and constraints.

---

# Scenario A: City Fitness Club Management

**Business Context:**  
FlexiFit Gym wants a database to manage its members, trainers, and fitness programs.

**Requirements:**  
- Members register with name, membership type, and start date.  
- Each member can join multiple programs (Yoga, Zumba, Weight Training).  
- Trainers assigned to programs; a program may have multiple trainers.  
- Members may book personal training sessions with trainers.  
- Attendance recorded for each session.  
- Payments tracked for memberships and sessions.

### ER Diagram:
![alt text](<Screenshot 2026-12-17 083522.png>)

### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|--------|--------------------|-------|
| Member | Member_ID (PK), Name, Membership_Type, Start_Date | Represents gym members. |
| Trainer | Trainer_ID (PK), Name, Specialization | Represents gym trainers. |
| Program | Program_ID (PK), Name, Description | Defines fitness programs. |
| Session | Session_ID (PK), Date, Time, Status | Represents training sessions. |
| Payment | Payment_ID (PK), Amount, Date, Payment_Type, Member_ID (FK) | Stores member payment details. |
| Attendance | Attendance_ID (PK), Status, Check_In_Time, Session_ID (FK) | Records session attendance. |

### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|--------------|-------------|---------------|-------|
| Member - Program | N:M | Optional | A member can enroll in multiple programs. |
| Trainer - Program | N:M | Optional | A trainer can teach multiple programs. |
| Trainer - Session | 1:N | Optional | A trainer can lead multiple sessions. |
| Member - Session | 1:N | Optional | A member can book multiple sessions. |
| Member - Payment | 1:N | Optional | A member can make multiple payments. |
| Payment - Session | 0:1 | Optional | A payment may cover a session. |
| Session - Attendance | 1:N | Mandatory | A session can have multiple attendance records. |

### Assumptions

- Member Registration: Members register with their name, membership type, and start date before joining fitness programs.
- Trainer-Managed Programs: Trainers teach fitness programs based on their specialization, and each program may have multiple trainers.
- Flexible Member Participation: Members can enroll in multiple fitness programs according to their interests.
- Session Booking: Members can book training sessions led by trainers.
- Payment Management: Members can make payments for membership or training sessions.
- Attendance Tracking: Attendance is recorded for every training session, including status and check-in time.

---

# Scenario B: City Library Event & Book Lending System

**Business Context:**  
The Central Library wants to manage book lending and cultural events.

**Requirements:**  
- Members borrow books, with loan and return dates tracked.  
- Each book has title, author, and category.  
- Library organizes events; members can register.  
- Each event has one or more speakers/authors.  
- Rooms are booked for events and study.  
- Overdue fines apply for late returns.

### ER Diagram:
![alt text](<Screenshot 2026-12-17 083536.png>)

### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|--------|--------------------|-------|
| Member | Member_ID (PK), Name, Email, Membership_Date | Represents library members. |
| Loan | Loan_ID (PK), Borrow_Date, Due_Date, Return_Date, Member_ID (FK) | Records book loans. |
| Fine | Fine_ID (PK), Amount, Status, Issue_Date, Loan_ID (FK) | Stores fine details. |
| Speaker_Author | Speaker_ID (PK), Name, Bio | Represents speakers and authors. |
| Event | Event_ID (PK), Date, Description | Represents library events. |
| Book | Book_ID (PK), Title, Author, Category | Represents library books. |
| Room | Room_ID (PK), Room_Name, Capacity, Type | Represents library rooms. |

### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|--------------|-------------|---------------|-------|
| Member - Loan | 1:N | Optional | A member can borrow multiple books. |
| Member - Event | N:M | Optional | A member can register for multiple events. |
| Speaker_Author - Event | N:M | Mandatory | A speaker can present at multiple events. |
| Book - Event | 1:N | Optional | A book can be involved in multiple events. |
| Loan - Fine | 1:0..1 | Optional | A loan may incur a fine. |
| Event - Room | N:1 | Optional | A room can host multiple events. |
| Loan - Room | N:M | Optional | Represents the Books relationship shown in the diagram. |

### Assumptions

- Member Registration: Library members register with their name, email, and membership date before borrowing books or attending events.
- Book Loan Management: Members can borrow books, and each loan has a borrow date, due date, and return date.
- Fine Management: A loan may incur a fine if the book is returned late or violates library rules.
- Event Participation: Members can register for multiple library events, and events may have multiple participants.
- Speaker and Author Participation: Speakers or authors can participate in multiple events and present their books or topics.
- Room Management: Library events are hosted in rooms based on their capacity and type.

---

# Scenario C: Restaurant Table Reservation & Ordering

**Business Context:**  
A popular restaurant wants to manage reservations, orders, and billing.

**Requirements:**  
- Customers can reserve tables or walk in.  
- Each reservation includes date, time, and number of guests.  
- Customers place food orders linked to reservations.  
- Each order contains multiple dishes; dishes belong to categories (starter, main, dessert).  
- Bills generated per reservation, including food and service charges.  
- Waiters assigned to serve reservations.

### ER Diagram:
![alt text](<Screenshot 2026-12-17 083555.png>)

### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|--------|--------------------|-------|
| Customer | Customer_ID (PK), Name, Phone, Email | Represents restaurant customers. |
| Reservation | Reservation_ID (PK), Date, Time, Guests_Count, Type, Customer_ID (FK), Table_ID (FK), Waiter_ID (FK) | Stores reservation details. |
| Table | Table_ID (PK), Table_Number, Capacity, Status | Represents restaurant tables. |
| Waiter | Waiter_ID (PK), Name, Shift, Phone | Represents restaurant waiters. |
| Order | Order_ID (PK), Order_Time, Status, Total_Amount, Reservation_ID (FK) | Stores customer orders. |
| Dish | Dish_ID (PK), Name, Price, Category | Represents food items. |
| Bill | Bill_ID (PK), Total_Amount, Food_Charge, Service_Charge, Payment_Status, Reservation_ID (FK) | Stores billing details. |

### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|--------------|-------------|---------------|-------|
| Customer - Reservation | 1:N | Optional | A customer can make multiple reservations. |
| Reservation - Table | N:1 | Optional | A table can be allocated to multiple reservations. |
| Waiter - Reservation | 1:N | Optional | A waiter can handle multiple reservations. |
| Reservation - Order | 1:N | Optional | A reservation can place multiple orders. |
| Order - Dish | N:M | Mandatory | An order can contain multiple dishes. |
| Reservation - Bill | 1:1 | Optional | A reservation can generate a bill. |

### Assumptions

- Customer Registration: Customers provide their name, phone number, and email to make reservations.
- Reservation Management: Customers can make multiple reservations, specifying the date, time, and number of guests.
- Table Allocation: Each reservation is assigned to a suitable table based on availability and capacity.
- Waiter Assignment: Waiters are assigned to reservations to manage customer service.
- Order Management: Customers can place orders containing multiple dishes, and each dish can be included in multiple orders.
- Billing Management: A bill is generated for a reservation, including food charges, service charges, total amount, and payment status.

---

## Instructions for Students

1. Complete **all three scenarios** (A, B, C).  
2. Identify entities, relationships, and attributes for each.  
3. Draw ER diagrams using **draw.io / diagrams.net** or hand-drawn & scanned.  
4. Fill in all tables and assumptions for each scenario.  
5. Export the completed Markdown (with diagrams) as **a single PDF**