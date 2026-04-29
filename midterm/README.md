# 📚 Introduction to Database — Study Guide & Practice Exercises
**HAI Monyoudom | p20240002 | SE Group**

---

## 📖 TABLE OF CONTENTS
1. [Part 1 — Core Concepts](#part-1--core-concepts)
   - [A. ER Diagrams & Entities](#a-er-diagrams--entities-tp40)
   - [B. Data Models & Relational Concepts](#b-data-models--relational-concepts-tp3)
   - [C. Relational Algebra](#c-relational-algebra-lab21)
2. [Part 2 — Practice Exercises (10 Questions)](#part-2--practice-exercises)
3. [Part 3 — Answer Key](#part-3--answer-key)

---

# PART 1 — Core Concepts

---

## A. ER Diagrams & Entities (TP4.0)

### What is an Entity, Attribute, and Relationship?

| Type | Definition | Example |
|------|-----------|---------|
| **Entity** | A real-world "thing" with its own data (noun) | STUDENT, BOOK, COURSE |
| **Attribute** | A property that describes an entity | `student_id`, `name`, `email` |
| **Relationship** | An action/connection between two entities (verb) | ENROLLS IN, TEACHES, PLACES |

> 💡 **Quick Test:** Can it have multiple rows of data with its own properties? → It's an **Entity**. Is it just one property of something else? → It's an **Attribute**. Is it an action between two things? → It's a **Relationship**.

---

### How to Determine Cardinality

Ask **two questions** for any relationship:
1. "One [A] relates to how many [B]?"
2. "One [B] relates to how many [A]?"

| Symbol | Meaning | Real Example |
|--------|---------|-------------|
| **1 : 1** | One-to-one | One country has one president |
| **1 : N** | One-to-many | One department has many teachers |
| **M : N** | Many-to-many | Many students enroll in many courses |

**Example walkthrough:**
> "A customer can place multiple orders. Each order is placed by one customer."
> - One customer → many orders ✅ (N side)
> - One order → one customer ✅ (1 side)
> - Result: **1 : N** (Customer to Order)

---

### ER Diagram Notation

```
[ Rectangle ]     = Entity
( Oval )          = Attribute
< Diamond >       = Relationship
────────          = Connection line
  (1) and (N)     = Cardinality labels on lines
```

**Example — Gym (Member assigned to Trainer):**
```
(member_id) (name) (join_date) (phone)
       \      |       /          /
        \     |      /          /
        [MEMBER] ──(N)──<ASSIGNED_TO>──(1)── [TRAINER]
                                              /   |    \    \
                                    (trainer_id) (name) (specialty) (hourly_rate)
```

**Example — Employee works on Project (M:N):**
```
(emp_id)(name)(position)(salary)      (proj_id)(name)(budget)(start_date)
           \                                   /
        [EMPLOYEE] ──(M)──<WORKS_ON>──(N)── [PROJECT]
```

---

## B. Data Models & Relational Concepts (TP3)

### The 3 Data Models

| Model | Structure | Supports M:N? | Best For |
|-------|-----------|--------------|----------|
| **Hierarchical** | Tree (parent → child) | ❌ No | Simple 1-to-many, file systems |
| **Network** | Graph (nodes + links) | ✅ Yes | Complex connections, social networks |
| **Relational** | Tables (rows + columns) | ✅ Yes | Almost everything modern |

> 💡 **How to choose:** Does the scenario have many-to-many relationships? If YES → Network or Relational. Do you need structured queries and tables? → Relational (most common today).

**Hierarchical Key Limitation:**
> Each child can only have **ONE parent**. If a professor works in two departments → the hierarchical model breaks because the professor node can't have two parents.

---

### Relational Vocabulary (Must Know!)

Given this table:
```
Book(BookID, Title, Author, Year, Price)
B001  Database Basics    Chan Dara   2020  25.00
B002  Web Programming    Lim Sophea  2019  30.00
B003  Network Security   Keo Vanna   2021  28.00
B004  Database Basics    Chan Dara   2020  25.00  ← duplicate!
```

| Term | Definition | Answer for above |
|------|-----------|-----------------|
| **Relation Schema** | Table blueprint | `Book(BookID, Title, Author, Year, Price)` |
| **Attribute** | A column | BookID, Title, Author, Year, Price |
| **Tuple** | One row | `(B001, Database Basics, Chan Dara, 2020, 25.00)` |
| **Degree** | Number of columns | **5** |
| **Cardinality** | Number of rows | **4** |
| **Data Issue** | Quality problem | B001 and B004 are duplicates |

---

### NULL Values

NULL means the data is **missing or not yet applicable**, NOT zero or empty string.

| NULL in ShipDate | NULL in TrackingNum |
|-----------------|-------------------|
| Order not shipped yet | No tracking number assigned yet |

> ⚠️ Not all NULLs mean the same thing — some = "not yet", some = "not applicable".

---

## C. Relational Algebra (LAB2.1)

### The 6 Key Operations

| Operation | Symbol | What It Does | Think of It As |
|-----------|--------|-------------|----------------|
| **Selection** | σ (sigma) | Filters **ROWS** by condition | SQL `WHERE` |
| **Projection** | π (pi) | Filters **COLUMNS** to show | SQL `SELECT col` |
| **Join** | ▷◁ | Combines tables on matching column | SQL `JOIN` |
| **Union** | ∪ | All rows from BOTH tables (no duplicates) | SQL `UNION` |
| **Intersection** | ∩ | Only rows in BOTH tables | SQL `INTERSECT` |
| **Difference** | − | Rows in first table but NOT second | SQL `EXCEPT` |

---

### Operation Examples

**Selection σ — filter rows:**
```
σ city = 'Phnom Penh' (Student)
→ Returns only students from Phnom Penh
```

**Projection π — filter columns:**
```
π name (Student)
→ Returns only the name column
```

**Join ▷◁ — merge tables:**
```
Student ▷◁ Enrollment
→ Each student gets matched with their enrollment rows
```

**Multi-step (inside out rule):**
```
π s.name (σ courseName = 'Physics' (Student ▷◁ Course ▷◁ Enrollment))
         ↑ Step 3: show only names
                   ↑ Step 2: filter to Physics only
                                 ↑ Step 1: join all 3 tables first
```

> 💡 **Rule:** Always work from **inside → out**. Join first → filter with σ → project with π.

**Set Operations (need same schema):**
```
MathStudents ∪ PhysicsStudents   → takes Math OR Physics
MathStudents ∩ PhysicsStudents   → takes Math AND Physics
MathStudents − PhysicsStudents   → takes Math but NOT Physics
```

---

# PART 2 — Practice Exercises

> ✏️ **Instructions:** Try to answer each question on your own before checking the Answer Key in Part 3. Cover the answers section while working!

---

### 🟦 Section 1: ER Diagrams & Entities

---

**Exercise 1 — Entity, Attribute, or Relationship?**

Classify each of the following terms. Write **Entity**, **Attribute**, or **Relationship** next to each one and give a one-sentence reason.

| Term | Your Answer | Your Reason |
|------|------------|-------------|
| Hospital | | |
| Treats | | |
| Patient Name | | |
| Doctor | | |
| Employee ID | | |
| Works In | | |

---

**Exercise 2 — Determine Cardinality**

For each situation below, determine the cardinality (1:1, 1:N, or M:N). Show your two-question reasoning.

1. A school has many classrooms. Each classroom belongs to one school.
2. A doctor can treat many patients. Each patient can be treated by many doctors.
3. A person has one passport. Each passport belongs to one person.
4. A playlist can have many songs. Each song can appear in many playlists.
5. A manager supervises many employees. Each employee has one manager.

---

**Exercise 3 — Draw an ER Diagram**

**Scenario:** A hospital manages doctors and patients. Each doctor can treat many patients. Each patient is treated by many doctors. Use the following attributes:

- **DOCTOR:** `doctor_id`, `name`, `specialty`
- **PATIENT:** `patient_id`, `name`, `age`, `diagnosis`

Draw the ER diagram using text notation showing: entities, attributes, relationship, and cardinality.

---

### 🟩 Section 2: Data Models & Relational Concepts

---

**Exercise 4 — Choose the Right Data Model**

For each situation, choose the best model: **Hierarchical**, **Network**, or **Relational**. Give one sentence of explanation.

1. A military chain of command where each soldier reports to exactly one officer.
2. A streaming platform storing users, movies, and watch history (users watch many movies, movies are watched by many users).
3. A university registrar system storing students, courses, grades, and professors in structured tables.
4. A family tree showing parents and children (each child has exactly two parents — father and mother).
5. A supply chain where suppliers provide many products and each product can come from many suppliers.

---

**Exercise 5 — Relational Vocabulary**

Given this table:

```
Employee(EmpID, Name, Department, Salary, City)
E001  Dara    Engineering  1500  Phnom Penh
E002  Sophea  Marketing    1200  Siem Reap
E003  Vanna   Engineering  1800  Phnom Penh
E004  Kosal   HR           1100  Battambang
```

Answer these questions:
1. Write the relation schema.
2. List all attributes.
3. Give one example of a tuple.
4. What is the degree?
5. What is the cardinality?
6. Write two potential data quality issues you should always check for.

---

**Exercise 6 — Design Relations (Schema)**

**Scenario:** A movie streaming service needs to store movies, actors, subscribers, and watch history.

Design **4 relation schemas**. For each one:
- Write the schema with all attributes
- Mark the Primary Key (PK)
- Mark any Foreign Keys (FK)

---

### 🟨 Section 3: Relational Algebra

---

**Exercise 7 — Basic Operations**

Using these tables:
- `Student(StudentID, Name, City)`
- `Course(CourseID, CourseName)`
- `Enrollment(StudentID, CourseID)`

Write relational algebra expressions for:
1. Find all students who live in Battambang.
2. Show only the names of all students.
3. Show student names and the course names they are enrolled in.
4. Find students who take the course named "Biology".

---

**Exercise 8 — Set Operations**

Given:
- `ScienceStudents(StudentID)` — students enrolled in Science
- `MathStudents(StudentID)` — students enrolled in Math
- `EnglishStudents(StudentID)` — students enrolled in English

Write relational algebra expressions for:
1. Students who take Science or Math (or both).
2. Students who take both Science and English.
3. Students who take Math but not English.
4. Students who take all three subjects.

---

**Exercise 9 — Multi-Step Expressions**

Using the same tables as Exercise 7 (`Student`, `Course`, `Enrollment`):

Write relational algebra expressions for:
1. Show the names of students who live in Phnom Penh **and** take "Chemistry".
2. Show the names of students who do **not** take "History".
3. Show only the city column, without duplicates, from the Student table.

---

**Exercise 10 — Mixed Challenge**

**Scenario:** You have these tables:
- `Doctor(DoctorID, Name, Specialty)`
- `Patient(PatientID, Name, Age)`
- `Treatment(DoctorID, PatientID, Date, Diagnosis)`

Write relational algebra expressions for:
1. Find all patients treated by a doctor whose specialty is "Cardiology".
2. Show the names of doctors and the names of patients they treated.
3. Find patients who were treated on "2024-01-15".
4. Show only patient names and their diagnosis from the Treatment records.

---

# PART 3 — Answer Key

> 📌 Check your answers here **after** attempting the exercises yourself!

---

## ✅ Exercise 1 Answers — Entity, Attribute, or Relationship?

| Term | Answer | Reason |
|------|--------|--------|
| Hospital | **Entity** | A real-world organization with many trackable properties (name, address, capacity) |
| Treats | **Relationship** | An action connecting Doctor and Patient |
| Patient Name | **Attribute** | A single property that describes the Patient entity |
| Doctor | **Entity** | A real-world person with trackable data (ID, name, specialty) |
| Employee ID | **Attribute** | A unique identifier property belonging to an Employee entity |
| Works In | **Relationship** | An action connecting Employee/Doctor and Department |

---

## ✅ Exercise 2 Answers — Cardinality

| # | Situation | Reasoning | Answer |
|---|-----------|-----------|--------|
| 1 | School — Classroom | One school has many classrooms. One classroom belongs to one school. | **1 : N** |
| 2 | Doctor — Patient | One doctor treats many patients. One patient is treated by many doctors. | **M : N** |
| 3 | Person — Passport | One person has one passport. One passport belongs to one person. | **1 : 1** |
| 4 | Playlist — Song | One playlist has many songs. One song appears in many playlists. | **M : N** |
| 5 | Manager — Employee | One manager supervises many employees. Each employee has one manager. | **1 : N** |

---

## ✅ Exercise 3 Answer — ER Diagram

```
(doctor_id)  (name)  (specialty)
      \         |        /
       \        |       /
       [DOCTOR] ──(M)──<TREATS>──(N)── [PATIENT]
                                          /   |    \      \
                                (patient_id) (name) (age) (diagnosis)
```

- **Relationship:** TREATS
- **Cardinality:** M : N (many doctors treat many patients)

---

## ✅ Exercise 4 Answers — Choose the Right Data Model

| # | Situation | Answer | Reason |
|---|-----------|--------|--------|
| 1 | Military chain of command | **Hierarchical** | Strict one-parent structure — each soldier has exactly one commanding officer |
| 2 | Streaming platform (users + movies) | **Network or Relational** | Many-to-many relationships between users and movies |
| 3 | University registrar system | **Relational** | Structured tables with multiple relationships — best for queries |
| 4 | Family tree (two parents per child) | **Network** | Each child has TWO parents — violates hierarchical one-parent rule |
| 5 | Supply chain (suppliers + products) | **Network or Relational** | Many suppliers provide many products → many-to-many |

---

## ✅ Exercise 5 Answers — Relational Vocabulary

1. **Schema:** `Employee(EmpID, Name, Department, Salary, City)`
2. **Attributes:** EmpID, Name, Department, Salary, City
3. **Tuple example:** `(E001, Dara, Engineering, 1500, Phnom Penh)`
4. **Degree:** 5 (5 columns)
5. **Cardinality:** 4 (4 rows)
6. **Data quality issues:**
   - Duplicate rows (same employee entered twice)
   - NULL values in required fields like EmpID or Name

---

## ✅ Exercise 6 Answer — Movie Streaming Relations

```
Movie(MovieID, Title, Genre, ReleaseYear, Duration)
      PK: MovieID

Actor(ActorID, Name, Nationality, BirthYear)
      PK: ActorID

Subscriber(SubscriberID, Name, Email, Phone, PlanType)
      PK: SubscriberID

WatchHistory(SubscriberID, MovieID, WatchDate, WatchDuration)
      PK: (SubscriberID, MovieID, WatchDate)
      FK: SubscriberID → Subscriber
      FK: MovieID → Movie
```

> Bonus: You could also add a `MovieActor(MovieID, ActorID)` associative table to handle the M:N relationship between movies and actors.

---

## ✅ Exercise 7 Answers — Basic Operations

```
1. σ City = 'Battambang' (Student)

2. π Name (Student)

3. π Name, CourseName (Student ▷◁ Enrollment ▷◁ Course)

4. σ CourseName = 'Biology' (Student ▷◁ Enrollment ▷◁ Course)
```

---

## ✅ Exercise 8 Answers — Set Operations

```
1. ScienceStudents ∪ MathStudents

2. ScienceStudents ∩ EnglishStudents

3. MathStudents − EnglishStudents

4. ScienceStudents ∩ MathStudents ∩ EnglishStudents
```

---

## ✅ Exercise 9 Answers — Multi-Step Expressions

```
1. π Name (σ City = 'Phnom Penh' ∧ CourseName = 'Chemistry' (Student ▷◁ Enrollment ▷◁ Course))

2. π Name (Student) − π Name (σ CourseName = 'History' (Student ▷◁ Enrollment ▷◁ Course))

3. π City (Student)
   (Note: projection automatically removes duplicate column values)
```

---

## ✅ Exercise 10 Answers — Mixed Challenge

```
1. π Patient.Name (
     σ Specialty = 'Cardiology' (Doctor ▷◁ Treatment ▷◁ Patient)
   )

2. π Doctor.Name, Patient.Name (Doctor ▷◁ Treatment ▷◁ Patient)

3. σ Date = '2024-01-15' (Treatment ▷◁ Patient)

4. π Patient.Name, Diagnosis (Treatment ▷◁ Patient)
```

---

## 📊 Score Yourself

| Score | Meaning |
|-------|---------|
| 9–10 correct | Excellent! You fully understand the concepts |
| 7–8 correct | Good! Review the sections where you made mistakes |
| 5–6 correct | Fair — re-read Part 1 and try the exercises again |
| Below 5 | Go back to basics — re-read the concept section carefully |

---

> 📝 *Study tip: The most important things to master are (1) cardinality determination using two questions, (2) the difference between entity/attribute/relationship, and (3) building relational algebra expressions inside-out using σ, π, and ▷◁.*