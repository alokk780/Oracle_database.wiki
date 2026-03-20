# Explain Plan and Execution Plan
## Explain Plan
- Explain Plan shows the estimated execution strategy that Oracle optimizer plans to use for a SQL query.It is generated BEFORE execution ,It shows what Oracle thinks will happen
### It is base on-
- Statistics
- Optimizer rules
### NOTE- It is Stored in a table called PLAN_TABLE
### How to get explain plan- 1
<img width="801" height="190" alt="1" src="https://github.com/user-attachments/assets/bebacdcc-8844-4e5b-97af-5caad60efcea" />

<img width="836" height="292" alt="2" src="https://github.com/user-attachments/assets/a261b5d3-7d2f-443a-ae27-61f43e2231af" />
<img width="844" height="283" alt="3" src="https://github.com/user-attachments/assets/51807103-f6dc-4725-b350-6e79e74c4689" />

- note with tranceonly option output of the query will not display

 How to get explain plan- 2

EXPLAIN PLAN FOR
SELECT * FROM employees  WHERE emp_id = 100;
### now lets create index and see the diffrence -

<img width="758" height="305" alt="4" src="https://github.com/user-attachments/assets/e8584a5d-0cf7-47df-a64d-bcb8f633ab2a" />

<img width="736" height="372" alt="5" src="https://github.com/user-attachments/assets/b9a29716-394c-4ce9-91a2-21a2c823a65d" />
<img width="725" height="340" alt="6" src="https://github.com/user-attachments/assets/1e578dba-3d69-43d8-870a-7c9abb1db475" />

### conclusion - we can see in the explain plan that instead of full table scan it has scan index. emp_indx and cpu cost also decreased.


## Execution Plan

- Execution Plan shows the actual path taken by optimizer when the query is executed.


***

# Concept of rownum and rowid -
## rownum- 
### Rownum is a pseudocolumn (oracle-specified) that assigns a sequential number to each row as it is returned by query - before any order by is applied.
### key observations -
- assigned before shorting , so using it with order by can give unexpected results.
- starts 1 for every query.
- commonly used for pagination or limiting rows.
### practical uses-

<img width="881" height="207" alt="rownum" src="https://github.com/user-attachments/assets/5f6782bb-e29f-4af1-b474-86b0b5333f71" />
<img width="838" height="219" alt="rownum1" src="https://github.com/user-attachments/assets/e71ab952-7278-4bfc-b28a-57363a35e75b" />

## rowid -
### Rowid is pseudocolumn that represents the physical address of each row on disk ,uniquely identifies where the row is stored in database.
### key observations
- uniquely identifies each row's physical location (file, block , rowslot)
- fastest way to access a single row ( used internally by indexes)
- can change if a row is moved ( e.g. - after table reorganization)
- not meant for application logic , mainly used for internal/admin purposes.
### pratical uses-
<img width="849" height="241" alt="row id" src="https://github.com/user-attachments/assets/ecafd0d3-5c09-43d9-9c2f-6f2a9fa284c0" />
- for faster access we can use rowid 

<img width="836" height="170" alt="row id 1" src="https://github.com/user-attachments/assets/b3ca9e0f-c11b-4232-953e-1b880ce94d63" />



***




