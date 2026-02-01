# School Management Database



This database is designed to manage information related to students, teachers, courses, classes, and grades in a school. It keeps track of personal information, academic data, and relationships between students, teachers, classes, and courses.

---

## Project Overview

This database manages academic data efficiently, linking students, teachers, classes, courses, and grades. Below is a simplified diagram showing the relationships between tables:


**Legend:**
- Arrows (`<--` or `-->`) indicate foreign key relationships.
- Each table stores specific information:
  - `StudentT` – Student data
  - `TeacherT` – Teacher data
  - `ClassT` – Class data
  - `CourseT` – Course data
  - `GradeT` – Grades of students
  - `GradeLetterT` – Definitions for grade letters

---

## Tables

### 1. `StudentT`
Stores information about students.
- **StudentID** (PK) – Unique identifier for each student
- **FirstName** – Student's first name
- **Middle** – Student's middle name
- **LastName** – Student's last name
- **Age** – Student's age
- **Gender** – Student's gender
- **Phone** – Contact number
- **Fess** – Fees paid or due
- **IsNew** – Indicates if the student is newly admitted
- **DateOfBirth** – Student's date of birth
- **Email** – Email address
- **Adress** – Residential address
- **StudentPhoto** – Photo of the student
- **ClassID** (FK) – References `ClassT.ClassID`

---

### 2. `TeacherT`
Stores information about teachers.
- **TeacherID** (PK) – Unique identifier for each teacher
- **FullName** – Full name of the teacher
- **Gender** – Teacher's gender
- **Contact** – Phone or email contact
- **Address** – Residential address

---

### 3. `ClassT`
Stores information about classes.
- **ClassID** (PK) – Unique identifier for each class
- **ClassName** – Name of the class
- **Description** – Additional details about the class

---

### 4. `CourseT`
Stores information about courses.
- **CourseID** (PK) – Unique identifier for each course
- **CourseName** – Name of the course
- **Description** – Course description
- **StudentID** (FK) – References `StudentT.StudentID` (if a course is linked to a student)
- **ClassID** (FK) – References `ClassT.ClassID`
- **TeacherID** (FK) – References `TeacherT.TeacherID`

---

### 5. `GradeT`
Stores grades obtained by students.
- **GradeID** (PK) – Unique identifier for each grade record
- **Grade** – Numeric or letter grade
- **GradeLetter** – Letter representation of the grade
- **Description** – Additional information about the grade
- **StudentID** (FK) – References `StudentT.StudentID`

---

### 6. `GradeLetterT`
Stores definitions for grade letters.
- **GradeDetailID** (PK) – Unique identifier for the grade detail
- **GradeLetter** – Letter grade (e.g., A, B, C)
- **Description** – Description of the grade

---

## Relationships

- **StudentT → GradeT**: One student can have multiple grades.
- **GradeT → GradeLetterT**: Each grade is linked to one grade letter.
- **StudentT → ClassT**: Each student belongs to one class.
- **ClassT → CourseT**: One class can have multiple courses.
- **TeacherT → CourseT**: One teacher can teach multiple courses.
- **StudentT → CourseT**: A student can be associated with multiple courses.

---

## Notes

- Primary keys (PK) uniquely identify each record in a table.
- Foreign keys (FK) link tables together to maintain data integrity.
- This database structure supports managing student academic records, course assignments, and teacher information efficiently.

---

## Example Use Cases

1. Retrieve all students in a specific class.
2. Get all courses taught by a particular teacher.
3. Calculate the average grade of a student.
4. Track the fee status of each student.
5. Generate a report of student grades with letter grades and descriptions.

**Author:* Nathan R. Watalah
