1)CREATE TABLE customer(
  cust_id INT,
  cust_name VARCHAR(20),
  contact INT
  );
![Screenshot (257)](https://github.com/user-attachments/assets/b766815e-2945-4a9e-9b14-854c8c5459ef)

2)ALTER TABLE Customer ADD adrs;
![Screenshot (258)](https://github.com/user-attachments/assets/9e5675da-528b-4b78-9d1a-549ca22eb29e)

3)ALTER TABLE customer ADD City VARCHAR(10);
![Screenshot (259)](https://github.com/user-attachments/assets/701c1c05-ce2e-4634-a750-926930161ed1)

4)alter table customer drop city;
![Screenshot (260)](https://github.com/user-attachments/assets/d39cb2bb-34f1-4de2-bb16-15c3f923edeb)

5)INSERT INTO Customer (cust_id, cust_name, contact, adrs)
VALUES(1001, 'Prathap', 987654321, 'Salem'),
        (1002, 'Akil', 8234519721, 'Trichy'), 
(1003, 'Mugi', 967254323, 'tanjore')
![Screenshot (261)](https://github.com/user-attachments/assets/1efa977a-ef6d-4ef4-9769-f7a19bbca8a6)

6)SELECT * FROM customer;
SELECT cust_name,contact FROM customer;
![Screenshot (262)](https://github.com/user-attachments/assets/80c62350-5ed2-4161-9ee9-f5f835746a94)

7)SELECT cust_id
FROM Customer 
WHERE cust_id=1003;
![Screenshot (263)](https://github.com/user-attachments/assets/84d74904-2d62-41e2-a912-7751d5d8eb17)

8)SELECT * FROM Customer 
WHERE cust_id >1001;
![Screenshot (264)](https://github.com/user-attachments/assets/5f38239a-ea65-4a14-b454-44cdf9e927b0)

9)SELECT DISTINCT adrs FROM Customer;
![Screenshot (265)](https://github.com/user-attachments/assets/57b2f889-da01-4a0a-a02b-d4cab91dbd3d)

10)SELECT COUNT(DISTINCT cust_name) FROM Customer;
![Screenshot (266)](https://github.com/user-attachments/assets/2fe7a1ac-b77a-4266-a8db-126b247ff2f5)

11)SELECT * FROM Customer
WHERE NOT cust_id = 1002;

![Screenshot (267)](https://github.com/user-attachments/assets/2e4a453b-ee76-4f5b-9275-2768a2ca49a5)

12)CREATE TABLE product(
  product_id INT,
  prod_name VARCHAR(20),
  price INT
  );
