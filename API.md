# SQL Cookbook Example Syntax Transpilation

Code common to Sections 1-...

```rust
let schema = Schema::from_file("schema.sql");
let mut reader = schema.read();
```

## 1 Retrieving Records


### 1.1 Retrieving all ros and columns from a table

```sql
SELECT * FROM emp
```

```rust
reader.table("emp").select(|t| t["*"]);
```

### 1.2 Retrieving a subset of rows from a table

```sql
SELECT * 
FROM emp 
WHERE deptno = 10
```

```rust
reader
    .table("emp")
    .filter(|t| t["deptno"].eq(10))
    .select_all();
```

### 1.3 Finding rows that satisfy multiple conditions

```sql
SELECT *
FROM emp
WHERE deptno = 10 or comm is not null or sal <= 2000 and deptno = 20
-- (deptno = 10) | (comm is not null) | (sal <= 2000 and deptno = 20)
```

```rust
reader
    .table("emp")
    .filter(|t| t["deptno"].eq(10) | !t["comm"].is_null() | t["sal"].leq(2000) & t["deptno"].eq(20))
```

### 1.4 Retrieving a subset of columns from a table

```sql
SELECT ename,deptno,sal
FROM emp
```

```rust
reader
    .table("emp")
    .select(|t| [t["ename"], t["deptno"], t["sal"]]) // generic `select<COL_NUM>`
```

### 1.5 Providing meaningful names for columns

```sql
SELECT sal as salary, comm as commission
FROM emp
```

```rust
reader
    .table("emp")
    .select(|t| [t["sal"].as("salary"), t["comm"].as("commission")])
```

### 1.6 Referencing an aliased column in the WHERE clause

```sql
SELECT *
FROM (
    SELECT sal as salary, comm as commission
    FROM emp
) x
WHERE salary < 5000
```

```rust
reader
    .table("emp")
    .select(|t| [t["sal"].as("salary"), t["comm"].as("commission")])
    .filter(|t| t["salary"].le(5000))
    .select_all() // it is required to select again to have the correct builder state
```

### 1.7 Concatenating column values

```sql
SELECT ename||' works as a '||job as msg
FROM emp
WHERE deptno=10
```

TODO: Ensure that we want `+` to signify string concatonation
```rust
reader
    .table("emp")
    .filter(|t| t["deptno"].eq(10))
    .select(|t| {
        [(t["ename"] + " works as a " + t["job"]).as("msg")]
    })
```

### 1.8 Using conditional logic in a SELECT statement

```sql
SELECT 
    ename, 
    sal,
    case 
        when sal <= 2000 then 'underpaid'
        when sal >= 4000 then 'overpaid'
        else 'ok'
    end as status
FROM emp
```

```rust
reader
    .table("emp")
    .select(|t| {
        let status = case!{
            t["sal"].leq(2000) => "underpaid",
            t["sal"].geq(4000) => "overpaid",
            _ => "ok"
        };

        [t["ename"], t["sal"], status]
    })
```

### 1.9 Limiting the number of rows returned

```sql
SELECT * 
FROM emp
LIMIT 5
```

```rust
reader.table("emp").limit(5).select_all()
```

### 1.10 Returning n random rows from a table

```sql
SELECT ename, job
FROM emp
ORDER BY RANDOM()
LIMIT 5
```

```rust
reader
    .table("emp")
    .order_by(|t| random())
    .limit(5)
    .select(|t| [t["ename"], t["job"]])
```

### 1.11 Finding NULL values

```sql
SELECT *
FROM emp
WHERE comm IS NULL
```

```rust
reader
    .table("emp")
    .filter(|t| t["comm"].is_null())
    .select_all()
```

### 1.12 Transforming NULLs into real values

```sql
SELECT COALESCE(comm, 0)
FROM emp
```

```rust
reader
    .table("emp")
    .select(|t| t["comm"].coalesce(0)) // make select return an iterable so no brackets are needed for only 1?
```

### 1.13 Searching for patterns

```sql
SELECT ename, job
FROM emp
WHERE deptno in (10,20)
```

```rust
reader
    .table("emp")
    .filter(|t| t["deptno"].in([10, 20])) // `col.in()` takes in an `IntoIterator`
```

## 2 Sorting Query Results

### 2.1 Returning query results in a specified order

```sql
SELECT ename, job, sal
FROM emp
WHERE deptno=10
ORDER BY sal ASC
```

```rust
reader
    .table("emp")
    .filter(|t| t["deptno"].eq(10))
    .sort(|t| t["sal"]) // .sort(|t| [t["sal"], !t["empno"]]) 
    .select(|t| [ t["ename"], t["job"], t["sal"] ])
```

### 2.2 Sorting multiple fields

```sql
SELECT ename, job, sal
FROM emp
ORDER BY deptno, sal DESC
```

```rust
reader
    .table("emp")
    .sort(|t| (t["depno"], !t["sal"]))
    .select(|t| (t["ename"], t["job"], t["sal"]))
```

### 2.3 Sorting by substrings

```sql
SELECT ename, job
FROM emp
ORDER BY SUBSTR(job, LENGTH(job) - 1)
```


```rust
reader
    .table("emp")
    .sort(|t| t["job"].substr(t["job"].len() - 1))
    .select(|t| (t["ename"], t["job"], t["sal"]))
```

### 2.4 Sorting mixed alphanumeric data

```sql
CREATE VIEW V
AS SELECT ename||' '||deptno as data
FROM emp


/* order by deptno */
SELECT data
FROM V
ORDER BY replace(data,
         replace(
        translate(data,'0123456789','##########'),'#',''),'')

/* order by ename */
SELECT data
FROM V
ORDER BY replace(translate(data,'0123456789','##########'),'#','')
```

```rust
let view = reader
    .table("emp")
    .select(|t| (t["ename"] + " " + t["deptno"]).as("data"))
    .as("V");

let deptno_order = reader
    .table("V")
    .sort(|t| {
        t["data"].keep("0123456789") // some functions are wrappers for common SQL operations
    })
    .select_all();

let ename_order = reader
    .table("V")
    .sort(|t| {
        t["data"].remove("0123456789") // ^
    })
    .select_all();
```

### 2.5 Dealing with NULLs when sorting

```sql
/* NON-NULL COMM SORTED DESCENDING, ALL NULLS LAST */
SELECT ename, sal, comm
FROM (
    SELECT ename, sal, comm, CASE WHEN comm IS NULL THEN 0 ELSE 1 END as is_null
    FROM emp
) x
ORDER BY is_null DESC, comm
```

```rust
reader
    .table("emp")
    .column("is_null", |t| case! {
        t["comm"].is_null() => 0,
        _ => 1,
    })
    .sort(|t| (!t["is_null"], t["comm"]))
    .select(|t| (t["ename"], t["sal"], t["comm"]))
```

### 2.6 Sorting on a data-dependent key

```sql
SELECT ename, sal, job, comm
FROM emp
ORDER BY CASE WHEN job = 'SALESMAN' THEN comm ELSE sal END
```

```rust
reader
    .table("emp")
    .sort(|t| case!{
        t["job"].eq("SALESMAN") => t["comm"],
        _ => t["sal"],
    })
    .select(|t| (t["ename"], t["sal"], t["job"], t["comm"]))
```