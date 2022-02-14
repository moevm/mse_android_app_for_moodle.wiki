# Moodle API

[Статья](https://docs.moodle.org/dev/Creating_a_web_service_client) по созданию клиента с использованием Moodle API.

Для тех, кто не может развернуть докер у себя локально, [ссылка](https://drive.google.com/file/d/15vcCFKbSgUjY-LmAqMu70ik4ev0QBGTK/view?usp=sharing) на API Moodle.

Ссылка на статью с полным описанием работы с Moodle API в приложении: [ссылка](https://docs.google.com/document/d/1zAChMeqwGcSrxGs3Ww4XUmxCFJ4sD_CGt2E3O4Nt85g/edit)

## Пример работы с API

Запрос:

```
curl "http://localhost:1010/webservice/rest/server.php?wstoken=a593ccc6db7bc81f8d5aec127ed5b373&wsfunction=core_course_get_courses&moodlewsrestformat=json"
```

Ответ:

```
[{"id":1,"shortname":"moevmtest","categoryid":0,"categorysortorder":0,"fullname":"MOEVM Test","displayname":"MOEVM Test","idnumber":"","summary":"","summaryformat":1,"format":"site","showgrades":1,"newsitems":3,"startdate":0,"enddate":0,"numsections":1,"maxbytes":0,"showreports":0,"visible":1,"groupmode":0,"groupmodeforce":0,"defaultgroupingid":0,"timecreated":1604956351,"timemodified":1604956725,"enablecompletion":0,"completionnotify":0,"lang":"","forcetheme":"","courseformatoptions":[{"name":"numsections","value":1}]}]% 
```

> Токен получаем по инструкции развёртывания локального Moodle. В данном случае это токен админа. Функцию берём из списка API.