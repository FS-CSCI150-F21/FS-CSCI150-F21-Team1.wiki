# 2. Description

### 2.1 Components

### 2.2 Clients

### 2.3 Database

# 3. Requirements

### 3.1 UI Requirements
### 3.2 Functional Requirements

+ ID: FR1 \
**Database** \
Description: \
Rationale: \
Dependency: 

+ ID: FR2 \
**User registration** \
Description: Users are able to create a new account with a default role as a customer by providing first name, last name, email address, phone, id and password. \
Rationale: to create an identification for the user \ 
Dependency: FR1 

+ ID: FR3 \
**User Log-in/ Log-out** \
Description: verify identification for users to get access to the functions their looking for depending on their role, and to access their history input in the application \
Rationale: to verify user identification and give data access for the exact owner \
Dependency: FR1 

+ ID: FR4 \
*User (Manager) create/ edit menus* \
Description: Users with manager role are able to create and edit the restaurant menu by adding food plate and customizing food plate information \
Rationale: to create and edit menu/ food served in the restaurant  \
Dependency: FR1, FR3 

+ ID: FR5 \
**User (Manager) manage/edit other users' role (manager/employee/customer)** \
Description: Users with manager role can decide which role other users should possess. There are three roles in the system: manager, employee and customer. Managers are able to manage, edit and choose the role for every account on the account list \
Rationale: to give accurate and functional access for accounts \
Dependency: FR1, FR3 

+ ID: FR6 \
**Employees' information Access (for Manager)**\
Description: Users with manager role can observe every other account information such as name, email address, phone number; in addition, if the role of the accounts are employee or manager, users with manager role can observe their schedule and salary. \
Rationale: main function for manager role users, which is to manage and observe every other account information \ 
Dependency: FR1, FR3 \

+ ID: FR7 \
**Daily orders'/ tables' information access (for Manager)**  \
Description: Users with manager role can observe every previous or current table, dine-in order and to-go order information \
Rationale: main function for manager role users, which is to manage and observe customers' order information \
Dependency: FR1, FR3 \ 

+ ID: FR8 \
**Current Orders Access (for Manager/Employee)** \
Description: Users with manager and employee role can create a new order/table, access to current available table information such as number of customers and its orders, or to-go information such as food ordered, customer waiting time, to edit, add or delete the information \
Rationale: main function for manger and employee role users, which is to manage customers' order information\
Dependency: FR1, FR3

+ ID: FR9 \
**Inventory Access (for Manager/Employee)** \
Description: Users with manager and employee role can access to inventory information to edit, add, delete inventory items and numbers \
Rationale: for manager and employee to keep track of the restaurant inventory \
Dependency: FR1, FR3

+ ID: FR10 \
**Order food (for Manager/Employee/Customer)** \
Description: All users are able to make a food order through the application after they logging in to verify their identity; however, as users with customer role, they have to make payment before completing the order process \
Rationale: main function that provide a functional service for all users to order the food conveniently and productively \
Dependency: FR1, FR3

+ ID: FR11 \
**Pay/Save Order (for Manager/Employee/Customer)** \
Description: All users are able to make payment for an order through the application. After clicking pay, the order information will be saved in the database for supporting other functions of the application \
Rationale: to finish and save an order \
Dependency: FR1, FR3


### 3.3 Non-functional Requirements

# 4. Prioritization

#5. Diagrams

### 5.1 Use Case Diagram
### 5.2 Class Diagram
### 5.3 Sequence Diagram

<div align="center">

| Date | Hardware | Back-end | Front-end |
| ----: | :--------: | :--------: | :---------: |
| 09/16 |          |          |           |
| 09/23 |          |          |           |
| 09/30 |          |          |           |
| 10/7 |          |          |           |
| 10/14 |          |          |           |
| 10/21 |          |          |           |
| 10/28 |          |          |           |
| 11/4 |          |          |           |
| 11/11 |          |          |           |
| 11/18 |          |          |           |
| 11/15 |           *(Thanks giving)* |-|-
| 11/30 |               Review and presentation preparation |-|-
| 12/2 | Presentation |-|-
| 12/7 | Presentation |-|-
</div>