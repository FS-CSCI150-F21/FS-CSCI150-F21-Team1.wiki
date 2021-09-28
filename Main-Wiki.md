# Restaurant Manager

# 1 Introduction
### 1.1 Purpose
This is a website service that allows interaction between customers and the restaurant employees, as well as providing privileged features for restaurant owners to manage their employees and resources. Through this website service, a customer will be able to see how long their estimated time in queue to be served, and the managers will have access features such as managing tables, orders, employee wages, etc.

### 1.2 Scope
The program is designed with three user categories in mind, the customer, employee and restaurant manager. The employee and manager level will require login credentials. The customer program will only have limited features relevant to a customer, such as ordering, payment, menu display, as well as an estimated service time. The employee software will have everything the use has, but also access to incoming orders, table reservations, inventory supply, assigned tasks, etc. The manager has access to all features and and privileged ones such as employee wages, table layout editing.
# 2. Description
### 2.1 Components
The main components to the project are the client side user interface along with the database for data tracking and manipulation. The client user interface will be broken up into three levels for each type of user accessing it. Each level will have varying levels of access into the database.

### 2.2 Client User Interface

The manager/admin will have all privileges' and have direct access to the entire database, as well has the information of other users.

The employee level user will have restricted access to database modification but will have information on lower level users, like the customers. 

The basic customer user will have limited access to both the database and information. They will have the ability to view information from the database, like wait time, food options, and reservations. 


### 2.3 Database
The database will contain information on most things restaurant related that will change over time such as the stock, employees, customers, and table reservations. Managers can view their employee information as well as the current supply of food available. The employees will need a database to view orders, customers, and table status. The customers will need to be able to see tables and their respective wait times. 

The database will have many sub-tables for each respective aspect of the restaurant. Employee information, stock, customers, tables and orders will all be separated to allow for easier and faster manipulation.  

# 3. Requirements

### 3.1 UI Requirements
- Separate Portals - Once logged in, users will be taken to appropriate portal based on privilege level:
   * Manager 
     1. Admin page (employee information, information on expenses, inventory)
     2. Management page (change layout of tables, remove items from menu)
   * Employee 
     1. Restaurant page (see orders, table reservations, seating layout, customer information)
   * Customer  
     1. General page (see table reservations, wait times, menu, prices)

### 3.2 Functional Requirements
+ ID: FR1 \
**Database** \
Description: See each table's description below  
   * Reservations: reservation # (key), time, party size, table #, party name, user id (could be same as party name if self made, would be employee's id otherwise)   
   * Orders: order # (key), date (key), total cost, tip, time ticket opened, time ticket closed, party size, reservation # (FK to Reservations, null if walk-in), dine-in or to-go, server id, table #   
   * Kitchen: date (key), item # (key), item name, Order # (FK to Orders), time ordered, time prepared (cooked, prepared, mixed), time served, status (ordered, prepared, served)   
   * Menu: item name (key), item #, picture name, price, descriptions, times ever ordered (used to calculate popularity: # of times ordered divided by number of item type), item type (beverage, appetizer, children's entree, entree, dessert)  
   * Supplies: item name (key) (food ingredients, receipt paper, dishwasher soap, etc.), item category, quantity in stock, last shipment received date  
   * Users: id (key), password, privilege level, first name, last name, email address, phone #   
   * Employees: id (key, FK to Users), social security number, hourly wage / salary, start date, end date (null if still employed), primary role/position (cook, waiter, host, busser, dishwasher, manager)   
   * Labor Schedule: employee id (key, FK to Employees), date (key), time period (1-6 prep, 6pm-11pm dinner, otherwise "custom"), role/position (cook, waiter, host, busser, dishwasher, manager)   
   * Shift Hours: employee id (key, FK to Employees), date (key), time-in (key), time-out    
   * Pay-Check Hours: employee id (key, FK to Employees), two week period (key, denoted by Sunday date), hours accrued, wages, taxes taken  
Rationale: Organize and store data for application to retrieve and modify  
Dependency: 

+ ID: FR2 \
**User registration** 
   * Description: Users are able to create a new account with a default role as a customer by providing first name, last name, email address, phone, id and password. 
   * Rationale: to create an identification for the user  
   * Dependency: FR1 

+ ID: FR3 \
**User Log-in/ Log-out** \
   * Description: verify identification for users to get access to the functions their looking for depending on their role, and to access their history input in the application \
   * Rationale: to verify user identification and give data access for the exact owner \
   * Dependency: FR1 

+ ID: FR4 \
**User (Manager) create/ edit menus** \
   * Description: Users with manager role are able to create and edit the restaurant menu by adding food plate and customizing food plate information \
   * Rationale: to create and edit menu/ food served in the restaurant  \
   * Dependency: FR1, FR3 

+ ID: FR5 \
**User (Manager) manage/edit other users' role (manager/employee/customer)** \
   * Description: Users with manager role can decide which role other users should possess. There are three roles in the system: manager, employee and customer. Managers are able to manage, edit and choose the role for every account on the account list \
   * Rationale: to give accurate and functional access for accounts \
   * Dependency: FR1, FR3 

