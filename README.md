# Distributed databases homework 5. Cassandra.

## Підготовка

### 1. Запуск БД
```bash
docker compose up -d
```

### 2. Перевіряємо статус
```bash
docker exec -it cassandra-node1 nodetool status
```

### 3. Підключення до CQL
```bash
docker exec -it cassandra-node1 cqlsh
```

### 4. Створюємо keyspace

```sql
CREATE KEYSPACE shop
WITH replication = {
    'class': 'SimpleStrategy',
    'replication_factor': 1
};
```

Перехід до створеного keyspace
```sql
USE shop;
```

### 5. Створюємо таблицю items


```sql
CREATE TABLE items (
    category text,
    price decimal,
    item_id uuid,
    name text,
    producer text,
    properties map<text, text>,
    PRIMARY KEY (category, price, item_id)
) WITH CLUSTERING ORDER BY (price ASC);

CREATE INDEX items_properties_keys_idx
ON items (KEYS(properties));

CREATE INDEX items_properties_entries_idx 
ON items (ENTRIES(properties));

CREATE CUSTOM INDEX items_name_sai ON items (name)
USING 'org.apache.cassandra.index.sai.StorageAttachedIndex';

CREATE CUSTOM INDEX items_producer_sai ON items (producer)
USING 'org.apache.cassandra.index.sai.StorageAttachedIndex';
```


### 6. Додаємо тестові дані до items

```sql
INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('electronics', 299.99, uuid(), 'Galaxy S25', 'Samsung', {'color': 'black', 'storage': '128GB', 'ram': '8GB'});

INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('electronics', 599.99, uuid(), 'MacBook Air', 'Apple', {'color': 'silver', 'storage': '512GB', 'ram': '16GB', 'screen': '15.6'});

INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('electronics', 149.99, uuid(), 'T110', 'JBL', {'color': 'white', 'battery': '30h', 'noise_cancelling': 'yes'});

INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('electronics', 899.99, uuid(), 'iPad', 'Apple', {'color': 'gray', 'storage': '256GB', 'screen': '12.9'});

INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('books', 19.99, uuid(), 'Learn Cassandra', 'O''Reilly', {'pages': '350', 'language': 'English', 'format': 'hardcover'});

INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('books', 29.99, uuid(), 'Database Design', 'O''Reilly', {'pages': '500', 'language': 'English', 'format': 'paperback'});

INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('books', 15.99, uuid(), 'Python Basics', 'CodePress', {'pages': '280', 'language': 'Ukrainian', 'format': 'paperback'});
```

### 7. Створюємо таблицю orders

```sql
CREATE TABLE orders (
    customer_name text,
    order_date timestamp,
    order_id uuid,
    item_ids list<uuid>,
    total_amount decimal,
    status text,
    PRIMARY KEY (customer_name, order_date, order_id)
) WITH CLUSTERING ORDER BY (order_date DESC);

CREATE CUSTOM INDEX orders_items_sai ON orders (item_ids)
USING 'org.apache.cassandra.index.sai.StorageAttachedIndex';
```

### 8. Додавання тестових даних до orders

```sql
INSERT INTO orders (customer_name, order_date, order_id, item_ids, total_amount, status)
VALUES ('Олександр Перевернищенко', '2024-01-15 10:30:00', uuid(), [uuid(), uuid()], 319.98, 'completed');

INSERT INTO orders (customer_name, order_date, order_id, item_ids, total_amount, status)
VALUES ('Олександр Перевернищенко', '2024-02-20 14:15:00', uuid(), [uuid()], 599.99, 'completed');

INSERT INTO orders (customer_name, order_date, order_id, item_ids, total_amount, status)
VALUES ('Олександр Перевернищенко', '2024-03-10 09:00:00', uuid(), [uuid(), uuid(), uuid()], 1049.97, 'processing');

INSERT INTO orders (customer_name, order_date, order_id, item_ids, total_amount, status)
VALUES ('Марія Коваленко', '2024-01-25 11:45:00', uuid(), [uuid()], 149.99, 'completed');

INSERT INTO orders (customer_name, order_date, order_id, item_ids, total_amount, status)
VALUES ('Марія Коваленко', '2024-03-05 16:20:00', uuid(), [uuid(), uuid()], 45.98, 'completed');

INSERT INTO orders (customer_name, order_date, order_id, item_ids, total_amount, status)
VALUES ('Петро Сидоренко', '2024-02-10 13:30:00', uuid(), [uuid()], 899.99, 'completed');
```

---

## Частина 2 (Робота з запитами)

### Таблиця items

