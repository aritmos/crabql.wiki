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
reader.table("emp").select_all();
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
    .filter(col("deptno").eq(10))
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
    .filter(col("deptno").eq(10) | !col("comm").is_null() | col("sal").leq(2000) & col("deptno").eq(20))
```

### 1.4 Retrieving a subset of columns from a table

```sql
SELECT ename,deptno,sal
FROM emp
```

```rust
reader
    .table("emp")
    .select(() << col("ename") << col("deptno") << col("sal")) // piping
```

```rust
reader
    .table("emp")
    .select(multi![col("ename"), col("deptno"), col("sal")]) // macro
```

### 1.5 Providing meaningful names for columns

```sql
SELECT sal as salary, comm as commission
FROM emp
```

```rust
reader
    .table("emp")
    .select(() << col("sal").alias("salary") << col("comm").alias("commission"))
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
    .select(col("sal").alias("salary"), col("comm").alias("commission"))
    .filter(col("salary").le(5000))
    .select_all()
```

### 1.7 Concatenating column values

```sql
SELECT ename||' works as a '||job as msg
FROM emp
WHERE deptno=10
```

```rust
reader
    .table("emp")
    .filter(col("deptno").eq(10))
    .select_one((col("ename") + " works as a " + col("job")).alias("msg"))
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
    .select(
        let status = case!{
            col("sal").leq(2000) => "underpaid",
            col("sal").geq(4000) => "overpaid",
            _ => "ok"
        };
        () << col("ename") << col("sal") << status
    )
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
    .order_by(random())
    .limit(5)
    .select(() << col("ename") << col("job"))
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
    .filter(col("comm").is_null())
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
    .select(col("comm").coalesce(0))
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
    .filter(col("deptno").in([10, 20])) // `col.in()` takes in an `IntoIterator`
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
    .filter(col("deptno").eq(10))
    .sort(col("sal").asc())
    .select(() << col("ename") << col("job") << col("sal"))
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
    .sort(() << col("depno").asc() << col("sal").desc())
    .select(() << col("ename") << col("job") << col("sal"))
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
    .sort(col("job").substr(col("job").len() - 1))
    .select(() << col("ename") << col("job") << col("sal"))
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
    .select_one((col("ename") + " " + col("deptno")).alias("data"))
    .as("V");

let deptno_order = reader
    .table("V")
    .sort(col("data").keep("0123456789")) // some functions are wrappers for common SQL operations
    .select_all();

let ename_order = reader
    .table("V")
    .sort(col("data").remove("0123456789")) // ^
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
    .column(
        case! {
            col("comm").is_null() => 0,
            _ => 1,
        }.alias("is_null")
    )
    .sort(() << col("is_null").desc() << col("comm").asc()))
    .select(() << col("ename") << col("sal") << col("comm"))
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
    .sort(
        case!{
            col("job").eq("SALESMAN") => col("comm"),
            _ => col("sal"),
        }.asc()
    )
    .select(() << col("ename") << col("sal") << col("job") << col("comm"))
```