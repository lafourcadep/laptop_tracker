# Student & Office Management Web App

A simple web application to manage students, offices, and their assignments with a visual timeline.

## Features

- **Office Management**: Register and delete offices with capacity limits
- **Student Management**: Register and delete students with optional profile photos
- **Assignment Management**: Assign students to offices with date ranges
- **Timeline Visualization**: View office occupancy over time with color-coded capacity status
- **Data Persistence**: Changes save automatically via the server API
- **Validation**: Prevents capacity overflows and invalid date ranges

## Technology Stack

- **Frontend**: Vanilla HTML, CSS, and JavaScript (no frameworks)
- **Data Storage**: Three JSON files under `data/` (`laptops.json`, `students.json`, `assignments.json`)
- **Server**: Python 3 HTTP server or Node.js HTTP server (functionally identical)

## File Structure

```
laptop_tracker/
├── index.html              # Main HTML page
├── styles.css              # All CSS styles
├── app.js                  # Application logic
├── server.py               # Python HTTP server
├── server.js               # Node.js HTTP server
├── data/
│   ├── laptops.json        # Laptop records
│   ├── students.json       # Student records
│   └── assignments.json    # Assignment records
├── data_old/
│   ├── laptops.json        # Archived (deleted) laptops
│   ├── students.json       # Archived (deleted) students
│   └── assignments.json    # Archived (deleted) assignments
├── static/                 # Uploaded student photos
├── data.json               # Legacy artifact (not used)
└── README.md               # This file
```

## Setup Instructions

### Prerequisites

- **Python option**: Python 3.x installed on your system
- **Node.js option**: Node.js installed on your system
- A modern web browser (Chrome, Firefox, Safari, or Edge)

### Starting the Application

1. **Open Terminal** and navigate to the project directory:
   ```bash
   cd laptop_tracker
   ```

2. **Start the server** using either Python or Node.js:

   **Option A — Python:**
   ```bash
   python3 server.py
   ```

   **Option B — Node.js:**
   ```bash
   node server.js
   ```

3. **Open your web browser** and visit:
   ```
   http://localhost:8000
   ```

### Stopping the Server

Press `Ctrl+C` in the terminal where the server is running.

## Usage Guide

### Managing Offices

1. Navigate to the **Offices** tab
2. Fill in the form with:
   - Office Name (e.g., "Room 101")
   - Location (e.g., "Building A")
   - Capacity (number of students)
3. Click **Add Office**
4. View all offices in the table below
5. Click **Delete** to remove an office (only if it has no assignments)

### Managing Students

1. Navigate to the **Students** tab
2. Fill in the form with:
   - Student Name
   - Email Address
   - Student ID
   - Profile photo (optional)
3. Click **Add Student**
4. View all students in the table below
5. Click **Delete** to remove a student (only if they have no assignments)

### Creating Assignments

1. Navigate to the **Assignments** tab
2. Select a student from the dropdown
3. Select an office from the dropdown
4. Choose start and end dates
5. Click **Create Assignment**
6. The system will validate:
   - End date is after start date
   - Office capacity is not exceeded on any day in the range
7. View all assignments in the table below
8. Click **Delete** to remove an assignment

### Viewing the Timeline

1. Navigate to the **Timeline** tab
2. View office occupancy by month:
   - **Green cells**: Available (< 80% capacity)
   - **Yellow cells**: Near full (80–99% capacity)
   - **Red cells**: Full or over capacity (≥ 100%)
3. Each cell shows the occupancy fraction (e.g., "3/4" means 3 out of 4 spots filled)

## Data Persistence

All changes (add, delete) are saved automatically to the JSON files under `data/` via the server API. The server must be running for changes to persist.

Deleted entities are not permanently removed — they are appended to the corresponding file under `data_old/` for archival purposes.

Student photos are uploaded via the server and stored as image files under `static/`, referenced by path in the student record.

### Data Structure

**Office:**
```json
{ "id": "off-1", "name": "Room 101", "location": "Building A", "capacity": 4 }
```

**Student:**
```json
{ "id": "stu-1", "name": "John Doe", "email": "john@example.com", "studentId": "S12345", "photo": "static/photo_johndoe_123.jpg" }
```

**Assignment:**
```json
{ "id": "asn-1", "studentId": "stu-1", "officeId": "off-1", "startDate": "2026-02-01", "endDate": "2026-06-30" }
```

## Validation Rules

- **Office capacity**: Must be a positive integer (≥ 1)
- **Email format**: Must be a valid email address
- **Assignment dates**: End date must be after start date
- **Capacity limits**: Cannot exceed office capacity on any day in the assignment period
- **Deletion constraints**:
  - Cannot delete offices with active assignments
  - Cannot delete students with active assignments

## Troubleshooting

**Problem**: Page shows "Error loading data"
- **Solution**: Ensure the server is running and the `data/` directory contains valid JSON files. Check the browser console for details.

**Problem**: Changes don't persist after refresh
- **Solution**: The server must be running. Changes are saved via API — if the server is stopped, writes will fail silently in the browser.

**Problem**: Timeline shows empty
- **Solution**: Ensure you have at least one office registered. The timeline will show the current year by default if no assignments exist.

**Problem**: Cannot delete office or student
- **Solution**: Delete all their assignments first, then delete the office or student.

## Browser Compatibility

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