![Screenshot (268)](https://github.com/user-attachments/assets/e849ccd8-8baf-46c5-9678-5e03778db31a)

13)INSERT INTO Product  (product_id, prod_name, price)
VALUES(1101, 'laptop', 20000), (1102, 'mobile', 15000), 
(1103, 'fan', 1500),(1104, 'Tv', 40000)
![Screenshot (269)](https://github.com/user-attachments/assets/7b1ae73d-e3f2-46bd-9755-b6ac09427e96)

14)SELECT prod_name
FROM Product 
WHERE prod_name IS NOT NULL;
![Screenshot (270)](https://github.com/user-attachments/assets/dcc5720d-819a-423d-afe0-934ad4a20314)

15)UPDATE Customer
SET cust_name = ' Prathap', adrs= 'hosur'
WHERE cust_id = 1001;
![Screenshot (271)](https://github.com/user-attachments/assets/dd417d03-8c63-40fe-87be-bdb0f6bf0aef)

16)DELETE FROM Customer WHERE adrs=' tanjore';
![Screenshot (272)](https://github.com/user-attachments/assets/f26664f2-7492-4a6b-af1c-fa15dd6c2aba)

17)SELECT * FROM Customer
LIMIT 2;
![Screenshot (273)](https://github.com/user-attachments/assets/858a3442-a5d7-4746-9c9e-4e516ccc28c7)

18)SELECT TOP 1 * FROM Customer
WHERE adrs='hosur';
![Screenshot (274)](https://github.com/user-attachments/assets/fa9c6c02-19d8-4888-a5d0-bc016d0997ae)

19)SELECT prod_name,price FROM  Product 
WHERE price>=20000;
![Screenshot (275)](https://github.com/user-attachments/assets/a3ed0a2f-804a-48aa-8230-c97908b9abcb)

20)SELECT MAX(Price)
FROM Product;
![Screenshot (276)](https://github.com/user-attachments/assets/fe72deb6-de0d-4fc6-92e5-9095643e668d)

21)SELECT MIN(Price)
FROM Product;
![Screenshot (277)](https://github.com/user-attachments/assets/be8913b1-61f7-43f6-93e5-94d159e4d2f4)

22)SELECT SUM(Price)
FROM Product;
![Screenshot (278)](https://github.com/user-attachments/assets/ca963578-dd7e-48fe-a045-492315f8c283)

23)SELECT AVG(Price)
FROM Product;
![Screenshot (279)](https://github.com/user-attachments/assets/2fce9b3c-0a4b-4b81-a179-cce7ac8d44aa)

24)SELECT * FROM Customer
WHERE adrs LIKE 't_n_%';
![Screenshot (280)](https://github.com/user-attachments/assets/0bae55f6-02bf-4a57-9788-fc8e6f581537)

25)SELECT * FROM Product  
WHERE prod_name='mobile' OR prod_name='Tv';
![Screenshot (281)](https://github.com/user-attachments/assets/043006ab-3479-4aac-93a4-6e0002b1f3de)

26)INSERT INTO Customer (cust_id, cust_name, contact, adrs)
VALUES(1004, 'mano', 6789654321, 'Salem'),
        (1005, 'karthik', 8334519721, 'Trichy'), 
(1006, 'Sam', 7654389278, 'madurai')
![Screenshot (282)](https://github.com/user-attachments/assets/04a9d469-7252-4bf7-afb8-ce1510efb340)

27)SELECT * FROM Customer 
WHERE adrs NOT IN ('Trichy','hosur');
![Screenshot (283)](https://github.com/user-attachments/assets/07d2e88a-d405-40cf-8447-bd825bf5d4dc)

28)SELECT * FROM Product 
WHERE price BETWEEN 1500 AND 15000
LIMIT 2;
![Screenshot (284)](https://github.com/user-attachments/assets/60979c45-0988-4287-a2e0-67753808f560)

29)SELECT * FROM Product 
ORDER BY price
![Screenshot (285)](https://github.com/user-attachments/assets/952ea3a9-f448-4ab7-a4a2-36cb8e4560a8)

30)SELECT * FROM Customer 
WHERE adrs="Trichy"
ORDER BY cust_id DESC;
![Screenshot (286)](https://github.com/user-attachments/assets/bcdc8d8b-008b-4f03-b53a-a8e2c2e70d3c)

31)SELECT * FROM Customer 
ORDER BY (CASE adrs
WHEN 'Salem' THEN 1
WHEN 'Trichy' THEN 2
WHEN 'tanjore' THEN 3
WHEN 'hosur' THEN 4
ELSE 100 END);
![Screenshot (287)](https://github.com/user-attachments/assets/f9deac1e-4b24-48fb-83c0-2472756d4488)

32)SELECT prod_name,CONCAT(price,"/-")
FROM Product ;
![Screenshot (288)](https://github.com/user-attachments/assets/87eb04b7-f07b-4f4b-afb4-1e23168ffe63)

33)ALTER TABLE Customer ADD COLUMN pincode INT;
![Screenshot (289)](https://github.com/user-attachments/assets/5117c39c-aa2d-47e8-965b-2b82cab51e37)

34)ALTER TABLE Product
DROP FOREIGN KEY cust_name;
![Screenshot (290)](https://github.com/user-attachments/assets/a756b4c8-9afd-4c07-8638-96a06ea88878)

35)SHOW INDEX FROM Customer;

