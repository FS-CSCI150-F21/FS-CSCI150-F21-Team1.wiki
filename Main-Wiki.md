# Restaurant Manager

# 1 Introduction
### 1.1 Purpose
This is a website service that allows interaction between customers and the restaurant employees, as well as providing privileged features for restaurant owners to manage their employees and resources. Through this website service, a customer will be able to see how long their estimated time in queue to be served, and the managers will have access features such as managing tables, orders, employee wages, etc.

### 1.2 Scope
The program is designed with three user categories in mind, the customer and employee restaurant manager. The employee and manager level will require login credentials. The customer program will only have limited features relevant to a customer, such as ordering, payment, menu display, as well as an estimated service time. They employee software will have everything the use has, but also access to incoming orders, table reservations, inventory supply, assigned tasks, etc. The manager has access to all features and and privileged ones such as employee wages, table layout editing.
# 2. Description

### 2.1 Components

### 2.2 Clients

### 2.3 Database

# 3. Requirements

### 3.1 UI Requirements
- # Separate Portals
     ***Home page will lead to three login pages for each user, Manager/Employee/Customer.***

     ***Separate home pages for each type of user once logged in.***

     ## Manager 
     1. Admin page (employee information, information on expenses, inventory)
     2. Management page (change layout of tables, remove items from menu)

     ## Employee
     1. Restaurant page (see orders, table reservations, seating layout, customer information)

     ## Customer 
     1. General page (see table reservations, wait times, menu, prices)

### 3.2 Functional Requirements
* ID: FR-H1 \
**Raspberry Pi 4 Hardware** \
_Description:_ This is the main computing unit for the people detection feature. This project uses the Raspberry Pi 4 model B with 8GB RAM. The 4GB model will also be sufficient. The PiCam is also used as video stream input for the algorithm.\
_Dependency_: N/A 

* ID: FR-H2 \
**People Counting Algorithm** \
_Description:_ Detects as how many people cross a boundary line and how many people exit that boundary to determine the number of people in the restaurant at any given moment. Base python program algorithm courtesy of [saimj7's project repo](https://github.com/saimj7/People-Counting-in-Real-Time). \
_Dependency_: FR-H1, Python, Python libraries: schedule, numpy, argparse, imutils, dlib, opencv-python, scipy.

* ID: FR-H3 \
**Customer Wait Time Algorithm** \
_Description:_ This builds on the on the people counting algorithm above and incorporates timestamps to calculate an estimated wait time for the customer to be served at the restaurant. This will be shared with the database. \
_Dependency_: FR-H2, [database dep]

### 3.3 Non-functional Requirements

# 4. Prioritization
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

# 5. Diagrams

### 5.1 Use Case Diagram
### 5.2 Class Diagram
### 5.3 Sequence Diagram
