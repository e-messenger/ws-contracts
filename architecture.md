# AsyncAPI WebSocket Contract Structure

## main.yaml

**main.yaml** — это главный файл контракта.

### Что хранится в main.yaml

В этом файле находится:

- версия AsyncAPI;
- метаинформация о контракте (`info`);
- описание серверов (`servers`);
- описание каналов (`channels`);
- описание операций (`operations`);
- схема аутентификации (`security`, если используется).

### Зачем нужен main.yaml

`main.yaml` отвечает за верхнюю карту WebSocket API:

- какие события существуют;
- по каким именам они идут;
- кто их отправляет;
- кто их получает;
- к каким `message definitions` они привязаны.

### Что в main.yaml хранить не нужно

В `main.yaml` не нужно хранить:

- большие payload-схемы;
- повторяющиеся DTO;
- подробные структуры данных для каждого события.

Для этого существуют `events/` и `shared/`.

---

## events/

Папка **events/** хранит _message definitions_.

### Что такое message definition

Message definition — это описание конкретного сообщения как части публичного API.

Оно отвечает на вопросы:

- как называется событие;
- что это за сообщение;
- какой у него payload;
- какой смысл у этого сообщения в API.

### Что лежит в events/

Файлы в `events/` сгруппированы по доменам, а не по одному событию на файл.

Примеры:

- `events/chat.yaml` — все chat-related сообщения;
- `events/presence.yaml` — presence-события;
- `events/webrtc.yaml` — signaling-события;
- `events/error.yaml` — ошибки.

### Почему events/ нужен отдельно

Потому что событие — это больше, чем просто структура данных.

Например:

- `chat.send`
- `new-message`
- `user.presence.updated`

могут ссылаться на payload-схемы,  
но сами по себе являются отдельными API-сущностями.

### Что хранится в events/\*.yaml

Обычно внутри `events/*.yaml` лежат:

- `name`
- `title`
- `summary`
- `contentType`
- `payload`

### Как думать про events/

Если `shared/` отвечает на вопрос:

> "Как выглядит payload?"

то `events/` отвечает на вопрос:

> "Что это за сообщение в API?"

---

## shared/

Папка **shared/** хранит переиспользуемые payload schemas.

### Зачем нужен shared

Одинаковые структуры данных не должны копироваться в нескольких сообщениях.

Например:

- payload нового сообщения;
- payload typing state;
- payload presence snapshot;
- payload webrtc signal.

Если хранить их прямо в `events/`, контракт быстро начнёт дублироваться.

### Что хранится в shared/

В `shared/` лежат именно схемы данных:

- объекты;
- массивы;
- поля;
- required properties;
- enum values;
- reusable primitives.

### Примеры

- `OpenChatPayload`
- `SendMessagePayload`
- `MessageNotificationPayload`
- `PresenceSnapshotPayload`
- `PresenceUpdatedPayload`
- `WebrtcSignalPayload`
- `ChatErrorPayload`

### Как думать про shared/

`shared/` — это слой shape данных.

Он отвечает на вопрос:

> "Как устроен payload?"

---

## Разделение ответственности

### main.yaml

Отвечает за:

- структуру всей спецификации;
- верхний уровень API;
- `channels`;
- `operations`;
- связь между событиями.

---

### events/

Отвечает за:

- message definitions;
- API-смысл сообщений;
- связь события с payload schema.

---

### shared/

Отвечает за:

- переиспользуемые структуры данных;
- общие payload schemas;
- единый формат DTO.

---

## Channel

**Channel** — это логический канал обмена сообщениями.

В нашем проекте channel соответствует публичному имени Socket.IO события.

### Примеры channel:

- `chat.open`
- `chat.send`
- `new-message`
- `user.presence.updated`
- `webrtc.signal`

### Что описывает channel

Channel отвечает на вопрос:

> "По какому имени передаётся сообщение?"

То есть:

- имя события;
- логическая точка входа/выхода сообщения.

---

## Operation

**Operation** описывает действие над channel.

Она отвечает на вопрос:

> "Кто и как использует этот channel?"

### Типы operation:

- `send`
- `receive`

### Примеры operation:

- клиент `send` `chat.send`
- клиент `receive` `new-message`
- клиент `send` `user.presence.get`
- клиент `receive` `user.presence.snapshot`

### Зачем нужен operation

Потому что одного имени события недостаточно.

Одно и то же имя может использоваться в разных направлениях.

Например:

`chat.typing` может быть:

- командой от клиента;
- событием от сервера.

Channel в этом случае один,  
а operations — разные.

---

## Как связаны папки и файлы между собой

Связь репозитория выглядит так:

```
shared -> events -> main.yaml
```

### Шаг 1. shared/

Сначала описывается форма данных.

Например:

- `TypingCommandPayload`
- `TypingEventPayload`

---

### Шаг 2. events/

Потом создаётся message definition,  
который использует payload из `shared/`.

Например:

- `chatTypingCommand`
- `chatTypingEvent`

---

### Шаг 3. main.yaml

Потом message definition подключается в:

- `channels`
- `operations`

То есть верхний уровень API собирается из описанных ниже частей.

---

## Почему не делать больше папок

На текущем этапе структура специально упрощена.

Мы не выносим отдельно:

- `channels/`
- `operations/`
- `messages/`

в свои каталоги, потому что это привело бы к избыточной декомпозиции.

Сейчас удобнее:

- держать `channels` и `operations` в `main.yaml`;
- держать messages по доменам в `events/`;
- держать схемы в `shared/`.

Если контракт сильно вырастет,  
структуру можно будет расширить позже.

---

## Практический принцип

### main.yaml

Показывает карту API.

---

### events/

Показывает какие сообщения существуют.

---

### shared/

Показывает как выглядят данные этих сообщений.

---

## Итог

Архитектура `ws-contracts` строится вокруг простой идеи:

- **main.yaml** — верхнеуровневый контракт;
- **events/** — доменные WebSocket-сообщения;
- **shared/** — переиспользуемые payload-схемы.

Это даёт:

- понятную структуру;
- умеренную декомпозицию;
- хорошую читаемость;
- возможность генерации типов;
- удобную эволюцию контракта без переусложнения.
