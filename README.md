# StudShare

> Крос-платформний застосунок для студентів ЛНУ імені Івана Франка, який допомагає знайти житло та співмешканців у Львові з урахуванням сумісності за способом життя.

Ключова ідея: знайти не просто квартиру, а **людей, з якими комфортно жити**. StudShare поєднує дві групи студентів: тих, хто вже має квартиру чи кімнату і шукає ще одну людину, та тих, хто шукає, до кого підселитися. Окрім дошки оголошень, застосунок рахує **сумісність** між користувачами за звичками (режим сну, охайність, рівень шуму, куріння), бюджетом і текстом «про себе».

Реєстрація доступна лише з університетською поштою `@lnu.edu.ua` з підтвердженням кодом, тож спільнота лишається студентською.

---

## Автор

- **ПІБ**: Диман Софія Орестівна
- **Група**: ФеІ-36
- **Керівник**: Мисюк Р. В., доцент
- **Дата виконання**: 10.12.2026

---

## Загальна інформація

- **Тип проєкту**: Крос-платформний застосунок (мобільний + веб) з REST API
- **Мови програмування**: TypeScript (клієнт), JavaScript / Node.js (сервер), Python (NLP-сервіс), SQL
- **Фреймворки / Бібліотеки**: Expo, React Native, Expo Router, Express, MySQL, FastAPI, sentence-transformers

| Шар | Стек |
| --- | --- |
| Клієнт | Expo SDK 58, React Native 0.88, React 19, Expo Router (файлова маршрутизація), TypeScript, Axios |
| Карти | `react-native-maps` (мобільні), Leaflet + OpenStreetMap (веб) |
| Сервер | Node.js, Express 5, `mysql2`, `jsonwebtoken`, `bcryptjs`, `multer`, `nodemailer`, `express-rate-limit`, `swagger-jsdoc`, `swagger-ui-express` |
| База даних | MySQL 8.0 (у Docker) |
| NLP-сервіс | Python, FastAPI, Uvicorn, `sentence-transformers` (модель `paraphrase-multilingual-MiniLM-L12-v2`) |
| Геокодування | Nominatim (OpenStreetMap) |

У клієнті також увімкнені React Compiler і типізовані маршрути (`typedRoutes`).

**Де працює.** Клієнт написаний один раз на Expo / React Native і працює у браузері на комп'ютері (верхня навігація, адаптивна сітка оголошень) та як мобільний застосунок на iOS і Android (нижня панель вкладок, нативні карти). Платформо-специфічні місця (карта, зберігання токена, вставка фото) винесені в окремі модулі.

---

## Опис функціоналу

- Реєстрація з університетською поштою та підтвердження 6-значним кодом
- Два типи оголошень: «Маю житло» та «Шукаю підселення»
- Стрічка з фільтрами за типом, районом, максимальною ціною та статтю
- До 6 фото на оголошення житла: додавання, видалення, заміна (на вебі можна вставити з буфера, `Ctrl+V`)
- Карта Львова з оголошеннями, адреси автоматично перетворюються на координати
- Обране з миттєвим оновленням інтерфейсу (при помилці мережі зміна відкочується)
- Анкета співмешканця: повзунки звичок, бюджет, опис про себе
- Відсоток сумісності на картках оголошень і на сторінках профілів
- Редагування, видалення та закриття оголошення кнопкою «Місце знайдено»
- Зв'язок з автором через Telegram або телефон
- Відкриття адреси в Apple Maps чи Google Maps
- Адаптивний інтерфейс: дві колонки на великих екранах, одна на телефоні
- Інтерактивна документація API (Swagger) за адресою `/api-docs`

---

## Опис основних класів / файлів

