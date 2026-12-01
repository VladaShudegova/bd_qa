
# План

Первый инструмент тестировщика. Он уже стоит в твоём браузере.

## ЧТО ПОСМОТРЕТЬ

> **Как ПОЛЬЗОВАТЬСЯ DevTools? / ПРОСТАЯ инструкция для QA тестировщиков!**

▶ [https://www.youtube.com/watch?v=-zwTOLMfABs](https://www.youtube.com/watch?v=-zwTOLMfABs)

Смотри с открытым браузером. Основное — вкладка Network с 01:06, дальше Elements, Console и Application.

## ЧТО НУЖНО ПОНЯТЬ

- где посмотреть все запросы страницы;
- как найти нужный запрос и увидеть его тело и ответ;
- где смотреть статус-код;
- зачем нужна консоль и что делать с красными ошибками;
- где лежат куки и локальное хранилище.

## ЧТО СДЕЛАТЬ

Открой любой сайт с авторизацией и пройди по шагам.

1. Залогинься с открытой вкладкой Network. Найди запрос на вход, посмотри, что улетело и что вернулось.
2. Введи неверный пароль. Сравни ответ с предыдущим: код, тело.
3. Найди в консоли хотя бы одну ошибку и скопируй её текст.
4. Перезагрузи страницу и найди самый долгий запрос.
5. Удали куки, обнови страницу — посмотри, что стало.

По каждому пункту скриншот. Так и выглядит нормальный баг-репорт: не «не работает», а запрос, ответ и код.

## ПРАКТИКА

Тренажёры, на которых удобно отрабатывать:
- [https://devtools.qa.studio/](https://devtools.qa.studio/)
- [https://aklimenkoschool.ru/simulators/devtools/elements](https://aklimenkoschool.ru/simulators/devtools/elements)
    

Задачи:
- сними HAR и найди минимум три проблемных запроса;
- проверь кэш: Cache-Control и ETag;
- проверь куки: Secure, HttpOnly, SameSite.

Что сохранить: HAR-файл, скрины Network и Console, короткий отчёт по найденному.

Проверь себя: чем from memory cache отличается от disk cache, что такое CORS и CSP, что показывают TTFB и LCP.

---

# Мои записи

##### ЧТО НУЖНО ПОНЯТЬ
- <mark style="background: #FFF3A3A6;">где посмотреть все запросы страницы?</mark>
Network. F12 | Fn + F12 | cmd + options + I

- <mark style="background: #FFF3A3A6;">как найти нужный запрос и увидеть его тело и ответ?</mark>
Network -> Name(выбираем подходящее наименование искомой операции и выбираем его) ->  ссылка и ответ сервера располагаются во вкладке Headers, тело, отправляемое на сервер расположено в Payload, ответ находится в Response

- <mark style="background: #FFF3A3A6;">где смотреть статус-код?</mark>
	network -> headers

- <mark style="background: #FFF3A3A6;">зачем нужна консоль и что делать с красными ошибками?</mark>
в консоли отображаются ошибки в работе javascript

- <mark style="background: #FFF3A3A6;">где лежат куки и локальное хранилище?</mark>
Applcation. Здесь можно посмотреть сохраненные куки и кэш


#####  ЧТО СДЕЛАТЬ
По каждому пункту скриншот. Так и выглядит нормальный баг-репорт: не «не работает», а запрос, ответ и код.

1. Залогинься с открытой вкладкой Network. Найди запрос на вход, посмотри, что улетело и что вернулось.
![[Pasted image 20261201201341.png]]
  Данные, отправленные на сервер:
![[Pasted image 20261201201624.png]]

Ответ сервера
![[Pasted image 20261201202251.png]]


2. Введи неверный пароль. Сравни ответ с предыдущим: код, тело.

3. Найди в консоли хотя бы одну ошибку и скопируй её текст.
``` js
login/:1 Error while trying to use the following icon from the Manifest: https://my.hwschool.online/android-chrome-192x192.png (Download error or resource isn't a valid image)
```
4. Перезагрузи страницу и найди самый долгий запрос.
![[Pasted image 20261201202520.png]]

Самый долгий запрос 
``` c
curl --url 'https://my.hwschool.online/static/assets/img/favicon/favicon.ico?21.09.2021%2010:01:09' \
  -H 'sec-ch-ua-platform: "macOS"' \
  -H 'Referer: https://my.hwschool.online/accounts/login/' \
  -H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36' \
  -H 'sec-ch-ua: "Chromium";v="158", "Not.A/Brand";v="24", "Google Chrome";v="158"' \
  -H 'sec-ch-ua-mobile: ?0'
```
5. Удали куки, обнови страницу — посмотри, что стало.
![[Pasted image 20261201210454.png]]




- [x] ДЕНЬ ПРОЙДЕН