+ ID: FR6 \
**Employees' information Access (for Manager)**\
   * Description: Users with manager role can observe every other account information such as name, email address, phone number; in addition, if the role of the accounts are employee or manager, users with manager role can observe their schedule and salary. \
   * Rationale: main function for manager role users, which is to manage and observe every other account information \ 
   * Dependency: FR1, FR3 \

+ ID: FR7 \
**Daily orders'/ tables' information access (for Manager)**  \
   * Description: Users with manager role can observe every previous or current table, dine-in order and to-go order information \
   * Rationale: main function for manager role users, which is to manage and observe customers' order information \
   * Dependency: FR1, FR3 \ 

+ ID: FR8 \
**Current Orders Access (for Manager/Employee)** \
   * Description: Users with manager and employee role can create a new order/table, access to current available table information such as number of customers and its orders, or to-go information such as food ordered, customer waiting time, to edit, add or delete the information \
   * Rationale: main function for manger and employee role users, which is to manage customers' order information\
   * Dependency: FR1, FR3

+ ID: FR9 \
**Inventory Access (for Manager/Employee)** \
   * Description: Users with manager and employee role can access to inventory information to edit, add, delete inventory items and numbers \
   * Rationale: for manager and employee to keep track of the restaurant inventory \
   * Dependency: FR1, FR3

+ ID: FR10 \
**Order food (for Manager/Employee/Customer)** \
   * Description: All users are able to make a food order through the application after they logging in to verify their identity; however, as users with customer role, they have to make payment before completing the order process \
   * Rationale: main function that provide a functional service for all users to order the food conveniently and productively \
   * Dependency: FR1, FR3

+ ID: FR11 \
**Pay/Save Order (for Manager/Employee/Customer)** \
   * Description: All users are able to make payment for an order through the application. After clicking pay, the order information will be saved in the database for supporting other functions of the application \
   * Rationale: to finish and save an order \
   * Dependency: FR1, FR3

* ID: FR12 \
**Customer Wait Time** \
   * Description: This builds on the on the people counting algorithm above and incorporates timestamps to calculate an estimated wait time for the customer to be served at the restaurant. Calculations of this estimate will be stored onto the database. \
   * Rationale: feature to attract more potential customers. \
   * Dependency: FR-H2, FR1

* ID: FR13  
**Employee Schedule**  
   * Description: Shows weekly scheduled hours for all employees as table data.  Can browse history to see previous weeks' schedules.  Can select specific employee to highlight his hours. \
   * Dependency: FR1

### 3.3 Non-functional Requirements
* ID: FR-H1 \
**Raspberry Pi 4 Hardware** \
   * Description: This is the main computing unit for the people detection feature. This project uses the Raspberry Pi 4 model B with 8GB RAM. The 4GB model will also be sufficient. The PiCam is also used as video stream input for the algorithm.\
   * Rationale: reference hardware for manager setup. \
   * Dependency: N/A 

* ID: FR-H2 \
**People Counting Algorithm** \
   * Description: Detects how many people cross a boundary line and how many people exit that boundary to determine the number of people in the restaurant at any given moment. Base python program algorithm courtesy of [saimj7's project repo](https://github.com/saimj7/People-Counting-in-Real-Time). \
   * Rationale: modifying a pretrained model is much more faster and efficient than building one from scratch. \
   * Dependency: FR-H1, Python, Python libraries: schedule, numpy, argparse, imutils, dlib, opencv-python, scipy.

+ ID: NFR1 Password security (for Manager/Employee) \
   * Description: Password that the manager/Employee uses should be a strong password (at least 8 characters,  at least 1 capital letter, at least 1 number, and at least 1 special character.) \
   * Rationale: A strong password ensures that no one can access an employee/manager's respective account. \
   * Dependency:

+ ID: NFR2 Real-Time Wait Time Estimates (for customers) \
   * Description: The wait time estimate algorithm should update in real time or close to real time. \
   * Rationale: Customers expect to know the current waiting time. This means that the wait time estimate algorithm should update in real time, or as close as possible, to ensure the customer gets accurate information. \
   * Dependencies: FR-H3


# 4. Prioritization
<div align="center">

| Date | Back-end | Front-end |
| ----: | :--------: | :---------: |
| 09/16             |Create prototype back end with node/postgreSQL         |Create test VUE page that communicates with backend|
| 09/23            |Create heroku account and setup database               |Fetch data from heroku to display on front end|
| 09/30           |Outline database structure                             |Outline theming and CSS|
| 10/7              |Finalize database structure                            |Outline VUE component tree|
| 10/14             |Outline backend API                                    |Finalize VUE component tree|
| 10/21             |Create backend API in node starting with database      |Create home pages for each user type|
| 10/28             |Create distinct accounts with varied privileges        |Create pages to view database information|
| 11/4              |Create employee management methods                     |Create VUE components that are used by all levels|
| 11/11             |Add account system for customers                       |Create distinct VUE components for customers|
| 11/18             |Add manager and employee functionality                 |Create distinct VUE components for manager/employee level|
| 11/15 *(Thanksgiving)*|-|-
| 11/30|Deploy to heroku|Finalize theming and CSS
| 12/2 Presentation |-|-
| 12/7 Presentation |-|-
</div>

# 5. Diagrams

### 5.1 Use Case Diagram
### 5.2 Class Diagram
### 5.3 Sequence Diagram
