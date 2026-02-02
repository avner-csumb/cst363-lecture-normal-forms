---
# try also 'default' to start simple
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: CST 363
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# duration of the presentation
duration: 35min
---

# Database Design ---<br>Normal Forms


CST 363



---
layout: section
---


## Modeling Complications



---

## Complication: Redundant Attributes

<div class="p-5">

Suppose we have two entity sets (tables):

```
instructor(ID, name, dept_name, salary)
department(dept_name, building, budget)
```

- Each instructor works in one department.
- dept_name in both tables indicates which department the instructor belongs to.

<br>

> What happens when we add a relationship set?

</div>

---


## Relationship Set with Redundancy

<div class="p-5">



- Create a relationship called inst_dept between the two entities:<br>
`inst_dept(instructor_ID, dept_name)`
- With this relationship connecting instructors and departments, dept_name becomes redundant
- If we change a department name in one place but forget to update the other, we get inconsistency

<br>

> How do we remove the redundancy?


</div>

---

## Removing Redundancy

<div class="p-5">


- We remove redundancy from the **dependent** entity
  - `dept_name` is the primary key of department
    - it uniquely identifies each department.
  - In instructor, `dept_name` is not a key
    - just a foreign key (a reference to the department).

<br>

> Introduce relationship `inst_dept(instructor_ID, dept_name)`<br> 
> connects every instructor to their department


</div>


---
layout: center
---

<img src="/images/img1.png" class="w-120" />


---


## Complication: Weak Entity

<div class="p-5">


- An entity that can’t be uniquely identified by its own attributes alone.
  - It needs its owner’s key via an identifying relationship.
  - Examples: `Section` (needs `Course`), `OrderLine` (needs `Order`), `Apartment` (needs `Building`).
- Typical modeling mistake:
  - Define the weak entity with a stand-alone key 
    - leads to collisions (e.g., “Section 1” for two different courses)

</div>

---

## Weak Identity Fix (Identifying Relationship + Partial Key)

<div class="p-5">


- Full identity = Owner’s PK + Partial key.
  - Mark the relationship identifying (total on the weak side, 1:N).
  - Put the owner’s key in the weak entity as both FK and part of its composite PK <br>
Section key = `(course_id, sec_no, semester, year);` <br>
`course_id` in Section is FK + PK component.

</div>


---
layout: section
---

## Normal Forms


---

## Features of Good Relational Designs

<div class="p-5">


- Suppose we start with a combination of  `instructor` and `department`,  `inst_dept`

<br>

<img src="/images/img2.png" class="w-120" />

</div>


---

## The Issue…


<div class="p-5">


- There is repetition of information.  
  - building and budget are repeated for each instructor in the department.  

<br>

> Good design should not have repeated information --- <br>should not allow for insert, delete, and update anomalies.

</div>


---

## Insert Anomaly

<div class="p-5">

- **Insert anomaly:**  occurs when you cannot insert data into a table <br>without including unrelated or redundant information.
- What if you want to add a new department, but currently no employee <br>works in that department?
  - If `ID` is the primary key, it must have a non-null value.


</div>

---


## Delete Anomaly


<div class="p-5">

- **Delete anomaly:**  occurs when deleting one piece of data accidentally <br>removes other important information that should be kept.
- What happens if we delete the last instructor in a department?
  - For example,  we lose department’s budget, etc.


</div>


---

## Update Anomaly

<div class="p-5">

- **Update anomaly:** occurs when the same piece of information is <br>stored in multiple rows
  - updating it in one place but not all causes inconsistent data
- What if the budget is updated for Physics for Einstein’s row, but not Gold?
  - We have 2 different  values for the Physics department’s budget.

</div>

---

## Functional Dependency

<div class="p-5">


- From math: $y = f(x)$
- We say that $x$ determines $y$
- Can also be expressed as $x → y$
- Database Example: `(student_id, course_id)` $→$ `grade`
- This means the combination of `student_id` and `course_id` <br>functionally determines a unique grade
- You can't just use one or the other --- you need both to know the grade.



</div>

---

## Relational Table Rule

<div class="p-5">

<br>