| Клас / Файл | Призначення |
| --- | --- |
| `backend/server.js` | Точка входу сервера: підключення маршрутів, статика `/uploads`, Swagger |
| `backend/db.js` | Пул з'єднань MySQL |
| `backend/routes/auth.js` | Реєстрація, підтвердження коду, вхід, повторне надсилання коду |
| `backend/routes/posts.js` | CRUD оголошень, фільтри, пошук поруч, фото, закриття |
| `backend/routes/favorites.js` | Додавання та видалення обраного |
| `backend/routes/profile.js` | Анкета користувача та публічний профіль із сумісністю |
| `backend/middleware/auth.js` | Перевірка JWT |
| `backend/middleware/requireVerified.js` | Доступ лише для підтверджених користувачів |
| `backend/services/compatibility.js` | Формула сумісності (є Jest-тести) |
| `backend/services/nlp.js` | Звернення до NLP-сервісу за вектором тексту |
| `backend/services/geocode.js` | Перетворення адреси на координати через Nominatim |
| `backend/services/mailer.js` | Надсилання коду підтвердження поштою |
| `nlp-service/main.py` | FastAPI-сервіс: `POST /embed` повертає вектор тексту, `GET /health` |
| `mobile/app/(auth)/` | Екрани входу, реєстрації та підтвердження коду |
| `mobile/app/(tabs)/` | Вкладки: стрічка, карта, обране, профіль |
| `mobile/app/post/` | Перегляд, створення та редагування оголошення |
| `mobile/context/AuthContext.tsx` | Стан авторизації та токен |
| `mobile/context/FavoritesContext.tsx` | Стан обраного з оптимістичним оновленням |
| `mobile/components/PostCard.tsx` | Картка оголошення з бейджем сумісності |
| `mobile/components/PostsMap.tsx`, `PostsMap.web.tsx` | Карта для мобільних і для вебу |
| `mobile/components/PhotoPicker.tsx` | Вибір і вставка фото |
| `mobile/services/api.ts` | Axios-клієнт з токеном і таймаутом |
| `database/schema.sql`, `seed-demo.sql` | Схема бази та демо-дані |

### Структура репозиторію

```
.
├── backend/          REST API на Express (routes, middleware, services, seed-uploads)
├── mobile/           Expo-застосунок для iOS, Android і вебу (app, components, context, services)
├── nlp-service/      FastAPI-сервіс текстових ембедингів
├── database/         schema.sql, seed-demo.sql, migrations/
├── screenshots/      скриншоти для README
├── docker-compose.yml   MySQL
└── .env.example         шаблон змінних середовища
```

### Схема бази даних

| Таблиця | Призначення |
| --- | --- |
| `users` | Підтверджені акаунти: ім'я, email, хеш пароля, `is_verified` |
| `pending_registrations` | Незавершені реєстрації: тимчасові дані, хеш коду, строк дії, лічильник спроб |
| `profiles` | Анкета: `sleep`, `cleanliness`, `noise` (1–5), `smoking` (1–3), бюджет, `bio`, `bio_embedding` (JSON) |
| `posts` | Оголошення: тип, ціна, район, стать, адреса, координати, контакт, статус `open` / `closed` |
| `post_photos` | Фото, прив'язані до оголошення |
| `favorites` | Зв'язок «користувач — оголошення» |

`profiles`, `posts` і `favorites` посилаються на `users`, а `post_photos` і `favorites` на `posts`. Усі зовнішні ключі мають `ON DELETE CASCADE`.

---

## Як це працює

### Сумісність

Сумісність показує, наскільки двоє студентів підходять один одному. Вона складається з анкетної частини **Q** (вага 60%) і текстової частини **T** (вага 40%). Логіка розміщена в `backend/services/compatibility.js`, тести запускаються командою `cd backend && npm test`.

```mermaid
flowchart TD
    P["Профілі користувачів A і B<br/>таблиця profiles"]

    subgraph QS["Анкета, вага 60%"]
        Q1["Сон, охайність, шум, куріння<br/>1 - abs(a - b) / діапазон"]
        Q2["Бюджет<br/>діапазони перетинаються = 1<br/>інакше 1 - розрив / 2000"]
        Q3["Q = середнє всіх<br/>доступних балів"]
        Q1 --> Q3
        Q2 --> Q3
    end

    subgraph TS["Текст про себе, вага 40%"]
        T1["bio обох користувачів"]
        T2["NLP-сервіс, вектор з 384 чисел<br/>рахується при збереженні анкети"]
        T3["T = косинусна подібність<br/>обмежена діапазоном 0..1"]
        T1 --> T2 --> T3
    end

    P --> Q1
    P --> Q2
    P --> T1

    Q3 --> C{"Є обидві<br/>оцінки?"}
    T3 --> C

    C -->|"так"| F1["0.6 * Q + 0.4 * T"]
    C -->|"лише одна"| F2["Береться наявна"]
    C -->|"жодної"| N["null<br/>бейдж не показується"]

    F1 --> R["Множення на 100<br/>і округлення"]
    F2 --> R

    R --> V{"Значення"}
    V -->|"від 75"| G["Зелений бейдж"]
    V -->|"50 - 74"| Y["Жовтий бейдж"]
    V -->|"нижче 50"| D["Червоний бейдж"]

    style QS fill:#f4f7ef,stroke:#b9c7ae
    style TS fill:#f1f4f8,stroke:#b4c3d6
    style N fill:#eeeeea,stroke:#9a9f94,color:#555
    style G fill:#e3f4ea,stroke:#2e9e5b,color:#1f6d3e
    style Y fill:#fbf1d9,stroke:#d99a1b,color:#8a6410
    style D fill:#f8e4e3,stroke:#c0504d,color:#8c3431
```

