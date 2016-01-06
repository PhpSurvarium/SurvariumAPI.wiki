## Answers
API answers are JSON objects.  
API отвечает в формате JSON.  

## Errors
Errors indicated by response status code >= 400 and JSON error message in body.  
Ошибки можно идентифицировать по коду ответа >= 400 и описанию ошибки в теле ответа.  

## RPS (requests per seconds)
At the moment API allows to receive maximum 5 requests per second from a host.  
На данный момент API разрешает до 5 запросов в секунду с одного хоста.

## Oldest available data
Самые давние данные  
* match – `2253073`  
* detailed player actions in match – `3096798` (матчи с доступной расширенной статистикой)

## i18n
Available `language` values is  
Доступные значения параметра `language`  
* `english` (default)
* `russian`

## Ammunition
Ammunition will be `false` before each patch release because of auto-moving them to inventory.  
Аммуниция будет иметь значение `false` перед каждой раскаткой игрового патча по причине автоматического перекладывания вещей в инвентарь.

## Player credentials
There is no way to fetch players SteamID because of privacy.  
Получить SteamID через API невозможно, т.к. это конфиденциальная информация.

## Account details
There is no way to fetch details from forum profiles. Not yet.  
На данный момент невозможно получить данные из профилей форума. Пока что.

## GetNewMatches
Returns a hash of `matchId:import_date`, not `matchId:match_start`.
Возвращает хэш вида `ID_матча:дата_импорта`, а не `ID_матча:дата_начала_матча`.