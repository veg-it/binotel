<a id="rest-api"></a>
# REST API

## Содержание

- [Introduction](#introduction)
- [Готовые API библиотеки к использованию](#api)
- [Как создать собственную API библиотеку](#api-2)

<a id="introduction"></a>
## Introduction

REST API используется для:

- получения всей инфомрации с личного кабинета (звонки, клиенты, задачи, настройки)
- создание и управление звонком

> В примерах учетные данные для REST API авторизации - **нерабочие**!
> Напишите письмо в техническую
> поддержку по адресу **support@binotel.ua** с почты администратора виртуальной АТС с темой: "Получение
> авторизационных данных для REST API".

<a id="api"></a>
## Готовые API библиотеки к использованию

<a id="php"></a>
### PHP:

- [binotel-api-4.0.0-samples.zip](https://www.binotel.ua/files/library/binotel-api-4.0.0-samples.zip)
- Установка зависимостей на Ubuntu: apt-get install php5 php5-curl

<a id="api-2"></a>
## Как создать собственную API библиотеку

REST API реализовано по RESTful принцыпу. Это POST запросы, с уникальными ссылками для каждого метода.

<a id="api-3"></a>
### Основная информация для написания своей API библиотеки:

- для авторизации используется: key, secret
- ссылка каждого метода описана в HTTP full path
- метод HTTP запроса: POST
- формат передачи данных: **raw post data в json**

Фактически, Вы шлете raw post data в json на адрес метода.

Пример:

- ссылка: https://api.binotel.com/api/4.0/stats/all-incoming-calls-since.json
- содержимое: `{"timestamp":1390528862,"key":"6po1f4-7oPzCo1","secret":"8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb"}`

где **timestamp** - это необходимый параметр для метода all-incoming-calls-since,
**key** и **secret** - параметры для авторизации.
