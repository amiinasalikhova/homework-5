# Отчет по ДЗ 5

Салихова Амина Ильшатовна

Я нарешала на 8

## 4. Готовый инструмент на localhost

запустила сервер на localhost, сначала согласовала версию протокола 2025-11-25

initialize

curl -i http://127.0.0.1:8000/mcp \\  
  -H 'Content-Type: application/json' \\  
  -H 'Accept: application/json, text/event-stream' \\  
  -d '{  
    "jsonrpc": "2.0",  
    "id": 1,  
    "method": "initialize",  
    "params": {  
      "protocolVersion": "2025-11-25",  
      "capabilities": {},  
      "clientInfo": {"name": "my-client", "version": "1.0"}  
    }  
  }'

HTTP/1.1 200 OK  
date: Sun, 20 Dec 2026 17:37:51 GMT  
server: uvicorn  
content-type: application/json  
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

notifications/initialized

curl -i http://127.0.0.1:8000/mcp \\  
  -H 'Content-Type: application/json' \\  
  -H 'Accept: application/json, text/event-stream' \\  
  -H 'MCP-Protocol-Version: 2025-11-25' \\  
  -d '{  
    "jsonrpc": "2.0",  
    "method": "notifications/initialized"  
  }'

HTTP/1.1 202 Accepted  
date: Sun, 20 Dec 2026 17:38:52 GMT  
server: uvicorn  
content-type: application/json  
content-length: 0

tools/list

curl -i http://127.0.0.1:8000/mcp \\  
  -H 'Content-Type: application/json' \\  
  -H 'Accept: application/json, text/event-stream' \\  
  -H 'MCP-Protocol-Version: 2025-11-25' \\  
  -d '{  
    "jsonrpc": "2.0",  
    "id": 2,  
    "method": "tools/list"  
  }'

HTTP/1.1 200 OK  
date: Sun, 20 Dec 2026 17:39:54 GMT  
server: uvicorn  
content-type: application/json  
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}

tools/call

curl -i http://127.0.0.1:8000/mcp \\  
  -H 'Content-Type: application/json' \\  
  -H 'Accept: application/json, text/event-stream' \\  
  -H 'MCP-Protocol-Version: 2025-11-25' \\  
  -d '{  
    "jsonrpc": "2.0",  
    "id": 3,  
    "method": "tools/call",  
    "params": {  
      "name": "ping",  
      "arguments": {}  
    }  
  }'

HTTP/1.1 200 OK  
date: Sun, 20 Dec 2026 17:40:07 GMT  
server: uvicorn  
content-type: application/json  
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}

у ping в inputSchema поле properties пустое, поэтому передала пустой объект arguments

## 6. Поиск аудитории на localhost

добавила поиск по точному совпадению club_id. Для поиска inputSchema требует строку club_id, проверила orbit и ORBIT, поиск учитывает регистр

Вывод тестов

.venv/bin/python -m unittest discover -s tests -v

test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok  
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok  
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok  
test_ping (test_ping.PingTests.test_ping) ... ok

\----------------------------------------------------------------------  
Ran 4 tests in 0.000s

OK

Список инструментов после регистрации поиска

curl -i http://127.0.0.1:8000/mcp \\  
  -H 'Content-Type: application/json' \\  
  -H 'Accept: application/json, text/event-stream' \\  
  -H 'MCP-Protocol-Version: 2025-11-25' \\  
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'

HTTP/1.1 200 OK  
date: Sun, 20 Dec 2026 17:44:41 GMT  
server: uvicorn  
content-type: application/json  
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

Вызов для orbit

curl -i http://127.0.0.1:8000/mcp \\  
  -H 'Content-Type: application/json' \\  
  -H 'Accept: application/json, text/event-stream' \\  
  -H 'MCP-Protocol-Version: 2025-11-25' \\  
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'

HTTP/1.1 200 OK  
date: Sun, 20 Dec 2026 17:45:03 GMT  
server: uvicorn  
content-type: application/json  
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

Вызов для ORBIT

curl -i http://127.0.0.1:8000/mcp \\  
  -H 'Content-Type: application/json' \\  
  -H 'Accept: application/json, text/event-stream' \\  
  -H 'MCP-Protocol-Version: 2025-11-25' \\  
  -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'

HTTP/1.1 200 OK  
date: Sun, 20 Dec 2026 17:45:10 GMT  
server: uvicorn  
content-type: application/json  
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}

## 8. Контейнер на ВМ

контейнер запустила на своем Mac в Docker Desktop, как разрешено в задании. Внутри контейнера сервер слушает 0.0.0.0:8000, с ноутбука доступен через 127.0.0.1:8000

Dockerfile

FROM python:3.14-slim  
WORKDIR /app

COPY requirements.txt .  
RUN pip install -r requirements.txt

COPY server.py tools.py schedule.json ./

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]

Команды сборки и запуска

docker build -t club-mcp .  
docker run -d --name club-server -p 127.0.0.1:8000:8000 club-mcp  
docker ps

CONTAINER ID   IMAGE      COMMAND                  CREATED         STATUS         PORTS                      NAMES  
6355fdde2f49   club-mcp   "python server.py --…"   3 minutes ago   Up 3 minutes   127.0.0.1:8000->8000/tcp   club-server

Проверка сервера в Docker

curl -i http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"my-client","version":"1.0"}}}'

HTTP/1.1 200 OK  
date: Sun, 20 Dec 2026 17:59:16 GMT  
server: uvicorn  
content-type: application/json  
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

curl -i http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'

HTTP/1.1 202 Accepted  
date: Sun, 20 Dec 2026 17:59:16 GMT  
server: uvicorn  
content-type: application/json  
content-length: 0

curl -i http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'

HTTP/1.1 200 OK  
date: Sun, 20 Dec 2026 17:59:16 GMT  
server: uvicorn  
content-type: application/json  
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

curl -i http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'

HTTP/1.1 200 OK  
date: Sun, 20 Dec 2026 17:59:16 GMT  
server: uvicorn  
content-type: application/json  
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

## 10. Вопрос ассистенту

Задание на 10 баллов не выполнялось
