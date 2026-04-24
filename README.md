# Проект: МАХ-бот клиники с подписанием через Госключ

## Содержание

1. [Архитектура целиком](#архитектура-целиком)
2. [Госключ — главный барьер и как его обойти](#госключ--главный-барьер-и-как-его-обойти)
3. [ЕСИА / Госуслуги](#есиа--госуслуги)
4. [MAX Bot API](#max-bot-api)
5. [КЭДО-прослойка: Диадок vs Контур.Сайн](#кэдо-прослойка-диадок-vs-контурсайн)
6. [Юридический каркас](#юридический-каркас)
7. [Безопасность передачи данных](#безопасность-передачи-данных)
8. [Работа с данными пользователя в MAX](#работа-с-данными-пользователя-в-max)
9. [Пошаговая логика работы](#пошаговая-логика-работы)
10. [Оценка сложности, сроков и стоимости](#оценка-сложности-сроков-и-стоимости)
11. [Главные риски](#главные-риски)
12. [Вердикт](#вердикт)
13. [Источники](#источники)

---

## Архитектура целиком

```
[Пациент в MAX]
     │
     │ ① старт диалога с ботом
     ▼
[MAX Bot API] ──webhook──► [Наш бэкенд клиники]
                                  │
                                  │ ② inline-кнопка "Войти через Госуслуги"
                                  ▼
                          [ЕСИА OAuth 2.0 + OIDC]
                          (подтверждение личности, scope: fullname, birthdate,
                           snils, inn, email, mobile, docs)
                                  │ ③ ID token + access_token
                                  ▼
                          [Наш бэкенд: создаём PDF/A-1
                           с ФИО, паспортом, СНИЛС,
                           текстом ИДС/оферты]
                                  │
                                  │ ④ POST документ + СНИЛС
                                  ▼
                 [Оператор-прослойка: Контур.Сайн / Диадок /
                  Астрал «API Госключ» / Агредатор «Госключ Директ»]
                                  │
                                  │ ⑤ СМЭВ 3
                                  ▼
                          [ЕПГУ → push в Госключ]
                                  │
                                  │ ⑥ пациент подписывает в Госключе
                                  │    (УНЭП или УКЭП)
                                  ▼
                 [Оператор ◄── СМЭВ ◄── подписанный пакет]
                                  │
                                  │ ⑦ webhook / polling
                                  ▼
                          [Наш бэкенд: PDF + CMS/CAdES подпись]
                                  │
                                  │ ⑧ уведомление в MAX
                                  ▼
                              [Пациент]
```

---

## Госключ — главный барьер и как его обойти

### Критичный факт
**У Госключа НЕТ публичного REST-API, в который может постучаться любая компания.** Интеграция с Госключом осуществляется только двумя способами.

### Путь А. Прямой через СМЭВ 3 (не подходит клинике)
- Ключ ЭП-ОВ (технологическая подпись организации)
- Защищённый канал (ViPNet/КриптоПро IPsec) к инфраструктуре электронного правительства
- Соответствие требованиям ФСТЭК и ФСБ, аттестация ИБ
- Лицензии: ФСТЭК на ТЗКИ, ФСБ на криптографию
- Регистрация ИС в реестре СМЭВ, заявка в Минцифры
- **Сроки: 6–8 месяцев, стоимость: несколько миллионов ₽ только на инфраструктуру**

### Путь Б. Через аккредитованного оператора (✅ адекватный путь)

| Оператор | Что даёт | Сроки | Ориентир стоимости |
|---|---|---|---|
| **Астрал «API Госключ»** | Готовый API, демо-контур, договор + NDA | ~2–4 недели | Под запрос, сотни тыс. ₽/год |
| **Агредатор «Госключ Директ»** (esia.pro) | SaaS или on-prem, документ + СНИЛС → подпись | **~1 неделя** | От ~150–300 тыс./год |
| **Контур.Диадок** | КЭДО-сервис + работа с Госключом | 2–4 недели | По тарифам Диадока |
| **Контур.Сайн** | ЭДО с физлицами, УНЭП через Госуслуги | 2–4 недели | От 15 700 ₽ интеграция |
| **Квантум (Quorum)**, **ELMA365**, **DocsVision** | Адаптеры Госключ | 2–8 недель | Под запрос |

### Протокол «компания ↔ Госключ» (единый через СМЭВ)

1. **Запрос подписания** `SendDocumentRequest`:
   - `DocumentContent` — файл **PDF/A-1**, max **6 Мб**
   - `RecipientIdentifier` — `СНИЛС` или `OID ЕСИА` пациента
   - `SignatureType` — `UNEP` (УНЭП) или `UKEP` (УКЭП)
   - `DocumentMetadata` — название, хэш
   - Пакет ≤ 20 файлов, суммарно ≤ 100 Мб
2. **Пациент** получает пуш в Госключ, видит все документы. **Выбрать «подписать только один» нельзя** — подписывает весь пакет.
3. **Ответ** `SignResult`:
   - `SignedContent` — файлы
   - `Signature` — `CMS/CAdES-BES` (отделённая) или `PAdES` (встроенная в PDF)
   - `CertificateInfo` — сертификат подписанта
4. **Доставка** — через callback в СМЭВ или polling (`GetResultRequest` по `messageId`).

### Форматы подписи
- **CAdES-BES / CMS** (`.sig`) — отделённая
- **PAdES** — встроенная в PDF (для PDF/A-1)
- Криптография: **ГОСТ Р 34.10-2012** (256 или 512)
- Проверка на нашей стороне: **КриптоПро CSP** / **ViPNet CSP** или **OpenSSL + gost-engine**

---

## ЕСИА / Госуслуги

**OAuth 2.0 + OpenID Connect 1.0** с национальной спецификой.

### Подключение (нужно юрлицу-клинике)
1. Подтверждённая учётка организации на Госуслугах
2. Заявка в техпортале ЕСИА (`esia.gosuslugi.ru`) с подписанием УКЭП
3. Загрузка сертификата ИС (`GOST3410_2012_256`)
4. Указание `redirect_uri`, выбор scopes
5. Тестовый контур → прод

### Scopes для клиники
- `openid` — обязательно
- `fullname` — ФИО
- `birthdate` — дата рождения
- `snils` — СНИЛС
- `id_doc` — паспорт
- `contacts` — телефон и email
- `gender`
- `usr_org` — если нужно проверить работу в организации

### Эндпойнты
```
GET  https://esia.gosuslugi.ru/aas/oauth2/ac      (авторизация)
POST https://esia.gosuslugi.ru/aas/oauth2/te      (обмен code → token)
GET  https://esia.gosuslugi.ru/rs/prns/{oid}      (базовые данные)
GET  https://esia.gosuslugi.ru/rs/prns/{oid}/docs (паспорт)
GET  https://esia.gosuslugi.ru/rs/prns/{oid}/ctts (контакты)
```

### Нюансы
- Каждый запрос подписывается **ГОСТ Р 34.10-2012-256**. Нужен крипто-провайдер (КриптоПро, OpenSSL gost-engine, esia-gw).
- Сервер должен быть в РФ.
- Библиотеки: Python `sokolovs/esia-oauth2` + `pycades`; готовый платный шлюз **esia.pro**.

---

## MAX Bot API

- REST на `https://botapi.max.ru`, HTTPS + `Authorization: <token>`
- Похож на Telegram Bot API: сообщения, inline-клавиатуры (до 210 кнопок)
- Типы кнопок: `link`, `callback`, `contact_request`, `location_request`, `app_launcher`
- Webhook (HTTPS) для прода, Long Polling для разработки
- Rate limit: **30 RPS**
- Форматирование: Markdown/HTML
- Поддерживает файлы
- SDK: официальный JS/TS; неофициальные Python (`maxapi`, `max-botapi-python`)

### Модерация и требования
- Модерация бота **до 48 часов**
- Медицинская тема разрешена (в MAX уже работают гос.кейсы: запись к врачу, больничные)
- Клиника должна быть зарегистрирована, иметь Политику обработки ПДн, быть Оператором ПДн в РКН

---

## КЭДО-прослойка: Диадок vs Контур.Сайн

### Контур.Диадок
- ЭДО между юрлицами (B2B)
- Работа с физлицом — только если у него КЭП
- В боте: разрывает UX, пациент идёт в веб-Диадок

### Контур.Сайн ← **рекомендуется**
- Специально для ЮЛ ↔ ФЛ / самозанятые
- Встроенный выпуск УНЭП через Госуслуги
- REST API:
  - `POST /v1/contents` — загрузить файл → `contentId`
  - `POST /v1/signatures` — создать операцию: `contentId[]`, `recipient`
  - `GET /v1/search` — статусы
  - `GET /v1/certificates` — найти сертификат получателя
- Документы ≤ 6 Мб, формат подписи — CAdES-BES отсоединённая
- Юридически достаточно для ИДС (ст. 20 ФЗ-323) и договоров (УНЭП по соглашению)

---

## Юридический каркас

1. **ФЗ-152 «О персональных данных»**:
   - Регистрация Оператора ПДн в РКН
   - Политика обработки ПДн
   - Согласие пациента (можно подписать через Госключ)
   - УЗ-3 (здоровье = спецкатегория)
   - Модель угроз, СЗИ: антивирус, МСЭ, СКЗИ
2. **ФЗ-63 «Об электронной подписи»** — соглашение о применении ЭП (оферта, подписывается в Госключе)
3. **ФЗ-323 ст. 20** — ИДС может быть подписано УКЭП или ПЭП через ЕСИА
4. **ФЗ-242** — медданные хранятся на территории РФ
5. Если передавать ИДС в ЕГИСЗ/РМИС — отдельная интеграция (через МИС: Медиалог, ArchiMed+, 1С:Медицина)

### Ответственность (уголовная/административная)

| Статья | За что | Санкция |
|---|---|---|
| ст. 13.11 КоАП (152-ФЗ) | Нарушение правил обработки ПДн | До 18 млн ₽ для ЮЛ |
| ст. 13.11 ч. 12–15 (2024) | Утечка ПДн | Оборотные 1–3%, до 500 млн ₽ |
| ст. 274 УК РФ | Нарушение правил эксплуатации СЗИ | До 5 лет |
| ст. 272 УК РФ | Неправомерный доступ | До 7 лет |
| ст. 272.1 УК РФ (2024) | Незаконное использование/передача ПДн | До 10 лет |
| ст. 137 УК РФ | Сбор сведений о частной жизни | До 4 лет |

---

## Безопасность передачи данных

### Схема слоёв защиты

```
[Пациент] ──ГОСТ TLS──► [Госключ (Минцифры)]
                              ▲
                              │ ГОСТ-TLS + VPN
                              │
[СМЭВ 3] ◄─── IPsec/ViPNet ───┘
   ▲
   │ IPsec + ViPNet Coordinator (ГОСТ-шифрование)
   │
[Оператор: Контур / Астрал / Агредатор]
   ▲
   │ HTTPS TLS 1.2/1.3 + API-токен + (опц.) mTLS
   │
[Наш бэкенд клиники]
   ▲
   │ HTTPS TLS 1.3
   │
[MAX Bot] ◄─── [Пациент]
```

### По участкам
1. **Пациент ↔ MAX** — TLS 1.3. Паспортные данные не передаются.
2. **Пациент ↔ ЕСИА** — логин напрямую у Госуслуг, ГОСТ-TLS.
3. **Бэкенд ↔ ЕСИА** — HTTPS + ГОСТ 34.10-2012 подпись каждого запроса.
4. **Бэкенд ↔ Оператор** — TLS 1.2/1.3 + Bearer/mTLS + HMAC-подпись тела + УКЭП клиники на самом документе.
5. **Оператор ↔ СМЭВ** — ViPNet/IPsec с ГОСТ Кузнечик, ЭП-ОВ на каждом SOAP, аттестация ФСТЭК УЗ-1.
6. **СМЭВ → Госключ** — внутренняя сеть Минцифры. Приватный ключ в Android Keystore / iOS Secure Enclave.

### Целостность документа
Документ имеет **хэш ГОСТ Р 34.11-2012 (Стрибог)**, фиксируется на каждом этапе. Подмена на лету невозможна — подпись не пройдёт проверку.

### ПДн в покое на нашей стороне
- БД с шифрованием диска (LUKS/BitLocker)
- Шифрование полей ПДн (AES-256 или ГОСТ Кузнечик)
- Сервер в РФ, УЗ-3
- Роли, аудит-логи, ротация ключей (Vault/KMS)

---

## Работа с данными пользователя в MAX

### Три уровня данных

**🟢 Уровень 1. Обычные ПДн (можно вводить в чат):**
- ФИО, телефон, email
- Вопросы администратору
- Выбор услуги из меню

**🟡 Уровень 2. Чувствительные ПДн (НЕ вводить текстом):**
- Паспорт, СНИЛС, полис ОМС/ДМС
- Адрес регистрации
- Правильно: кнопка «Подтвердить через Госуслуги» → редирект ЕСИА → данные приходят напрямую на наш сервер.

**🔴 Уровень 3. Медицинская тайна (спецкатегория):**
- Диагноз, симптомы, анализы
- **Нельзя в чате.** Только через **MAX Mini App** (WebView с нашего домена под нашим TLS) или защищённый ЛК на сайте.

### Архитектура «бот = триггеры и кнопки»

В чате нет полей, куда пациент руками вводит паспорт/СНИЛС. Всё — через кнопки и редиректы.

### Обязательное первое сообщение (ст. 18 152-ФЗ)
1. Кто оператор ПДн (ЮЛ, ИНН, адрес)
2. Какие данные собираются
3. Цель обработки
4. Срок хранения (25 лет по приказу Минздрава 530н)
5. Права пациента (отозвать, запросить, удалить)
6. Ссылка на Политику обработки ПДн
7. Кнопка «Согласен» — фиксируется в БД с timestamp + user_id + policy_hash

### Про MAX
- Сервис VK, серверы в РФ, соответствует 242-ФЗ
- VK — оператор ПДн с регистрацией в РКН
- E2E для бот-чатов нет (как в Telegram), но есть TLS
- DPA с VK не нужен — MAX считается каналом связи

---

## Пошаговая логика работы

### Акт 1. Знакомство и согласие на ПДн

**1.1** Пациент пишет `/start`:
```json
POST /max/webhook
{
  "update_type": "message_created",
  "message": {
    "sender": { "user_id": 88775544, "name": "Иван" },
    "body": { "text": "/start" }
  }
}
```
Бэкенд создаёт `users` с `status=NEW, consent_given=false`.

**1.2** Бот отвечает:
```json
POST https://botapi.max.ru/messages?access_token=<BOT_TOKEN>
{
  "chat_id": 88775544,
  "text": "👋 Здравствуйте! Для работы нужно согласие на обработку ПДн...",
  "attachments": [{
    "type": "inline_keyboard",
    "payload": {
      "buttons": [[
        { "type": "callback", "text": "✅ Согласен", "payload": "consent_yes" },
        { "type": "callback", "text": "❌ Отказаться", "payload": "consent_no" }
      ]]
    }
  }]
}
```

**1.3** Нажал «Согласен»:
- `consents (user_id, policy_hash, timestamp, ip, source='max_bot')`
- `users.consent_given = true`

### Акт 2. Идентификация через ЕСИА

**2.1** Бот формирует OAuth URL (запрос подписан ГОСТ):
```python
state = secrets.token_urlsafe(32)
timestamp = datetime.utcnow().strftime('%Y.%m.%d %H:%M:%S +0000')
scopes = "openid fullname birthdate gender snils id_doc contacts"
client_secret = gost_sign(scopes + timestamp + client_id + nonce, our_esia_cert)

url = f"https://esia.gosuslugi.ru/aas/oauth2/ac?client_id={CLIENT_ID}" \
      f"&scope={scopes}&response_type=code&client_secret={client_secret}" \
      f"&state={state}&timestamp={timestamp}" \
      f"&redirect_uri=https://bot.clinic.ru/esia/callback&access_type=online"
```

Отправляем кнопку-ссылку в MAX.

**2.2** ЕСИА редиректит:
```
GET https://bot.clinic.ru/esia/callback?code=ABC123&state=<state>
```

Бэкенд обменивает code на токены:
```
POST https://esia.gosuslugi.ru/aas/oauth2/te
client_id=...&code=ABC123&grant_type=authorization_code
&client_secret=<ГОСТ-подпись>&state=...&timestamp=...
```
Ответ: `access_token`, `id_token` (JWT с `oid`), `refresh_token`, `expires_in=3600`.

**2.3** Получаем данные:
```
GET https://esia.gosuslugi.ru/rs/prns/{oid}
Authorization: Bearer <access_token>
```
Ответ содержит ФИО, дату рождения, СНИЛС, ИНН, `trusted=true`.

```
GET https://esia.gosuslugi.ru/rs/prns/{oid}/docs
```
Паспорт (серия, номер, дата, кем выдан).

```
GET https://esia.gosuslugi.ru/rs/prns/{oid}/ctts
```
Телефон, email.

Данные шифруются и сохраняются в `users`. `identity_verified=true`.

**2.4** Бот показывает меню: «Подписать ИДС», «Записаться», «Мои документы».

### Акт 3. Формирование документа

**3.1** Нажал «Подписать ИДС».

**3.2** Генерация PDF/A-1:
1. Шаблон ИДС + данные пациента
2. `weasyprint` / `iText` → PDF/A-1 ≤ 6 Мб
3. `sha256_hash = sha256(pdf_bytes)`
4. УКЭП клиники (PAdES через КриптоПро) — первая подпись
5. S3: `documents/{doc_id}.pdf`
6. `documents (id, user_id, type='ids', status='pending_sign', hash)`

**3.3A** Загрузка в Контур.Сайн:
```
POST https://api.kontur.ru/sign/v1/contents
Authorization: Bearer <KONTUR_TOKEN>
Content-Type: multipart/form-data
file: <ids_signed.pdf>
```
Ответ: `{"contentId": "cnt_...", "sha256": "...", "size": 87234}`

**3.3B** Операция подписания:
```json
POST https://api.kontur.ru/sign/v1/signatures
{
  "contents": [{ "contentId": "cnt_..." }],
  "recipient": {
    "snils": "12345678900",
    "fullName": "Петров Иван Сергеевич",
    "phone": "+79991234567"
  },
  "signatureType": "UNEP_GOSKEY",
  "documentTitle": "Информированное согласие",
  "callbackUrl": "https://bot.clinic.ru/kontur/callback",
  "redirectUrl": "max://open/bot/clinic_bot?startPayload=signed_{docId}"
}
```
Ответ:
```json
{
  "signatureOperationId": "sig_op_a1b2c3d4",
  "status": "PENDING_SIGN",
  "goskeyDeeplink": "https://goskey.ru/sign/...",
  "shortLink": "https://kontur.ru/s/abc123",
  "expiresAt": "2026-04-27T23:59:59Z"
}
```

**3.4** Бот присылает ссылку в MAX:
```json
{
  "chat_id": 88775544,
  "text": "📄 Документ готов. Откроется Госуслуги → «Подписать в Госключе»...",
  "attachments": [{
    "type": "inline_keyboard",
    "payload": {
      "buttons": [[
        { "type": "link", "text": "🔑 Подписать в Госключе",
          "url": "https://kontur.ru/s/abc123" }
      ]]
    }
  }]
}
```
`documents.status = 'sent_to_signing'`.

### Акт 4. Подписание (вне нашего контроля)

1. Открывает ссылку → веб-страница Контура
2. Авторизация через Госуслуги
3. «Отправить в Госключ» → Контур через СМЭВ шлёт документ
4. Пуш в Госключ → открывает → «Подписать»
5. Госключ подписывает УНЭП (ГОСТ 34.10-2012, ключ на устройстве)
6. Подпись через СМЭВ → Контур

### Акт 5. Получение подписи

**5.1** Webhook от Контура:
```json
POST https://bot.clinic.ru/kontur/callback
X-Kontur-Signature: <HMAC-SHA256>

{
  "event": "signature_completed",
  "signatureOperationId": "sig_op_a1b2c3d4",
  "status": "SIGNED",
  "signedAt": "2026-04-24T18:45:21Z",
  "signer": {
    "fullName": "Петров Иван Сергеевич",
    "snils": "12345678900",
    "certificate": {
      "serial": "0123456789ABCDEF",
      "issuer": "УЦ Госключ",
      "validFrom": "2026-01-15",
      "validTo": "2027-01-15"
    }
  },
  "artifacts": [
    { "type": "signed_pdf",    "url": "...", "sha256": "..." },
    { "type": "signature_cms", "url": "...", "sha256": "..." }
  ]
}
```

**5.2** Бэкенд:
```python
assert hmac_verify(body, header_signature, KONTUR_SECRET)
signed_pdf    = GET artifacts[0].url
signature_cms = GET artifacts[1].url
verify = cryptopro.verify(signed_pdf, signature_cms, signer_cert)
assert verify.valid
assert verify.cert.snils == user.snils
s3.upload(f"documents/{doc_id}_signed.pdf", signed_pdf)
s3.upload(f"documents/{doc_id}.sig", signature_cms)
UPDATE documents SET status='signed', signed_at=..., signer_cert_serial=... WHERE id=...
```

**5.3** Бот отправляет файл пациенту:
```json
{
  "chat_id": 88775544,
  "text": "✅ Документ подписан!",
  "attachments": [{
    "type": "file",
    "payload": { "url": "https://bot.clinic.ru/docs/download/{doc_id}?token=<one_time>" }
  }]
}
```
Одноразовая ссылка живёт 24 часа.

### Акт 6. Нештатные ситуации

**Таймаут подписания** — cron каждые 5 минут, после 24 ч напоминание, после 72 ч → `expired`.

**Ошибка подписания:**
```json
{
  "event": "signature_failed",
  "status": "REJECTED",
  "errorCode": "USER_REJECTED"  // CERT_INVALID | TIMEOUT | SNILS_MISMATCH
}
```
Бот: «Документ отклонён. Повторить?»

**Текст вместо кнопок** — LLM/regex-классификатор интентов, fallback «напишите /menu».

**Отзыв согласия** — команда `/revoke`, через 30 дней hard delete (кроме медкарт — 25 лет с анонимизацией).

### Таблица внешних вызовов

| № | Направление | Метод | Что передаём | Что получаем |
|---|---|---|---|---|
| 1 | MAX → нас | webhook | `message`, `callback` | — |
| 2 | Нас → MAX | `POST /messages` | `chat_id`, `text`, `buttons` | `message_id` |
| 3 | Пациент → ЕСИА | redirect | `client_id`, `scope`, `state`, ГОСТ-подпись | `code` |
| 4 | Нас → ЕСИА | `POST /te` | `code`, `client_secret` | `access_token`, `id_token` |
| 5 | Нас → ЕСИА | `GET /rs/prns/{oid}` | `Bearer token` | ФИО, паспорт, СНИЛС |
| 6 | Нас → Контур | `POST /contents` | PDF | `contentId` |
| 7 | Нас → Контур | `POST /signatures` | `contentId`, СНИЛС | `deeplink`, `operationId` |
| 8 | Контур → нас | webhook | `operationId`, `status`, артефакты | — |
| 9 | Нас → Контур | `GET /artifacts/{id}` | `Bearer token` | Подписанный PDF, CMS |
| 10 | Нас → MAX | `POST /messages` | `chat_id`, файл | — |

### State machine документа

```
DRAFT
  ↓ PDF сгенерирован
PENDING_CLINIC_SIGN
  ↓ УКЭП клиники
READY_TO_SEND
  ↓ залит в Контур
SENT_TO_SIGNING
  ↓                         ↓
  ↓ webhook SIGNED          ↓ 72h без ответа
  ↓                         ↓
VERIFYING                   EXPIRED
  ↓ подпись проверена
SIGNED ✅
  ↓ доставлен
DELIVERED ✅
```

### Ключевые моменты реализации

1. **Идемпотентность webhook'ов** — `processed_webhooks (hash)` с TTL 7 дней.
2. **Подпись webhook'ов** — HMAC у Контура, `X-MAX-Signature` у MAX.
3. **Очередь задач** — RabbitMQ/Redis Streams с ретраями.
4. **Токены ЕСИА** — `access_token` 1 ч, `refresh_token` для обновления, хранить зашифровано.
5. **Маскирование ПДн в логах** — паспорт `45**:*****6`.
6. **Rate limit MAX** — 30 RPS, bucket-ограничитель.

---

## Оценка сложности, сроков и стоимости

### Трудоёмкость MVP

| Блок | Сложность | Часы |
|---|---|---|
| MAX-бот (webhook, кнопки, файлы) | 🟢 низкая | 30–50 |
| Бэкенд (NestJS/FastAPI/Go), БД, очереди | 🟡 средняя | 80–120 |
| ЕСИА OAuth + ГОСТ-криптография | 🔴 высокая | 60–100 (через esia.pro — 20) |
| Генерация PDF/A-1 | 🟢 низкая | 20–30 |
| Контур.Сайн API | 🟡 средняя | 40–60 |
| Верификация подписи ГОСТ (CAdES) | 🟡 средняя | 20–40 |
| Админка, отчётность, хранение | 🟡 средняя | 60–100 |
| Юрдок-пакет | — | юрист ~30–60 тыс. ₽ |
| Продовая инфраструктура в РФ | 🟡 средняя | 40–60 |
| Модерация MAX | 🟢 низкая | 48 ч календарно |
| **Итого** | | **~350–550 ч** |

**Сроки MVP:** 8–12 недель командой middle+senior fullstack (1 senior + 1 middle). В одиночку — 14–18 недель.

### Стоимость разработки

| Уровень | Ставка | Оценка (350–550 ч) |
|---|---|---|
| Один разработчик, фикс-прайс | — | **1 200 000 – 1 900 000 ₽** |
| Команда из студии | 4 500–7 000 ₽/ч | 2 000 000 – 3 500 000 ₽ |
| Интеграторская компания | 8 000–15 000 ₽/ч | 4 000 000 – 8 000 000 ₽ |

### Ежемесячные расходы после запуска
- Контур.Сайн — от 5–15 тыс. ₽/мес
- ЕСИА-шлюз (esia.pro) — 5–20 тыс. ₽/мес
- Хостинг РФ (Selectel/VK Cloud) с УЗ-3 — 15–40 тыс. ₽/мес
- Поддержка/SRE — 50–150 тыс. ₽/мес
- УКЭП юрлица — ~5 тыс. ₽/год

---

## Главные риски

1. **ЕСИА + ГОСТ-криптография** — единственная зона с высоким риском залипания. Без опыта — 2–4 недели на разбор. Снимается через платный шлюз esia.pro.
2. **Требования 152-ФЗ** — DPA с Контуром, сервер в РФ, УЗ-3.
3. **Модерация MAX** — 48 ч, может завернуть при некорректных текстах про ПДн.
4. **Пакетная подпись Госключа** — все документы подписываются разом. Для раздельного согласия — отдельные запросы.
5. **Длина UX** — 6–8 шагов у пациента, нужна отдельная работа по конверсии.

---

## Вердикт

- **Проект реальный и технически посильный.**
- **Ключевое решение:** НЕ прямая СМЭВ-интеграция, а связка **MAX Bot + ЕСИА OAuth (через esia.pro или свой ГОСТ-OpenSSL) + Контур.Сайн + Госключ**.
- **Единственная неприятная переменная** — ЕСИА/ГОСТ. Перед фиксированием цены — 1–2 дневный спайк на тестовом контуре.
- **Оценка одним разработчиком:** 1,2–1,9 млн ₽, 8–12 недель.

### Условие: перед стартом — 2–3 дня research-спайка
- Поднять ЕСИА OAuth в тестовом контуре
- Прогнать один документ через Контур.Сайн (демо)
- Если зелёный → фиксируем цену и сроки
- Если красный (маловероятно) → пересматриваем

---

## Источники

### Госключ / интеграция
- Астрал — API Госключ: https://astral.ru/corporate/api-gosklyuch/
- Агредатор — Госключ Директ: https://agredator.ru/goskey
- esia.pro — Госключ Директ: https://esia.pro/goskey
- Кворум — Адаптер Минцифры Госключ: https://www.quorum.ru/smev/goskey/
- ads-soft — интеграция Госключ: https://ads-soft.ru/articles/kak-gosklyuch-zakryvaet-yuridicheskie-riski-i-kak-ego-integrirovat-cherez-api/
- ELMA365 — интеграция КЭДО с Госключ: https://elma365.com/ru/help/kedo/kedo-goskey-integration.html
- Диадок — отправка в Госключ: https://www.diadoc.ru/articles/84046-dokumenty_iz_diadoka
- Диадок — работа с Госключом: https://support.kontur.ru/diadoc/79739-rabota_s_gosklyuchom
- id-sys — про Госключ: https://www.id-sys.ru/articles/goskluch.html
- Госключ (ФНС): https://www.nalog.gov.ru/rn77/goskey/

### ЕСИА / OAuth
- ГАРАНТ — Методические рекомендации ЕСИА: https://base.garant.ru/71509172/3e22e51c74db8e0b182fad67b502e640/
- esia.pro — Wiki: https://wiki.esia.pro/docs/esia-gw/for-developers/general-provisions/
- sokolovs/esia-oauth2: https://github.com/sokolovs/esia-oauth2
- МИАЦ — OAUTH2 в ЕСИА: https://miac.volmed.org.ru/wiki/index.php/Авторизация_пользователей_через_OAUTH2_в_ЕСИА
- iitrust — интеграция с ЕСИА: https://iitrust.ru/articles/expert/integratsiya-s-esia-kak-i-dlya-chego-nujno-integrirovat-svou-sistemu/

### MAX Bot API
- dev.max.ru — API MAX: https://dev.max.ru/docs-api
- dev.max.ru — портал разработчика: https://dev.max.ru/
- max-botapi-python: https://github.com/max-messenger/max-botapi-python
- VK — медсервисы в MAX: https://vk.company/ru/press/releases/12207/

### Контур.Сайн / Диадок
- Контур.Сайн — интеграция: https://kontur.ru/sign/integration
- Контур.Сайн: https://kontur.ru/sign
- API Сайн — методы: https://www.kf4.ru/api/api-sajn
- Диадок — API: https://www.diadoc.ru/integrations/api

### СМЭВ и инфобезопасность
- iitrust — СМЭВ: https://iitrust.ru/articles/sistema-mejvedomstvennogo-elektronnogo-vzaimodeystviya-smev-chto-eto-zachem-ona-nujna-i-kak-rabotaet
- РЦН — требования ИБ при подключении к ЕСИА/СМЭВ: https://rcngroup.ru/blog/esia-i-smjev-trebovanija-k-ib-pri-podkljuchenii-k-sisteme/

### Юридическая база
- КонсультантПлюс — ст. 20 ФЗ-323 (ИДС): https://www.consultant.ru/document/cons_doc_LAW_121895/0b1cadf39ebeb0f1fed2ef0b8ebab5973197d7f1/
- ГАРАНТ — правила подписания ИДС: https://www.garant.ru/news/1506542/
