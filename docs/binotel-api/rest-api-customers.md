<a id="rest-api-customers"></a>
# REST API: CUSTOMERS

## Содержание

- [Структура данных, возвращаемая сервером в разделе CUSTOMERS](#customers)
- [list](#list)
- [take-by-id](#take-by-id)
- [take-by-label](#take-by-label)
- [search](#search)
- [create](#create)
- [update](#update)
- [delete](#delete)
- [listOfLabels](#listoflabels)

Данный раздел используется для работы с Binotel CRM.

<a id="customers"></a>
## Структура данных, возвращаемая сервером в разделе CUSTOMERS

> Структура данных, возвращаемая сервером в разделе CUSTOMERS

```json
{
  "status": "success",
  "customerData": {
    "48945487": {
      "id": 48945487,
      "name": "Руслан",
      "description": "",
      "email": "rusl.go@gmail.com",
      "assignedToEmployee": {
        "id": 99132,
        "email": "alina@gmail.com",
        "internalNumber": "932",
        "name": "Алина",
      },
      "numbers": [
        "0675639050",
        "0445221717"
      ],
      "labels": [
        {
          "id": 9025,
          "name": "Окна Rehau"
        },
        {
          "id": 8401,
          "name": "20000+"
        },
      ]
    }
  }
}
```

<a id="binotel-crm"></a>
### Структура данных о клиенте в Binotel CRM

| Parameter | Description |
| --- | --- |
| id | идентификатор клиента |
| name | имя клиента |
| description | информация о клиенте |
| email | email клиента |
| assignedToEmployee | информация об ответственном сотруднике (формат данных: массив) |
| assignedToEmployee[id] | идентификатор ответственного сотрудника |
| assignedToEmployee[email] | email ответственного сотрудника |
| assignedToEmployee[internalNumber] | внутренний номер ответственного сотрудника |
| assignedToEmployee[name] | имя ответственного сотрудника |
| numbers | список номеров клиента |
| labels | список меток (формат данных: массив) |
| labels[id] | идентификатор метки |
| labels[name] | название метки |

<a id="list"></a>
## list

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('customers/list', array());

if ($result['status'] === 'success') {
  var_dump($result['customerData']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Выбор всех клиентов.

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **10 секунд** от предыдущего запроса.

<a id="http-full-path-16"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/customers/list.json`

<a id="take-by-id"></a>
## take-by-id

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('customers/take-by-id', array(
  'customerID' => array('6611')
));

if ($result['status'] === 'success') {
  var_dump($result['customerData']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Выбор клиентов по идентификатору клиента.

<a id="query-parameters-14"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| customerID | yes | Идентификаторы клиентов в массиве |

<a id="http-full-path-17"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/customers/take-by-id.json`

<a id="take-by-label"></a>
## take-by-label

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('customers/take-by-label', array(
  'labelID' => 18274
));

if ($result['status'] === 'success') {
  var_dump($result['customerData']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Выбор клиентов по метке.

<a id="query-parameters-15"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| labelID | yes | Идентификатор метки |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **10 секунд** от предыдущего запроса.

<a id="http-full-path-18"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/customers/take-by-label.json`

<a id="search"></a>
## search

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('customers/search', array(
  'subject' => 'Генадий'
));

if ($result['status'] === 'success') {
  var_dump($result['customerData']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Поиск клиентов по имени или номеру телефона.

<a id="query-parameters-16"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| subject | yes | Часть имени или номера телефона |

<a id="http-full-path-19"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/customers/search.json`

<a id="create"></a>
## create

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('customers/create', array(
  'name' => 'New client',
  'numbers' => array(
    '0970003322', '0939990099'
  ),
  'description' => 'Информаиця о клиенте!',
  'email' => 'new.client@gmail.com',
  'assignedToEmployee' => array(
    'internalNumber' => '904'
  ),
));

if ($result['status'] === 'success') {
  var_dump($result);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

> The above command returns JSON structured like this:

```json
{
  "status": "success",
  "customerID": 51813101
}
```

Создание клиента.

<a id="query-parameters-17"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| name | yes | Имя клиента |
| numbers | yes | Номера телефонов в массиве, номера должны быть **уникальными** |
| description | no | Информация о клиенте |
| email | no | Email клиента |
| assignedToEmployee[internalNumber] | no | Внутренний номер сотрудника в АТС Binotel (пример: 904, важно чтобы линия была закреплена за сотрудником в MyBinotel!) |
| assignedToEmployee[id] | no | Идентификаторв сотрудника в АТС Binotel |
| labels | no | Идентификаторы меток в массиве |

<a id="http-full-path-20"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/customers/create.json`

<a id="update"></a>
## update

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('customers/update', array(
  'id' => '51813101',
  'name' => 'Георгий',
  'numbers' => array(
    '0971553605', '0939990099'
  ),
  'description' => '',
  'assignedToEmployee' => array(
    'internalNumber' => ''
  ),
));

if ($result['status'] === 'success') {
  var_dump($result);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Редактирование клиента.

> ВНИМАНИЕ: все данные в массиве которые будут передаваться, будут изменяться, по этому если Вам нужно изменить
> только имя клиента, необходимо передавать только поле с новым именем с идентификатором клиента. Если вам
> необходимо добавить новый номер, или удалить номер, для этого нужно передавать новый актуальный список
> номеров. Редактирование меток происходит так же как и редактирование номеров.

<a id="query-parameters-18"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| id | yes | Имя клиента |
| name | no | Имя клиента |
| numbers | no | Номера телефонов в массиве, номера должны быть **уникальными** |
| description | no | Информация о клиенте |
| email | no | Email клиента |
| assignedToEmployee[internalNumber] | no | Внутренний номер сотрудника в АТС Binotel (пример: 904, важно чтобы линия была закреплена за сотрудником в MyBinotel!) |
| assignedToEmployee[id] | no | Идентификаторв сотрудника в АТС Binotel |
| labels | no | Идентификаторы меток в массиве |

<a id="http-full-path-21"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/customers/update.json`

<a id="delete"></a>
## delete

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('customers/delete', array(
  'customerID' => array(51813101)
));

if ($result['status'] === 'success') {
  var_dump($result);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Удаление клиента.

<a id="query-parameters-19"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| customerID | yes | Идентификаторы клиентов в массиве. |

<a id="http-full-path-22"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/customers/delete.json`

<a id="listoflabels"></a>
## listOfLabels

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('customers/listOfLabels', array());

if ($result['status'] === 'success') {
  var_dump($result);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

> The above command returns JSON structured like this:

```json
{
  "status": "success",
  "listOfLabels": {
    "9025": {
      "id": 9025,
      "name": "Окна Rehau"
    },
    "8401": {
      "id": 8401,
      "name": "20000+"
    },
  }
}
```

Выбор всех меток.

<a id="binotel-crm-2"></a>
### Структура данных меток в Binotel CRM

| Parameter | Description |
| --- | --- |
| id | идентификатор метки |
| name | имя метки |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **5 секунд** от предыдущего запроса.

<a id="http-full-path-23"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/customers/listOfLabels.json`