#### 1. Напишіть запит, який показує структуру створеної таблиці (команда DESCRIBE)

<details open>

<summary>Запит</summary>

```sql
DESCRIBE TABLE items;
```

</details>

<details open>

<summary>Результат</summary>

```sql
CREATE TABLE shop.items (
    category text,
    price decimal,
    item_id uuid,
    name text,
    producer text,
    properties map<text, text>,
    PRIMARY KEY (category, price, item_id)
) WITH CLUSTERING ORDER BY (price ASC, item_id ASC)
    AND additional_write_policy = '99p'
    AND allow_auto_snapshot = true
    AND bloom_filter_fp_chance = 0.01
    AND caching = {'keys': 'ALL', 'rows_per_partition': 'NONE'}
    AND cdc = false
    AND comment = ''
    AND compaction = {'class': 'org.apache.cassandra.db.compaction.SizeTieredCompactionStrategy', 'max_threshold': '32', 'min_threshold': '4'}
    AND compression = {'chunk_length_in_kb': '16', 'class': 'org.apache.cassandra.io.compress.LZ4Compressor'}
    AND memtable = 'default'
    AND crc_check_chance = 1.0
    AND default_time_to_live = 0
    AND extensions = {}
    AND gc_grace_seconds = 864000
    AND incremental_backups = true
    AND max_index_interval = 2048
    AND memtable_flush_period_in_ms = 0
    AND min_index_interval = 128
    AND read_repair = 'BLOCKING'
    AND speculative_retry = '99p';

CREATE CUSTOM INDEX items_name_sai ON shop.items (name) USING 'org.apache.cassandra.index.sai.StorageAttachedIndex';

CREATE CUSTOM INDEX items_producer_sai ON shop.items (producer) USING 'org.apache.cassandra.index.sai.StorageAttachedIndex';

CREATE INDEX items_properties_entries_idx ON shop.items (entries(properties));

CREATE INDEX items_properties_keys_idx ON shop.items (keys(properties));
```

</details>

#### 2. Напишіть запит, який виводить усі товари в певній категорії відсортовані за ціною

<details open>

<summary>Запит</summary>

```sql
SELECT * 
FROM items 
WHERE category = 'electronics' 
ORDER BY price DESC;
```

</details>

<details open>

<summary>Результат</summary>

```sql
 category    | price  | item_id                              | name        | producer | properties
-------------+--------+--------------------------------------+-------------+----------+--------------------------------------------------------------------------
 electronics | 899.99 | d2409f3c-e1aa-4f5e-8bd6-b6f0916f4373 |        iPad |    Apple |                  {'color': 'gray', 'screen': '12.9', 'storage': '256GB'}
 electronics | 599.99 | 96e885dc-d931-42da-823b-10b0e994e613 | MacBook Air |    Apple | {'color': 'silver', 'ram': '16GB', 'screen': '15.6', 'storage': '512GB'}
 electronics | 299.99 | 03daf166-6b3f-4069-b1bd-98e1f048d1d8 |  Galaxy S25 |  Samsung |                     {'color': 'black', 'ram': '8GB', 'storage': '128GB'}
 electronics | 149.99 | e1a81ef8-2217-401d-bf5f-44e46131a99a |        T110 |      JBL |          {'battery': '30h', 'color': 'white', 'noise_cancelling': 'yes'}
```

</details>

#### 3. Напишіть запити, які вибирають товари за різними критеріями в межах певної категорії

##### 3.1. За назвою

<details open>

<summary>Запит</summary>

```sql
SELECT * 
FROM items 
WHERE category = 'electronics' 
    AND name = 'iPad';
```

</details>

<details open>

<summary>Результат</summary>

```sql
 category    | price  | item_id                              | name | producer | properties
-------------+--------+--------------------------------------+------+----------+---------------------------------------------------------
 electronics | 899.99 | d2409f3c-e1aa-4f5e-8bd6-b6f0916f4373 | iPad |    Apple | {'color': 'gray', 'screen': '12.9', 'storage': '256GB'}
```

</details>

##### 3.2. За ціною (в проміжку)

<details open>

<summary>Запит</summary>

```sql
SELECT * 
FROM items 
WHERE category = 'electronics' 
    AND price >= 200 
    AND price <= 600;
```

</details>

<details open>

<summary>Результат</summary>

```sql
 category    | price  | item_id                              | name        | producer | properties
-------------+--------+--------------------------------------+-------------+----------+--------------------------------------------------------------------------
 electronics | 299.99 | 03daf166-6b3f-4069-b1bd-98e1f048d1d8 |  Galaxy S25 |  Samsung |                     {'color': 'black', 'ram': '8GB', 'storage': '128GB'}
 electronics | 599.99 | 96e885dc-d931-42da-823b-10b0e994e613 | MacBook Air |    Apple | {'color': 'silver', 'ram': '16GB', 'screen': '15.6', 'storage': '512GB'}
```

