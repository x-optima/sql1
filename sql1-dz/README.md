# Домашнее задание к занятию "SQL. Часть 1" - Кучин Виталий



### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. Для проверки домашнего задания преподавателем в личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в чате учебной группы и/или в разделе “Вопросы по заданию” в личном кабинете.
   
Желаем успехов в выполнении домашнего задания!
   
### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

---

### Задание 1
1) Подключаемся к базе данных sakila.
2) Запрашиваем данные SELECT DISTINCT district FROM address WHERE district LIKE 'K%a' AND district NOT LIKE '% %';

Скриншоты.  
![Задание 1. Скриншот 1](screenshots/scr1_1.png)  

### Задание 2

1) Запрашиваем данные следующим образом SELECT * FROM payment WHERE payment_date >= '2005-06-15 00:00:00' AND payment_date <= '2005-06-18 23:59:59' AND amount > 10.00 ORDER BY payment_date;  

![Задание 2. Скриншот 1](screenshots/scr2_1.png)  


### Задание 3

1) Получим последние 5 аренд фильмов SELECT * FROM rental ORDER BY rental_date DESC LIMIT 5;

![Задание 3. Скриншот 1](screenshots/scr3_1.png)  

### Задание 4

1) Используем комаду SELECT REPLACE(LOWER(first_name), 'll', 'pp') AS first_name, LOWER(last_name) AS last_name FROM customer WHERE (first_name = 'Kelly' OR first_name = 'Willie') AND active = 1; 

![Задание 4. Скриншот 1](screenshots/scr4_1.png)  

### Задание 5*

1)  Применяем команду SUBSTRING_INDEX(email, '@', 1) AS local_part, SUBSTRING_INDEX(email, '@', -1) AS domain FROM customer WHERE email IS NOT NULL;
 
Одна часть SUBSTRING_INDEX(email, '@', 1) выбирает имя ящика ( до @ ).  
Вторая часть SUBSTRING_INDEX(email, '@', -1) выбирает домен (после @ ).  
WHERE email IS NOT NULL — только покупатели, имеющие email.  

![Задание 5. Скриншот 1](screenshots/scr5_1.png)  
![Задание 5. Скриншот 2](screenshots/scr5_2.png)  

 ### Задание 6*

1) Дорабатаываем предыдущую команду SELECT CONCAT(UPPER(SUBSTRING(SUBSTRING_INDEX(email, '@', 1), 1, 1)), LOWER(SUBSTRING(SUBSTRING_INDEX(email, '@', 1), 2))) AS local_part, CONCAT(UPPER(SUBSTRING(SUBSTRING_INDEX(email, '@', -1), 1, 1)),LOWER(SUBSTRING(SUBSTRING_INDEX(email, '@', -1), 2))) AS domain FROM customer WHERE email IS NOT NULL;

![Задание 6. Скриншот 1](screenshots/scr6_1.png)  
![Задание 6. Скриншот 2](screenshots/scr6_2.png)  
