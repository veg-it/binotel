<a id="rest-api-settings"></a>
# REST API: SETTINGS

## Содержание

- [list-of-employees](#list-of-employees)
- [list-of-routes](#list-of-routes)
- [list-of-voice-files](#list-of-voice-files)

Настройки виртуальной АТС Binotel.

<a id="list-of-employees"></a>
## list-of-employees

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('settings/list-of-employees', array());

if ($result['status'] === 'success') {
  var_dump($result['listOfEmployees']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

> The above command returns JSON structured like this:

```json
{
  "status": "success",
  "listOfEmployees": {
    "al1985@urk.net": {
      "employeeID": 99132,
      "email": "al1985@urk.net",
      "name": "Алина",
      "mobileNumber": "",
      "presenceState": "active",
      "department": "Отдел продаж",
      "isAdministrator": "0",
      "crmIsEnabled": 1,
      "chatIsEnabled": 0,
      "callCenterIsEnabled": 0,
      "language": "",
      "endpointData": {
        "id": 81190,
        "login": "dafc933e",
        "internalNumber": "932",
        "status": "offline"
    },
  }
}
```

Выбор всех сотрудников.

<a id="-2"></a>
### Структура данных списка сотрудников

| Parameter | Description |
| --- | --- |
| employeeID | идентификатор сотрудника |
| email | email сотрудника |
| name | имя сотрудника |
| mobileNumber | мобильный номер сотрудника (в разработке) |
| presenceState | статус сотрудника (активен / перерыв в работе / неактивен, используется для функции липкости и модуля Call Center) |
| department | название отдела |
| isAdministrator | функции администратора |
| crmIsEnabled | модуль CRM |
| chatIsEnabled | модуль Chat |
| callCenterIsEnabled | модуль Call Center |
| language | язык интерфейса MyBusiness |
| endpointData | информация о SIP устройстве сотрудника |
| endpointData[id] | идентификатор SIP устройства |
| endpointData[login] | логин SIP устройства |
| endpointData[internalNumber] | внутренний номер сотрудника (пример: 902) |
| endpointData[status] | состояние внутренней линии сотрудника (online - онлайн, inuse - разговаривает, ringing - совершается вызов на эту линию, offline - офлайн) |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **5 секунд** от предыдущего запроса.

<a id="http-full-path-31"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/settings/list-of-employees.json`

<a id="list-of-routes"></a>
## list-of-routes

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('settings/list-of-routes', array());

if ($result['status'] === 'success') {
  var_dump($result['listOfRoutes']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

> The above command returns JSON structured like this:

```json
{
  "status": "success",
  "listOfRoutes": {
    "routeWithTime": {
      "193249": {
        "id": 193249,
        "name": "Время работы отдела продаж",
        "description": ""
      },
    },
    "route": {
      "377010": {
        "id": 377010,
        "name": "Рабочее время",
        "description":""
      },
    "377012": {
        "id": 377012,
        "name": "Нерабочее время",
        "description":""
      }
    }
  },
}
```

Выбор всех сценариев для обработки входящих звонков.

<a id="-3"></a>
### Структура данных списка сценариев

| Parameter | Description |
| --- | --- |
| routeWithTime | временной сценарий |
| route | сценарий с правилами обработки звонка |
| id | идентификатор сценария (внимение, в сценариях route и routeWithTime могут быть одинаковые идентификаторы) |
| name | имя сценария |
| description | информация о сценарии |

<a id="http-full-path-32"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/settings/list-of-routes.json`

<a id="list-of-voice-files"></a>
## list-of-voice-files

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('settings/list-of-voice-files', array());

if ($result['status'] === 'success') {
  var_dump($result['listOfVoiceFiles']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

> The above command returns JSON structured like this:

```json
{
  "status": "success",
  "listOfVoiceFiles": {
    "45529": {
      "id": 45529,
      "name": "Стандартное приветствие в рабочее время",
      "type": "greeting"
    },
    "46517": {
      "id": 46517,
      "name": "Приветствие в не рабочее время",
      "type": "off-hoursvm"
    },
    "46890": {
      "id": 46890,
      "name": "Извините, все операторы заняты",
      "type": "sorryvm"
    }
  }
}
```

Выбор всех голосовых сообщений.

<a id="-4"></a>
### Структура данных списка голосовых сообщений

| Parameter | Description |
| --- | --- |
| id | идентификатор голосового файла |
| name | имя голосового файла |
| type | тип голосового файла (в разработке) |

<a id="http-full-path-33"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/settings/list-of-voice-files.json`
