# Домашнее задание к занятию "`SQL. Часть 1`" - `Куликов Юрий`

Задание можно выполнить как в любом IDE, так и в командной строке.

### Задание 1
Получите уникальные названия районов из таблицы с адресами, которые начинаются на “K” и заканчиваются на “a” и не содержат пробелов.

---

### Решение 1

<img src = "img/task1_01.png" width = 100%>

<img src = "img/task1_02.png" width = 100%>

<img src = "img/task1_03.png" width = 100%>

Решение можно реализовать несколькоими способами. Например:

Способ 1:
```
SELECT DISTINCT  
	a.district  
FROM
	sakila.address a
WHERE 
	a.district LIKE 'K%a' AND a.district NOT LIKE '% %';
```
Способ 2:

```
SELECT DISTINCT  
	a.district  
FROM
	sakila.address a
WHERE 
	a.district LIKE 'K%a' AND a.district NOT RLIKE ' ';
```

---

### Задание 2
Получите из таблицы платежей за прокат фильмов информацию по платежам, которые выполнялись в промежуток с 15 июня 2005 года по 18 июня 2005 года включительно и стоимость которых превышает 10.00.

---

### Решение 2
<img src = "img/task2_01.png" width = 100%>

<img src = "img/task2_02.png" width = 100%>

```
SELECT p.amount, p.payment_date  
	FROM sakila.payment p
	WHERE p.amount >10 AND p.payment_date BETWEEN '2005-06-15 00:00:00' AND '2005-06-18 23:59:59';
```

---

### Задание 3
Получите последние пять аренд фильмов.

---

### Решение 3

<img src = "img/task3_01.png" width = 100%>

<img src = "img/task3_02.png" width = 100%>

```
SELECT *  
FROM sakila.payment p
ORDER BY p.payment_date DESC
LIMIT 5;
```

---

### Задание 4
Одним запросом получите активных покупателей, имена которых Kelly или Willie.

Сформируйте вывод в результат таким образом:

все буквы в фамилии и имени из верхнего регистра переведите в нижний регистр,
замените буквы 'll' в именах на 'pp'.

---

### Решение 4

<img src = "img/task4_01.png" width = 100%>

<img src = "img/task4_02.png" width = 100%>

```
SELECT LOWER (c.first_name), REPLACE (LOWER (c.first_name),'ll','pp')
FROM sakila.customer c
WHERE c.first_name LIKE 'Willie' OR c.first_name LIKE 'Kelly'; 
```

---
