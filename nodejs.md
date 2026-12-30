# Node.js: план на ~6 месяцев (16 учебных недель, 26 календарных при 8 ч/неделю) до уровня Senior

Ритм: **8 часов в неделю = 4 сессии по ~2 ч** (например, 3 будних вечера + одна в выходные). Одна сессия = один учебный день плана; блок «Выходные» (мини-проект, повторение, Senior-практика, ~3,5 ч) делится на две сессии. Одна «неделя плана» ≈ 1,7 календарной недели (~13,5 ч); дни с пометкой **2 сессии** тяжелее обычного и закладываются на два захода.
Каждый день: **Теория** → **Задание** → **Самопроверка** (ответить вслух, без подсказок).
Отмечайте `[x]` по мере прохождения.

**Структура:**
- **Блок 1 (недели плана 1–4)** — фундамент: JS, V8, event loop, модули, TypeScript, async, Node API, сеть.
- **Блок 2 (недели плана 5–8)** — веб и данные: API design, Express (на HREG), миграция HREG на NestJS, MongoDB/PostgreSQL/Redis, auth, тестирование, архитектура.
- **Блок 3 (недели плана 9–12)** — продакшен: производительность, распределённые системы, observability, безопасность, деплой, system design.
- **Блок 4 (недели плана 13–16)** — облако (AWS): IAM, сеть, Terraform, деплой HREG на ECS/Fargate, управляемые БД/очереди/секреты, стоимость, надёжность и disaster recovery.

**Фреймворки:** основной — **NestJS**, на нём строится весь сквозной проект. **Express** изучается отдельно как исключение:
это самый распространённый фреймворк и платформа по умолчанию под Nest, поэтому его модель middleware и обработки ошибок
нужно знать. Fastify встречается только как HTTP-адаптер Nest для оптимизации; Koa/Hapi/Feathers в план не входят.

**Сквозной проект (недели 5–12): миграция `sbx-hreg-be` (Express + MongoDB) на NestJS.**
Это ваше рабочее приложение «HR emails: server part»: SAML-вход, прокси к EPAM API (OIDC client credentials),
CRUD по recognitions / categories / newcomers / countries / departments, статистика писем (`emailsAnalytics`),
выгрузка в Excel; клиент — `sbx-hreg-ui`. Растёт так: baseline и characterization-тесты на Express →
Nest-версия в новом каталоге `sbx-hreg-nest` → Mongo-практика + Postgres + Redis → SAML и роли в Nest →
модульный монолит с тестами → оптимизация → новый сервис уведомлений (очередь, outbox) → метрики/трейсинг →
Docker/k8s/GitLab CI + одна Lambda → деплой в AWS (блок 4).

**Правила проекта:**
- Оригинал `sbx-hreg-be` **не меняем** (кроме baseline-тестов недели 5) — он эталон: те же тесты и Pact-контракты
  должны проходить на обеих версиях, замеры производительности сравниваются с ним.
- Каждый день практики делается в `sbx-hreg-nest`; если тема в HREG естественно не встречается, задание помечено
  «ради практики» — это честное расширение приложения, а не часть оригинала.

**Что в HREG уже есть для практики:**

| Тема плана | Где в HREG |
|---|---|
| DI, слои, паттерны | `new XService()` в каждом хендлере, `model = XModel` в конструкторе сервиса |
| Middleware, ошибки | `middlewares/`, `decorators/catchError.ts`, `{ status, message }` через `next()` |
| Конфигурация | `loaders/envInit.ts`, `process.env['X']!` по всему коду |
| Mongo, транзакции, атомарность | `emailsAnalytics.vote` (`$inc`), `recognition.updateList` (`bulkWrite`), `updateCategoryList` (`deleteMany` + `create`) |
| Auth, сессии | `auth/saml` (passport-saml, сессия, cookie `secure`/`sameSite`), `isUserAuthenticated` |
| Внешний API, resilience | `auth/openid/client.ts` + `employees/` (токен client credentials, `searchBatch`) |
| Streams, память, CPU | `excel/` (`/recognitionsExcel`, exceljs) |
| Health, shutdown, Docker, CI | `/health`, `server.ts`, `Dockerfile`, `.gitlab-ci.yml` |

**Что в HREG нет и добавляется ради практики:** Postgres-версия слоя данных (неделя 6), JWT для машинного доступа
(неделя 7), сервис `hreg-notifications` с брокером и outbox, GraphQL и WebSocket (неделя 10), Lambda (неделя 12).

**Стартовый backlog — наблюдения по коду оригинала** (каждое сначала подтвердить тестом, потом чинить в Nest-версии):
1. `middlewares/handleError.ts` принимает 3 аргумента, а Express считает error-middleware только функции с 4 — похоже, он не вызывается.
2. `req.query`/`req.body` почти без валидации попадают в Mongo-фильтры и `updateOne` (NoSQL-инъекция, mass assignment); `limit` без верхней границы.
3. `updateCategoryList`: `deleteMany`, затем `create` — не атомарно, при сбое второго шага данные потеряны.
4. `express-session` без `store` (MemoryStore), в сессии весь профиль; в `auth/saml/middleware.ts` это отмечено комментарием.
5. `employees/searchBatch` запускает неограниченный `Promise.all`; `OpenIDClient.initToken` не защищён от гонки при обновлении токена.
6. Нет graceful shutdown; `db()` вызывается уже после `listen`; `/health` один, без разделения на liveness/readiness.
7. Тестов нет (`server.test.js` проверяет `1 + 1`).
8. Устаревшие зависимости (mongoose 5, nodemon 1, exceljs 3, dotenv 8).
9. `wantAssertionsSigned: false` и `wantAuthnResponseSigned: false` в SAML-стратегии.

**Senior-практика по выходным:** одна задача system design (45–60 мин, нарисовать схему, оценить нагрузку,
назвать trade-offs) и одна инженерная практика (ADR, code review, postmortem и т.п.).

### Что значит «Senior» в этом плане
К концу плана вы должны уметь:
- объяснить, что происходит внутри Node (V8, libuv, GC, event loop), и диагностировать по этому знанию проблемы в проде;
- спроектировать API и структуру сервиса, выбрать хранилище, обосновать решение в ADR;
- работать с БД на уровне индексов, планов запросов, транзакций и безопасных миграций;
- построить надёжное взаимодействие сервисов: очереди, идемпотентность, outbox, ретраи, circuit breaker;
- найти и устранить CPU-узкое место и утечку памяти, доказать результат цифрами;
- выстроить стратегию тестирования, observability (SLO, алерты) и безопасность (OWASP, supply chain);
- довести сервис до продакшена: Docker, k8s, CI/CD, zero-downtime деплой;
- развернуть сервис в облаке кодом (Terraform), с минимальными правами IAM, приватной сетью, управляемыми БД/очередями/секретами, и объяснить его стоимость и план восстановления;
- провести system design-интервью и code review, менторить и документировать решения.


### Календарь при 8 часах в неделю

Блоки 1–3: ~162 ч ≈ 20 календарных недель + 2 недели буфера = 22 недели. Блок 4: 4 недели плана по 8 ч = 4 календарные недели. Итого **26 недель (~6 месяцев)**. Границы приблизительны: недели плана пересекаются.

| Календарные недели | Неделя плана | Фокус |
|---|---|---|
| 1–2 | 1 | Core JS, V8, GC, event loop, CLI |
| 3–4 | 2 | Модули, npm/pnpm, публикация, TypeScript, линтеры |
| 4–5 | 3 | Events, async, ошибки, graceful shutdown |
| 6–7 | 4 | Node API, потоки, HTTP/TLS, undici, WebSocket |
| 8–9 | 5 | Web API, паттерны, Express на HREG, старт Nest-миграции |
| 10–11 | 6 | Mongo/Postgres, транзакции, Redis, выбор хранилища |
| 12–13 | 7 | Nest глубже, Swagger, SAML, роли |
| 14–15 | 8 | Тесты, Pact, k6, архитектура, DDD |
| 16–17 | 9 | Отладка, профилирование, утечки, оптимизация |
| 18–19 | 10 | Очереди, outbox, resilience, GraphQL, real-time |
| 19–21 | 11 | Observability, OWASP, supply chain, секреты |
| 21–22 | 12 | Docker, k8s, CI/CD, Lambda, system design |
| 23 | 13 | AWS: IAM, Terraform, VPC и сеть |
| 24 | 14 | Деплой HREG на ECS/Fargate, CI/CD в AWS, EKS |
| 25 | 15 | RDS/Mongo, ElastiCache, S3, SQS/SNS, секреты и KMS |
| 26 | 16 | CloudWatch/OTel, надёжность и DR, стоимость, Well-Architected |

**Правила, чтобы план не развалился:**
- День не уложился в 2 часа — переносите остаток на следующую сессию, а не пропускайте задание.
- Самопроверку отвечайте вслух сразу после задания.
- Дни с пометкой **2 сессии** и вся неделя 10 планируются на два захода.
- Раз в 4 недели — одна лёгкая сессия на повторение вопросов самопроверки.
- Если нужно быстрее, сокращайте темы, а не время на задания; кандидаты: неделя 2 (публикация пакета, monorepo), GraphQL и real-time (неделя 10), Serverless (неделя 12). Ядро: недели 1, 3, 5–9, 11. В блоке 4 при нехватке времени оставьте недели 13–14 (IAM, Terraform, сеть, деплой) и 16 (стоимость и DR).

---

# Блок 1. Фундамент

## Неделя 1. Core JS, V8, GC, Event Loop, CLI

### День 1 — Core JS refresh
- [ ] **Теория:** scope и closures, `this` (4 правила + стрелки), прототипная цепочка, `class` как сахар, `#private`, `Object.create`, getters/setters, `Symbol.iterator`/`Symbol.asyncIterator`, генераторы, `WeakMap`/`WeakRef`/`FinalizationRegistry`, `using`/`Symbol.dispose` (explicit resource management).
- [ ] **Задание:** реализовать без `class` (через прототипы) `EventLog` с методами `add`, `[Symbol.iterator]`; потом то же через `class` с `#private` полями. Написать генератор `range(start, end, step)` и async-генератор, читающий страницы из фейкового API.
- **Самопроверка:**
  - Чем `__proto__` отличается от `prototype`?
  - Что выведет `const o = { f() { return () => this } }; o.f()()` и почему?
  - Когда `WeakMap` предпочтительнее `Map`? Почему на `FinalizationRegistry` нельзя строить логику?

### День 2 — Архитектура Node и V8
- [ ] **Теория:** Node = V8 + libuv + bindings + JS stdlib. V8: Ignition (bytecode) → Sparkplug/Maglev → TurboFan, деоптимизации. Hidden classes (shapes) и inline caches; моно/поли/мегаморфные вызовы. Как устроены строки (cons/sliced strings) и числа (Smi vs HeapNumber).
- [ ] **Задание:** бенчмарк: функция, суммирующая поле `x` у 1M объектов одинаковой формы vs объектов с разным порядком полей. Запустить с `--trace-opt --trace-deopt`, посмотреть на деоптимизации.
- **Самопроверка:**
  - Почему добавление полей в разном порядке замедляет код?
  - Что такое деоптимизация и что её вызывает?
  - Какие части Node написаны на C/C++ и зачем?