</details>

##### 3.3. За ціною та виробником

<details open>

<summary>Запит</summary>

```sql
SELECT * 
FROM items 
WHERE category = 'electronics' 
    AND producer = 'Samsung' 
    AND price >= 200 
    AND price <= 600;
```

</details>

<details open>

<summary>Результат</summary>

```sql
 category    | price  | item_id                              | name       | producer | properties
-------------+--------+--------------------------------------+------------+----------+------------------------------------------------------
 electronics | 299.99 | 03daf166-6b3f-4069-b1bd-98e1f048d1d8 | Galaxy S25 |  Samsung | {'color': 'black', 'ram': '8GB', 'storage': '128GB'}
```

</details>

#### 4. Напишіть запити, які вибирають товари за

##### 4.1. Наявність певних характеристик

<details open>

<summary>Запит</summary>

```sql
SELECT * 
FROM items 
WHERE category = 'electronics' 
    AND properties CONTAINS KEY 'storage';  
```

</details>

<details open>

<summary>Результат</summary>

```sql
 category    | price  | item_id                              | name        | producer | properties
-------------+--------+--------------------------------------+-------------+----------+--------------------------------------------------------------------------
 electronics | 299.99 | 03daf166-6b3f-4069-b1bd-98e1f048d1d8 |  Galaxy S25 |  Samsung |                     {'color': 'black', 'ram': '8GB', 'storage': '128GB'}
 electronics | 599.99 | 96e885dc-d931-42da-823b-10b0e994e613 | MacBook Air |    Apple | {'color': 'silver', 'ram': '16GB', 'screen': '15.6', 'storage': '512GB'}
 electronics | 899.99 | d2409f3c-e1aa-4f5e-8bd6-b6f0916f4373 |        iPad |    Apple |                  {'color': 'gray', 'screen': '12.9', 'storage': '256GB'}
```

</details>

##### 4.2. Певна характеристика та її значення

<details open>

<summary>Запит</summary>

```sql
SELECT * 
FROM items 
WHERE category = 'electronics' 
    AND properties['color'] = 'black';
```

</details>

<details open>

<summary>Результат</summary>

```sql
 category    | price  | item_id                              | name       | producer | properties
-------------+--------+--------------------------------------+------------+----------+------------------------------------------------------
 electronics | 299.99 | 03daf166-6b3f-4069-b1bd-98e1f048d1d8 | Galaxy S25 |  Samsung | {'color': 'black', 'ram': '8GB', 'storage': '128GB'}
```

</details>

#### 5. Оновити опис товару

```sql
-- Знаходимо товар для оновлення в наступних підпунктах
SELECT item_id, price, properties 
FROM items 
WHERE category = 'electronics' 
    AND name = 'Galaxy S25';
```

##### 5.1. Змінити існуючі значення певної характеристики

<details open>

<summary>Запит</summary>

```sql

UPDATE items 
SET properties['color'] = 'blue' 
WHERE category = 'electronics' 
    AND price = 299.99 
    AND item_id = 03daf166-6b3f-4069-b1bd-98e1f048d1d8;
```

</details>

##### 5.2. Додайте нові властивості (характеристики) товару

<details open>

<summary>Запит</summary>

```sql
UPDATE items 
SET properties = properties + {'wi-fi version': '6', 'weight': '180g'} 
WHERE category = 'electronics' 
    AND price = 299.99 
    AND item_id = 03daf166-6b3f-4069-b1bd-98e1f048d1d8;
```

</details>

##### 5.3. Видалити характеристику товару

<details open>

<summary>Запит</summary>

```sql
UPDATE items 
SET properties = properties - {'storage'} 
WHERE category = 'electronics' 
    AND price = 299.99 
    AND item_id = 03daf166-6b3f-4069-b1bd-98e1f048d1d8;
```

</details>

---

### Таблиця orders

#### 6. Напишіть запит, який показує структуру створеної таблиці (команда DESCRIBE)

<details open>

<summary>Запит</summary>

```sql
DESCRIBE TABLE orders;
```

</details>

<details open>

<summary>Результат</summary>

