
# How to detect sqli

- The Single quote character  `'` and look for errors
- Inject SQL conditions that return TRUE and FALSE and see if the application behaves differently.
- Boolean conditions such as `OR 1=1` and `OR 1=2`, and look for differences in the application's responses.
- OAST payloads designed to trigger an out-of-band network interaction when executed within a SQL query, and monitor any resulting interactions.


# Sql Injection in parts of the query 


1. Most common Location - `WHERE` Clause
  ```sql
SELECT * FROM products WHERE category = 'Gifts';
  ```
  
User inputs
```Plain Text
Gifts
```
If the application does not sanitize input, an attacker could send:

```
Gifts' OR 1=1--
```

Query becomes:
```SQL
SELECT * FROM products WHERE category = 'Gifts' OR 1=1--';
```


2. Sql Injection in `UPDATE` Satements
Update Query Modifies the data.

Example Querry :
```SQL
UPDATE users SET password='newpass' WHERE username='carlos';
```

if input is not sanitized 

user input: 

```SQL
newpass', role='admin
```
Querry Becomes 
```SQL
UPDATE users SET password='newpass', role='admin' WHERE username='carlos';
```

Now the attacker changed the **user role to admin**.

So injection occurs **inside the updated values**.



