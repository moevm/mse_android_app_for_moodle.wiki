# Авторизация
Для проверки Авторизации пользователя разумно реализовать запрос на сервер, аргументами которого будут:
* service=moodle_mobile_app
* username=test
* password=test@22G

**Обрати внимание**
`username != user email`

Пример запроса:

```
curl "http://localhost:1010/login/token.php?service=moodle_mobile_app&username=test&password=test@22G"
```
В данном случае `service=moodle_mobile_app` говорит серверу, что обращение идет именно к службе moodle_mobile_app, а не самому moodle api. 
Для корректной работы нужно включить `moodle_mobile_app` при настройке сервера. 
[Тут](https://github.com/moevm/mse_android_app_for_moodle/wiki/%D0%9B%D0%BE%D0%BA%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D0%BA%D0%B0%D1%84%D0%B5%D0%B4%D1%80%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-Moodle) подробно описано, как это сделать. `п.17` 
 
*В случае, если пользователь авторизован и введены корректные `username` и `password` ответы сервера будет: 

```
{"token":"7572dc8a98bcc53ce5661e13dcc17def","privatetoken":null}
```
Данный токен в дальнейшем уместно использовать для обращения к moodle api.

*В случае, если пользователь авторизован но введены некорректные `username` и/или `password` ответы сервера будет: 

```
{"error":"\u041d\u0435\u0432\u0435\u0440\u043d\u044b\u0439 \u043b\u043e\u0433\u0438\u043d \u0438\u043b\u0438 \u043f\u0430\u0440\u043e\u043b\u044c, \u043f\u043e\u043f\u0440\u043e\u0431\u0443\u0439\u0442\u0435 \u0437\u0430\u043d\u043e\u0432\u043e.","errorcode":"invalidlogin","stacktrace":null,"debuginfo":null,"reproductionlink":null}
```
Или если преобразовать к "приятному" виду:
```
{
    "error": "Неверный логин или пароль, попробуйте заново.",
    "errorcode": "invalidlogin",
    "stacktrace": null,
    "debuginfo": null,
    "reproductionlink": null
}
```
`errorcode` удобно использовать для обработки исключений

*В случае, если один или несколько из параметров запроса отсутсвует(-ют) или введенны некорректно, сервер так же предупредит нас:
 
```
curl "http://localhost:1010/login/token.php?service=moodle_mobile_app&useremail=test&password=test@22G"
```

```
{
    "error": "Отсутствует обязательный параметр (username)",
    "errorcode": "missingparam",
    "stacktrace": null,
    "debuginfo": null,
    "reproductionlink": null
}
```

# Получение курсов, на которые записан пользователь.
Как говорилось ранее, токен, полученный при проверке авторизации можно использовать в будущем. 
Для того, чтобы получить список курсов, на которые записан пользователь можно использовать следующий запрос

 
```
curl "http://localhost:1010/webservice/rest/server.php?wstoken=7572dc8a98bcc53ce5661e13dcc17def&wsfunction=mod_assign_get_assignments&moodlewsrestformat=json"
```
* wstoken - токен пользователя
* wsfunction=mod_assign_get_assignments, подробнее [тут](https://drive.google.com/file/d/15vcCFKbSgUjY-LmAqMu70ik4ev0QBGTK/view?usp=sharing)
* moodlewsrestformat=json - указываем, что хотим получить ответ в формате json

В ответ получим:
```
{
    "courses": [
        {
            "id": 3,
            "fullname": "Programmig",
            "shortname": "cpp",
            "timemodified": 1606759834,
            "assignments": []
        },
        {
            "id": 2,
            "fullname": "TEST",
            "shortname": "test",
            "timemodified": 1606328033,
            "assignments": []
        }
    ],
    "warnings": []
}
```
**Для приведенных выше запросов никаких особых прав не нужно**

Далее, используя id курса мы можем получить информацию о данном курсе

# work in progress