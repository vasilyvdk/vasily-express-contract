# vasily-express-contract

Контракты запросов и ответов для Express с ядром Rust/N-API.
Схемы помогают проверять входные данные, ограничивать поля ответа и
генерировать OpenAPI и TypeScript.

## Возможности

- Схемы для параметров, query, тела и заголовков.
- Проверка и проекция ответов.
- CLI для проверки контрактов и генерации документов.
- Примеры с метриками, ограничениями очередей и проверками состояния.

## Пример маршрута

```js
const express = require('express');
const { createContractRouter, createContractJsonParser, schema: s } =
  require('vasily-express-contract');
const app = express();
const api = createContractRouter({ maxBodySize: 64 * 1024 });
app.use(createContractJsonParser({ maxBodySize: api.maxBodySize }));
api.define({
  method: 'POST', path: '/users',
  input: { body: s.object({ name: s.string({ minLength: 1 }) }) },
  output: s.object({ id: s.integer(), name: s.string() }),
  handler: ({ body }) => ({ id: 1, name: body.name }),
});
app.use(api.expressRouter);
app.listen(3000, '127.0.0.1');
```

Пример использует фиксированный ID. Для запуска сначала получите архив,
поместите его в каталог приложения и установите через
`npm install ./vasily-express-contract-0.1.0.tgz express`.

## Платный доступ к сборкам

Для получения готового архива и обновлений свяжитесь с
[владельцем](https://github.com/vasily19921992) по контактам в его профиле GitHub.
После согласования условий и оплаты доступ к
закрытым релизам выдаётся вручную. Условия поддержки согласуются отдельно.
В состав сборок входит лицензия MIT. Она допускает копирование, изменение
и распространение с сохранением уведомлений.

## Платформы

Полные релизы рассчитаны на Windows x64, macOS x64/arm64 и Linux x64/arm64
с glibc. Требуются Node.js 20.17+ и Express 4.18 или 5. Alpine/musl
не поддерживается. Результаты производительности зависят от нагрузки.
