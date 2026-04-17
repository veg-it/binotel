<a id="rest-api-calls"></a>
# REST API: CALLS

## Содержание

- [internal-number-to-external-number](#internal-number-to-external-number)
- [external-number-to-external-number](#external-number-to-external-number)
- [external-number-to-incoming-call](#external-number-to-incoming-call)
- [attended-call-transfer](#attended-call-transfer)
- [hangup-call](#hangup-call)
- [call-with-announcement](#call-with-announcement)
- [call-with-interactive-voice-response](#call-with-interactive-voice-response)

Создание и управление звонком.

<a id="internal-number-to-external-number"></a>
## internal-number-to-external-number

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('calls/internal-number-to-external-number', array(
  'internalNumber' => '910',
  'externalNumber' => '0443334023'
));

if ($result['status'] === 'success') {
  var_dump($result['generalCallID']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Создание двустороннего звонка. Внутреннюю линию с внешним телефонным номером.

<a id="query-parameters-20"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| internalNumber | yes | Внутренний номер сотрудника |
| externalNumber | yes | Внешний телефонный номер |
| pbxNumber | no | Номер через который будет совершаться звонок на телефонный номер |
| limitCallTime | no | Ограничение длительности звонка в секундах |
| callTimeToExt | no | Длительность дозвона на внутреннюю линию (по умолчанию 30 секунд) |
| playbackWaiting | no | Проигрывание, первому участнику разговора, сообщения: "ожидайте пожалуйста на линии, происходит соединение со 2-м участником разговора". По умолчанию TRUE, принимает значения: TRUE или FALSE. |
| callerIdForEmployee | no | Смена отображения информации о номере куда будем звонить на экране телефона у сотрудника, по умолчанию отображается внешний телефонный номер. В основном данный параметр используется для скрытия телефонного номера от сотрудника (примеры: Private или CRM client id 3320) |
| async | no | Не дожидаться результата звонка на внутреннюю линию. По умолчанию FALSE, принимает значения: TRUE или FALSE |

<a id="http-full-path-24"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/calls/internal-number-to-external-number.json`

<a id="external-number-to-external-number"></a>
## external-number-to-external-number

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('calls/external-number-to-external-number', array(
  'externalNumber1' => '0970002233',
  'externalNumber2' => '0443334333',
  'pbxNumber' => '0443334023'
));

if ($result['status'] === 'success') {
  var_dump($result['generalCallID']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Создание двустороннего звонка. Внешний телефонный номер с внешним телефонным номером.

<a id="query-parameters-21"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| externalNumber1 | yes | Первый внешний телефонный номер |
| externalNumber2 | yes | Второй внешний телефонный номер |
| pbxNumber | yes | Номер через который будут совершаться оба звонка |
| limitCallTime | no | Ограничение длительности звонка в секундах |
| playbackWaiting | no | Проигрывание, первому участнику разговора, сообщения: "ожидайте пожалуйста на линии, происходит соединение со 2-м участником разговора". По умолчанию TRUE, принимает значения: TRUE или FALSE. |

> В АТС Binotel этот двусторонний звонок фактически будет состоять с 2-х звонков. Первый звонок на первый
> внешний номер, второй звонок на второй внешний номер соответственно. У этих двух звонков будет одинаковое имя
> кто звонил, пример: "Звонок 0321879" (0321879 - случайный набор чисел).
> API запрос возвращает
> generalCallID первого звонка (на первый внешний номер).
>
>
> Для отслеживания второго звонка (на второй внешний номер), нужно:
>
> 1) выбрать все звонки за этот день
>
> 2) найти второй звонок по имени кто звонил (пример: Звонок 0321879).
>
> 3) запомнить generalCallID второго звонка, для последующих отслеживаний

<a id="http-full-path-25"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/calls/external-number-to-external-number.json`

<a id="external-number-to-incoming-call"></a>
## external-number-to-incoming-call

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('calls/external-number-to-incoming-call', array(
  'externalNumber' => '0968487126',
  'pbxNumber' => 'CB_0800330683',
  'pbxNumberInExternalCall' => '0443339283',
));

if ($result['status'] === 'success') {
  var_dump($result['generalCallID']);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Создание двустороннего звонка. Внешний телефонный номер с внешним телефонным номером.

<a id="query-parameters-22"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| externalNumber | yes | Внешний телефонный номер |
| pbxNumber | yes | Номер на который будет поступать входящий звонок |
| pbxNumberInExternalCall | no | Номер через который будет совершаться исходящий звонок |

<a id="http-full-path-26"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/calls/external-number-to-incoming-call.json`

<a id="attended-call-transfer"></a>
## attended-call-transfer

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('calls/attended-call-transfer', array(
  'generalCallID' => '22661563',
  'externalNumber' => '912'
));

if ($result['status'] === 'success') {
  var_dump($result);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Перевод звонка с участием.

<a id="query-parameters-23"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| generalCallID | yes | Идентификатор звонка |
| externalNumber | yes | Номер на который переводится звонок |

<a id="http-full-path-27"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/calls/attended-call-transfer.json`

<a id="hangup-call"></a>
## hangup-call

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('calls/hangup-call', array(
  'generalCallID' => '22661891'
));

if ($result['status'] === 'success') {
  var_dump($result);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Принудительное завершение звонка.

<a id="query-parameters-24"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| generalCallID | yes | Идентификатор звонка |

<a id="http-full-path-28"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/calls/hangup-call.json`

<a id="call-with-announcement"></a>
## call-with-announcement

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('calls/call-with-announcement', array(
  'externalNumber' => '0443334023',
  'voiceFileID' => '4'
));

if ($result['status'] === 'success') {
  var_dump($result);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

Звонок с оповещением голосового файла.

<a id="query-parameters-25"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| externalNumber | yes | Телефонный номер |
| voiceFileID | yes | Идентификатор голосового файла ([список голосовых файлов](./rest-api-settings.md#list-of-voice-files)) |

<a id="http-full-path-29"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/calls/call-with-announcement.json`

<a id="call-with-interactive-voice-response"></a>
## call-with-interactive-voice-response

```php
<?php
require_once(__DIR__ .'/BinotelApi.php');

$key = '6po1f4-7oPzCo1';
$secret = '8weKdP-o2b12d-f6a2P8-eBw4c4-0d2g88wb';

$api = new BinotelApi($key, $secret);

$result = $api->sendRequest('calls/call-with-interactive-voice-response', array(
  'externalNumber' => '0443334023',
  'ivrName' => 'confirmation-call'
));

if ($result['status'] === 'success') {
  var_dump($result);
} else {
  printf('REST API ошибка %s: %s %s', $result['code'], $result['message'], PHP_EOL);
}
```

звонок с голосовым меню.

<a id="query-parameters-26"></a>
### Query Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| externalNumber | yes | Телефонный номер |
| ivrName | yes | Имя голосового меню |
| rewriteInternalNumber | no | для изменения отображения "Кто звонил" в MyBusiness |

<a id="http-full-path-30"></a>
### HTTP full path

`https://api.binotel.com/api/4.0/calls/call-with-interactive-voice-response.json`
