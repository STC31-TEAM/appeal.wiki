# Welcome to the appeal application wiki!

В проекте используется модель ветвления gitflow. 

Модель gitflow подразумевает наличие двух веток **develop** и **master**.

Расширение функционала, исправления, доработки ведутся в ветке **develop**.
### Сценарий внесения изменений в ветку develop:
1. Выполнить `git pull` ветки **develop**. (`navbar -> git -> pull`)
2. Создать новую ветку с префиксом **feature-** или **feature/**. (`statusbar -> [название текущей ветки] -> new branch`)
3. Добавить функционал или сделать исправления.
4. Сделать `git commit` изменений. (`navbar -> git -> commit`)
5. Сделать `git push` ветки с префиксом **feature-**.
6. На сайте [github.com](https://github.com/) сделать **pull request**.
7. Если ветка **feature-** больше не нужна, удалить.

### Важно помнить!
Запрещено делать прямые коммиты в ветку **develop**, изменения загружать только через **pull request**.

### Авторизация git в IntelliJ IDEA
Для авторизации аккаунта git использовать [персональный токен](https://github.com/settings/tokens).

### Ссылки
* [IntelliJ IDEA UI](https://www.jetbrains.com/help/idea/guided-tour-around-the-user-interface.html)
* Подробнее [о gitflow](https://bitworks.software/2019-03-12-gitflow-workflow.html)