### День 3 — GC в V8
- [ ] **Теория:** generational GC: young generation (Scavenge, semi-space), old generation (Mark-Sweep-Compact, incremental/concurrent marking), stop-the-world паузы. `--max-old-space-size`, `--max-semi-space-size`, влияние размера young gen на throughput.
- [ ] **Задание:** скрипт, создающий много короткоживущих объектов, и скрипт с растущим массивом. Запустить оба с `--trace-gc`, сравнить частоту Scavenge vs Mark-Compact. Вывести `process.memoryUsage()` до/после. Поэкспериментировать с `--max-semi-space-size`.
- **Самопроверка:**
  - Почему большинство объектов умирает молодыми и как GC это использует?
  - Что такое `heapUsed`, `heapTotal`, `rss`, `external`, `arrayBuffers`?
  - Что произойдёт при достижении `max-old-space-size`?

### День 4 — Event Loop и libuv
- [ ] **Теория:** фазы libuv: timers → pending callbacks → idle/prepare → poll → check → close. Microtask queue (Promises) и `process.nextTick` queue — между каждым callback. Thread pool (`UV_THREADPOOL_SIZE`, по умолчанию 4): fs, `dns.lookup`, crypto, zlib. Сеть — через epoll/kqueue/IOCP, без пула. Event loop utilization (`performance.eventLoopUtilization`).
- [ ] **Задание:** 10 задачек «порядок вывода» (смесь `setTimeout`, `setImmediate`, `nextTick`, `Promise.then`, `queueMicrotask`, внутри и вне I/O callback). Сначала предсказать, потом запустить. Отдельно: 8 параллельных `crypto.pbkdf2` при `UV_THREADPOOL_SIZE=4` и `=8` — замерить время.
- **Самопроверка:**
  - Почему порядок `setTimeout(0)` vs `setImmediate` недетерминирован в main, но детерминирован внутри I/O callback?
  - Чем опасен рекурсивный `process.nextTick`?
  - Как забитый thread pool может замедлить никак не связанные HTTP-запросы?

### День 5 — CLI и NVM
- [ ] **Теория:** `node -e`, `-p`, `--watch`, `--env-file`, `--run`, `--inspect(-brk)`, `--test`, `NODE_OPTIONS`, `process.argv`, `util.parseArgs`, `util.styleText`, exit codes, stdin/stdout/stderr. NVM: `nvm install --lts`, `nvm use`, `.nvmrc`, `nvm alias default`; график LTS-релизов и политика обновления версий в команде.
- [ ] **Задание:** CLI-утилита `loopwatch` на `util.parseArgs`: флаги `--interval`, `--threshold`, печатает задержку event loop через `perf_hooks.monitorEventLoopDelay` (p50/p99) и ELU, корректный exit code при превышении. Добавить `.nvmrc` и `engines` в `package.json`.
- **Самопроверка:**
  - Как передать флаг V8 через переменную окружения?
  - Чем `process.exit()` хуже, чем выставить `process.exitCode`?
  - Что значит «Active LTS» vs «Maintenance LTS» и когда переходить на новую мажорную версию?

### Выходные
- [ ] Довести `loopwatch` и опубликовать на GitHub. Перерешать задачки по event loop, в которых ошиблись.
- [ ] **HREG, старт проекта:** запустить `sbx-hreg-be` локально, составить карту роутов (`loaders/api.ts`) и схему зависимостей (Mongo, IdP, EPAM API), выписать из «Стартового backlog» то, что уже понятно после недели 1 (нет graceful shutdown, порядок `listen` → `db()`).
- [ ] **Senior-практика:** написать короткую внутреннюю заметку «Как работает event loop и почему CPU-код в обработчике запроса — плохо» так, чтобы её понял джун. Объяснение — ключевой навык senior.

---

## Неделя 2. Modules, NPM, Publishing, TypeScript, Tooling

### День 1 — CommonJS, ESM и interop
- [ ] **Теория:** CJS: module wrapper, `require.cache`, алгоритм резолвинга, `module.exports` vs `exports`, циклические зависимости. ESM: статический анализ, live bindings, top-level await, `import.meta.dirname/filename`, `type: "module"`, `.mjs/.cjs`. Interop: `import cjs` (default = module.exports), `require(esm)` (синхронный ESM без TLA). `exports`/`imports` в `package.json`, conditional exports (`import`/`require`/`types`/`default`), module customization hooks.
- [ ] **Задание:** воспроизвести циклическую зависимость a ↔ b в CJS и в ESM, объяснить разницу. Написать мини-`require` (читает файл, оборачивает, `vm.runInThisContext`, кэширует). Пакет с `exports` для двух entry points (`.` и `./utils`), закрыть приватные пути, проверить из ESM и CJS.
- **Самопроверка:**
  - Почему `exports = {...}` не работает?
  - Что такое live binding — пример, где это видно?
  - Что такое dual package hazard и как его избежать?

### День 2 — NPM, pnpm, monorepo
- [ ] **Теория:** semver (`^`, `~`, ranges, pre-release), lockfile и зачем коммитить, `npm ci` vs `npm install`, типы зависимостей (`peer`, `optional`), `overrides`, lifecycle scripts и их риски, `npx`, `npm ls`/`explain`/`dedupe`. pnpm: content-addressable store, строгий `node_modules`, phantom deps. Monorepo: workspaces, Turborepo/Nx (кэш задач, affected), версионирование через changesets.
- [ ] **Задание:** monorepo на pnpm workspaces: `packages/core` + `packages/cli`, cli зависит от core. Настроить Turborepo-пайплайн `build → test` с кэшем. Найти через `pnpm why`/`npm explain`, почему установлен транзитивный пакет.
- **Самопроверка:**
  - Что установит `^0.2.3`? А `^1.2.3`?
  - Когда нужен `peerDependencies`?
  - Какие проблемы hoisting решает pnpm?

### День 3 — Публикация модуля
- [ ] **Теория:** `npm pack` (проверить содержимое!), `files`, `main`/`exports`/`types`, scoped пакеты и `--access public`, `npm version`, dist-tags (`next`, `beta`), `npm deprecate`, provenance и trusted publishing из CI, 2FA. Dual ESM/CJS сборка (tsup/tsc), проверка через `publint` и `are-the-types-wrong`.
- [ ] **Задание:** поднять локальный Verdaccio, опубликовать `@me/loopwatch` с dual-сборкой и `.d.ts`, выпустить `1.1.0-beta.0` под тегом `beta`, установить в другом проекте. Прогнать `publint`.
- **Самопроверка:**
  - Как убедиться, что в пакет не попали секреты/тесты?
  - Чем `npm unpublish` ограничен и почему лучше `deprecate`?
  - Что даёт provenance потребителю пакета?

