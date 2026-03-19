# Relational Algebra Cheat Sheet

This README explains common relational algebra symbols and provides examples for easy understanding.

---

## 1. σ (Selection)

* **Meaning:** Filter rows based on a condition (like SQL `WHERE`).
* **Syntax:** `σ condition (Table)`
* **Example:**

```
Table Student:
StudentID | Name  | Age
S01       | Dara  | 20
S02       | Sophea| 22
S03       | Vanna | 19

Query: Find students older than 20
σ Age > 20 (Student)

Result:
StudentID | Name  | Age
S02       | Sophea| 22
```

---

## 2. π (Projection)

* **Meaning:** Select specific columns (like SQL `SELECT`).
* **Syntax:** `π Column1, Column2 (Table)`
* **Example:**

```
Query: Show only student names
π Name (Student)

Result:
Name
Dara
Sophea
Vanna
```

---

## 3. ▷◁ (Join)

* **Meaning:** Combine two tables using matching attributes (like SQL `JOIN`).
* **Syntax:** `Table1 ▷◁ Table2`
* **Example:**

```
Student:
StudentID | Name
S01       | Dara
S02       | Sophea

Enrollment:
StudentID | CourseID
S01       | C1
S02       | C2

Query: Show student names with course IDs
Student ▷◁ Enrollment

Result:
StudentID | Name   | CourseID
S01       | Dara   | C1
S02       | Sophea | C2
```

---

## 4. ∪ (Union)

* **Meaning:** Combine all rows from two tables (remove duplicates).
* **Example:**

```
A = {1, 2}, B = {2, 3}
A ∪ B = {1, 2, 3}
```

---

## 5. ∩ (Intersection)

* **Meaning:** Keep only rows that appear in **both tables**.
* **Example:**

```
A = {1, 2}, B = {2, 3}
A ∩ B = {2}
```

---

## 6. − (Difference)

* **Meaning:** Keep rows in A that are **not in B**.
* **Example:**

```
A = {1, 2}, B = {2, 3}
A − B = {1}
```

---

## 7. Example: Combined Query

```
π Name (σ Age > 20 (Student))
```

**Explanation:**

1. `σ Age > 20 (Student)` → filter students older than 20.
2. `π Name (...)` → show only the Name column.

Result:

```
Name
Sophea
```

---

## 8. More Combined Queries

### Example 1: Students with their course names

```
π Name, CourseName (Student ▷◁ Enrollment ▷◁ Course)
```

**Explanation:** Join Student with Enrollment and then Course, then select Name and CourseName.

### Example 2: Students in Phnom Penh taking Physics

```
π Name (
    σ City = 'Phnom Penh' (Student) ▷◁ Enrollment ▷◁ σ CourseName = 'Physics' (Course)
)
```

**Explanation:** Filter students in Phnom Penh, join with Enrollment and Physics course, then show Name.

### Example 3: Students taking Math but not Physics

```
π StudentID (
    σ CourseName = 'Math' (Course) ▷◁ Enrollment
) − π StudentID (
    σ CourseName = 'Physics' (Course) ▷◁ Enrollment
)
```

**Explanation:** Get StudentIDs enrolled in Math and remove those also enrolled in Physics.

### Example 4: Students taking both Math and Physics

```
π StudentID (
    σ CourseName = 'Math' (Course) ▷◁ Enrollment
) ∩ π StudentID (
    σ CourseName = 'Physics' (Course) ▷◁ Enrollment
)
```

**Explanation:** Intersection of students enrolled in Math and Physics.

### Example 5: All students and all courses (even if not enrolled)

```
Student × Course
```

**Explanation:** Cartesian product of Student and Course, shows all possible combinations regardless of enrollment.
