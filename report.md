# Отчет по ДЗ 5

Я нарешал на **10 баллов**

## 4. Готовый инструмент на localhost

- `initialize`:   
###  Команда:
 ```curl.exe -i -N "http://127.0.0.1:8000/mcp" --header "Content-Type: application/json" `
    --header "Accept: application/json, text/event-stream" `
    --header "MCP-Protocol-Version: 2025-11-25" `
    --data "@initialize.json"```  
### Результат:  
`HTTP/1.1 200 OK  
date: Sun, 13 Dec 2026 07:23:21 GMT  
server: uvicorn  
content-type: application/json  
content-length: 275  
      
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}} `
- `notifications/initialized`: моя команда и HTTP-статус  
### Команда:
` curl.exe -i -N "http://127.0.0.1:8000/mcp" --header "Content-Type: application/json" 
    --header "Accept: application/json, text/event-stream" `
    --header "MCP-Protocol-Version: 2025-11-25" `
    --data "@notifications/initialized.json" `
### Результат:  
HTTP/1.1 202 Accepted  
date: Sun, 13 Dec 2026 07:32:48 GMT  
server: uvicorn  
content-type: application/json  
content-length: 0  
- `tools/list`: моя команда и ответ
### Команда:
` curl.exe -i -N "http://127.0.0.1:8000/mcp" --header "Content-Type: application/json" `
        --header "Accept: application/json, text/event-stream" `
        --header "MCP-Protocol-Version: 2025-11-25" `
        --data "@tools\list.json" `
### Результат:  
HTTP/1.1 200 OK  
date: Sun, 13 Dec 2026 07:49:18 GMT  
server: uvicorn  
content-type: application/json  
content-length: 334  

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
- `tools/call`: моя команда и ответ  
### Команда:  
`curl.exe -i -N "http://127.0.0.1:8000/mcp" --header "Content-Type: application/json" `
    --header "Accept: application/json, text/event-stream" `
    --header "MCP-Protocol-Version: 2025-11-25" `
    --data "@tools\call.json" `
### Результат:  
HTTP/1.1 200 OK  
date: Sun, 13 Dec 2026 08:08:15 GMT  
server: uvicorn  
content-type: application/json  
content-length: 131  

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}  
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:  
**Я смотрел на значение properties, т.к. оно пустое значит и аргументы для ping не нужны**  

## 6. Поиск аудитории на localhost

- Вывод тестов:
### После регестрации lookup_club_room()
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok   
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok  
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok  
test_ping (test_ping.PingTests.test_ping) ... ok  

----------------------------------------------------------------------  
Ran 4 tests in 0.001s  
OK  
- Список инструментов после регистрации поиска:
### Вывод tools/list после регистрации lookup_club_room():
    HTTP/1.1 200 OK  
    date: Sun, 13 Dec 2026 08:28:39 GMT  
    server: uvicorn  
    content-type: application/json  
    content-length: 767  
    {"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
**Как видим в списке инструментов появился lookup_club_room"**  
- Мои вызовы для `orbit` и `ORBIT` и оба результата:
### Вызов для `orbit`:  
    `curl.exe -i -N "http://127.0.0.1:8000/mcp" --header "Content-Type: application/json" `
     --header "Accept: application/json, text/event-stream" `
     --header "MCP-Protocol-Version: 2025-11-25" `
     --data "@tools\call.json" `
### Ответ:  
HTTP/1.1 200 OK  
date: Sun, 13 Dec 2026 09:55:26 GMT  
server: uvicorn  
content-type: application/json  
content-length: 135  

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
### Вызов для `ORBIT`:  
    `curl.exe -i -N "http://127.0.0.1:8000/mcp" --header "Content-Type: application/json" `
     --header "Accept: application/json, text/event-stream" `
     --header "MCP-Protocol-Version: 2025-11-25" `
     --data "@tools\call.json" `  
### Ответ:  
HTTP/1.1 200 OK  
date: Sun, 13 Dec 2026 10:01:41 GMT  
server: uvicorn  
content-type: application/json  
content-length: 175  

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
### Команды:  
`docker build -t mcp_server . `  
`docker run --name mcp-server -p 127.0.0.1:8080:8000 mcp_server`
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:
### Результат docker ps: 

CONTAINER ID   IMAGE        COMMAND                  CREATED          STATUS              PORTS                      NAMES  
8ed4bcd885b8   mcp_server   "python3 server.py -…"   15 minutes ago   Up About a minute   127.0.0.1:8080->8000/tcp   mcp-server  

### Результат вызова tools/list:  
HTTP/1.1 200 OK  
date: Sun, 13 Dec 2026 11:00:48 GMT  
server: uvicorn  
content-type: application/json  
content-length: 767  

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

### Результат вызова в tools/call функции lookup_club_room для клуба `orbit`: 
HTTP/1.1 200 OK  
date: Sun, 13 Dec 2026 11:05:05 GMT  
server: uvicorn   
content-type: application/json  
content-length: 135  
 
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов): 
**В работе я использовал Codex CLI и модель GPT-6.2-Sol**  
Я локально запустил **Docker container** с сервером и добавил его в список mcp серверов codex командой `codex mcp add club-server --url http://127.0.0.1:18000/mcp` после чего агент уже увидел сам mcp сервер  
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
### Скриншоты - список mcp серверов у Codex CLI и диалог с агентом  



![Список](screenshot1.bmp)

![Диалог](screenshot.png)