### День 4 — TypeScript для бэкенда
- [ ] **Теория:** строгий `tsconfig` (`strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `verbatimModuleSyntax`, `module`/`moduleResolution: NodeNext`, `erasableSyntaxOnly`). Generics с ограничениями, conditional и mapped types, `infer`, template literal types, discriminated unions и exhaustive check через `never`, branded types для ID, `satisfies`, type guards и assertion functions. Валидация на границе: zod/valibot и вывод типов из схемы. Способы запуска: native type stripping, `tsx`, `tsc`, swc/esbuild; project references.
- [ ] **Задание:** типизированный `Result<T, E>` и `match` с exhaustive check; branded `RecognitionId`/`CategoryId`/`NomineeId` (в HREG это просто `string`, а у recognition есть и `category: number`, и `category_id: string`), которые нельзя перепутать; типобезопасный `EventEmitter<{ added: [Job]; done: [Job, number] }>`; zod-схема конфига с выведенным типом (переменные HREG: `DB_URI`, `IDP_*`, `OIDC_*`, `SESSION_COOKIE_SECRET_KEY`, `API_EPAM_COM`, `PORT`).
- **Самопроверка:**
  - Почему типы TS не защищают от плохих данных из сети и что с этим делать?
  - Чем `unknown` лучше `any` на границах системы?
  - Какие TS-конструкции не поддерживает type stripping и почему?

### День 5 — Code style, JSDoc, качество кода
- [ ] **Теория:** ESLint flat config, `eslint-plugin-n`, `typescript-eslint` (type-aware правила: `no-floating-promises`, `no-misused-promises`), Prettier (или Biome) и разделение ответственности с линтером, husky + lint-staged, EditorConfig, conventional commits. JSDoc: `@param`, `@typedef`, `@template`, `// @ts-check` + `checkJs`, TypeDoc.
- [ ] **Задание:** подключить ESLint (type-aware) + Prettier + lint-staged в monorepo из дня 2. Специально написать «плавающий» промис и убедиться, что линтер его ловит. Один модуль на чистом JS с JSDoc и `checkJs: true`. **На HREG:** прогнать type-aware правила (`no-floating-promises`, `no-misused-promises`) по `sbx-hreg-be` и разобрать находки.
- **Самопроверка:**
  - Почему `no-floating-promises` — одно из важнейших правил для Node?
  - Как описать generic-функцию в JSDoc?
  - Какие правила вы бы сделали обязательными в команде, а какие — нет, и почему?

### Выходные
- [ ] Ревизия: пакет `@me/loopwatch` — TS strict, линтер, README, CHANGELOG (changesets), тесты на `node:test`, публикация из CI.
- [ ] **Senior-практика:** написать первый ADR (Architecture Decision Record): «npm vs pnpm для monorepo команды» — контекст, варианты, решение, последствия.

---

## Неделя 3. Events, Async, Error Handling, Context

### День 1 — EventEmitter
- [ ] **Теория:** `on`/`once`/`off`/`prependListener`, синхронный вызов listeners, событие `error` (без обработчика → throw), `maxListeners` и предупреждение об утечке, `captureRejections`, `events.once()` и `events.on()` как promise/async iterator, `EventTarget`.
- [ ] **Задание:** свой `MyEmitter` с нуля (on/once/off/emit/error-семантика), прогнать на тех же тестах, что и встроенный. Класс `JobQueue extends EventEmitter` с событиями `added`, `done`, `failed`.
- **Самопроверка:**
  - Listeners вызываются синхронно или асинхронно? Что это значит для порядка кода?
  - Что будет при `emit('error')` без подписчика?
  - Как избавиться от утечки listeners в долгоживущем объекте?

### День 2 — От callbacks к async/await
- [ ] **Теория:** error-first callbacks, `util.promisify`/`callbackify`, Promise состояния, `Promise.all`/`allSettled`/`race`/`any`, `Promise.withResolvers`, async/await, последовательность vs параллельность, `for await`, async iterators как модель потока данных.
- [ ] **Задание:** одна и та же задача (прочитать 3 файла, объединить, записать) тремя стилями. Найти и исправить «случайную последовательность»: `for (...) await` вместо `Promise.all`.
- **Самопроверка:**
  - Чем `allSettled` отличается от `all` при одной ошибке?
  - Почему `await` в `forEach` не работает как ожидается?
  - Что происходит с остальными промисами в `Promise.all`, когда один упал?

### День 3 — Конкурентность, отмена, таймауты
- [ ] **Теория:** ограничение конкурентности (пул задач), `AbortController`/`AbortSignal`, `AbortSignal.timeout()`, `AbortSignal.any()`, поддержка signal в `fetch`, `fs`, `timers/promises`, `events.once`. Retry с exponential backoff + jitter, retry budget. Дедлайны, передаваемые вниз по цепочке вызовов.
- [ ] **Задание:** `pLimit(n)` с нуля. `retry(fn, { retries, signal })` с backoff и jitter. Загрузчик: 50 URL, лимит 5, таймаут на запрос 2 с, общий дедлайн 20 с, отмена по Ctrl+C. **На HREG:** `searchBatch` в `employees/controller.ts` делает `Promise.all` по всем `queries` без лимита — ограничить через `pLimit`, добавить дедлайн и отмену (`signal`).
- **Самопроверка:**
  - Почему jitter важен при массовых ретраях?
  - Что происходит с уже запущенным `fetch` при `abort()`?
  - Какие ошибки ретраить, а какие — нет? Почему ретраи без лимита могут положить зависимость?

### День 4 — Error Handling
- [ ] **Теория:** operational vs programmer errors, иерархия ошибок (`AppError` → `NotFoundError`...), `error.cause`, `AggregateError`, стратегия «упасть и перезапуститься» для programmer errors. `uncaughtException`, `unhandledRejection` (по умолчанию процесс падает), `process.on('warning')`. Ошибки как значения (`Result`) vs исключения — когда что.
- [ ] **Задание:** иерархия ошибок с кодами и `cause`; функция `toHttpError(err)`. Сценарии: необработанный reject, throw в callback, throw в EventEmitter — посмотреть, что падает и как. **На HREG:** сейчас ошибки — это `next({ status, message })` и ручные `res.status(400).json(...)`; описать иерархию для будущего Nest exception filter (формат `{ error: { status, message } }` пока сохранить — его читает UI).
- **Самопроверка:**
  - Почему после `uncaughtException` нельзя продолжать работу?
  - Как сохранить исходную ошибку при оборачивании?
  - Пример operational ошибки и programmer ошибки.

### День 5 — Graceful shutdown и AsyncLocalStorage
- [ ] **Теория:** сигналы `SIGTERM`/`SIGINT`, порядок shutdown: перестать принимать соединения → дождаться активных запросов → закрыть БД/очереди → выйти; таймаут на shutdown; `server.close()` и keep-alive (`closeIdleConnections`). `AsyncLocalStorage` (request context, как работает и чего стоит), `diagnostics_channel` и `tracing channel` — на чём построены APM-инструменты.
- [ ] **Задание:** HTTP-сервер с эндпоинтом, отвечающим через 5 с; graceful shutdown — отправить SIGTERM во время запроса, убедиться, что ответ дошёл. Добавить requestId через ALS в логи. Подписаться на `diagnostics_channel` `http.server.request.start`. **На HREG:** `server.ts` не обрабатывает SIGTERM и не закрывает соединение mongoose — добавить graceful shutdown и проверить на `docker stop`; requestId через ALS подключить к `utils/logger.ts`.
- **Самопроверка:**
  - Почему без обработки SIGTERM в k8s теряются запросы?
  - Что делать, если shutdown завис?
  - Как ALS «теряет» контекст и в каких библиотеках это бывает?

### Выходные
- [ ] Мини-проект: `crawler` — обход сайта на глубину N с лимитом конкурентности, ретраями, дедлайном, отменой и отчётом через EventEmitter-события.
- [ ] **Senior-практика:** сделать code review собственного crawler'а через неделю «чужими глазами»: записать 5+ замечаний по категориям (корректность, читаемость, ошибки, тестируемость).

---

## Неделя 4. Node API и Network

### День 1 — fs, path, process, Buffer
- [ ] **Теория:** `fs/promises` vs sync vs callback API, `fs.watch`, `path` (posix/win32), `os`, `process.env/cwd/hrtime.bigint`, `Buffer` (alloc vs allocUnsafe, кодировки, `subarray`), `TextEncoder/Decoder`, `structuredClone`.
- [ ] **Задание:** утилита `dirsize` — рекурсивный размер каталога с конкурентным обходом, топ-10 по размеру. Сравнить скорость с `fs.readdir({ recursive: true })`.
- **Самопроверка:**
  - Когда sync-методы fs допустимы?
  - Почему `allocUnsafe` быстрее и в чём риск?
  - Чем `subarray` отличается от `slice` у Buffer и TypedArray?

### День 2 — Streams
- [ ] **Теория:** Readable (flowing/paused), Writable, Duplex, Transform, `objectMode`, `highWaterMark`, backpressure (`write()` → false → `drain`), `stream.pipeline` (promises), `Readable.from`, async iteration, `compose`, Web Streams и `Readable.toWeb/fromWeb`.
- [ ] **Задание:** обработать лог на 2+ ГБ: Transform-парсер строк → фильтр по уровню → gzip → файл. Сравнить пиковый RSS с вариантом `readFile`. Специально сломать backpressure и посмотреть на память. Сделать стриминговый экспорт из БД в CSV (пока — из генератора). **На HREG:** `/api/recognitionsExcel` загружает все записи и строит workbook целиком в памяти — переписать на потоковую запись (streaming writer в exceljs + Mongo cursor), сравнить пиковый RSS на 100k записей.
- **Самопроверка:**
  - Что такое backpressure и что будет без неё?
  - Почему `pipeline` лучше `.pipe()`?
  - Как корректно резать поток на строки на границах чанков?

### День 3 — child_process, worker_threads, crypto, zlib
- [ ] **Теория:** `spawn`/`exec`/`execFile`/`fork` — различия и безопасность (shell injection), IPC; `worker_threads` (`Worker`, `MessageChannel`, `SharedArrayBuffer`, `Atomics`, transferables); `crypto`: hash, HMAC, `randomUUID`, `scrypt`, `timingSafeEqual`, AES-GCM, Web Crypto; `zlib` (gzip vs brotli).
- [ ] **Задание:** хэши 1000 файлов: main thread vs пул из N worker'ов. HMAC-подпись webhook'а и проверка с `timingSafeEqual`.
- **Самопроверка:**
  - Почему `exec` с пользовательским вводом опасен, а `execFile` — меньше?
  - Чем worker отличается от child process? Сколько стоит старт worker'а?
  - Зачем `timingSafeEqual`?

### День 4 — TCP, HTTP, TLS
- [ ] **Теория:** `net` (TCP server/socket), `dns.lookup` vs `dns.resolve`, `http` — request/response как стримы, заголовки, chunked encoding, keep-alive, таймауты сервера (`headersTimeout`, `requestTimeout`, `keepAliveTimeout`) и их согласование с балансировщиком, `http.Agent` и пул соединений, TLS (handshake, сертификаты, SNI, mTLS).
- [ ] **Задание:** (1) TCP-чат на `net`; (2) HTTP-сервер на голом `node:http` с роутингом, разбором JSON-тела с лимитом размера, отдачей файла стримом с `Range` и gzip; (3) локальный mTLS между клиентом и сервером на самоподписанных сертификатах.
- **Самопроверка:**
  - Чем `dns.lookup` отличается от `dns.resolve` и почему это важно для thread pool?
  - Почему `keepAliveTimeout` в Node должен быть больше, чем у балансировщика?
  - Что даёт mTLS по сравнению с API-ключом?

### День 5 — fetch/undici, HTTP/2, WebSocket, SSE
- [ ] **Теория:** `fetch` в Node (undici): `Agent`/`Pool`, connection limits, таймауты, `MockAgent`; HTTP/2 (`node:http2`, мультиплексирование, head-of-line blocking), HTTP/3 обзорно; WebSocket (встроенный клиент, сервер на `ws`), heartbeat/ping-pong; SSE и `Last-Event-ID`.
- [ ] **Задание:** HTTP-клиент-обёртка над undici с пулом, таймаутами, ретраями и метрикой длительности запросов. SSE-эндпоинт с переподключением. WebSocket-чат на `ws` с heartbeat и очисткой мёртвых соединений. **На HREG:** за основу взять `auth/openid/client.ts` + `employees/` (EPAM API с токеном client credentials): убрать гонку, когда несколько одновременных запросов видят `expired()` и каждый просит новый токен; добавить таймауты, ретраи, метрики.
- **Самопроверка:**
  - Как ограничить число соединений к одному upstream и зачем?
  - SSE vs WebSocket vs long polling — когда что?
  - Как определить «мёртвое» WebSocket-соединение?

### Выходные
- [ ] Повторить недели 1–4: все вопросы самопроверки, слабые места — переделать задания.
- [ ] **Senior-практика (system design):** «Сервис сокращения ссылок» — API, хранилище, генерация ID, кэш, оценка нагрузки (QPS, объём данных за 5 лет).

---

# Блок 2. Веб, данные, архитектура

## Неделя 5. Web API, Patterns, Express, старт NestJS

### День 1 — Web API design
- [ ] **Теория:** REST: ресурсы, методы и идемпотентность, статус-коды, пагинация (offset vs cursor), фильтрация и сортировка, версионирование, формат ошибок (RFC 9457 Problem Details), idempotency keys, ETag и условные запросы, rate limit заголовки, обратная совместимость и deprecation. Слои: controller → service → repository; DTO; 12-factor config.
- [ ] **Задание:** инвентаризировать текущий HREG API (роуты из `loaders/api.ts`: коды ответов, формат ошибок, `limit`/`offset`, `sort` как JSON в query, массовые `PUT`) и спроектировать целевой v1: ресурсы, коды, Problem Details, cursor-пагинация вместо `limit/offset`, idempotency для `POST /recognitions` и массового `PUT /recognitions`. Отметить, какие отличия ломают `sbx-hreg-ui`, а какие нет. OpenAPI 3.1 черновик руками.
- **Самопроверка:**
  - PUT vs PATCH — идемпотентность?
  - Почему cursor-пагинация лучше для ленты?
  - Какие изменения API ломают клиентов, а какие нет?

### День 2 — Patterns and Principles
- [ ] **Теория:** SOLID на примерах Node, DI/IoC (ручной composition root), GoF в Node: Factory, Singleton (кэш модуля), Observer, Strategy, Decorator/Proxy, Adapter, Chain of Responsibility (middleware), Repository, Unit of Work. DRY/KISS/YAGNI и когда их нарушать. Anti-patterns: god-service, логика в контроллерах, преждевременные абстракции.
- [ ] **Задание:** `RecognitionService` (сейчас `new RecognitionService()` в каждом хендлере и `model = RecognitionModel` в конструкторе) зависит от интерфейса `RecognitionRepository`; реализации: Mongoose (текущая), in-memory (для тестов) и позже Postgres. Composition root в `main.ts`. Стратегия уведомлений (email/slack/noop) — заготовка под сервис уведомлений (ради практики).
- **Самопроверка:**
  - Чем DI отличается от Service Locator?
  - Почему singleton через модуль затрудняет тесты?
  - Когда абстракция вредит больше, чем помогает?

### День 3 — Express: configuration и routing
- [ ] **Теория:** `app` и `Router`, `app.set`/`app.locals`, `trust proxy`, параметры пути, `router.param`, query, вложенные роутеры, `express.json()` с лимитом, статика. Express 5: async-ошибки ловятся автоматически, новый path-синтаксис. Организация по фичам (feature folders). Как Express устроен внутри (стек layer'ов, матчинг роутов) — это пригодится для понимания Nest на Express-адаптере.
- [ ] **Задание:** без прототипа с нуля — на существующем `sbx-hreg-be`: (1) **characterization-тесты** (supertest + mongodb-memory-server) на все роуты, auth в тестах — фиктивный пользователь; они зафиксируют текущее поведение и станут регрессионным набором для Nest-версии; (2) конфиг из env с zod-валидацией на старте; (3) убрать `new XService()` из контроллеров через composition root. По желанию в отдельной ветке — апгрейд до Express 5.
- **Самопроверка:**
  - Зачем `trust proxy` за балансировщиком?
  - Как организовать роуты по фичам?
  - Что изменилось в обработке async-ошибок в Express 5?

### День 4 — Express: middlewares и error handling
- [ ] **Теория:** порядок middleware, `next()`/`next(err)`, уровни, error middleware (4 аргумента), 404. helmet, cors, compression, rate-limit, pino-http. Request context через `AsyncLocalStorage`.
- [ ] **Задание:** на `sbx-hreg-be`: доказать тестом, что `handleError` (3 аргумента) не работает как error-middleware, и починить; requestId (ALS) и логирование с длительностью вместо `console.log`; валидация через zod вместо ручных `validateNewcomer`/`validateRecognition`; централизованный error handler с Problem Details (формат согласовать с UI); helmet, rate-limit на `/employees/search/batch`; 404. Тесты через supertest.
- **Самопроверка:**
  - Почему error middleware должен стоять последним?
  - Как прокинуть requestId в логи сервиса, не передавая его аргументом?
  - Что будет, если middleware не вызовет ни `next`, ни `res.send`?

### День 5 — NestJS: concepts, configuration, routing · **2 сессии**
- [ ] **Теория:** зачем Nest поверх Express: modules, providers, controllers, DI-контейнер (reflect-metadata, токены), `@Module({ imports, providers, exports })` и инкапсуляция модулей, глобальные модули и почему их стоит избегать. Routing: декораторы `@Get/@Post`, `@Param/@Query/@Body`, версионирование (`enableVersioning`), глобальный префикс. `ConfigModule` + валидация env, lifecycle hooks, `enableShutdownHooks`. Nest CLI, структура проекта. Express-адаптер по умолчанию; Express middleware в Nest (`MiddlewareConsumer`).
- [ ] **Задание:** создать `sbx-hreg-nest`: `AppModule` + feature-модули `Countries`, `Departments`, `Categories`, `Recognitions`, `Newcomers`, `EmailsAnalytics`, `Employees`, `Excel`; Mongo через `@nestjs/mongoose` (схемы из `*/model.ts`); репозиторий и сервисы из дня 2 подключить через custom providers (`useClass`/`useFactory`, токен интерфейса). Начать со справочников (countries, departments); `/health` — через `@nestjs/terminus`; requestId-middleware из дня 4 — как Nest middleware; auth пока заглушка-guard (SAML — неделя 7). Прогнать characterization-тесты дня 3 против Nest-приложения: зелёные — миграция эквивалентна. Сравнить таблицей Express и Nest: routing, middleware, errors, validation, DI, тестируемость.
- **Самопроверка:**
  - Что Nest добавляет поверх Express и чем за это платишь?
  - Почему провайдер не виден в другом модуле без `exports`?
  - Как работает DI в Nest, если в TS интерфейсы стираются при компиляции?

### Выходные
- [ ] HREG на Nest: все модули и эндпоинты, конфиг, middleware, e2e-тесты через `@nestjs/testing` + supertest, characterization-набор зелёный на обеих версиях. Оригинальный `sbx-hreg-be` остаётся эталоном.
- [ ] **Senior-практика:** ADR «Почему NestJS, а не чистый Express для HREG» — структура, DI, онбординг команды, накладные расходы.

---

## Неделя 6. Базы данных

### День 1 — PostgreSQL: моделирование и индексы
- [ ] **Теория:** нормализация и осознанная денормализация, типы (`uuid`/`bigint` identity, `timestamptz`, `jsonb`, `numeric`), constraints как защита инвариантов. Индексы: B-tree, составные (порядок колонок), partial, covering (`INCLUDE`), GIN для `jsonb`/полнотекста. `EXPLAIN (ANALYZE, BUFFERS)`: Seq Scan, Index Scan, Index Only Scan, Bitmap, Nested Loop/Hash/Merge Join. `pg_stat_statements`. Mongo: compound-индексы (правило ESR), multikey, partial, TTL, `explain('executionStats')`.
- [ ] **Задание:** (1) на реальной Mongo: `explain` для `RecognitionService.get` (фильтры `country`/`status`/`dept` + `sort` из query) — в схеме recognition индексов не объявлено; подобрать индексы, зафиксировать планы до/после на 1M документов. (2) Реляционная схема HREG для Postgres (categories, recognitions, countries, departments, newcomers, email_analytics), сгенерировать 5M recognitions, оптимизировать запрос списка с cursor-пагинацией — планы и время до/после.
- **Самопроверка:**
  - Почему индекс `(a, b)` не помогает запросу по `b`?
  - Когда Postgres выберет Seq Scan, даже если индекс есть?
  - Чем дорог лишний индекс?

### День 2 — Транзакции, изоляция, блокировки
- [ ] **Теория:** ACID, MVCC, уровни изоляции (Read Committed, Repeatable Read, Serializable) и аномалии (lost update, write skew, phantom), row-level locks (`FOR UPDATE`, `FOR SHARE`, `SKIP LOCKED`), deadlocks, optimistic locking (версия), advisory locks, VACUUM и bloat обзорно.
- [ ] **Задание:** `emailsAnalytics.vote` уже атомарен (`$inc`) — написать наивную read-modify-write версию, воспроизвести lost update под параллельной нагрузкой и исправить тремя способами: атомарный update, `SELECT FOR UPDATE` (Postgres), optimistic locking. Для `updateCategoryList` (`deleteMany` + `create`) воспроизвести потерю данных при падении второго шага и исправить транзакцией (Mongo-транзакции требуют replica set — поднять в docker; аналог в Postgres). Очередь задач в Postgres на `FOR UPDATE SKIP LOCKED`. Воспроизвести deadlock.
- **Самопроверка:**
  - Что такое write skew и какой уровень изоляции его ловит?
  - Почему при Serializable нужно уметь ретраить транзакции?
  - Как избегать deadlock'ов на уровне кода?

### День 3 — Postgres из Node и Nest: драйверы, ORM, миграции · **2 сессии**
- [ ] **Теория:** `pg`: Pool, размер пула и его связь с `max_connections`, prepared statements, параметризация, транзакции в пуле (один client!), стриминг больших выборок (cursor). Query builders vs ORM: Kysely, Drizzle, Prisma, TypeORM — trade-offs. Интеграция с Nest: `@nestjs/typeorm` или Prisma/Drizzle через свой провайдер, закрытие пула в `onModuleDestroy`, транзакции через `nestjs-cls` (`@nestjs-cls/transactional`). N+1. Миграции; zero-downtime миграции (expand/contract, `CREATE INDEX CONCURRENTLY`, добавление `NOT NULL`). PgBouncer (transaction mode и его ограничения).
- [ ] **Задание:** Postgres-реализация `RecognitionRepository` (ради практики; HREG остаётся на Mongo по умолчанию) на выбранном ORM/query builder с миграциями; переключение Mongo ↔ Postgres конфигом без изменения сервисов; скрипт переноса данных Mongo → Postgres (батчами, идемпотентный, со сверкой счётчиков). `bulkWrite` из `updateList` → один `UPDATE ... FROM (VALUES ...)`; Unit of Work для `updateCategoryList`. Расписать zero-downtime миграцию «два поля категории» (`category: number` → `category_id: string`) по шагам expand/contract. Найти N+1 при выдаче recognition с категорией.
- **Самопроверка:**
  - Почему транзакцию нельзя выполнять через `pool.query` по частям?
  - Как выбрать размер пула для 10 подов приложения?
  - Как безопасно переименовать колонку в работающей системе?

### День 4 — Redis
- [ ] **Теория:** структуры данных (string, hash, list, set, sorted set, stream), TTL и eviction policies, pipeline и `MULTI`, Lua-скрипты. Паттерны: cache-aside, write-through, инвалидация, cache stampede (lock, probabilistic early expiration), rate limiter (fixed/sliding window, token bucket), distributed lock (`SET NX PX`, почему Redlock спорен, fencing tokens), pub/sub vs streams. Персистентность (RDB/AOF), Sentinel/Cluster обзорно.
- [ ] **Задание:** `RedisModule` в Nest. (1) Сессии: `express-session` без `store` → хранилище в Redis; проверить, что вход на одной реплике работает на другой. (2) Cache-aside для справочников (countries, departments, categories) с инвалидацией при записи и для `employees/search` (TTL, защита от stampede); сравнить с готовым `CacheModule`/`CacheInterceptor`. (3) Sliding window rate limiter на Lua для `/employees/search/batch`. (4) Опционально: топ-N номинаций по стране на sorted set.
- **Самопроверка:**
  - Чем опасен кэш без TTL и без лимита памяти?
  - Почему distributed lock без fencing token небезопасен?
  - Pub/sub vs streams — в чём разница гарантий доставки?

### День 5 — Выбор хранилища, NoSQL, масштабирование данных
- [ ] **Теория:** MongoDB: документная модель, embedding vs referencing, индексы, aggregation pipeline, транзакции. Когда SQL, когда документная БД, когда key-value. Полнотекстовый поиск: Postgres FTS vs OpenSearch. Масштабирование: read replicas и replication lag, партиционирование таблиц, шардирование, CAP/PACELC на практике.
- [ ] **Задание:** сравнить хранение recognition в Mongo (документ, как сейчас) и в Postgres (нормализация vs `jsonb`) на запросах HREG. Добавить полнотекстовый поиск по `message` и `selfIntroduction` (newcomers) на Postgres FTS или Mongo text index. Партиционировать таблицу recognitions по месяцам `createdDate`.
- **Самопроверка:**
  - Какие проблемы приносит чтение с реплики сразу после записи и как их решать?
  - Когда партиционирование помогает, а когда нет?
  - По каким критериям вы выбираете БД для нового сервиса?

### Выходные
- [ ] HREG на Nest: Mongo + Postgres-вариант репозитория + Redis (сессии, кэш), миграции, docker-compose для БД, integration-тесты; characterization-набор зелёный на обоих хранилищах.
- [ ] **Senior-практика (system design):** «Лента новостей соцсети» — fan-out on write vs on read, кэш, хранилище, пагинация, горячие пользователи.

---

## Неделя 7. NestJS глубже, Swagger, Authentication, Authorization

### День 1 — NestJS: request lifecycle, pipes, guards, interceptors, filters
- [ ] **Теория:** `ValidationPipe` + class-validator/class-transformer (или zod pipe), `whitelist`/`forbidNonWhitelisted` против mass assignment, guards, interceptors (логирование, трансформация, кэш, таймаут через RxJS), exception filters и встроенные `HttpException`; порядок: middleware → guards → interceptors (до) → pipes → handler → interceptors (после) → filters. Global/controller/method-level привязка и `APP_GUARD`/`APP_FILTER`. Custom decorators, `Reflector`, `applyDecorators`.
- [ ] **Задание:** глобальный `ValidationPipe` с DTO вместо `validateNewcomer`/`validateRecognition`; `whitelist` закрывает mass assignment в `PUT /recognitions/:id` (там `req.body` целиком уходит в `updateOne`); query-DTO вместо передачи `req.query` в Mongo-фильтр (проверить `?country[$ne]=x` на оригинале и на Nest); interceptor с замером времени и таймаутом; exception filter: доменные ошибки (иерархия из недели 3) → Problem Details; декоратор `@CurrentUser()`; e2e-тесты на ошибки валидации и 404.
- **Самопроверка:**
  - Назовите порядок request lifecycle в Nest.
  - Где проверять права — guard или interceptor? Почему?
  - Как filter ловит ошибки из guard? Чем Nest filter отличается от error middleware Express?

### День 2 — NestJS: продвинутый DI и модули
- [ ] **Теория:** custom providers (`useValue`/`useClass`/`useFactory`/`useExisting`, async providers), injection scopes (singleton/request/transient) и их цена, `ModuleRef` и `REQUEST`, dynamic modules (`forRoot`/`forRootAsync`, `ConfigurableModuleBuilder`), циклические зависимости и `forwardRef` (почему это запах), `@nestjs/event-emitter`, `@nestjs/schedule`, request context через `nestjs-cls` вместо request scope. Nest CLI monorepo mode, общие библиотеки (`libs/`).
- [ ] **Задание:** свой dynamic module `NotificationsModule.forRootAsync({ useFactory })` со стратегиями email/slack/noop; доменное событие `RecognitionStatusChanged` (при `updateList`) через `@nestjs/event-emitter`; ежедневный дайджест через `@nestjs/schedule`. Замерить autocannon'ом эндпоинт с request-scoped провайдером и с `nestjs-cls`.
- **Самопроверка:**
  - Почему request-scoped провайдер «заражает» всю цепочку зависимостей?
  - Как в Nest подменить провайдер в тесте (`overrideProvider`)?
  - Что делать вместо `forwardRef`, если модули зависят друг от друга?

### День 3 — Swagger/OpenAPI
- [ ] **Теория:** OpenAPI 3.1, code-first (`@nestjs/swagger`, CLI-плагин) vs contract-first, версионирование спеки, генерация клиента (openapi-typescript), проверка breaking changes спеки в CI (oasdiff), Swagger UI в проде — да/нет.
- [ ] **Задание:** полная Swagger-документация HREG (DTO, ответы, ошибки, auth). Сгенерировать TS-типы клиента и сравнить с тем, что `sbx-hreg-ui` описывает вручную. Добавить в CI проверку, что спека не ломает обратную совместимость.
- **Самопроверка:**
  - Плюсы/минусы contract-first?
  - Как не дать спеке разойтись с реализацией?
  - Стоит ли открывать Swagger UI в production?

### День 4 — Authentication · **2 сессии**
- [ ] **Теория:** хэширование паролей (argon2id/bcrypt), сессии vs JWT (access + refresh, ротация, reuse detection, отзыв), подпись JWT (HS256 vs RS256/EdDSA, JWKS, ротация ключей), безопасные cookies (`HttpOnly`, `Secure`, `SameSite`), OAuth2 (authorization code + PKCE, client credentials для service-to-service), OIDC, passkeys/WebAuthn и MFA обзорно. В Nest: `@nestjs/passport` (Local/JWT strategies), `@nestjs/jwt`, глобальный `AuthGuard` + декоратор `@Public()`.
- [ ] **Задание (основное):** перенести SAML из `auth/saml` (стратегия, `getCert` из IdP metadata, cookie `secure`/`sameSite`) в `AuthModule`: `PassportStrategy(SamlStrategy)`, глобальный `AuthGuard` + `@Public()` для `/health` и `/saml/*`, сессии в Redis (неделя 6), в сессии — только id пользователя (как предлагает комментарий в оригинале). Разобраться, почему `wantAssertionsSigned`/`wantAuthnResponseSigned` выключены и можно ли включить. Для e2e — подмена стратегии тестовой.
- [ ] **Задание (JWT, ради практики):** `ApiClientsModule` для машинного доступа (скрипты отчётности): access JWT (15 мин, RS256 + JWKS-эндпоинт) + refresh с ротацией, хэш refresh в БД, reuse detection; logout = отзыв. Тесты на истёкший/подделанный токен и `alg: none`.
- **Самопроверка:**
  - Почему JWT сложно отозвать и как с этим жить?
  - Зачем асимметричная подпись, если сервис один?
  - Что такое PKCE и от чего защищает?

### День 5 — Authorization
- [ ] **Теория:** RBAC vs ABAC vs ReBAC (Zanzibar, OpenFGA обзорно), проверка владельца (IDOR!), `@Roles` + guard, политики в сервисе (CASL), multi-tenancy (tenant isolation, row-level security в Postgres).
- [ ] **Задание:** роли `viewer`/`admin` (источник — атрибуты/группы SAML-профиля, уточнить у IdP; пока — конфигурируемый список): менять `status`, категории, удалять recognitions и скачивать Excel — по ролям; видимость данных по `country` (аналог tenant) через фильтр в репозитории и, в Postgres-варианте, через RLS. Тесты на каждое правило, включая IDOR и доступ к чужой стране.
- **Самопроверка:**
  - Что такое IDOR и почему guard по роли его не ловит?
  - Где держать правила доступа — в контроллере, guard или сервисе?
  - Плюсы и риски RLS для multi-tenancy?

### Выходные
- [ ] HREG на Nest: хранилища и Redis из недели 6 + SAML + роли + область видимости по стране + события + Swagger + e2e-тесты.
- [ ] **Senior-практика:** threat modeling (STRIDE) для SAML-флоу HREG (браузер → Nest → IdP → ACS, сессия, logout) — таблица угроз и мер.

---

## Неделя 8. Тестирование и архитектура приложения

### День 1 — Unit-тесты и моки
- [ ] **Теория:** пирамида и «тестовый трофей», что считать unit'ом, `node:test` (`describe/it`, `mock.fn`, `mock.timers`, `mock.module`, snapshot, coverage), Vitest/Jest как альтернатива; test doubles (stub/mock/fake/spy), тестирование через публичный API, property-based testing (fast-check).
- [ ] **Задание:** покрыть unit-тестами чистую логику HREG без моков фреймворка и без Mongo (вынести из сервисов: построение фильтра в `RecognitionService.get`, `getCode` в departments, `convertFromSAMLUserToUserVO`, проверки newcomer); `retry` из недели 3 — через `mock.timers`; один property-based тест для cursor-пагинации.
- **Самопроверка:**
  - Как протестировать код с `setTimeout` без реального ожидания?
  - Когда мок — плохая идея?
  - Почему тесты, завязанные на детали реализации, мешают рефакторингу?

### День 2 — Integration-тесты
- [ ] **Теория:** Testcontainers (Postgres, Redis), стратегии изоляции БД (транзакция с откатом, схема на воркер, truncate), фабрики и фикстуры, моки сети (undici `MockAgent`, MSW, nock), тестирование миграций, параллельный запуск.
- [ ] **Задание:** integration-тесты HREG на реальных Mongo/Postgres и Redis в Testcontainers с параллельным запуском и изоляцией; сравнить с `mongodb-memory-server` (скорость, отличия поведения, транзакции); тест миграций «up на пустой БД → down → up»; прогнать characterization-набор из недели 5 в этом окружении.
- **Самопроверка:**
  - Почему мок БД часто хуже реальной БД в контейнере?
  - Как сделать integration-тесты быстрыми и независимыми?
  - Чем integration-тест отличается от e2e в бэкенде?

### День 3 — Contract, e2e, нагрузочное тестирование, flaky
- [ ] **Теория:** consumer-driven contract testing (Pact), e2e на собранном приложении, нагрузочное тестирование k6 (сценарии, thresholds, ramp-up, soak/spike/stress), flaky tests (причины, карантин), стратегия тестов в CI (что запускать на PR, что nightly), mutation testing (Stryker) обзорно.
- [ ] **Задание:** Pact-контракт: consumer — `sbx-hreg-ui` (только эндпоинты, которые он реально вызывает), provider — Nest-API; тот же контракт проверить на оригинальном Express-API — доказательство эквивалентной миграции. k6-сценарий «список recognitions + массовая смена статусов» с thresholds `p(99)<300ms`, прогнать на Express и на Nest и записать базовую линию.
- **Самопроверка:**
  - Какую проблему решает contract testing в микросервисах?
  - Чем load, stress и soak тесты отличаются по целям?
  - Как бороться с flaky-тестами системно?

### День 4 — Clean/Hexagonal architecture и DDD
- [ ] **Теория:** layered vs hexagonal (ports & adapters) vs clean architecture, правило зависимостей. DDD: ubiquitous language, bounded contexts, context map; тактика: entity, value object, aggregate и его границы транзакции, domain events, domain services. Модульный монолит: границы модулей, публичные API модулей, запрет прямых импортов (dependency-cruiser / eslint-plugin-boundaries).
- [ ] **Задание:** разделить HREG на bounded contexts: `identity` (auth, employees-прокси), `recognition` (recognitions, categories, excel), `newcomers`, `reference-data` (countries, departments), `email-feedback` (emailsAnalytics) с явными публичными API; aggregate `Recognition` с инвариантами (допустимые переходы `status`, целостность группы `recognitionGroupId`); domain event `RecognitionStatusChanged`. Настроить проверку границ модулей в CI.
- **Самопроверка:**
  - Как выбрать границы aggregate?
  - Почему модульный монолит часто лучше раннего перехода на микросервисы?
  - Как понять, что абстракции DDD избыточны для задачи?

### День 5 — CQRS, event sourcing, документация архитектуры
- [ ] **Теория:** CQRS (разделение моделей чтения и записи, read models), event sourcing (когда оправдан, снапшоты, проекции, версионирование событий), C4-модель, ADR, RFC/design doc процесс, управление техдолгом.
- [ ] **Задание:** read model «опубликованные номинации по стране и категории» (сейчас — `get` с фильтрами и `excludeStatus`), обновляемая по событию `RecognitionStatusChanged` (пока in-process). C4-диаграммы HREG (Context: UI, IdP, EPAM API, Mongo; Container; Component) в Mermaid/Structurizr. Design doc «Выделение сервиса уведомлений» — вход для недели 10.
- **Самопроверка:**
  - Какие проблемы приносит event sourcing вместе с выгодами?
  - Чем design doc отличается от ADR?
  - Как аргументировать бизнесу приоритет техдолга?

### Выходные
- [ ] HREG на Nest: модульный монолит, 80%+ coverage, Testcontainers, Pact (UI ↔ API), k6-базовая линия (Express vs Nest), C4 + ADR.
- [ ] Повторить недели 5–8 по вопросам самопроверки.
- [ ] **Senior-практика (system design):** «Система бронирования (отели/переговорки)» — конкурентное бронирование, блокировки, consistency, идемпотентность.

---

# Блок 3. Продакшен и масштаб

## Неделя 9. Debugging, Profiling, Memory, High load

### День 1 — Debugging
- [ ] **Теория:** `--inspect`/`--inspect-brk`, Chrome DevTools, VS Code launch.json / auto attach, source maps для TS (`--enable-source-maps`), conditional breakpoints, logpoints, отладка тестов, `NODE_DEBUG=http,net`, удалённая отладка в контейнер, `--report-on-fatalerror` и diagnostic report, core dumps обзорно.
- [ ] **Задание:** отладить Nest-приложение в VS Code с breakpoint в guard; отладить падающий тест; сгенерировать diagnostic report (`process.report.writeReport()`) и разобрать его.
- **Самопроверка:**
  - Почему `--inspect` нельзя открывать наружу в проде?
  - Как отладить код, который падает на старте?
  - Что есть в diagnostic report и когда он полезен?

### День 2 — Profiling CPU
- [ ] **Теория:** `--cpu-prof`, DevTools Performance, flame graphs, clinic.js, 0x; нагрузка: autocannon/k6 (rps, p99). Типичные проблемы: синхронный JSON.parse/stringify больших объектов, regex, sync crypto, тяжёлый логгер, лишние аллокации, мегаморфный код. Методика: гипотеза → замер → изменение → замер, warmup, шум.
- [ ] **Задание:** `/api/recognitionsExcel` (xlsx через exceljs) — CPU- и память-тяжёлый эндпоинт: 20 параллельных скачиваний под autocannon. Профилировать, найти горячую функцию по flame graph, оптимизировать, зафиксировать «до/после» (rps, p99).
- **Самопроверка:**
  - Как читать flame graph — ширина vs высота?
  - Почему p99 важнее среднего?
  - Как один медленный эндпоинт влияет на все остальные?

### День 3 — Memory leaks и GC
- [ ] **Теория:** heap snapshots (DevTools, `--heapsnapshot-signal`, `v8.writeHeapSnapshot`), Comparison view, retainers, allocation timeline, `--heapsnapshot-near-heap-limit`, типичные утечки: кэши без TTL, замыкания, неотписанные listeners, таймеры, ALS-контексты, срезы больших строк; утечки вне heap (Buffer, native).
- [ ] **Задание:** внести утечку (кэш без лимита + listener на каждый запрос), найти её через 3 снапшота под нагрузкой, исправить (LRU с лимитом, отписка). График `heapUsed` до/после. Затем проверить реальных подозреваемых HREG: сессии в памяти (10k входов, смотреть `heapUsed`) и singleton `OpenIDClient`.
- **Самопроверка:**
  - Почему растущий `heapUsed` ещё не доказательство утечки?
  - Что такое retainer path?
  - Как снять heap snapshot в проде с минимальным ущербом?

### День 4 — Масштабирование и кэширование
- [ ] **Теория:** вертикальное vs горизонтальное масштабирование, stateless-сервисы, `cluster` vs реплики в k8s, worker pool (piscina) для CPU-задач, многоуровневое кэширование (in-process LRU → Redis → HTTP/CDN, ETag, `Cache-Control`), connection pooling, фоновые задачи (BullMQ).
- [ ] **Задание:** вынести сборку Excel в piscina; двухуровневый кэш справочников и `employees/search` (LRU + Redis) с инвалидацией через pub/sub; HTTP-кэширование публичных эндпоинтов через ETag. Прогнать k6 и сравнить с базовой линией недели 8.
- **Самопроверка:**
  - Когда `cluster` имеет смысл, а когда лучше реплики?
  - Как синхронизировать in-process кэш между репликами?
  - Как избежать cache stampede?

### День 5 — Оптимизация Nest/Express и устойчивость под нагрузкой
- [ ] **Теория:** Framework optimizations: стоимость middleware и глобальных interceptors, Nest на Express vs Fastify-адаптере (почему Fastify быстрее: роутер, сериализация по схеме), цена class-transformer/`ValidationPipe` на горячих путях, request-scoped провайдеры, логгер (pino через `nestjs-pino` vs стандартный), compression на reverse proxy вместо Node, `etag`/`x-powered-by` в Express. Load shedding по event loop lag, rate limiting (`@nestjs/throttler` + Redis storage), таймауты на каждом уровне, Little's law, capacity planning (сколько подов нужно для N rps), стоимость (cost-awareness).
- [ ] **Задание:** замерить HREG в трёх вариантах: оригинальный Express, Nest + Express-адаптер, Nest + Fastify-адаптер (Express-специфичные `express-session`/`passport` могут сломаться — зафиксировать, что потребует замены); с `nestjs-pino` и без, с compression в Node и без; таблица «до/после». Добавить load shedding по event loop lag и `@nestjs/throttler` на `POST /recognitions` и `/employees/search/batch`; stress-тест k6 — найти точку деградации и убедиться, что сервис отдаёт 503 вместо зависания. Посчитать, сколько реплик нужно для 2000 rps.
- **Самопроверка:**
  - Что даёт переход Nest на Fastify-адаптер и что может сломаться (Express-специфичные middleware)?
  - Почему быстрый отказ лучше медленного успеха под перегрузкой?
  - Как Little's law помогает выбрать размер пула?
  - Какие метрики подсказывают, что пора масштабироваться?

### Выходные
- [ ] Отчёт по производительности HREG: таблица «до/после» по каждой оптимизации, сравнение Express vs Nest, flame graph и heap скриншоты.
- [ ] **Senior-практика:** провести «postmortem» по утечке из дня 3 в формате blameless: таймлайн, root cause, action items.

---

## Неделя 10. Распределённые системы и интеграции

### День 1 — Очереди и брокеры сообщений · **2 сессии**
- [ ] **Теория:** зачем асинхронная коммуникация, BullMQ (Redis), RabbitMQ (exchanges, routing, ack/nack, prefetch), Kafka (topics, partitions, consumer groups, offsets, ordering по ключу), SQS обзорно. Семантики доставки: at-most-once, at-least-once, «exactly-once» и почему это обычно миф; DLQ, poison messages, ретраи с задержкой. В Nest: `@nestjs/microservices` (транспорты RMQ/Kafka, `@EventPattern`/`@MessagePattern`, hybrid application), `@nestjs/bullmq`.
- [ ] **Задание:** добавить сервис `hreg-notifications` (ради практики, в оригинале его нет): HREG публикует `RecognitionStatusChanged` (при массовой смене статусов в `updateList`) в RabbitMQ (или Kafka в docker-compose), notifications потребляет с prefetch, ретраями и DLQ. Проверить поведение при падении консьюмера посреди обработки.
- **Самопроверка:**
  - Как в Kafka сохраняется порядок и где он теряется?
  - Почему консьюмер должен быть идемпотентным?
  - Когда выбрать RabbitMQ, а когда Kafka?

### День 2 — Консистентность между сервисами · **2 сессии**
- [ ] **Теория:** проблема dual write, transactional outbox (polling vs CDC/Debezium), inbox для дедупликации, idempotency keys, saga (orchestration vs choreography, компенсации), eventual consistency и как объяснять её продукту, версионирование и эволюция схем событий.
- [ ] **Задание:** transactional outbox в HREG (событие пишется в той же транзакции, что и `updateList`/`updateCategoryList`; relay на `FOR UPDATE SKIP LOCKED` в Postgres-варианте или поллинг коллекции outbox в Mongo), inbox-дедупликация в notifications. Тест: убить relay посреди публикации — ни одно событие не потеряно, дубли не обработаны дважды.
- **Самопроверка:**
  - Почему «записать в БД, потом отправить в очередь» ненадёжно?
  - Orchestration vs choreography — плюсы/минусы?
  - Как менять формат события, не ломая консьюмеров?

### День 3 — Resilience и service-to-service · **2 сессии**
- [ ] **Теория:** таймауты и дедлайны, ретраи + retry budget, circuit breaker (opossum), bulkhead, fallback, hedged requests, каскадные отказы. gRPC (protobuf, unary/streaming, deadlines, `@grpc/grpc-js`, gRPC-транспорт `@nestjs/microservices`), REST vs gRPC внутри системы, service discovery и service mesh обзорно.
- [ ] **Задание:** notifications вызывает «внешний email-провайдер» (фейковый сервис с задержками и ошибками) через circuit breaker + bulkhead. Та же защита (таймаут + circuit breaker + кэш как fallback) вокруг `OpenIDClient.requestResource` в `employees` — сейчас падение EPAM API превращается в 500. gRPC-эндпоинт `GetUserProfile` в HREG, клиент в notifications с deadline. Хаос-тест: провайдер отвечает 10 с — система не деградирует.
- **Самопроверка:**
  - Как circuit breaker переходит между состояниями?
  - Почему ретраи на нескольких уровнях умножают нагрузку?
  - Когда gRPC лучше REST и наоборот?

### День 4 — GraphQL (+ tRPC обзорно) · **2 сессии**
- [ ] **Теория:** schema-first vs code-first, resolvers, N+1 и DataLoader, пагинация (Relay connections), ограничения сложности и глубины запросов, persisted queries, авторизация на уровне полей, кэширование, federation обзорно; tRPC и когда он уместен.
- [ ] **Задание:** GraphQL-слой для recognitions на `@nestjs/graphql` (code-first, Apollo driver): recognition → category (по `category_id`) → данные сотрудника из EPAM API через DataLoader; лимит глубины и сложности; сравнить число запросов к Mongo/EPAM API с DataLoader и без.
- **Самопроверка:**
  - Почему GraphQL без DataLoader почти всегда даёт N+1?
  - Как защитить GraphQL-сервер от дорогих запросов?
  - Когда GraphQL — плохой выбор?

### День 5 — Real-time в масштабе · **2 сессии**
- [ ] **Теория:** WebSocket gateways в Nest (`@WebSocketGateway`, guards/pipes для сокетов, `@nestjs/platform-socket.io` vs `platform-ws`). Масштабирование WebSocket: sticky sessions, Redis adapter для Socket.IO / собственный fan-out через Redis pub/sub, presence, backpressure на сокетах, лимиты соединений на под, graceful shutdown с переподключением клиентов.
- [ ] **Задание:** real-time: админы в UI видят смену `status` номинаций онлайн (WebSocket из события `RecognitionStatusChanged`; аутентификация сокета по cookie SAML-сессии), работающее при 3 репликах (Redis pub/sub); нагрузочный тест на 5k соединений; rolling restart без потери сообщений (клиент переподключается и дочитывает пропущенное).
- **Самопроверка:**
  - Почему WebSocket сложнее масштабировать, чем HTTP?
  - Как клиент получит события, пропущенные во время переподключения?
  - Сколько соединений выдержит один Node-процесс и от чего это зависит?

### Выходные
- [ ] HREG + notifications: outbox, брокер, circuit breaker, gRPC, real-time; диаграмма взаимодействий и ADR «выбор брокера».
- [ ] **Senior-практика (system design):** «Сервис уведомлений на 10M пользователей» — каналы, приоритеты, ретраи, дедупликация, rate limits провайдеров.

---

## Неделя 11. Observability и Security

### День 1 — Логи и метрики, SLO
- [ ] **Теория:** структурированные логи (pino, уровни, redaction секретов и PII, корреляция по traceId), метрики Prometheus (`prom-client`: counter/gauge/histogram, RED/USE, event loop lag, ELU, GC, пул БД), кардинальность лейблов. SLI/SLO/error budget, алерты на симптомы, а не на причины, burn rate алерты.
- [ ] **Задание:** `/metrics` для обоих сервисов (http latency histogram, event loop lag, размер outbox, lag очереди, латентность и ошибки EPAM API), Grafana-дашборд, SLO «99.5% запросов `GET /api/recognitions` < 300 мс», burn rate алерт в Prometheus.
- **Самопроверка:**
  - Что такое RED и USE?
  - Почему user ID в лейбле метрики — плохая идея?
  - Как error budget влияет на решения о релизах?

### День 2 — Tracing и эксплуатация
- [ ] **Теория:** OpenTelemetry (SDK, auto-instrumentation, ручные спаны, propagation через HTTP/gRPC/очереди), sampling (head vs tail), Jaeger/Tempo, health checks (liveness/readiness/startup), incident management: on-call, runbooks, severity, blameless postmortem.
- [ ] **Задание:** OTel-трейсинг сквозь HREG → Mongo / EPAM API → брокер → notifications → email-провайдер (контекст через заголовки сообщения), посмотреть трейс в Jaeger. Readiness, учитывающий БД и брокер (сейчас `/health` один на всё). Runbook для алерта из дня 1.
- **Самопроверка:**
  - Как протащить trace context через очередь?
  - Чем liveness отличается от readiness и почему liveness не должен проверять БД?
  - Что делает postmortem полезным?

### День 3 — OWASP Top 10 и атаки
- [ ] **Теория:** OWASP Top 10 и OWASP API Security Top 10 (BOLA, broken function level auth, mass assignment, unrestricted resource consumption, SSRF). Node-специфика: prototype pollution, ReDoS, command injection, path traversal, NoSQL injection, XSS через API, CSRF при cookie-auth, brute force, небезопасная десериализация.
- [ ] **Задание:** аудит оригинального `sbx-hreg-be` как «уязвимой» версии: проэксплуатировать curl'ом NoSQL-инъекцию через `req.query`, mass assignment в `PUT /recognitions/:id`, unrestricted resource consumption (`limit` без границы, `searchBatch` с произвольным числом `queries` → усиление нагрузки на EPAM API); проверить CSRF-риск при `sameSite: none`; убедиться, что в Nest-версии каждая закрыта и покрыта тестом. Остальные классы (prototype pollution, ReDoS, path traversal, SSRF) воспроизвести в отдельной учебной ветке.
- **Самопроверка:**
  - Как работает prototype pollution и как защититься?
  - Почему regex может «положить» Node-сервер целиком?
  - Как защититься от SSRF, если пользователь задаёт URL?

### День 4 — Hardening и supply chain
- [ ] **Теория:** helmet (CSP, HSTS), CORS правильно, лимиты тела и запросов, `npm audit` и `--omit=dev`, `npm audit signatures`, Snyk/Socket/Dependabot/Renovate, lockfile-lint, supply chain атаки (typosquatting, захват maintainer'а, вредоносный postinstall), `--ignore-scripts`, SBOM (CycloneDX), Node permission model (`--permission`, `--allow-fs-read`...), SAST (Semgrep, CodeQL).
- [ ] **Задание:** `npm audit` и Socket по оригиналу и по Nest-версии (mongoose 5, exceljs 3, nodemon 1 — что закрыла миграция); Renovate-конфиг с группировкой и automerge для patch; SBOM; запуск с `--permission` и минимальными разрешениями; Semgrep в CI. Пройти OWASP Node.js Cheat Sheet как чеклист.
- **Самопроверка:**
  - Что делать с уязвимостью в транзитивной зависимости без фикса?
  - Как оценить, стоит ли добавлять новую зависимость?
  - Что ограничивает permission model, а что — нет?

### День 5 — Секреты, криптография, данные
- [ ] **Теория:** управление секретами (Vault, AWS Secrets Manager/KMS, ротация, не в env-файлах образа), envelope encryption, шифрование at rest / in transit, хранение PII и GDPR (минимизация, право на удаление, маскирование в логах), audit log, подпись webhook'ов, безопасная загрузка файлов.
- [ ] **Задание:** шифровать `personalMessage` в recognition через envelope encryption (локальный KMS-эмулятор или Vault в docker); audit log действий admin (смена статусов, удаление); эндпоинт «удалить данные newcomer» (PII: ФИО, соцсети) с учётом outbox и логов.
- **Самопроверка:**
  - Зачем envelope encryption, если есть KMS?
  - Как ротировать ключ шифрования без даунтайма?
  - Где в системе обычно «утекают» персональные данные?

### Выходные
- [ ] Security- и observability-ревью HREG: чеклист OWASP, дашборды, алерты, runbooks.
- [ ] **Senior-практика:** провести «учебный инцидент»: сломать БД под нагрузкой, найти проблему только по дашбордам и трейсам, написать postmortem.

---

## Неделя 12. Delivery: Docker, Kubernetes, CI/CD, Serverless, System Design

### День 1 — Docker
- [ ] **Теория:** Dockerfile для Node: multi-stage, `npm ci --omit=dev`, кэширование слоёв и BuildKit cache mounts, `.dockerignore`, non-root user, distroless/alpine (и проблемы musl), PID 1 и сигналы (exec-форма CMD, `--init`/tini), `HEALTHCHECK`, `NODE_ENV=production`, лимиты памяти и `--max-old-space-size`, сборка monorepo (`turbo prune`).
- [ ] **Задание:** образы HREG и notifications < 200 МБ, non-root; сравнить с текущим `Dockerfile` HREG (multi-stage на `node:24-alpine`, `USER node`) — добавить `HEALTHCHECK` и проверить обработку сигналов; compose: API + notifications + Mongo/Postgres + Redis + брокер + Jaeger + Prometheus/Grafana; graceful shutdown через `docker stop`; сканирование образа (trivy/docker scout).
- **Самопроверка:**
  - Почему `CMD npm start` плохо работает с сигналами?
  - Как Node узнаёт лимит памяти контейнера?
  - Зачем multi-stage?

### День 2 — Kubernetes и деплой
- [ ] **Теория:** Pod, Deployment, Service, Ingress, ConfigMap/Secret, probes, requests/limits, HPA (по CPU и кастомным метрикам), PodDisruptionBudget, rolling update, `preStop` + graceful shutdown, миграции БД при деплое (Job, порядок с expand/contract), Helm/Kustomize. Почему в k8s обычно 1 процесс на под. IaaS vs PaaS vs FaaS vs CaaS.
- [ ] **Задание:** kind/minikube: задеплоить оба сервиса через Helm (Deployment + Service + ConfigMap + Secret + probes + HPA + PDB), миграция как Job; rolling update под нагрузкой k6 — ноль 5xx.
- **Самопроверка:**
  - Почему без readiness probe rolling update даёт ошибки?
  - Как подобрать requests/limits для Node?
  - Как совместить деплой новой версии и миграцию схемы БД?

### День 3 — CI/CD, релизы, IaC
- [ ] **Теория:** пайплайн: lint → typecheck → unit → integration → build → scan → push → deploy; кэширование в CI, матрица версий Node, preview-окружения, blue-green/canary, feature flags (OpenFeature), trunk-based development, semantic versioning сервисов, откат. Terraform/Pulumi обзорно, GitOps (Argo CD) обзорно.
- [ ] **Задание:** расширить существующий `.gitlab-ci.yml` HREG (stages validate → build → scan → deploy уже есть): тесты с Testcontainers, Pact verify, проверка OpenAPI breaking changes, Semgrep, сканирование образа, деплой в kind. Для практики с monorepo — эквивалент на GitHub Actions + Turborepo (affected-сборка). Feature flag для новой функции.
- **Самопроверка:**
  - Что должно блокировать merge, а что — только предупреждать?
  - Canary vs blue-green — когда что?
  - Как feature flags помогают отделить деплой от релиза и какой у них долг?

### День 4 — Serverless
- [ ] **Теория:** FaaS-модель, AWS Lambda: handler, event/context, cold start (размер бандла, init вне handler, provisioned concurrency, SnapStart), лимиты, API Gateway, триггеры (S3, SQS, EventBridge), partial batch failures, идемпотентность, соединения с БД (RDS Proxy), SST/SAM/Serverless Framework, LocalStack. Когда serverless подходит и когда нет, стоимость.
- [ ] **Задание:** вынести генерацию Excel-отчёта (`/recognitionsExcel`) или обработку уведомлений в Lambda через SQS (free tier или LocalStack), с partial batch failure и идемпотентностью; замерить cold vs warm start и влияние размера бандла.
- **Самопроверка:**
  - Что выполняется один раз на контейнер Lambda, а что — на каждый вызов?
  - Почему пул соединений к БД в Lambda — проблема?
  - Назовите 3 сценария, где serverless хуже контейнера.

### День 5 — System design и подготовка к Senior-интервью
- [ ] **Теория:** фреймворк system design-интервью: требования (функциональные/нефункциональные) → оценки нагрузки → API → модель данных → высокоуровневая схема → узкие места → trade-offs. Типовые блоки: балансировщик, кэш, CDN, очередь, шардирование, репликация, rate limiter, ID-генерация. Поведенческие вопросы senior-уровня (STAR): конфликт, сложное техническое решение, менторство, провал.
- [ ] **Задание:** два design-интервью по 60 мин с таймером (вслух или с коллегой): «Rate limiter как сервис» и «Чат-мессенджер». Подготовить 5 STAR-историй из своего опыта.
- **Самопроверка:**
  - Как вы оцениваете нагрузку и объём хранилища за 1 минуту?
  - Какие 3 вопроса вы задаёте интервьюеру в начале system design?
  - Расскажите про техническое решение, о котором вы пожалели, и что изменили.

### Выходные — итог
- [ ] HREG в финальном виде: `sbx-hreg-nest` (модульный монолит) + сервис notifications, Mongo/Postgres/Redis/брокер, outbox, SAML и роли, Swagger, тесты всех уровней, метрики/трейсинг/SLO, Docker, Helm, GitLab CI, одна Lambda. README с архитектурой (C4), ADR и отчётом по производительности. **Критерий готовности миграции:** Pact и characterization-набор зелёные на Nest-версии, `sbx-hreg-ui` работает с ней без правок (или с перечнем осознанных отличий).
- [ ] Пройти все вопросы самопроверки за весь план; темы, где не смогли ответить, — повторить.
- [ ] Сверить с `goldbergyoni/nodebestpractices` и закрыть найденные пробелы.
- [ ] Самооценка по списку «Что значит Senior» в начале документа: для каждого пункта — ссылка на артефакт (код, ADR, отчёт), который это доказывает.

---

# Блок 4. Облако (AWS)

Одна неделя плана = одна календарная неделя = 4 сессии по ~2 ч. Облако платное: заведите отдельный sandbox-аккаунт, в первый же день поставьте budget alarm
и после каждой недели делайте `terraform destroy` (или используйте LocalStack там, где достаточно эмуляции). Концепции переносятся на GCP и Azure.
Практика — деплой `sbx-hreg-nest` и `hreg-notifications` в AWS кодом.

## Неделя 13. Фундамент облака: IAM, Terraform, сеть

### День 1 — IAM и безопасность аккаунта
- [ ] **Теория:** AWS Organizations и отдельные аккаунты под окружения, root-пользователь (MFA, не использовать), IAM users/groups/roles/policies, identity-based vs resource-based policies, STS и `AssumeRole`, принцип минимальных прав, `Condition`, permission boundaries, SCP, IAM Identity Center, IAM Access Analyzer. Доступ CI без долгоживущих ключей: OIDC (GitLab/GitHub → роль в AWS). Task role и execution role контейнера.
- [ ] **Задание:** sandbox-аккаунт, budget alarm; роли `deployer` (для CI через OIDC) и `hreg-task-role` с минимально необходимыми правами (только свой S3-бакет и свои секреты); проверить через IAM Policy Simulator и Access Analyzer, что лишнего нет.
- **Самопроверка:**
  - Чем роль отличается от пользователя и почему для приложений и CI предпочтительны роли?
  - Что будет, если identity-based policy разрешает, а SCP запрещает?
  - Почему долгоживущие access keys в CI — риск и чем их заменяет OIDC?

### День 2 — Terraform на практике
- [ ] **Теория:** провайдеры, ресурсы, переменные и outputs, модули, `plan`/`apply`/`destroy`, state и remote backend (S3 + блокировка), drift, `import`, workspaces vs отдельные окружения, секреты в state, `terraform validate`/`tflint`/`checkov`. Terraform vs Pulumi vs CDK — trade-offs.
- [ ] **Задание:** репозиторий `hreg-infra`: remote state в S3, структура `modules/` + `envs/dev`, первый модуль (S3-бакет с шифрованием и блокировкой публичного доступа). Намеренно изменить ресурс вручную в консоли, найти drift через `plan`, вернуть. Прогнать `tflint` и `checkov`.
- **Самопроверка:**
  - Что такое state, почему его нельзя хранить локально в команде и что в нём опасно хранить?
  - Что делает `terraform import` и когда он нужен?
  - Как организовать несколько окружений без копипасты?

### День 3 — VPC и сеть
- [ ] **Теория:** CIDR, VPC в нескольких AZ, public/private подсети, Internet Gateway, NAT Gateway (и его стоимость), route tables, security groups vs NACL, VPC endpoints (gateway/interface), ALB vs NLB, Route 53, ACM (TLS-сертификаты), CloudFront обзорно, bastion vs SSM Session Manager.
- [ ] **Задание:** модуль `network` в Terraform: VPC в 2 AZ, public (ALB) и private (приложение, БД) подсети, NAT, security groups по цепочке ALB → app → БД, VPC endpoint для S3. Нарисовать схему и пройти трассу запроса от пользователя до приложения.
- **Самопроверка:**
  - Чем public подсеть отличается от private и как приватный контейнер выходит в интернет?
  - Чем security group отличается от NACL?
  - Почему NAT Gateway бывает неожиданно дорогим и как это снизить?

### Сессия 4 — Итог недели
- [ ] Собрать и задокументировать (README + схема) базовую инфраструктуру; `terraform destroy`.
- [ ] **Senior-практика:** ADR «Один AWS-аккаунт или несколько (по окружениям)».

---

## Неделя 14. Деплой HREG: контейнеры и вычисления

### День 1 — Контейнерные платформы AWS
- [ ] **Теория:** ECR (сканирование, lifecycle policy), ECS на Fargate vs EC2, EKS, Lambda, App Runner; сравнение по стоимости, операционной нагрузке, масштабированию и холодному старту. Task definition: CPU/память, `stopTimeout`, health checks, логирование, secrets из Secrets Manager.
- [ ] **Задание:** модуль `ecr` + пуш образов HREG (из недели 12) и notifications; lifecycle policy на удаление старых образов. Таблица «ECS Fargate vs EKS vs Lambda» для HREG с цифрами стоимости.
- **Самопроверка:**
  - Когда Fargate лучше EC2, а когда нет?
  - Что такое task role и execution role, чем они различаются?
  - Когда вместо ECS стоит выбрать EKS?

### День 2 — HREG на ECS/Fargate
- [ ] **Теория:** ECS service, target groups и health checks ALB, deregistration delay и graceful shutdown (SIGTERM, `stopTimeout`), autoscaling по CPU/запросам, rolling update и circuit breaker деплоя, логи в CloudWatch.
- [ ] **Задание:** модуль `hreg-service`: ECS service за ALB в private подсетях, HTTPS через ACM, `/health` как health check, autoscaling, секреты (пока из Secrets Manager без БД). Под нагрузкой k6 выкатить новую версию — ноль 5xx; убедиться, что graceful shutdown из недели 3 отрабатывает при остановке задачи.
- **Самопроверка:**
  - Как связаны deregistration delay, `stopTimeout` и время graceful shutdown?
  - Как ALB решает, что задача здорова?
  - Что произойдёт при деплое с нерабочим образом и как этому помогает deployment circuit breaker?

### День 3 — CI/CD в AWS
- [ ] **Теория:** деплой из GitLab CI через OIDC-роль (без ключей), цепочка build → push в ECR → обновление task definition → deploy, blue/green через CodeDeploy, откат, миграции БД как отдельный шаг, environments и ручной апрув на prod.
- [ ] **Задание:** расширить `.gitlab-ci.yml` HREG: OIDC-аутентификация, push в ECR, деплой в dev автоматически и в prod вручную; откат одной командой. Проверить сценарий «сломанный релиз → автоматический откат».
- **Самопроверка:**
  - Почему деплой через OIDC безопаснее, чем ключи в CI-переменных?
  - Как откатить релиз, если миграция БД уже применена?
  - Blue/green vs rolling в ECS — когда что?

### Сессия 4 — EKS обзорно и ADR
- [ ] **Теория:** EKS: control plane и node groups/Fargate, IRSA (роль на pod), AWS Load Balancer Controller, Karpenter обзорно. Сравнить с вашим деплоем в kind из недели 12.
- [ ] **Задание:** поднять минимальный EKS (или разобрать готовый Terraform-модуль без запуска, если дорого) и описать, что из Helm-чартов недели 12 переносится без изменений.
- [ ] **Senior-практика:** ADR «ECS/Fargate или EKS для HREG».

---

## Неделя 15. Данные, сообщения и секреты в облаке

### День 1 — Управляемые БД
- [ ] **Теория:** RDS/Aurora Postgres (Multi-AZ, read replicas, automated backups и PITR, parameter groups, maintenance windows, failover и его последствия для приложения), RDS Proxy, DocumentDB (совместимость с Mongo ограничена) vs MongoDB Atlas, шифрование at rest, группы безопасности для БД.
- [ ] **Задание:** Aurora/RDS Postgres для Postgres-варианта HREG в private подсети; приложение подключается по секрету из Secrets Manager. Выполнить failover и измерить, сколько запросов упало и как ведёт себя пул соединений. Восстановить БД в новый инстанс через PITR. Для Mongo-варианта — решение «DocumentDB или Atlas» с проверкой, что нужные операции (транзакции, индексы) поддерживаются.
- **Самопроверка:**
  - Что происходит с приложением при failover Multi-AZ и как к нему подготовиться?
  - Чем read replica отличается от Multi-AZ standby?
  - Почему DocumentDB не равен Mongo?

### День 2 — S3 и ElastiCache
- [ ] **Теория:** S3: бакеты, политики, блокировка публичного доступа, шифрование (SSE-S3/SSE-KMS), versioning, lifecycle, presigned URL, события S3. ElastiCache Redis (cluster mode, failover, шифрование, доступ только из VPC).
- [ ] **Задание:** выгрузку Excel (`/recognitionsExcel`) сделать асинхронной: задача формирует файл, кладёт в S3, пользователь получает presigned URL с коротким TTL; lifecycle удаляет файлы через 7 дней. Сессии и кэш HREG — на ElastiCache.
- **Самопроверка:**
  - Почему presigned URL лучше, чем отдавать файл через приложение?
  - Как случайно открыть бакет миру и как это предотвратить?
  - Что даёт SSE-KMS по сравнению с SSE-S3?

### День 3 — SQS, SNS, EventBridge, MSK
- [ ] **Теория:** SQS standard vs FIFO, visibility timeout, DLQ, long polling, partial batch response; SNS fan-out; EventBridge (правила, шины, схемы событий); MSK vs SQS/SNS по гарантиям и стоимости.
- [ ] **Задание:** заменить RabbitMQ из недели 10 на SNS → SQS с DLQ для `RecognitionStatusChanged`; идемпотентный консьюмер и inbox остаются. Сравнить с вариантом на EventBridge и записать trade-offs.
- **Самопроверка:**
  - Как visibility timeout связан с идемпотентностью и дублями?
  - Когда FIFO нужен, а когда он вредит пропускной способности?
  - SQS или Kafka/MSK — по каким критериям выбираете?

### Сессия 4 — Секреты и KMS
- [ ] **Теория:** Secrets Manager vs Parameter Store, ротация секретов, KMS: ключи (customer managed), key policies и grants, envelope encryption (`GenerateDataKey`), аудит через CloudTrail.
- [ ] **Задание:** заменить локальный KMS-эмулятор из недели 11 на реальный KMS для шифрования `personalMessage`; ротация секрета БД без рестарта всех инстансов; включить CloudTrail и найти в логах собственные вызовы KMS.
- **Самопроверка:**
  - Как приложение получает секрет и что будет, если он ротировался во время работы?
  - Чем key policy отличается от IAM policy для KMS?
  - Как по CloudTrail выяснить, кто расшифровал данные?

---

## Неделя 16. Эксплуатация, надёжность, стоимость

### День 1 — Observability в AWS
- [ ] **Теория:** CloudWatch Logs (Logs Insights), метрики и алармы, Container Insights, X-Ray vs OpenTelemetry (ADOT Collector), Amazon Managed Prometheus/Grafana, structured logs и корреляция по traceId, стоимость логов (retention, кардинальность).
- [ ] **Задание:** логи и метрики HREG и notifications в CloudWatch, OTel-трейсы через ADOT; SLO и burn rate алерт из недели 11 перенести на CloudWatch Alarms/Managed Prometheus; Logs Insights запрос для разбора ошибок по requestId. Выставить retention на логи.
- **Самопроверка:**
  - Когда CloudWatch достаточно, а когда нужен Prometheus/Grafana?
  - Из чего складывается стоимость логов и как её контролировать?
  - Как найти в логах конкретный запрос по requestId?

### День 2 — Надёжность и disaster recovery
- [ ] **Теория:** AZ vs регион, RPO/RTO, стратегии DR (backup & restore, pilot light, warm standby, active-active), бэкапы и их проверка, Route 53 health checks и failover, cross-region репликация, single points of failure, Well-Architected: Reliability pillar.
- [ ] **Задание:** описать для HREG RPO/RTO и выбрать DR-стратегию; провести «game day»: убить одну AZ (остановить задачи и подсети), проверить, что сервис жив; восстановить БД из бэкапа в другом регионе и замерить время восстановления.
- **Самопроверка:**
  - Чем RPO отличается от RTO и как они определяют стоимость решения?
  - Почему бэкап, который ни разу не восстанавливали, — не бэкап?
  - Какие у HREG остаются единые точки отказа?

### День 3 — Стоимость (FinOps)
- [ ] **Теория:** Cost Explorer, теги и распределение затрат, Budgets и anomaly detection, Savings Plans/Reserved/Spot, цена NAT и межзонного трафика, right-sizing, S3 storage classes, цена логов и метрик.
- [ ] **Задание:** расставить теги, посчитать TCO HREG (dev и prod) по компонентам, найти три способа сэкономить минимум 30% и оценить их риск; настроить budget и anomaly alert.
- **Самопроверка:**
  - Что обычно оказывается самой неожиданной статьёй расхода?
  - Когда Spot/Savings Plans оправданы, а когда нет?
  - Как показать бизнесу цену конкретной фичи?

### Сессия 4 — Well-Architected review и итог
- [ ] Провести Well-Architected review HREG по 6 столпам (операционка, безопасность, надёжность, производительность, стоимость, устойчивость): таблица находок и план исправлений.
- [ ] Финал: `terraform apply` с нуля поднимает всё окружение HREG, `terraform destroy` убирает; README с архитектурной схемой AWS и ADR из блока 4.
- [ ] **Senior-практика (system design):** «Мультирегиональный сервис с RPO < 1 мин» — репликация данных, маршрутизация, failover, стоимость.
- [ ] Обновить самооценку по списку «Что значит Senior», включая новый пункт про облако.
