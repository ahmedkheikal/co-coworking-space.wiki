[Database Structure](https://github.com/ahmedkheikal/co-coworking-space/wiki/Database-Structure)
## Customer CRUD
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

## Room CRUD
### Create 
```sql
INSERT INTO `rooms`(
        `name`,
        `description`,
        `capacity`,
        `type`
    ) VALUES (
        ?, ?, ?, ?
    );
```
#### Pricing is added implicitly in the application logic with its room 
``` sql 
INSERT INTO `pricing`(
        `amount`,
        `type`,
        `room_id`
    ) VALUES (
        ?, ?, ?
    )
```

### Read 
``` sql 
SELECT * FROM rooms
```

### Update 
```sql
UPDATE `rooms` SET
        `name` = ?,
        `description` = ?,
        `capacity` = ?,
        `type` = ?
        WHERE id = ?
```
### Delete
```sql 
    DELETE FROM rooms WHERE id = ?
```

## Reservations CRUD
### Create
```sql 
INSERT INTO `reservations`(
        `start`,
        `end`,
        `room_id`,
        `user_id`,
        `seat_number`,
        `description`,
        `type`,
        `price`
    ) VALUES (
        ?, ?, ?, ?, ?, ?, ?, ?
    )
```
#### Preventing overlapping reservations 
``` sql 
SELECT * FROM reservations
        WHERE (
            `start` BETWEEN ? AND ?
         OR `end` BETWEEN ? AND ?
        )
        AND type = ?
        AND seat_number = ?
        AND room_id = ?
```
... if `seat_number` is `NULL`
```sql
-- AND seat_number = ?
AND seat_number IS null
```