```sql
CREATE TABLE shop.orders (
    customer_name text,
    order_date timestamp,
    order_id uuid,
    status text,
    total_amount decimal,
    item_ids list<uuid>,
    PRIMARY KEY (customer_name, order_date, order_id)
) WITH CLUSTERING ORDER BY (order_date DESC, order_id ASC)
    AND additional_write_policy = '99p'
    AND allow_auto_snapshot = true
    AND bloom_filter_fp_chance = 0.01
    AND caching = {'keys': 'ALL', 'rows_per_partition': 'NONE'}
    AND cdc = false
    AND comment = ''
    AND compaction = {'class': 'org.apache.cassandra.db.compaction.SizeTieredCompactionStrategy', 'max_threshold': '32', 'min_threshold': '4'}
    AND compression = {'chunk_length_in_kb': '16', 'class': 'org.apache.cassandra.io.compress.LZ4Compressor'}
    AND memtable = 'default'
    AND crc_check_chance = 1.0
    AND default_time_to_live = 0
    AND extensions = {}
    AND gc_grace_seconds = 864000
    AND incremental_backups = true
    AND max_index_interval = 2048
    AND memtable_flush_period_in_ms = 0
    AND min_index_interval = 128
    AND read_repair = 'BLOCKING'
    AND speculative_retry = '99p';

CREATE CUSTOM INDEX orders_items_sai ON shop.orders (values(item_ids)) USING 'org.apache.cassandra.index.sai.StorageAttachedIndex';
```

</details>

#### 7. Для замовника виведіть всі його замовлення відсортовані за часом коли вони були зроблені

<details open>

<summary>Запит</summary>

```sql
SELECT * 
FROM orders 
WHERE customer_name = 'Олександр Перевернищенко'
ORDER BY order_date DESC;
```

</details>

<details open>

<summary>Результат</summary>

```sql
 customer_name            | order_date                      | order_id                             | item_ids                                                                                                           | status     | total_amount
--------------------------+---------------------------------+--------------------------------------+--------------------------------------------------------------------------------------------------------------------+------------+--------------
 Олександр Перевернищенко | 2024-03-10 09:00:00.000000+0000 | 9e184cbf-6edb-492b-9d55-d50e9c54ce32 | [06680f52-62e1-45e2-adeb-2487a5a4653a, a0b62779-dfbf-4c2a-a634-bbce6c68dd55, 6ea44f54-82ea-48e1-bbac-6c6d2ff81bb7] | processing |      1049.97
 Олександр Перевернищенко | 2024-02-20 14:15:00.000000+0000 | e8be8665-3177-4149-9072-4d856a5e3d7e |                                                                             [75160ae0-78be-4ad3-a1d7-0cadfcb0e40e] |  completed |       599.99
 Олександр Перевернищенко | 2024-01-15 10:30:00.000000+0000 | 5ee0015c-6aea-4847-aca8-cf648cfd7fb2 |                                       [aff46b65-f96b-41ac-9b4a-3f56071a601f, ed6f0275-0d4e-4cd9-bd85-f7221433d7a7] |  completed |       319.98

```

</details>

#### 8. Для замовника знайдіть замовлення з певним товаром

<details open>

<summary>Запит</summary>


```sql
SELECT * FROM orders 
WHERE customer_name = 'Олександр Перевернищенко' 
AND item_ids CONTAINS 9e8c4c82-785f-45c9-999b-98d9a0eca7fb;
```

</details>

<details open>

<summary>Результат</summary>

```sql
 customer_name            | order_date                      | order_id                             | item_ids                                                                                                           | status     | total_amount
--------------------------+---------------------------------+--------------------------------------+--------------------------------------------------------------------------------------------------------------------+------------+--------------
 Олександр Перевернищенко | 2024-03-10 09:00:00.000000+0000 | 865ae7f0-4bab-4553-abf5-621c53a57a42 | [8cba7b8c-611a-47b0-a2d5-130f1829c385, 9e8c4c82-785f-45c9-999b-98d9a0eca7fb, c594bf82-c2f2-482f-a571-17416c819a6f] | processing |      1049.97
```

</details>

#### 9. Для замовника знайдіть:
##### 9.1 Замовлення за певний період часу
<details open>

<summary>Запит</summary>

```sql
SELECT * FROM orders 
WHERE customer_name = 'Олександр Перевернищенко' 
AND order_date >= '2024-02-01' 
AND order_date <= '2024-03-31';
```

</details>

<details open>

<summary>Результат</summary>

