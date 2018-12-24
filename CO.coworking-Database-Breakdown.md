## Customer Crud
### Create
``` sql
INSERT INTO `customers`(
        `first_name`,
        `last_name`,
        `phone`,
        `email`
    ) VALUES (
        ?, ?, ?, ?
    )
```

### Read
```sql
SELECT * FROM customers 
```

### Update
```sql 
UPDATE `customers` SET
        `first_name` = ?,
        `last_name` = ?,
        `phone` = ?,
        `email` = ?
        WHERE `id` = ?
```

### Delete 
```sql 
DELETE FROM customers WHERE id = ?;
```
