# Отчет по ДЗ 5

Я выполнил пункты на **8**. Дополнительно проверил диалог с ассистентом через локальный контейнер.

## 4. Готовый инструмент на localhost

Для проверки ping использована копия стартового сервера без регистрации поиска. Команды выполнены в PowerShell 7. Полный журнал также сохранён в [ping-curl.txt](evidence/ping-curl.txt).

```text
'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-client","version":"1.0"}}}' | curl.exe --silent --show-error --include --request POST --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --data-binary '@-' 'http://127.0.0.1:8000/mcp'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 20:31:48 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

'{"jsonrpc":"2.0","method":"notifications/initialized"}' | curl.exe --silent --show-error --include --request POST --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --header 'MCP-Protocol-Version: 2025-11-25' --data-binary '@-' 'http://127.0.0.1:8000/mcp'
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 20:31:48 GMT
server: uvicorn
content-type: application/json
content-length: 0


'{"jsonrpc":"2.0","id":2,"method":"tools/list"}' | curl.exe --silent --show-error --include --request POST --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --header 'MCP-Protocol-Version: 2025-11-25' --data-binary '@-' 'http://127.0.0.1:8000/mcp'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 20:31:48 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}

'{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}' | curl.exe --silent --show-error --include --request POST --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --header 'MCP-Protocol-Version: 2025-11-25' --data-binary '@-' 'http://127.0.0.1:8000/mcp'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 20:31:48 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

В `inputSchema` у `ping` пустой объект `properties` и нет обязательных полей, поэтому передан `arguments: {}`. У уведомления нет `id`, сервер вернул HTTP 202 без тела. Согласованная версия — 2025-11-25.

## 6. Поиск аудитории на localhost

Реализован точный поиск по `club_id` и регистрация `lookup_club_room`.

Команда из `starter`

```powershell
python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

Список инструментов и оба вызова сохранены в [local-curl.txt](evidence/local-curl.txt). В `tools/list` присутствуют `ping` и `lookup_club_room`, у поиска обязательный строковый параметр `club_id`. Вызов с `orbit` вернул `Б-204`, с `ORBIT` — `Клуб не найден`. В обоих ответах `isError: false`.

## 8. Контейнер

Использован локальный ПК с Docker Desktop (Linux containers), что допускается условием. Dockerfile находится в [starter/Dockerfile](starter/Dockerfile). Команды из `starter`

```powershell
docker build --tag hse-ipr-hw5-mcp:local .
docker run --detach --name hse-ipr-hw5-demo --publish 127.0.0.1:8000:8000 hse-ipr-hw5-mcp:local
docker ps --filter "name=hse-ipr-hw5-demo" --format "table {{.Names}}	{{.Image}}	{{.Status}}	{{.Ports}}"
```

```text
NAMES              IMAGE                   STATUS              PORTS
hse-ipr-hw5-demo   hse-ipr-hw5-mcp:local   Up About a minute   127.0.0.1:8000->8000/tcp
```

[docker-curl.txt](evidence/docker-curl.txt) содержит обмен с контейнером, включая `tools/list` и вызов `orbit` с результатом `Б-204`.