```sql
 customer_name            | order_date                      | order_id                             | item_ids                                                                                                           | status     | total_amount
--------------------------+---------------------------------+--------------------------------------+--------------------------------------------------------------------------------------------------------------------+------------+--------------
 Олександр Перевернищенко | 2024-03-10 09:00:00.000000+0000 | 865ae7f0-4bab-4553-abf5-621c53a57a42 | [8cba7b8c-611a-47b0-a2d5-130f1829c385, 9e8c4c82-785f-45c9-999b-98d9a0eca7fb, c594bf82-c2f2-482f-a571-17416c819a6f] | processing |      1049.97
 Олександр Перевернищенко | 2024-02-20 14:15:00.000000+0000 | 063065a5-3966-4325-bc62-11719eb3f4de |                                                                             [b2907a39-9263-4d69-b8b6-620f4e41ac8b] |  completed |       599.99
```

</details>


##### 9.2 Кількість замовлень за певний період часу

<details open>

<summary>Запит</summary>

```sql
SELECT COUNT(*) FROM orders 
WHERE customer_name = 'Олександр Перевернищенко' 
AND order_date >= '2024-02-01' 
AND order_date <= '2024-03-31';
```

</details>

<details open>

<summary>Результат</summary>

```sql
 count
-------
     2
```

</details>

#### 10. Для кожного замовника визначте суму на яку були зроблені усі його замовлення

<details open>

<summary>Запит</summary>

```sql
SELECT customer_name, SUM(total_amount) as total_spent 
FROM orders 
GROUP BY customer_name;
```

</details>

**Примітка:** в результаті отримуємо warning про використання агрегації без указання partition key, що призведе до скану всієї таблиці. Альтернативою буде указання partition key (`customer_name`) з клієнтського коду, або створення окремих таблиць з агрегованими даними.  
<details open>

<summary>Результат</summary>

```sql
 customer_name            | total_spent
--------------------------+-------------
          Марія Коваленко |      195.97
 Олександр Перевернищенко |     1969.94
          Петро Сидоренко |      899.99

(3 rows)

Warnings :
Aggregation query used without partition key
```

</details>

#### 11. Для кожного замовника визначте замовлення з максимальною вартістю

<details open>

<summary>Запит</summary>

```sql
SELECT customer_name, MAX(total_amount) as max_order_amount 
FROM orders 
GROUP BY customer_name;
```

</details>

<details open>

<summary>Результат</summary>

```sql
 customer_name            | max_order_amount
--------------------------+------------------
          Марія Коваленко |           149.99
 Олександр Перевернищенко |          1049.97
          Петро Сидоренко |           899.99

(3 rows)

Warnings :
Aggregation query used without partition key
```

</details>

#### 12. Модифікуйте певне замовлення додавши / видаливши один або кілька товарів при цьому також змінюючи вартість замовлення

<details open>

<summary>Запит</summary>

```sql
-- Знаходимо замовлення для модифікації
SELECT * 
FROM orders 
WHERE customer_name = 'Олександр Перевернищенко' 
LIMIT 1;

UPDATE orders 
SET 
    item_ids = item_ids + [uuid()], 
    total_amount = 1200 
WHERE customer_name = 'Олександр Перевернищенко' 
    AND order_date = '2024-03-10 09:00:00' 
    AND order_id = 865ae7f0-4bab-4553-abf5-621c53a57a42;
```

</details>

#### 13. Для кожного замовлення виведіть час коли його ціна була занесена в базу (SELECT WRITETIME)

<details open>

<summary>Запит</summary>

```sql
SELECT order_id, total_amount, 
       WRITETIME(total_amount) as price_write_time 
FROM orders;
```

</details>

<details open>

<summary>Результат</summary>

```sql
 order_id                             | total_amount | price_write_time
--------------------------------------+--------------+------------------
 2f4bbf73-001e-4058-bc20-5412d1f8dab0 |        45.98 | 1771278079450778
 b11d31d9-858a-4d8e-a87a-184d90eaed47 |       149.99 | 1771278079445653
 865ae7f0-4bab-4553-abf5-621c53a57a42 |         1200 | 1771279600054623
 063065a5-3966-4325-bc62-11719eb3f4de |       599.99 | 1771278079433948
 0f67b540-e4bf-488c-9476-a57be497d423 |       319.98 | 1771278079419744
 a5d53a43-8f51-4c62-ae80-c0044c0273c4 |       899.99 | 1771278080226524
```

</details>

#### 14. Створіть замовлення з певним часом життя (TTL), після якого воно видалиться

<details open>

<summary>Запит</summary>

```sql
INSERT INTO orders (customer_name, order_date, order_id, item_ids, total_amount, status)
VALUES ('Григорій Бублик', toTimestamp(now()), uuid(), [uuid()], 99.99, 'temporary')
USING TTL 20;
```

```sql
-- Перевірити TTL замовлення
SELECT customer_name, order_date, order_id, total_amount, TTL(total_amount) 
FROM orders 
WHERE customer_name = 'Григорій Бублик';
```

</details>
