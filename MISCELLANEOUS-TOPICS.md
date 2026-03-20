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