In a well-designed relational table, every non-key column must depend only on the primary key --- <br>avoids redundancy and anomalies


</div>

---

## Example

<div class="p-5">



`student`


|  |     |   |  | 
| ---------- | ------- | ---------------- | ---------------- |
| <small>`student_id`</small> | <small>`name`</small>    | <small>`dept_name`</small>  | <small>`tot_creds`</small> | 

<br>


`student_id` $→$ `(name, dept_name, tot_creds)`

<br>

If two rows have the same `student_id`, they must also have the same name, <br>`dept_name`, and `tot_creds` $→$ `student_id` uniquely determines those attributes


</div>


---

## Normal forms --- 1NF, 2NF

<div class="p-5">

- **1NF (First Normal Form)**
  - Each field contains only atomic (indivisible) values
  - Each record is unique.<br><br>
- **2NF (Second Normal Form))**
  - The relation is already in 1NF.
  - Every non-key attribute is fully functionally dependent on the entire primary key
  - no partial dependencies


</div>


---


## 1NF Violation?

<div class="p-5">



| `student_id` | `name`    | `courses`          |
| ---------- | ------- | ---------------- |
| 1001       | Alice   | CS101, MATH200   |
| 1002       | Bob     | CS101            |
| 1003       | Charlie | PHYS300, MATH200 |


</div>


---

## 2NF Violation?

<div class="p-5">


| `student_id` | `course_id` | `student_name` | `grade` |
| ---------- | --------- | ------------ | ----- |
| 1001       | CS101     | Alice        | A     |
| 1001       | MATH200   | Alice        | B+    |
| 1002       | CS101     | Bob          | B     |


</div>

---


## Third Normal Form (3NF)
 
<div class="p-5">

- Must be in 2NF
- Every non-key attribute is non-transitively dependent on the primary key
  - every non-key attribute depends only on the key, the whole key, and nothing but the key
- A transitive dependency happens when a non-key attribute depends on another non-key attribute, which in turn depends on the key.

<br><br>

> $\text{Key} → A → B$
>
> 
> means that $B$ is transitively dependent on the key.


</div>

---

## Example

<div class="p-5">

| <u>`student_id`</u> | `dept_id` | `dept_name`        |
| ---------- | ------- | ---------------- |
| 1001       | CS      | Computer Science |
| 1002       | MATH    | Mathematics      |


<br>

- Functional dependencies
  - `student_id` $→$ `dept_id`
  - `dept_id` $→$ `dept_name` <br><br>
- By transitivity:
  - `student_id` $→$ `dept_name`

</div>

---


## 3NF Violation?

<div class="p-5">

<table cellspacing="0" cellpadding="0" dir="ltr" border="1" style="" data-sheets-root="1" data-sheets-baot="1">
  <thead>
    <tr style="height:21px;">
      <th><code>employee_id</code></th>
      <th><code>employee_name</code></th>
      <th><code>department_id</code></th>
      <th><code>department_name</code></th>
    </tr>
  </thead><colgroup><col width="100"><col width="100"><col width="100"><col width="100"></colgroup>
  <tbody>
    <tr style="height:21px;">
      <td style="overflow:hidden;padding:2px 3px 2px 3px;vertical-align:bottom;">2001</td>
      <td style="overflow:hidden;padding:2px 3px 2px 3px;vertical-align:bottom;">Alice</td>
      <td style="overflow:hidden;padding:2px 3px 2px 3px;vertical-align:bottom;">D10</td>
      <td style="overflow:hidden;padding:2px 3px 2px 3px;vertical-align:bottom;">Accounting</td>
    </tr>
    <tr style="height:21px;">
      <td style="overflow:hidden;padding:2px 3px 2px 3px;vertical-align:bottom;">2002</td>
      <td style="overflow:hidden;padding:2px 3px 2px 3px;vertical-align:bottom;">Bob</td>
      <td style="overflow:hidden;padding:2px 3px 2px 3px;vertical-align:bottom;">D20</td>
      <td style="overflow:hidden;padding:2px 3px 2px 3px;vertical-align:bottom;">HR</td>
    </tr>
    <tr style="height:21px;">
      <td style="overflow:hidden;padding:2px 3px 2px 3px;vertical-align:bottom;">2003</td>
      <td style="overflow:hidden;padding:2px 3px 2px 3px;vertical-align:bottom;">Charlie</td>
      <td style="overflow:hidden;padding:2px 3px 2px 3px;vertical-align:bottom;">D10</td>
      <td style="overflow:hidden;padding:2px 3px 2px 3px;vertical-align:bottom;">Accounting</td>
    </tr>
  </tbody>