**Анкетна частина Q.** Для кожної риси, вказаної в обох користувачів, рахується `1 - abs(a - b) / range`, де `range` дорівнює 4 для сну, охайності й шуму та 2 для куріння. Для бюджету: якщо діапазони перетинаються, бал 1, інакше кожні 1000 грн розриву знімають 0.5 (`max(0, 1 - gap / 2000)`). Q є середнім усіх отриманих балів.

**Текстова частина T.** Під час збереження анкети (`PUT /api/profile`) бекенд надсилає `bio` у NLP-сервіс. Мультимовна модель `paraphrase-multilingual-MiniLM-L12-v2` повертає нормалізований вектор із 384 чисел, який зберігається в `profiles.bio_embedding` і клієнту не віддається. T дорівнює косинусній подібності векторів, обмеженій діапазоном 0..1. Якщо NLP-сервіс недоступний, анкета все одно зберігається, а T просто не рахується.

**Підсумок.** `round((0.6 * Q + 0.4 * T) * 100)`, якщо є обидві частини; інакше береться наявна, а якщо немає жодної, бейдж не показується. Ціна, тип оголошення і стать у розрахунку не беруть участі.

**Приклад.** Сон 4 і 5, охайність 3 і 5, шум 2 і 2, куріння 1 і 1, бюджети 3000–5000 і 4000–6000 грн дають Q = (0.75 + 0.5 + 1 + 1 + 1) / 5 = 0.85. Якщо T = 0.55, то 0.6 · 0.85 + 0.4 · 0.55 = 0.73, тобто **73%** (жовтий бейдж).

