# Отчёт по ДЗ 5

Целевая оценка — **8**.

## 4. Готовый инструмент на localhost

Четыре команды выполнены в Терминале на исходном сервере курса.

### Инициализация

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"hw5-terminal","version":"1.0"}}}'
```

```text
HTTP/1.1 200 OK
content-length: 275

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "listChanged": false,
        "subscribe": false
      },
      "tools": {
        "listChanged": false
      }
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {
      "name": "Клубное расписание",
      "version": "0.1.0"
    }
  }
}
```

### Уведомление о готовности

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```text
HTTP/1.1 202 Accepted
content-length: 0
```

### Список инструментов

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```text
HTTP/1.1 200 OK
content-length: 334

{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
}
```

### Вызов ping

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

```text
HTTP/1.1 200 OK
content-length: 131

{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "pong",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "pong"
    }
  }
}
```

### Аргументы ping

В `inputSchema` инструмента `ping` указано, что аргументы передаются объектом (`"type": "object"`). В `properties` нет полей, а список обязательных полей `required` отсутствует. Поэтому в `tools/call` передан пустой объект `"arguments": {}`.

## 6. Поиск аудитории на localhost

Поиск сравнивает `club_id` с идентификатором в `schedule.json`. При совпадении он возвращает поле `room`. Функция зарегистрирована рядом с `ping` в [server.py](starter/server.py).

Проверка из каталога `starter/`.

```text
$ python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

Локальный сервер принял `tools/list` и показал `ping` и `lookup_club_room`. Для `tools/call` проверены параметры `{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}` и `{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}`. Ответы — `Б-204` и `Клуб не найден`. В обоих ответах `isError: false`.

<details>
<summary>Ответы локального сервера</summary>

```text
tools/list (HTTP 200, 767 bytes)
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
tools/call (HTTP 200, 135 bytes)
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}
tools/call (HTTP 200, 175 bytes)
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "text": "Клуб не найден",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Клуб не найден"
    }
  }
}
```

</details>

## 8. Контейнер в Docker Desktop

Среда — Docker Desktop на локальном Mac. Сборка выполнялась из `starter/` с [Dockerfile](starter/Dockerfile). Порт опубликован на `127.0.0.1`.

```sh
docker build -t hw5-club-room .
docker run --rm -d --name hw5-club-room -p 127.0.0.1:8000:8000 hw5-club-room
```

Вывод одного сеанса с запущенным контейнером. Запросы к `http://127.0.0.1:8000/mcp` отправлены через `curl`.

```text
2026-12-21 14:52:51 MSK
Docker engine 29.9.3 · Docker Desktop · linux/aarch64

$ docker ps --filter name=hw5-club-room
CONTAINER ID   IMAGE           COMMAND                  CREATED         STATUS        PORTS                      NAMES
4794aa538c6b   hw5-club-room   "python server.py --…"   2 seconds ago   Up 1 second   127.0.0.1:8000->8000/tcp   hw5-club-room

initialize
HTTP/1.1 200 OK
date: Mon, 21 Dec 2026 11:52:51 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

notifications/initialized
HTTP/1.1 202 Accepted
date: Mon, 21 Dec 2026 11:52:51 GMT
server: uvicorn
content-type: application/json
content-length: 0



tools/list
HTTP/1.1 200 OK
date: Mon, 21 Dec 2026 11:52:51 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

tools/call — orbit
HTTP/1.1 200 OK
date: Mon, 21 Dec 2026 11:52:51 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

После проверки контейнер остановлен командой `docker stop hw5-club-room`.
