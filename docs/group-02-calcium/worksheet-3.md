# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

  <img width="481" height="885" alt="image" src="https://github.com/user-attachments/assets/bb70c3a8-e305-4d57-88fa-89bc85cacfe8" />


---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
|Person  |A general person in school who takes part in the classroom attendance process. |Avoids repeating shared details (Name, Age, Gender) across Class_Monitor, Subject_Teacher, and Class_Adviser.|
|Attendance_Record |A digital record of a student's attendance (Student_Name, Date, Time, Subject, Type of Infraction).|Replaces manual paper logs with structured, organized records that can be updated and checked easily.|
|Class_Monitor  |The student assigned to track and report attendance infractions for the class.|Handles initial attendance logging (Attendance_Check()) and records when the class has no absences or infractions (Perfect_Attendance()).  |
|Subject_Teacher  |The teacher handling a specific class period who checks attendance during their subject. |Lets the period teacher review logged attendance (Display_Attendance()) and assign a monitor (Assign_Monitor()) when needed.|
|Class_Adviser  |The teacher in charge of the entire section who oversees attendance and student monitors. |Ensures the adviser can check attendance records for accuracy (View_Attendance()) and manage who acts as monitor (Assign_Monitor()). |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
Inheritance (Person → Class_Monitor, Subject_Teacher, Class_Adviser)  |The three classes inherit the basic attributes (Name, Age, Gender) from the Person superclass. 
  |Association (Class_Monitor → Attendance_Record)  |The Class_Monitor creates and updates attendance records using Attendance_Check() and Perfect_Attendance().
  |Association (Subject_Teacher and Class_Adviser → Attendance_Record)  |Both classes can access and review attendance records to monitor student attendance.
  |Association (Subject_Teacher and Class_Adviser → Class_Monitor)  |They can assign a student to become the Class_Monitor using Assign_Monitor().
 
#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.

The proposed classroom attendance system uses Person as a base superclass so Class_Monitor, Subject_Teacher, and Class_Adviser share basic identification attributes (Name, Age, Gender) without duplicating code. During daily classes, the Class_Adviser or Subject_Teacher designates a student monitor using Assign_Monitor(), and the Class_Monitor logs daily attendance into Attendance_Record objects via Attendance_Check() or Perfect_Attendance(). Finally, the Subject_Teacher and Class_Adviser access these stored Attendance_Record entries through Display_Attendance() and View_Attendance() to verify accuracy and monitor section attendance without relying on manual paper logs.