</table>



</div>


---


## Movie data

<div class="p-5">


<style type="text/css">
	table.tableizer-table {
		font-size: 10px;
		border: 1px solid #CCC; 
		font-family: Arial, Helvetica, sans-serif;
	} 
	.tableizer-table td {
		padding: 4px;
		margin: 3px;
		border: 1px solid #CCC;
	}
	.tableizer-table th {
		background-color: #104E8B; 
		color: #FFF;
		font-weight: bold;
	}
</style>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>title</th><th>year</th><th>length</th><th>genre</th><th>studio_name</th><th>star_name</th></tr></thead><tbody>
 <tr><td>Star Wars</td><td>1977</td><td>124</td><td>SciFi</td><td>Fox</td><td>Carrie Fisher</td></tr>
 <tr><td>Star Wars</td><td>1977</td><td>124</td><td>SciFi</td><td>Fox</td><td>Mark Hamill</td></tr>
 <tr><td>Star Wars</td><td>1977</td><td>124</td><td>SciFi</td><td>Fox</td><td>Harrison Ford</td></tr>
 <tr><td>Gone with the Wind</td><td>1939</td><td>231</td><td>Drama</td><td>MGM</td><td>Vivien Leigh</td></tr>
 <tr><td>Wayne's World</td><td>1992</td><td>95</td><td>Comedy</td><td>Paramount</td><td>Dana Carvey</td></tr>
 <tr><td>Wayne's World</td><td>1992</td><td>95</td><td>Comedy</td><td>Paramount</td><td>Mike Meyers</td></tr>
</tbody></table>

<br>

- Is this in 1NF?
- Given the data, what would be a primary key?


FDs<br>
`title, year →  length, genre, studio_name` ?

`title,year → star_name` ?


</div>

---


## Normalized movie data

<div class="p-5">


<style type="text/css">
	table.tableizer-table {
		font-size: 10px;
		border: 1px solid #CCC; 
		font-family: Arial, Helvetica, sans-serif;
	} 
	.tableizer-table td {
		padding: 4px;
		margin: 3px;
		border: 1px solid #CCC;
	}
	.tableizer-table th {
		background-color: #104E8B; 
		color: #FFF;
		font-weight: bold;
	}
</style>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th><u>title</u></th><th><u>year</u></th><th>length</th><th>genre</th><th>studio_name</th></tr></thead><tbody>
 <tr><td>Star Wars</td><td>1977</td><td>124</td><td>SciFi</td><td>Fox</td></tr>
 <tr><td>Gone with the Wind</td><td>1939</td><td>231</td><td>Drama</td><td>MGM</td></tr>
 <tr><td>Wayne's World</td><td>1992</td><td>95</td><td>Comedy</td><td>Paramount</td></tr>
</tbody></table>

<br>

<style type="text/css">
	table.tableizer-table {
		font-size: 10px;
		border: 1px solid #CCC; 
		font-family: Arial, Helvetica, sans-serif;
	} 
	.tableizer-table td {
		padding: 4px;
		margin: 3px;
		border: 1px solid #CCC;
	}
	.tableizer-table th {
		background-color: #104E8B; 
		color: #FFF;
		font-weight: bold;
	}
</style>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th><u>title</u></th><th><u>year</u></th><th><u>star_name</u></th></tr></thead><tbody>
 <tr><td>Star Wars</td><td>1977</td><td>Carrie Fisher</td></tr>
 <tr><td>Star Wars</td><td>1977</td><td>Mark Hamill</td></tr>
 <tr><td>Star Wars</td><td>1977</td><td>Harrison Ford</td></tr>
 <tr><td>Gone with the Wind</td><td>1939</td><td>Vivien Leigh</td></tr>
 <tr><td>Wayne's World</td><td>1992</td><td>Dana Carvey</td></tr>
 <tr><td>Wayne's World</td><td>1992</td><td>Mike Meyers</td></tr>
