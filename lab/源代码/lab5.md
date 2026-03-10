#### lab5

```sql
-- 创建测试数据库和表
CREATE DATABASE IF NOT EXISTS mvcc_test;
USE mvcc_test;

-- 创建测试表
CREATE TABLE account (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    balance DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    version INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_balance (balance)
);

-- 插入初始数据
INSERT INTO account (name, balance) VALUES
('Coco', 1000.00),
('Nono', 500.00),
('Charlie', 1500.00);

-- 查看当前数据
SELECT * FROM account;

--TEST1
-- 用户A：查询并修改数据
START TRANSACTION;
SELECT * FROM account WHERE name = 'Nono';

-- 用户B：在另一个会话中修改数据
START TRANSACTION;
UPDATE account SET balance = balance + 100 WHERE name = 'Nono';
SELECT * FROM account WHERE name = 'Nono';

-- 用户A：再次查询
SELECT * FROM account WHERE name = 'Nono'; 

-- 用户B：提交事务
COMMIT;

-- 用户A：再次查询
SELECT * FROM account WHERE name = 'Nono'; 
COMMIT;


--TEST2
-- 用户A：修改并查询数据
START TRANSACTION;
UPDATE account SET balance = balance + 100 WHERE name = 'Nono';
SELECT * FROM account WHERE name = 'Nono';

-- 用户B：同时修改数据
START TRANSACTION;
SELECT * FROM account WHERE name = 'Nono';
UPDATE account SET balance = balance + 100 WHERE name = 'Nono';
SELECT * FROM account WHERE name = 'Nono';
COMMIT;

-- 用户A：提交事务
COMMIT;
```