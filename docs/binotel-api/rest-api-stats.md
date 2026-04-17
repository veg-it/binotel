<a id="rest-api-stats"></a>
# REST API: STATS

## Содержание

- [Структура данных, возвращаемая сервером в разделе STATS](#stats)
- [incoming-calls-for-period](#incoming-calls-for-period)
- [outgoing-calls-for-period](#outgoing-calls-for-period)
- [calltracking-calls-for-period](#calltracking-calls-for-period)
- [all-incoming-calls-since](#all-incoming-calls-since)
- [all-outgoing-calls-since](#all-outgoing-calls-since)
- [list-of-calls-by-internal-number-for-period](#list-of-calls-by-internal-number-for-period)
- [list-of-calls-per-day](#list-of-calls-per-day)
- [list-of-calls-for-period](#list-of-calls-for-period)
- [list-of-lost-calls-for-today](#list-of-lost-calls-for-today)
- [online-calls](#online-calls)
- [history-by-external-number](#history-by-external-number)
- [history-by-customer-id](#history-by-customer-id)
- [recent-calls-by-internal-number](#recent-calls-by-internal-number)
- [call-details](#call-details)
- [call-record](#call-record)

Данный раздел используется для работы со статистикой звонков.

<a id="stats"></a>
## Структура данных, возвращаемая сервером в разделе STATS

> Структура данных, возвращаемая сервером в разделе STATS

```json
{
  "status": "success",
  "callDetails": {
    "1387100932": {
      "companyID": 26912,
      "generalCallID": 1387100932,
      "startTime": 1505591081,
      "callType": 0,
      "internalNumber": "930",
      "internalAdditionalData": "801 >",
      "externalNumber": "0675639050",
      "waitsec": 22,
      "billsec": 478,
      "disposition": "ANSWER",
      "isNewCall": 1,
      "customerData": {
        "id": 48945487,
        "name": "Руслан"
      },
      "employeeData": {
        "name": "Алина",
        "email": "al1985@urk.net"
      },
      "pbxNumberData": {
        "number": "0443339292",
        "name": "Отдел продаж"
      },
      "historyData": [
        {
          "internalNumber": "930",
          "internalAdditionalData": "801 >",
          "employeeData": {
            "name": "Алина",
            "email": "al1985@urk.net"
          },
          "waitsec": 7,
          "billsec": 478,
          "disposition": "ANSWER"
        },
        {
          "internalNumber": "805",
          "internalAdditionalData": "",
          "employeeData": {},
          "waitsec": 15,
          "billsec": 0,
          "disposition": "NOANSWER"
        }
      ]
    }
  }
}
```

> Во всем разделе STATS **структура данных** возвращаемая сервером - **единая**.

### Структура данных звонка

| Parameter | Description |
| --- | --- |
| companyID | номер компании в виртуальной АТС Binotel |
| generalCallID | идентификатор звонка |
| startTime | время начала звонка в формате Unix time |
| callType | тип звонка: входящий - 0, исходящий - 1 |
| internalNumber | внутренний номер сотрудника / группы в виртуальной АТС (если звонок не был принят) |
| internalAdditionalData | номер группы в виртуальной АТС (если звонок был принят) |
| externalNumber | телефонный номер клиента |
| waitsec | ожидание до соединения |
| billsec | длительность разговора |
| disposition | состояние звонка (коды описаны ниже) |
| isNewCall | входящий звонок новый - 1, звонил ранее - 0 |
| customerData | информация о клиенте в Binotel CRM (формат данных: массив) |
| customerData[name] | имя сотрудника |
| customerData[email] | email сотрудника |
| employeeData | информации о сотруднике (формат данных: массив) |
| employeeData[name] | имя сотрудника |
| employeeData[email] | email сотрудника |
| pbxNumberData | информации о телефонном номере (формат данных: массив) |
| pbxNumberData[number] | телефонный номер на который пришел звонок или с которого осуществлялся звонок |
| pbxNumberData[name] | название телефонного номера |
| historyData | детализация истории звонка, используются теже параметры что и в структуре звонка (формат данных: массив, описание ниже) |
| callTrackingData | информации CallTracking звонка (формат данных: массив, описание ниже) |
| getCallData | информации GetCall звонка (формат данных: массив, описание ниже) |
| smsContent | содержимое SMS сообщения |

<a id="disposition"></a>
### Коды состояния звонка (disposition)

| Parameter | Description |
| --- | --- |
| ANSWER | успешный звонок |
| TRANSFER | успешный звонок который был переведен |
| ONLINE | звонок в онлайне |
| BUSY | неуспешный звонок по причине занято |
| NOANSWER | неуспешный звонок по причине нет ответа |
| CANCEL | неуспешный звонок по причине отмены звонка |
| CONGESTION | неуспешный звонок |
| CHANUNAVAIL | неуспешный звонок |
| VM | голосовая почта без сообщения |
| VM-SUCCESS | голосовая почта с сообщением |
| SMS-SENDING | SMS сообщение на отправке |
| SMS-SUCCESS | SMS сообщение успешно отправлено |
| SMS-FAILED | SMS сообщение не отправлено |
| SUCCESS | успешно принятый факс |
| FAILED | непринятый факс |

<a id="historydata"></a>
### Структура historyData (детализация истории звонка)

| Parameter | Description |
| --- | --- |
| internalNumber | внутренний номер сотрудника / группы в виртуальной АТС (если звонок не был принят) |
| internalAdditionalData | номер группы в виртуальной АТС (если звонок был принят) |
| employeeData | информации о сотруднике (формат данных: массив, описание выше) |
| waitsec | ожидание до соединения |
| billsec | длительность разговора |
| disposition | состояние звонка |

<a id="calltrackingdata-calltracking"></a>
### Структура callTrackingData (информации CallTracking звонка)

| Parameter | Description |
| --- | --- |
| id | Call Tracking id |
| gaClientId | Google Analytics Client ID |
| gaTrackingId | идентификатор отслеживания сайта в Google Analytics |
| utm_source | метка utm_source |
| utm_medium | метка utm_medium |
| utm_campaign | метка utm_campaign |
| utm_content | метка utm_content |
| utm_term | метка utm_term |
| ipAddress | IP адрес клиента |
| geoipCountry | страна по geoip |
| geoipRegion | регион по geoip |
| geoipCity | город по geoip |
| geoipOrg | организация по geoip |
| domain | сайт |
| timeSpentOnSiteBeforeMakeCall | пребывания на сайте до совершения звонка в секундах |
| firstVisitAt | клиент зашел на сайт впервые |

<a id="getcalldata-getcall"></a>
### Структура getCallData (информации GetCall звонка)

| Parameter | Description |
| --- | --- |
| id | GetCall id |
| gaClientId | Google Analytics Client ID |
| gaTrackingId | идентификатор отслеживания сайта в Google Analytics |
| utm_source | метка utm_source |
| utm_medium | метка utm_medium |
| utm_campaign | метка utm_campaign |
| utm_content | метка utm_content |
| utm_term | метка utm_term |
| ipAddress | IP адрес клиента |
| geoipCountry | страна по geoip |
| geoipRegion | регион по geoip |
| geoipCity | город по geoip |
| geoipOrg | организация по geoip |
| domain | сайт |
| isNewNumber | заказ сделан впервые |
| createdAt | звонок заказан в |
| callAt | звонок заказан на |
| processedAt | звонок обработан в |
| isProcessed | звонок обработан - 1, не обработан - 0 |
| requestsCounter | количество попыток заказа звонка клиентом |
| attemptsCounter | количество попыток соединения сотрудника с клиентом |
| employeesDontAnswerCounter | сколько раз не взяли трубку сотрудники |
| fullUrl | заказ сделан со страницы |
| description | дополнительное описание |

<a id="incoming-calls-for-period"></a>
## incoming-calls-for-period

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('stats/incoming-calls-for-period', array(
  'startTime' => 1370034000, // Sat, 01 Jun 2013 00:00:00 +0300
  'stopTime' => 1370120399 // Sat, 01 Jun 2013 23:59:59 +0300
));

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Входящие звонки за период времени

<a id="query-parameters"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| startTime | yes | Время начала выбора звонков (в формате unix timestamp) |
| stopTime | yes | Время окончания выбора звонков (в формате unix timestamp) |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **10 секунд** от предыдущего запроса.

> **Внимание!** Этот **метод имеет ограничения** по количеству предоставляемых данных.
> **2 000 звонков за один запрос**. Если результат API запроса соответствует ограничениям, Вам необходимо
> разделить временные промежутки в запросе на болеее мелкие.

<a id="http-full-path"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/incoming-calls-for-period.json`

<a id="outgoing-calls-for-period"></a>
## outgoing-calls-for-period

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('stats/outgoing-calls-for-period', array(
  'startTime' => 1370034000, // Sat, 01 Jun 2013 00:00:00 +0300
  'stopTime' => 1370120399 // Sat, 01 Jun 2013 23:59:59 +0300
));

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Исходящие звонки за период времени

<a id="query-parameters-2"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| startTime | yes | Время начала выбора звонков (в формате unix timestamp) |
| stopTime | yes | Время окончания выбора звонков (в формате unix timestamp) |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **10 секунд** от предыдущего запроса.

> **Внимание!** Этот **метод имеет ограничения** по количеству предоставляемых данных.
> **2 000 звонков за один запрос**. Если результат API запроса соответствует ограничениям, Вам необходимо
> разделить временные промежутки в запросе на болеее мелкие.

<a id="http-full-path-2"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/outgoing-calls-for-period.json`

<a id="calltracking-calls-for-period"></a>
## calltracking-calls-for-period

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('stats/calltracking-calls-for-period', array(
  'startTime' => 1370034000, // Sat, 01 Jun 2013 00:00:00 +0300
  'stopTime' => 1370120399 // Sat, 01 Jun 2013 23:59:59 +0300
));

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

CallTracking звонки за период времени

<a id="query-parameters-3"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| startTime | yes | Время начала выбора звонков (в формате unix timestamp) |
| stopTime | yes | Время окончания выбора звонков (в формате unix timestamp) |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **10 секунд** от предыдущего запроса.

> **Внимание!** Этот **метод имеет ограничения** по количеству предоставляемых данных.
> **2 000 звонков за один запрос**. Если результат API запроса соответствует ограничениям, Вам необходимо
> разделить временные промежутки в запросе на болеее мелкие.

<a id="http-full-path-3"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/calltracking-calls-for-period.json`

<a id="all-incoming-calls-since"></a>
## all-incoming-calls-since

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$lastRequestTimestamp = 1370034000; // Sat, 01 Jun 2013 00:00:00 +0300

$result = $api->sendRequest('stats/all-incoming-calls-since', array(
  'timestamp' => $lastRequestTimestamp
));

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Входящие звонки с N времени по настоящее время

<a id="query-parameters-4"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| timestamp | yes | Время начала выбора звонков (в формате unix timestamp) |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **10 секунд** от предыдущего запроса.

> **Внимание!** Этот **метод имеет ограничения** по количеству предоставляемых данных.
> **1 000 звонков за один запрос**. Если результат API запроса соответствует ограничениям, Вам необходимо
> разделить временные промежутки в запросе на болеее мелкие.

<a id="http-full-path-4"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/all-incoming-calls-since.json`

<a id="all-outgoing-calls-since"></a>
## all-outgoing-calls-since

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$lastRequestTimestamp = 1370034000; // Sat, 01 Jun 2013 00:00:00 +0300

$result = $api->sendRequest('stats/all-outgoing-calls-since', array(
  'timestamp' => $lastRequestTimestamp
));

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Исходящие звонки с N времени по настоящее время

<a id="query-parameters-5"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| timestamp | yes | Время начала выбора звонков (в формате unix timestamp) |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **10 секунд** от предыдущего запроса.

> **Внимание!** Этот **метод имеет ограничения** по количеству предоставляемых данных.
> **1 000 звонков за один запрос**. Если результат API запроса соответствует ограничениям, Вам необходимо
> разделить временные промежутки в запросе на болеее мелкие.

<a id="http-full-path-5"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/all-outgoing-calls-since.json`

<a id="list-of-calls-by-internal-number-for-period"></a>
## list-of-calls-by-internal-number-for-period

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('stats/list-of-calls-by-internal-number-for-period', array(
  'internalNumber' => '901',
  'startTime' => 1370034000, // Sat, 01 Jun 2013 00:00:00 +0300
  'stopTime' => 1370638799 // Fri, 07 Jun 2013 23:59:59 +0300
));

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Входящие и исходящие звонки по внутреннему номеру сотрудника за период времени (ограничение: период не может
быть больше 7 дней).

<a id="query-parameters-6"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| internalNumber | yes | внутренний номер сотрудника |
| startTime | yes | Время начала выбора звонков (в формате unix timestamp) |
| stopTime | yes | Время окончания выбора звонков (в формате unix timestamp) |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **10 секунд** от предыдущего запроса.

> **Внимание!** Этот **метод имеет ограничения** по количеству предоставляемых данных.
> **2 000 звонков за один запрос**. Если результат API запроса соответствует ограничениям, Вам необходимо
> разделить временные промежутки в запросе на болеее мелкие.

<a id="http-full-path-6"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/list-of-calls-by-internal-number-for-period.json`

<a id="list-of-calls-per-day"></a>
## list-of-calls-per-day

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('stats/list-of-calls-per-day', array(
  'dayInTimestamp' => mktime(0, 0, 0, 11, 25, 2015)
));

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Входящие и исходяшие звонки за день.

<a id="query-parameters-7"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| dayInTimestamp | no | День в формате unix timestamp. При отсутствии этого параметра звонки буду взяты за сегодня. |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **5 секунд** от предыдущего запроса.

<a id="http-full-path-7"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/list-of-calls-per-day.json`

<a id="list-of-calls-for-period"></a>
## list-of-calls-for-period

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('stats/list-of-calls-for-period', array(
  'startTime' => 1370034000, // Sat, 01 Jun 2013 00:00:00 +0300
  'stopTime' => 1370048400 // Sat, 01 Jun 2013 04:00:00 +0300
));

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Входящие и исходящие звонки за период времени (! но не больше 24 часов).

<a id="query-parameters-8"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| startTime | yes | Время начала выбора звонков (в формате unix timestamp) |
| stopTime | yes | Время окончания выбора звонков (в формате unix timestamp) |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **5 секунд** от предыдущего запроса.

<a id="http-full-path-8"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/list-of-calls-for-period.json`

<a id="list-of-lost-calls-for-today"></a>
## list-of-lost-calls-for-today

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('stats/list-of-lost-calls-for-today', array());

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Потерянные звонки за сегодня.

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **10 секунд** от предыдущего запроса.

<a id="http-full-path-9"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/list-of-lost-calls-for-today.json`

<a id="online-calls"></a>
## online-calls

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('stats/online-calls', array());

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Звонки которые в онлайне.

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **5 секунд** от предыдущего запроса.

<a id="http-full-path-10"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/online-calls.json`

<a id="history-by-external-number"></a>
## history-by-external-number

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('stats/history-by-external-number', array(
  'externalNumbers' => array('0443334023', '0443334444')
));

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Входящие и исходящие звонки по номеру телефона.

<a id="query-parameters-9"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| externalNumbers | yes | Номер или номера в массиве |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **5 секунд** от предыдущего запроса.

<a id="http-full-path-11"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/history-by-external-number.json`

<a id="history-by-customer-id"></a>
## history-by-customer-id

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('stats/history-by-customer-id', array(
  'customerID' => array('8916611', '8281940')
));

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Входящие и исходящие звонки по идентификатору клиента.

<a id="query-parameters-10"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| customerID | yes | идентификатор клиента или идентификаторы клиентов в массиве |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **5 секунд** от предыдущего запроса.

<a id="http-full-path-12"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/history-by-customer-id.json`

<a id="recent-calls-by-internal-number"></a>
## recent-calls-by-internal-number

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('stats/recent-calls-by-internal-number', array(
  'internalNumber' => '901'
));

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Входящие и исходящие звонки недавние звонки по внутреннему номеру сотрудника (ограничение: звонки за последние
2 недели, не более 50 звонков).

<a id="query-parameters-11"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| internalNumber | yes | внутренний номер сотрудника |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **5 секунд** от предыдущего запроса.

<a id="http-full-path-13"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/recent-calls-by-internal-number.json`

<a id="call-details"></a>
## call-details

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('stats/call-details', array(
  'generalCallID' => array('2255713', '2256039', '2252553')
));

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Данные о звонке по идентификатору звонка.

<a id="query-parameters-12"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| generalCallID | yes | Идентификаторы звонков в массиве |

> **Это нагружаемый метод.**
> В каждую минуту можно выполнить **5** нагружаемых запросов без
> ограничения, далее вступает ограничение перерыв в **10 секунд** от предыдущего запроса.

<a id="http-full-path-14"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/call-details.json`

<a id="call-record"></a>
## call-record

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('stats/call-record', array(
  'generalCallID' => '12501059'
));

if ($result['status'] === 'success') {
  var_dump($result['callDetails']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Ссылка на запись разговора.

<a id="query-parameters-13"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| generalCallID | yes | идентификатор звонка |

> ВНИМАНИЕ: время жизни ссылки на запись разговора 15 минут. Запись на разговор может быть только в звонках с
> состоянием (disposition): ANSWER, VM-SUCCESS, SUCCESS.

<a id="http-full-path-15"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/stats/call-record.json`
