# Student & Lecturer Course Enrolment System

## About the Project

A Windows desktop application designed to simplify academic administration by managing student records, lecturer information, courses and student enrolments in a centralised database.

## Features

- Student management: add, view, search, update and delete student records.
- Lecturer management: manage lecturer details and departments.
- Course management: manage course codes, names, credits and assigned lecturers.
- Course enrolment: register students for courses and manage enrolment dates.
- DataGridView tables for viewing records.
- Database connectivity using ADO.NET.

## Technologies Used

- C#
- Windows Forms
- .NET Framework 4.7.2
- SQL Server LocalDB
- ADO.NET
- Microsoft Visual Studio

## Database Structure

| Table | Fields |
|---|---|
| Student | StudentId, StudentName, Email, Phone |
| Lecturer | LecturerId, LecturerName, Email, Department |
| Course | CourseId, CourseCode, CourseName, Credits, LecturerId |
| Enrollment | EnrollmentId, StudentId, CourseId, EnrollmentDate |

Courses reference lecturers, and enrolments associate students with courses.

## Folder Structure

```text
Coursemanagement/
├── Coursemanagement.slnx
├── README.md
└── Coursemanagement/
    ├── Coursemanagement.csproj
    ├── App.config
    ├── Program.cs
    ├── Form1.cs
    ├── StudentManagement.cs
    ├── LecturerManagement.cs
    ├── CourseManagement.cs
    ├── CourseEnrollment.cs
    ├── CMdb.mdf
    ├── CMdb_log.ldf
    ├── Properties/
    └── Designer and resource files
```

## Requirements

- Windows
- Visual Studio with the .NET desktop development workload and SLNX support
- .NET Framework 4.7.2 targeting pack
- SQL Server Express LocalDB

## Installation and Setup

1. Clone or download the repository.
2. Open `Coursemanagement.slnx` in Visual Studio.
3. Ensure SQL Server LocalDB is installed.
4. Update the database connection string in `App.config` and the corresponding project setting to point to the local copy of `CMdb.mdf`.
5. Build the solution and press F5 to run.
6. Select a management module from the main menu.

The original connection string contains an absolute path specific to the development computer. Update it before running on another computer.

## Limitations and Future Improvements

- Replace concatenated SQL queries with parameterised commands.
- Improve input validation and error handling.
- Add authentication and role-based access control.
- Improve database portability and add backup functionality.

This is an academic desktop project, not a production-ready academic management system. GitHub Pages cannot run Windows Forms applications.

## Contributor

Chanul Neththaru — ICT Undergraduate, University of Vavuniya

GitHub: https://github.com/ZyrusVoid
