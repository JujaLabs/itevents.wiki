[Waffle.io](http://waffle.io) - канбан-доска для планирования задач и разделения их на группы. Интегрирован с GitHub. Позволяет визуализировать текущее состояние выполнения задач.
# Разделение задач на группы
| Группа  | Описание                   | Как добавить задачу в группу                 |
| ------- |----------------------------| ---------------------------------------------|
| Backlog | Новые задачи               | <ul><li>Вручную через GitHub/Waffle.io</li><li>pull request от conributor'а</li></ul> |
| Ready   | Задачи готовые к выполнению, желательно добавить ссылки на доп. материалы | <ul><li>GitHub (присвоить Label `"ready"`)</li><li>Waffle.io (перетянуть)</li></ul>|
| In Progress | Задачи, которые сейчас выполняются | <ul><li>GitHub (присвоить Label `"in progress"`) </li><li>  Waffle.io (перетянуть) </li><li> запушить ветку с номером таска в названии (например, `dbunit_#100`)</li></ul> |
| Review  | Задачи которые требуют code-review | <ul><li>Waffle.io (перетянуть)</li><li>с помощью пулл-реквеста (в названии/описании нужно написать номер закрываемой задачи, например, `close #100`)</li></ul> |
| Done    | Закрытые задачи | <ul><li>GitHub(принять пулл-реквест) </li><li> Waffle.io (перетянуть)</li></ul>|
***
:newspaper: [Статья о похожих срвисах](http://vielmetti.typepad.com/vacuum/2014/11/github-based-kanban-boards-zenhub-waffle-huboard-blossom-et-al.html).

:question: [FAQ](https://github.com/waffleio/waffle.io/wiki/FAQs)

:tv: [Видео 1](https://youtu.be/yEbRaA3rYuA)

:tv: [Видео 2](https://youtu.be/vWR8WkJ735c)