</tbody></table>

</div>

---


## Classroom data

<div class="p-5">


<style type="text/css">
	table.tableizer-table {
		font-size: 10px;
		border: 1px solid #CCC; 
		font-family: Arial, Helvetica, sans-serif;
	} 
	.tableizer-table td {
		padding: 4px;
		margin: 3px;
		border: 1px solid #CCC;
	}
	.tableizer-table th {
		background-color: #104E8B; 
		color: #FFF;
		font-weight: bold;
	}
</style>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>student_id</th><th>name</th><th>course_id</th><th>room</th><th>time</th></tr></thead><tbody>
 <tr><td>1234</td><td>Jack</td><td>CST363</td><td>104</td><td>T, Th 2pm</td></tr>
 <tr><td>2319</td><td>Lily</td><td>CST363</td><td>104</td><td>T, Th 2pm</td></tr>
 <tr><td>7123</td><td>Gary</td><td>CST363</td><td>222</td><td>M, W 2pm</td></tr>
 <tr><td>1234</td><td>Jack</td><td>CST438</td><td>104</td><td>T, Th 10am</td></tr>
 <tr><td>2319</td><td>Lily</td><td>CST438</td><td>222</td><td>T, Th 10am</td></tr>
</tbody></table>


Which of these dependencies are true? 


```
student_id  → name ?
student_id  → course_id, room, time ?
student_id, course_id  → room, time ?
student_id, room →  course_id, time
student_id, time  → course_id, room ?
room, time  → course_id  ?
```

</div>


---


## Classroom data normalized

<div class="p-5">

<style type="text/css">
	table.tableizer-table {
		font-size: 10px;
		border: 1px solid #CCC; 
		font-family: Arial, Helvetica, sans-serif;
	} 
	.tableizer-table td {
		padding: 4px;
		margin: 3px;
		border: 1px solid #CCC;
	}
	.tableizer-table th {
		background-color: #104E8B; 
		color: #FFF;
		font-weight: bold;
	}
</style>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th><u>student_id</u></th><th>name</th></tr></thead><tbody>
 <tr><td>1234</td><td>Jack</td></tr>
 <tr><td>2319</td><td>Lily</td></tr>
 <tr><td>7123</td><td>Gary</td></tr>
</tbody></table>


<br>

<style type="text/css">
	table.tableizer-table {
		font-size: 10px;
		border: 1px solid #CCC; 
		font-family: Arial, Helvetica, sans-serif;
	} 
	.tableizer-table td {
		padding: 4px;
		margin: 3px;
		border: 1px solid #CCC;
	}
	.tableizer-table th {
		background-color: #104E8B; 
		color: #FFF;
		font-weight: bold;
	}
</style>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th><u>student_id</u></th><th><u>course_id</u></th><th>room</th><th>time</th></tr></thead><tbody>
 <tr><td>1234</td><td>CST363</td><td>104</td><td>T, Th 2pm</td></tr>
 <tr><td>2319</td><td>CST363</td><td>104</td><td>T, Th 2pm</td></tr>
 <tr><td>7123</td><td>CST363</td><td>222</td><td>M, W 2pm</td></tr>
 <tr><td>1234</td><td>CST438</td><td>104</td><td>T, Th 10am</td></tr>
</tbody></table>

</div>

---

## Summary

<div class="p-5">

- Check design for 3NF
- Redundant data may be okay in a read only database
  - Used in a data warehouse.
  - There are no inserts/updates/deletes done, so no anomalies occur.
  - However repeated data does occupy additional space in the database.
- A design using ER modeling will almost always be “fully” normalized.
  - But sometimes you are given a file of data and want to load the data into a database.  
  - Should you load it into one table or split it into multiple tables that are normally ?
  - For example:  campaign contribution data
- Splitting tables may mean there are more joins when retrieving the data and this impacts performance in a negative way
  - For performance, you may want to have unnormalized tables with repeated data.


</div>


