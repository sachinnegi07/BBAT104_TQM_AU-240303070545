
# HOSTEL MANAGEMENT SYSTEM
## User Manual

**Course:** BBAT104 – Fundamentals of Total Quality Management  
**Project:** Hostel Management System  
**University:** Amrapali University  
**Academic Session:** 2026–27  
**Developed By:** Sachin Negi

---

# 1. Introduction

The Hostel Management System is a desktop-based application developed to manage hostel activities in an organized way.

The system helps users manage student records, hostel rooms, room allocations and complaints. It also provides a dashboard, calendar and appearance settings.

The application is developed using Python, CustomTkinter and SQLite.

# 2. System Requirements

| Component | Requirement |
|---|---|
| Operating System | Windows |
| Programming Language | Python 3.14.7 |
| GUI Framework | CustomTkinter 6.0.0 |
| Image Library | Pillow 13.0.0 |
| Database | SQLite |
| Code Editor | Visual Studio Code |

# 3. Installation and Setup

Follow these steps to set up the application:

1. Install Python on your computer.
2. Open the project folder in Visual Studio Code.
3. Open the integrated terminal.
4. Create a virtual environment if one does not already exist:

   `python -m venv .venv`

5. Activate the virtual environment:

   `.\.venv\Scripts\Activate.ps1`

6. Install the required packages:

   `pip install -r requirements.txt`

# 4. Running the Application

Open the project directory in the VS Code terminal and execute:

`.\.venv\Scripts\python.exe main.py`

The application initializes the SQLite database and opens the Hostel Management System interface.

# 5. Main Modules

The application provides the following modules:

- Dashboard
- Student Management
- Room Management
- Room Allocations
- Complaint Management
- Calendar

# 6. Dashboard

The Dashboard provides an overview of hostel operations.

It displays:

- Total Students
- Total Rooms
- Occupied Beds
- Available Beds
- Active Allocations
- Pending Complaints
- Recent Complaints
- Room Utilization

Use the Refresh Dashboard option to refresh the displayed information.


# 7. Student Management

The Student Management module is used to maintain student registration records.

## 7.1 Student Details

The form provides the following fields:

- Student ID: Enter a unique identification number for the student.
- Full Name: Enter the student's name.
- Phone Number: Enter the contact number.
- Course: Enter the student's course.

## 7.2 Adding a Student

1. Open the Students module from the sidebar.
2. Enter the required student details in the form.
3. Click the Add Student button.
4. Check the Student Records section to verify the record.

## 7.3 Searching Student Records

1. Open the Students module.
2. Enter the relevant search information in the search field.
3. Click Search to find matching records.
4. Click Show All to display all student records.

## 7.4 Selecting a Student

Click the Select button on a student record to select that record in the Student Details panel.

The selected student's information is displayed in the form.




# 8. Room Management

The Room Management module is used to maintain hostel room details and monitor bed availability.

## 8.1 Room Details

The room registration form contains:

- Room Number: Enter a unique room number, such as A101.
- Room Capacity: Enter the total number of beds available in the room.

Room capacity represents the maximum number of beds in a room.

## 8.2 Adding a Room

1. Open the Rooms module from the sidebar.
2. Enter the Room Number.
3. Enter the Room Capacity.
4. Click Add Room.
5. Verify that the new room appears in the Room Records section.

## 8.3 Viewing Room Records

The Room Records section displays registered rooms with:

- Room Number
- Total Capacity
- Occupied Beds
- Available Beds

The availability indicator shows the number of available beds.

## 8.4 Searching Rooms

1. Enter the room number or relevant search information in the search field.
2. Click Search to find matching room records.
3. Click Show All to display all registered rooms.

## 8.5 Selecting a Room

Click Select on a room record to load that room's details into the Room Details panel.

## 8.6 Updating a Room

1. Select the required room.
2. Modify its details in the Room Details panel.
3. Click Update Selected Room.
4. Verify the updated information in the room list.

## 8.7 Deleting a Room

1. Select the room you want to delete.
2. Click Delete Selected Room.
3. Follow the application's confirmation process, if displayed.

Only delete a room when it is safe to do so according to the application's allocation rules.


# 9. Room Allocations

The Room Allocations module manages student room assignments.

It helps maintain allocation information and room availability.

# 10. Complaint Management

The Complaint Management module is used to manage student complaints.

The application also maintains complaint deletion audit information in the database.

# 11. Calendar

The Calendar module provides a calendar interface for hostel-related activities.

# 12. Appearance Settings

The application provides appearance customization options.

Users can select:

- Dark Mode or Light Mode
- Available Custom Themes

The dashboard screenshot confirms the Dark appearance mode and Purple custom theme.

# 13. Database

The application uses SQLite for storing hostel management information.

The database file is located at:

`data/hostel.db`

The database includes tables for students, rooms, allocations, complaints and complaint deletion audit records.

# 14. Troubleshooting

**Application does not start**

- Check whether Python is installed.
- Confirm that the virtual environment exists.
- Install the required packages using `pip install -r requirements.txt`.
- Run the application from the project root directory.

**Missing dependency error**

Run:

`pip install -r requirements.txt`

**Database initialization issue**

Check that the project has permission to access the `data` directory.

---

## End of User Manual
