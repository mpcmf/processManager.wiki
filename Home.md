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

* `name` - имя процесса
* `description` - описание
* `state` - статус процесса
* `mode` - режим запуска процесса `one_run` или `repeatable`
* `command` - команда для запуска
* `work_dir` - из какой директории запустить процесс
* `tags` - теги процесса
* `std_out` - массив ресурсов для записи stdout процесса. В формате `protocol://path`
* `std_error` - массив ресурсов для записи stdout процесса. В формате `protocol://path`

Заполните все поля и нажмите **F6** для того чтобы сохранить новый процесс.

Чтобы запустить процесс нажмите **F7**

<img src="https://github.com/mpcmf/processManager/blob/master/htdocs/static/images/docs/process_run.png" >

перезапустить - **F8**, остановить - **F9**