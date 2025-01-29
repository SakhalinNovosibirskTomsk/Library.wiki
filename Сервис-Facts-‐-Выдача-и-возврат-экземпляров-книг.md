## Диаграмма вариантов использования сервиса Fatcs

[![Диаграмма вариантов использования сервиса Facts](https://github.com/den3011den/Library/blob/main/Docs/Services/Facts/UseCases%20сервиса%20Facts.drawio.png)](https://github.com/den3011den/Library/blob/main/Docs/Services/Facts/UseCases%20сервиса%20Facts.drawio.png)
[Ссылка на картинку](https://github.com/den3011den/Library/blob/main/Docs/Services/Facts/UseCases%20сервиса%20Facts.drawio.png)

[Ссылка на исходник схемы](https://github.com/den3011den/Library/blob/main/Docs/Services/Facts/UseCases%20сервиса%20Facts.drawio)

## БД сервиса Facts

### ER-диаграмма
[![ER-диаграмма БД сервиса Facts](https://github.com/den3011den/Library/blob/main/Docs/Services/Facts/БД%20сервиса%20Facts.drawio.png)](https://github.com/den3011den/Library/blob/main/Docs/Services/Facts/БД%20сервиса%20Facts.drawio.png)
[Ссылка на картинку](https://github.com/den3011den/Library/blob/main/Docs/Services/Facts/БД%20сервиса%20Facts.drawio.png)

[Ссылка на исходник схемы](https://github.com/den3011den/Library/blob/main/Docs/Services/Facts/БД%20сервиса%20Facts.drawio)


### Табличное описание

##### Facts - факты выдачи и возврата от читателей экземпляров книг

| Ключ                    | Наименование         | тип              | Описание                                             | внеш. ключ              | Доп инфо                                                            |
| ----------------------- | -------------------- | ---------------- | ---------------------------------------------------- | ----------------------- | ------------------------------------------------------------------- |
| <center>**PK**</center> | **Id**               | int              | Ид записи                                            |                         | not null, autoincrement                                             |
|                         | **BookInstanceId**   | int              | ИД экземпляра книги                                  | <center>**FK**</center> | not null, Связь по полю BookInstances.Id (сервис Каталог книг)      |
|                         | **FromDate**         | datetime         | дата выдачи                                          |                         | not null                                                            |
|                         | **PlanDateOfReturn** | datetime         | плановая дата возврата                               |                         | not null                                                            |
|                         | **DateOfReturn**     | datetime         | дата возврата                                        |                         |                                                                     |
|                         | **MemberId**         | int              | Ид читателя                                          | <center>**FK**</center> | not null, Связь по полю Members.Id (сервис Профиля читателя)        |
|                         | **GiveUserId**       | uniqueidentifier | ИД пользователя, выдавшего читателю книгу            | <center>**FK**</center> | not null, Связь по полю Users.Id (сервис Авторизация и регистрация) |
|                         | **ReturnUserId**     | uniqueidentifier | ИД пользователя, принявшего назад книгу от  читателя | <center>**FK**</center> | Связь по полю Users.Id (сервис Авторизация и регистрация)           |
|                         | **StateIdOut**       | int              | ИД статуса состояния книги при выдаче читателю       | <center>**FK**</center> | not null, Связь по полю States.Id (сервис Каталог книг)             |
|                         | **StateIdIn**        | int              | ИД статуса состояния книги при возврате от  читателя | <center>**FK**</center> | Связь по полю States.Id (сервис Каталог книг)                       |

##### FactComments - комментарии для фактов возврата книги

| Ключ                    | Наименование       | тип           | Описание                        | внеш. ключ              | Доп инфо                                                       |
| ----------------------- | ------------------ | ------------- | ------------------------------- | ----------------------- | -------------------------------------------------------------- |
| <center>**PK**</center> | **Id**             | int           | Ид записи                       |                         | not null, autoincrement                                        |
|                         | **FactId**         | int           | ИД факта                        | <center>**FK**</center> | not null, Связь по полю Facts.Id                               |
|                         | **BookInstanceId** | int           | ИД экземпляра книги             | <center>**FK**</center> | not null, Связь по полю BookInstances.Id (сервис Каталог книг) |
|                         | **Comment**        | nvarchar(300) | Комментарий                     |                         | not null                                                       |
