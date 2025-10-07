# Natural Language to SQL Query Generator (Rule-Based + NLP)

### 📘 Description  
This project converts simple **English sentences** into **SQL queries** using a combination of **rule-based logic** and **NLP (spaCy)**.  
It interprets phrases like “show all students with marks above 80” and generates equivalent SQL commands such as  
`SELECT * FROM students WHERE marks > 80;`.  
The focus is on **query generation only**.

---

### Example Inputs and Outputs

| Input | Output |
|--------|--------|
| Show all students with marks above 80 | `SELECT * FROM students WHERE marks > 80;` |
| Find students below 50 | `SELECT * FROM students WHERE marks < 50;` |
| List students between 60 and 90 | `SELECT * FROM students WHERE marks BETWEEN 60 AND 90;` |
| Show the average marks of students | `SELECT AVG(marks) FROM students;` |
| How many students are there? | `SELECT COUNT(*) FROM students;` |

---

###  Limitations
- Works only for predefined patterns and keywords.  
- Limited to one table (`students`) and simple conditions.  
- Cannot handle complex SQL queries (joins, nested queries, group by, etc.).  
- Lacks contextual understanding and grammar flexibility.  

---
 