| Значення | Колір бейджа |
| --- | --- |
| $\color{#2e9e5b}{\textsf{75–100\%}}$ | зелений |
| $\color{#d99a1b}{\textsf{50–74\%}}$ | жовтий |
| $\color{#c0504d}{\textsf{0–49\%}}$ | червоний |

### Реєстрація та безпека

Реєстрація двоетапна, і акаунт створюється тільки після підтвердження пошти:

1. `POST /api/auth/register` перевіряє домен `@lnu.edu.ua`, зберігає дані в `pending_registrations` і надсилає код на пошту (без SMTP код виводиться в консоль бекенду).
2. `POST /api/auth/verify` перевіряє код і в одній транзакції створює користувача та видаляє запис з очікування.
3. Повертається JWT на 30 днів, і користувач одразу входить у застосунок.

Що захищено:

- **Домен пошти**: дозволена лише `@lnu.edu.ua` (змінна `ALLOWED_EMAIL_DOMAIN`).
- **Код підтвердження**: криптографічно стійкий генератор, у базі лише HMAC-SHA256 хеш, порівняння через `timingSafeEqual`; діє 15 хвилин, після 5 невдалих спроб потрібен новий.
- **Паролі** хешуються через bcrypt.
- **Обмеження частоти**: 30 запитів за 15 хвилин на авторизацію, 5 запитів коду за 10 хвилин.
- **Без розкриття інформації**: відповідь на повторне надсилання коду однакова незалежно від того, чи існує реєстрація.
- **Гонки**: перевірка коду в транзакції з `SELECT ... FOR UPDATE`.
- **Права доступу**: створювати оголошення можуть лише підтверджені користувачі, змінювати й видаляти лише власні пости та фото.
- **Файли**: лише JPG, PNG і WEBP до 5 МБ, випадкові імена файлів.
- **SQL**: усі запити параметризовані.
- **Токен**: на телефоні в `expo-secure-store`, у браузері в `localStorage`.

### Карти та геокодування

- Під час публікації оголошення про житло бекенд перетворює адресу на координати через Nominatim (з додаванням «Львів, Україна»). Координати перераховуються лише при зміні адреси.
- На телефоні карта працює через `react-native-maps`, у браузері через Leaflet з тайлами OpenStreetMap. Маркери ведуть на сторінку оголошення.
- Ендпоінт `GET /api/posts/nearby` шукає оголошення в заданому радіусі за допомогою `ST_Distance_Sphere`.
- Кнопка «Показати на карті» відкриває адресу в Google Maps або Apple Maps.

---

## Як запустити проєкт "з нуля"

### 1. Встановлення інструментів

- Node.js 22.13 або новіший + npm
- Docker та Docker Compose
- Python 3.10 або новіший (для NLP-сервісу)
- Expo Go на телефоні (необов'язково, для запуску на пристрої)

### 2. Клонування репозиторію

```bash
git clone https://github.com/SofiiaDyman/StudShare-app.git
cd StudShare-app
```

### 3. Створення `.env` файлу

```bash
cp .env.example .env
```

Заповніть у `.env` значення `DB_PASSWORD`, `DB_ROOT_PASSWORD` та `JWT_SECRET`. Для кожного секрету згенеруйте окреме випадкове значення:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Приклад основних змінних:

```dotenv
DB_HOST=localhost
DB_PORT=3307
DB_NAME=studshare
DB_USER=studshare
DB_PASSWORD=<випадкове значення>
DB_ROOT_PASSWORD=<випадкове значення>
JWT_SECRET=<випадкове значення>
PORT=3000
ALLOWED_EMAIL_DOMAIN=lnu.edu.ua
```

#### Пошта для кодів (необов'язково)

Без SMTP код підтвердження виводиться в консоль бекенду. Щоб надсилати справжні листи, потрібна скринька-відправник (будь-яка, не обов'язково `@lnu.edu.ua`), найпростіше окремий акаунт Gmail:

1. Увімкніть двоетапну перевірку в акаунті Google.
2. Відкрийте [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords) і створіть пароль застосунку з назвою, наприклад, `StudShare`.
3. Скопіюйте 16-символьний пароль (повторно він не показується) і вставте в `.env` **без пробілів**.

```dotenv
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=studshare.project@gmail.com
SMTP_PASS=abcdefghijklmnop
MAIL_FROM=studshare.project@gmail.com
```

Файл `.env` уже в `.gitignore`, комітити його не можна. Після зміни `.env` перезапустіть бекенд.

### 4. База даних

```bash
docker compose up -d
```

При першому запуску автоматично виконуються `schema.sql` та `seed-demo.sql`, тож база одразу містить демо-користувачів і оголошення.

### 5. Встановлення залежностей і запуск

```bash
# Backend (http://localhost:3000, документація на /api-docs)
cd backend
npm install
npm run dev
```

```bash
# NLP-сервіс (http://localhost:8000)
cd nlp-service
python -m venv .venv
source .venv/bin/activate        # у Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --port 8000
```

Перший запуск NLP-сервісу довший, бо завантажується модель. Адресу можна змінити змінною `NLP_URL`. Без цього сервісу застосунок працює, але без текстової частини сумісності.

```bash
# Клієнт
cd mobile
npm install
npx expo start
```

Далі натисніть `w` для веб-версії, `a` / `i` для емулятора Android чи симулятора iOS, або скануйте QR-код у Expo Go. Адреса API визначається автоматично за IP комп'ютера; за потреби задайте її вручну:

```bash
EXPO_PUBLIC_API_URL=http://192.168.0.12:3000/api npx expo start
```

### 6. Демо-акаунти

`test1@lnu.edu.ua`, `test2@lnu.edu.ua`, `test3@lnu.edu.ua`, пароль `123456` (тільки для локальної розробки).

---

## API приклади

Усі маршрути, крім реєстрації та входу, потребують заголовка `Authorization: Bearer <token>`. Повний список доступний у Swagger: `http://localhost:3000/api-docs`.

### Авторизація

**POST /api/auth/register**

```json
{
  "full_name": "Софія Диман",
  "email": "student@lnu.edu.ua",
  "password": "123456"
}
```

**Response (202):**

```json
{
  "message": "Код підтвердження надіслано. Введіть його, щоб створити акаунт."
}
```

**POST /api/auth/verify**

```json
{
  "email": "student@lnu.edu.ua",
  "code": "482913"
}
```

**Response (201):**

```json
{
  "token": "jwt_token_here",
  "user": { "id": 4, "full_name": "Софія Диман", "email": "student@lnu.edu.ua", "is_verified": true }
}
```

**POST /api/auth/login** приймає `email` і `password` та повертає `token` і `user`.

**POST /api/auth/resend-code** надсилає новий код, **GET /api/auth/me** повертає поточного користувача.

---

### Оголошення

**GET /api/posts?type=has_housing&district=Франківський&maxPrice=6000&gender=female**

Стрічка відкритих оголошень з фільтрами. Кожне оголошення містить фото, автора, `is_favorite` і `compatibility`.

**POST /api/posts**

```json
{
  "type": "has_housing",
  "title": "Кімната біля головного корпусу",
  "description": "Шукаю спокійну співмешканку",
  "price": 4500,
  "district": "Галицький",
  "gender": "female",
  "address": "вул. Університетська, 1",
  "contact": "@telegram_nick"
}
```

**Response (201):**

```json
{
  "id": 12,
  "geocoded": true
}
```

| Метод і шлях | Опис |
| --- | --- |
| `GET /api/posts/:id` | Одне оголошення |
| `GET /api/posts/mine` | Мої оголошення |
| `GET /api/posts/nearby?lat=49.84&lng=24.03&radius=5` | Оголошення в радіусі (км) |
| `PUT /api/posts/:id` | Редагування власного оголошення |
| `PATCH /api/posts/:id/close` | Закрити оголошення («Місце знайдено») |
| `DELETE /api/posts/:id` | Видалення оголошення |
| `POST /api/posts/:id/photos` | Завантаження фото (multipart, до 6 шт.) |
| `PUT /api/posts/:id/photos/:photoId` | Заміна фото |
| `DELETE /api/posts/:id/photos/:photoId` | Видалення фото |

---

### Обране

| Метод і шлях | Опис |
| --- | --- |
| `GET /api/favorites` | Список обраних оголошень |
| `POST /api/favorites/:postId` | Додати в обране |
| `DELETE /api/favorites/:postId` | Прибрати з обраного |

---

### Анкета і профіль

**PUT /api/profile**

```json
{
  "sleep": 4,
  "cleanliness": 3,
  "noise": 2,
  "smoking": 1,
  "budget_min": 3000,
  "budget_max": 5000,
  "bio": "Навчаюсь на фізичному, люблю тишу і настільні ігри"
}
```

**Response:**

```json
{
  "message": "Анкету збережено"
}
```

**GET /api/profile** повертає мою анкету, а **GET /api/profile/:userId** повертає профіль іншого студента разом із `compatibility`.

---

## Інструкція для користувача

1. **Головна сторінка** — коротко про StudShare і кнопки:
   - `Знайти співмешканця` — реєстрація: ім'я, пошта `@lnu.edu.ua`, пароль, потім 6-значний код з листа (без SMTP код видно в консолі бекенду)
   - `У мене вже є акаунт` / `Увійти` — вхід для існуючого користувача

2. **Вкладка «Стрічка»**:
   - Перемикач типу: «Маю житло» / «Шукаю підселення»
   - Фільтри за районом, максимальною ціною та статтю
   - На кожній картці бейдж сумісності і зірочка для додавання в обране
   - Кнопка "+" створює нове оголошення (з фото та адресою)

3. **Сторінка оголошення**:
   - Перегляд фото, опису та автора; натискання на автора відкриває його профіль
   - Кнопки зв'язку через Telegram або телефон
   - `Показати на карті` — відкриває адресу в Google Maps чи Apple Maps
   - Для власного оголошення: `Редагувати`, `Видалити`, `Місце знайдено`

4. **Вкладка «Карта»** — оголошення на карті Львова, маркер веде на сторінку оголошення.

5. **Вкладка «Обране»** — збережені оголошення.

6. **Вкладка «Профіль»**:
   - Анкета: повзунки сну, охайності, шуму та куріння, бюджет і текст «про себе». Після заповнення з'являється відсоток сумісності з іншими
   - Мої оголошення
   - `Вийти` — завершує сесію

---

## Приклади / скриншоти

### Веб-версія

**Головна сторінка**

![Головна сторінка](screenshots/web-home.png)

**Вхід, реєстрація та підтвердження пошти**

| Вхід | Реєстрація | Код підтвердження |
| --- | --- | --- |
| ![Вхід](screenshots/web-login.png) | ![Реєстрація](screenshots/web-register.png) | ![Код підтвердження](screenshots/web-verify.png) |

**Стрічка оголошень з фільтрами та бейджами сумісності**

| Стрічка з фільтрами | Картки з сумісністю |
| --- | --- |
| ![Стрічка](screenshots/web-feed.png) | ![Картки оголошень](screenshots/web-feed-2.png) |

**Оголошення**

| Сторінка оголошення | Деталі оголошення | Створення оголошення |
| --- | --- | --- |
| ![Оголошення](screenshots/web-post.png) | ![Деталі оголошення](screenshots/web-post-2.png) | ![Створення оголошення](screenshots/web-new-post.png) |

**Карта та обране**

| Карта | Обране |
| --- | --- |
| ![Карта](screenshots/web-map.png) | ![Обране](screenshots/web-favorites.png) |

**Профіль і сумісність**

| Мій профіль з анкетою | Анкета в профілі | Профіль іншого студента |
| --- | --- | --- |
| ![Профіль](screenshots/web-profile.png) | ![Анкета](screenshots/web-profile-2.png) | ![Профіль іншого студента](screenshots/web-user.png) |

### Мобільна версія

<p>
  <img src="screenshots/mobile-home.png" width="200" alt="Головна сторінка">
  <img src="screenshots/mobile-feed.png" width="200" alt="Стрічка">
  <img src="screenshots/mobile-post.png" width="200" alt="Оголошення">
  <img src="screenshots/mobile-map.png" width="200" alt="Карта">
  <img src="screenshots/mobile-profile.png" width="200" alt="Профіль">
</p>

---

## Проблеми і рішення

| Проблема | Рішення |
| --- | --- |
| Сервер не підключається до бази | Перевірити, що контейнер MySQL запущений (`docker compose ps`), а дані в `.env` збігаються з `docker-compose.yml` |
| У старій базі немає нових таблиць чи полів | Застосувати файли з `database/migrations/` по черзі |
| Некоректно відображається український текст у демо-даних | Застосувати міграцію `004-fix-demo-text-encoding.sql` |
| Код підтвердження не приходить на пошту | Без SMTP код виводиться в консоль бекенду; для Gmail потрібен пароль застосунку без пробілів |
| Реєстрація повертає 503 | Лист не вдалося надіслати: перевірити SMTP-налаштування і запросити код повторно |
| «Забагато невдалих спроб» при введенні коду | Після 5 помилок запросити новий код (не частіше 5 разів за 10 хвилин) |
| Не показується відсоток сумісності | Заповнити анкету в профілі; для текстової частини запустити NLP-сервіс і зберегти анкету ще раз |
| NLP-сервіс довго стартує | При першому запуску завантажується модель, потрібно дочекатися |
| Оголошення не з'являється на карті | Адресу не вдалося визначити: вказати вулицю та номер будинку точніше |
| Застосунок на телефоні не бачить API | Телефон і комп'ютер мають бути в одній мережі; за потреби задати `EXPO_PUBLIC_API_URL` з IP комп'ютера |
| Пошта з іншим доменом проходить на клієнті, але не на сервері | Після зміни `ALLOWED_EMAIL_DOMAIN` оновити регулярний вираз `UNI_EMAIL` у `mobile/app/(auth)/register.tsx` |
| Фото не завантажується | Дозволені лише JPG, PNG і WEBP до 5 МБ, максимум 6 фото на оголошення |

---

## Використані джерела / література

- Reimers N., Gurevych I. Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks. EMNLP-IJCNLP, 2019. [aclanthology.org/D19-1410](https://aclanthology.org/D19-1410/)
- Reimers N., Gurevych I. Making Monolingual Sentence Embeddings Multilingual Using Knowledge Distillation. EMNLP, 2020. [aclanthology.org/2020.emnlp-main.365](https://aclanthology.org/2020.emnlp-main.365/)
- Jurafsky D., Martin J. H. Speech and Language Processing, 3rd ed. draft. Chapter: Vector Semantics and Embeddings. [web.stanford.edu/~jurafsky/slp3](https://web.stanford.edu/~jurafsky/slp3/)
- Модель [paraphrase-multilingual-MiniLM-L12-v2](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) на Hugging Face
- [Expo Documentation](https://docs.expo.dev/)
- [React Native Documentation](https://reactnative.dev/)
- [Express](https://expressjs.com/)
- [MySQL 8.0 Reference Manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Leaflet](https://leafletjs.com/) та [Nominatim Usage Policy](https://operations.osmfoundation.org/policies/nominatim/)
- JSON Web Token (JWT), [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519)
- OWASP [Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)