36)ALTER TABLE customer
DROP INDEX name_index;

37)CREATE TABLE branch (
branch_id INT PRIMARY KEY,
br_name VARCHAR(30) NOT NULL,
adrs VARCHAR(200) );
![Screenshot (291)](https://github.com/user-attachments/assets/aa738f5a-b500-4b0c-91e8-33a761f876ac)

38)CREATE TABLE student (
r_no INT PRIMARY KEY,
name VARCHAR(30),
department VARCHAR(5),
age INT,
branch_id INT,
CONSTRAINT FK_branchId FOREIGN KEY(branch_id) REFERENCES branch(branch_id));
![Screenshot (292)](https://github.com/user-attachments/assets/1742fb1e-4448-417d-b356-baefa4648419)

39)INSERT INTO branch VALUES(1,"Chennai","ABC Road");
INSERT INTO branch VALUES(2,"Coimbatore","115th Block");
INSERT INTO branch VALUES(3,"Mumbai","XYZ Road");
INSERT INTO branch VALUES(4,"Hydrabad","32 10th Street");
![Screenshot (293)](https://github.com/user-attachments/assets/a5e2ace2-c7e6-458a-8f56-a80ee4d6db96)

40)SELECT department, COUNT(*) AS employee_count
FROM employees
WHERE salary > 60000
GROUP BY department
![Screenshot (314)](https://github.com/user-attachments/assets/2b98a4b8-7469-4ade-97ea-c620b995053b)

41)UPDATE employees SET salary = salary * 1.10 WHERE department = 'Sales';
![Screenshot (315)](https://github.com/user-attachments/assets/f64133aa-1572-4ef1-9501-4a082d1374a9)

42)SELECT e1.first_name AS Employee1, e2.first_name AS Employee2, e1.department
FROM employees e1
JOIN employees e2 ON e1.department = e2.department AND e1.id <> e2.id;
![Screenshot (316)](https://github.com/user-attachments/assets/ef6af694-d5a8-4151-b9a3-119104a1d2bb)

43)SELECT e1.first_name AS Employee1, e2.first_name AS Employee2, e1.department
FROM employees e1
JOIN employees e2 ON e1.department = e2.department AND e1.id <> e2.id;
![Screenshot (317)](https://github.com/user-attachments/assets/447c8d9a-cf6f-4606-abc4-45e7192bbf28)

44)SELECT * FROM employees 
WHERE salary > (SELECT salary FROM employees WHERE first_name = 'Alice' AND last_name = 'Smith');
![Screenshot (318)](https://github.com/user-attachments/assets/0eedf42e-4a39-43dd-8a9f-fa792a224f61)

45)SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) > 1;
![Screenshot (319)](https://github.com/user-attachments/assets/720fdbd9-4c67-4a21-a564-6b7ea522efae)

46)SELECT 
    id, 
    first_name, 
    last_name, 
    salary,
    SUM(salary) OVER (ORDER BY id) AS running_total
FROM employees;
![Screenshot (320)](https://github.com/user-attachments/assets/01c16920-520b-429d-822c-649b4f7d8efc)

47)SELECT 
    e1.first_name AS Employee1,
    e2.first_name AS Employee2
FROM employees e1
CROSS JOIN employees e2
WHERE e1.id < e2.id;
![Screenshot (321)](https://github.com/user-attachments/assets/b8cc712a-0884-4b81-8c81-072a774c88aa)

48)SELECT 
    first_name,
    last_name,
    salary,
    CASE 
        WHEN salary < 60000 THEN 'Low'
        WHEN salary BETWEEN 60000 AND 80000 THEN 'Medium'
        ELSE 'High'
    END AS salary_category
FROM employees;
![Screenshot (322)](https://github.com/user-attachments/assets/0d2e28d1-d169-42b1-ba1e-8f65e4021c44)




