# Консольная панель администратора
```
bin/mpcmf apps/processHandler/console.php processHandler:processHandlerAdmin
```

<img src="https://github.com/mpcmf/processManager/blob/master/htdocs/static/images/docs/servers_list.png" >

<br/>
<br/>

Элементы меню можно отфильтровать, для этого просто начните вводить часть имени сервера.


<img src="https://github.com/mpcmf/processManager/blob/master/htdocs/static/images/docs/servers_list_filtered.png" >

Элементы меню можно выделять с помощью пробельной клавиши, так же можно выбрать все элементы нажатием **F6**.

<img src="https://github.com/mpcmf/processManager/blob/master/htdocs/static/images/docs/servers_list_selected_part.png" >

<br/>
<br/>

По нажатию **Enter** будет показан список процессов выделенных серверов. Если нет ни одного выделенного, то будет показан список процессов сервера находящегося под курсором.

<img src="https://github.com/mpcmf/processManager/blob/master/htdocs/static/images/docs/process_list.png" >

<br/>
<br/>

## Добавление и запуск новых процессов

Для того чтобы добавить новый процесс нажмите клавишу **insert**

<img src="https://github.com/mpcmf/processManager/blob/master/htdocs/static/images/docs/process_edit.png" >

* `name` - имя процесса (обязателен)
* `description` - описание (не обязателен)
* `state` - статус процесса, если указать `run` или `restart`, то процесс будет запущен сразу же после сохранения (обязателен)
* `mode` - режим запуска процесса `one_run` или `repeatable` - после завершения процесс будет запущен заново (обязателен)
* `command` - команда для запуска (обязателен)
* `work_dir` - из какой директории запустить процесс (обязателен)
* `tags` - теги процесса (не обязателен)
* `std_out` - массив ресурсов для записи stdout процесса. В формате `protocol://path` (не обязателен)
* `std_error` - массив ресурсов для записи stdout процесса. В формате `protocol://path` (не обязателен)

Заполните обязательные поля и нажмите **F6** для того чтобы сохранить новый процесс.

Чтобы запустить процесс нажмите **F7**

<img src="https://github.com/mpcmf/processManager/blob/master/htdocs/static/images/docs/process_run.png" >

перезапустить - **F8**, остановить - **F9**