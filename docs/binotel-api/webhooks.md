<a id="webhooks"></a>
# WebHooks

## Содержание

- [API CALL SETTINGS](#api-call-settings)
- [API CALL COMPLETED](#api-call-completed)

<a id="api-call-settings"></a>
## API CALL SETTINGS

Используется для интеграции виртуальной АТС Binotel с Вашей CRM и/или управления звонками.

Метод HTTP запроса: **POST**

> Пример: обслуживание запросов только с серверов Binotel

```php
<?php
/**
 * List of Binotel servers
 */
$listOfBinotelServers = array(
  '194.88.218.116' => 'my.binotel.ua',
  '194.88.218.114' => 'sip1.binotel.com',
  '194.88.218.117' => 'sip2.binotel.com',
  '194.88.218.118' => 'sip3.binotel.com',
  '194.88.219.67' => 'sip4.binotel.com',
  '194.88.219.78' => 'sip5.binotel.com',
  '194.88.219.70' => 'sip6.binotel.com',
  '194.88.219.71' => 'sip7.binotel.com',
  '194.88.219.72' => 'sip8.binotel.com',
  '194.88.219.79' => 'sip9.binotel.com',
  '194.88.219.80' => 'sip10.binotel.com',
  '194.88.219.81' => 'sip11.binotel.com',
  '194.88.219.82' => 'sip12.binotel.com',
  '194.88.219.83' => 'sip13.binotel.com',
  '194.88.219.84' => 'sip14.binotel.com',
  '194.88.219.85' => 'sip15.binotel.com',
  '194.88.219.86' => 'sip16.binotel.com',
  '194.88.219.87' => 'sip17.binotel.com',
  '194.88.219.88' => 'sip18.binotel.com',
  '194.88.219.89' => 'sip19.binotel.com',
  '194.88.219.92' => 'sip20.binotel.com',
  '194.88.218.119' => 'sip21.binotel.com',
  '194.88.218.120' => 'sip22.binotel.com',
  '185.100.66.145' => 'sip50.binotel.com',
  '185.100.66.146' => 'sip51.binotel.com',
  '185.100.66.147' => 'sip52.binotel.com',
);

/**
 * Allow access only from Binotel server
 */
if (!isset($listOfBinotelServers[$_SERVER['REMOTE_ADDR']])) {
  die(sprintf('Access denied!%s', PHP_EOL));
}
```

> Пример 1: быстрое создание карточки клиента при при входящем звонке

```php
<?php
die(json_encode(array(
  'customerData' => array(
    'linkToCrmUrl' => 'https://my.binotel.ua/?module=addClient&number=0443334023',
    'linkToCrmTitle' => 'Создать клиента'
  )
)));
```

> Пример 2: информация о клиенте при входящем звонке + привязка клиент-сотрудник

```php
<?php
die(json_encode(array(
  'customerData' => array(
    'name' => 'Имя клиента в CRM',
    'description' => 'Дополнительное описание в нотификации плагина для Chrome',
    'assignedToEmployeeEmail' => 'ic@binotel.ua',
    'linkToCrmUrl' => 'http://crm.crm.crm/show-client.php?id=142',
    'linkToCrmTitle' => 'Перейти в CRM'
  )
)));
```

> Пример 3: переопределения сценария входящего звонка для данного звонка

```php
<?php
die(json_encode(array(
  'routeData' => array(
    'type' => 'route',
    'id' => '3810'
  )
)));
```

> Пример 4: передача данных в сценарий входящего звонка

```php
<?php
die(json_encode(array(
  'variables' => array(
    'variableName' => 'value'
  )
)));
```

> **ВНИМАНИЕ!!!** В целях безопасности, принимайте запросы с API CALL SETTINGS WebHook-а
> **только с серверов Binotel**:
> 194.88.218.116
> 194.88.218.114
> 194.88.218.117
> 194.88.218.118
> 194.88.219.67
> 194.88.219.78
> 194.88.219.70
> 194.88.219.71
> 194.88.219.72
> 194.88.219.79
> 194.88.219.80
> 194.88.219.81
> 194.88.219.82
> 194.88.219.83
> 194.88.219.84
> 194.88.219.85
> 194.88.219.86
> 194.88.219.87
> 194.88.219.88
> 194.88.219.89
> 194.88.219.92
> 194.88.218.119
> 194.88.218.120
> 185.100.66.145
> 185.100.66.146
> 185.100.66.147

<a id="binotel-crm-br"></a>
### Интеграция виртуальной АТС Binotel с Вашей CRM. Как это работает:

1. При поступлении звонка на виртуальную АТС Binotel, отправляется запрос по адресу WebHook-а в CRM для получение данных: имени клиента, ответственного сотрудника и ссылки на контакт в CRM системе
2. В [плагине для Chrome](https://chrome.google.com/webstore/detail/%D0%B2%D0%B8%D1%80%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F-%D0%B0%D1%82%D1%81-binotel/pejnjcmcdnphdniiobdfgfdldlfoikij?hl=ru) производиться вывод информации сотрудникам у которых звонит телефон
3. Сотрудник в нотификации нажимая на ссылку и переходит на контакт в CRM системе

<a id="br"></a>
### Управление звонком. Как это работает:

1. При поступлении звонка на виртуальную АТС Binotel, отправляется запрос по адресу WebHook-а
2. Ваш скрипт имеет возможность: сменить сценарий для обработки данного звонка, передать переменные для сценария

<a id="post-api-call-settings"></a>
### Структура данных POST запроса API CALL SETTINGS

| Parameter | Description |
| --- | --- |
| requestType | тип запроса: apiCallSettings |
| pbxNumber | номер, на который поступил звонок (параметр доступен только при входящем звонке) |
| internalNumber | внутренний номер сотрудника (параметр доступен только при исходящем звонке) |
| externalNumber | телефонный номер клиента |
| companyID | номер компании в виртуальной АТС Binotel |
| callType | тип звонка: входящий - 0, исходящий - 1 |

<a id="json-webhook"></a>
### Структура данных JSON ответа с WebHook-а

| Parameter | Description |
| --- | --- |
| name | имя клиента будет отображенно на телефоне сотрудника и в плагине для Chrome. Рекомендуем использовать до 43 символов (ограничение в плагине для Chrome). |
| description | дополнительное описание в нотификации плагина для Chrome. Рекомендуем использовать до 70 символов. Ограничение в плагине для Chrome около 115 символов в 3-х строках. Описание сдвигает стандартную информацию в этом поле. |
| customerData[assignedToEmployeeEmail] | email отвественного сотрудника в MyBinotel для обработки входящего звонка |
| customerData[assignedToEmployeeNumber] | email отвественного сотрудника в MyBinotel для обработки входящего звонка |
| customerData[assignedToEmployeeID] | идентификатор отвественного сотрудника в MyBinotel для обработки входящего звонка |
| customerData[linkToCrmUrl] | ссылка, которая будет отображатся сотруднику в плагине для Chrome |
| customerData[linkToCrmTitle] | текст ссылки, которая будет отображатся сотруднику в плагине для Chrome |
| customerData[linkToCrm2Url] | ссылка №2, которая будет отображатся сотруднику в плагине для Chrome |
| customerData[linkToCrm2Title] | текст ссылки №2, которая будет отображатся сотруднику в плагине для Chrome |
| routeData[type] | тип сценария (route - обычный сценарий, routeWithTime - временной сценарий) |
| routeData[id] | идентификатор сценария |

<a id="api-call-completed"></a>
## API CALL COMPLETED

Используется для уведомления Вашего скрипта о каждом завершенном звонке. Обычно используется для интеграции
виртуальной АТС Binotel с Вашей CRM.

Метод HTTP запроса: **POST**

<a id="api-call-completed-7"></a>
### API CALL COMPLETED имеет 7 попыток отправки информации о звонке:

- 1 попытка: сразу после завершения звонка
- 2 попытка: через 20 минут от последней попытки (от завершения звонка: 20 минут)
- 3 попытка: через 40 минут от последней попытки (от завершения звонка: 1 час)
- 4 попытка: через 60 минут от последней попытки (от завершения звонка: 2 часа)
- 5 попытка: через 4 часа от последней попытки (от завершения звонка: 6 часов)
- 6 попытка: через 8 часов от последней попытки (от завершения звонка: 14 часов)
- 7 попытка: через 24 часа от последней попытки (от завершения звонка: 38 часов)

> **ВНИМАНИЕ!**
> Для подтверждения получения информации о звонке нужно вернуть строку:
> **{"status":"success"}**
> Иначе информация о звонке **будет отправлена 7 раз**.

<a id="post-api-call-completed"></a>
### Структура данных POST запроса API CALL COMPLETED

| Parameter | Description |
| --- | --- |
| requestType | тип запроса: apiCallCompleted |
| callDetails | информация о звонке: [cтруктура данных](./rest-api-stats.md#stats) |
