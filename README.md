Шаг 1: Подготовка
Установите VS Code
Установите расширение Live Server
Создайте папку проекта, например teammatefinder
Создайте файл index.html и вставьте в него ваш HTML (ваш код выше)
Шаг 2: Настройка Firebase
Загляните в index.html, найдите секцию:
js
12
// 🔑 === ЗАМЕНИ ЭТО НА СВОЙ FIREBASE CONFIG ===const firebaseConfig = { ... };

Вставьте ваш конфиг из Firebase Console.
Шаг 3: (Опционально) Steam API
Получите Steam API-ключ
Вставьте его:
js
1
const STEAM_API_KEY = "ваш_ключ_здесь";

Шаг 4: Запуск
Откройте index.html в VS Code
Правой кнопкой → Open with Live Server
Откроется http://127.0.0.1:5500
Шаг 5: Тестируем
Нажмите 📧 Email → введите test@example.com, пароль 123456
После регистрации откроется профиль → заполните поле «Основная игра» и т.п., нажмите Сохранить
Внизу появятся 2 демо-пользователя
Можно нажать 💬 Написать → перейти в чат
Попробуйте функцию 🎮 Steam (статус) — введите 76561197960287930 (это публичный аккаунт Gabe Newell 😄)
🔍 Часть 4: Как это работает «под капотом»?
Компонент
Технология
Как работает
Auth
Firebase Auth
signInWithEmailAndPassword() / createUserWithEmailAndPassword()
Профиль
Firestore (db.collection('users'))
Документы по uid. lastSeen обновляется каждые 30 сек — для онлайн-статуса (> now - 300 сек = онлайн)
Чат
Firebase Realtime DB (rtdb.ref('chats/chatId'))
chatId = [uid1, uid2].sort().join('_') — уникальный ID чата. on('child_added') → слушает новые сообщения.
Поиск
Firestore Query
Фильтрация через .where(), .limit() — но без full-text search (в реальном проекте нужен Algolia или Cloud Functions + Search)
Steam
fetch() → api.steampowered.com
Публичный REST API, не требует CORS-обхода (Steam разрешает).
⚠️ Ограничения текущей версии (и как улучшить)
Проблема
Решение
Ранг как строка → нельзя сортировать («Золото 3» vs «Серебро»)
Ввести числовое rankValue (1–20)
Нет защиты от XSS в чате (innerHTML += msg.text)
Использовать textContent или экранировать HTML (DOMPurify)
Демо-данные при каждом запуске? Нет — флаг в localStorage
Discord/Steam OAuth требуют бэкенд
Нужен Cloud Function, который обменивает код на токен и создаёт Custom Token
Нет уведомлений о новых сообщениях
Добавить Notification API + фоновый слушатель
🧪 Советы по отладке в VS Code
Откройте DevTools (F12) → вкладка Console, Network
Проверьте:
Запросы к www.gstatic.com (загрузились ли SDK?)
Ошибки auth/..., firestore/...
Запросы к api.steampowered.com — статус 200?
В Firebase Console:
Authentication → есть ли пользователи?
Firestore → появился ли документ в users?
Realtime DB → есть ли ветка chats/...?
✅ Итог: что нужно сделать, чтобы заработало
✅ Создать проект в Firebase
✅ Включить Auth, Firestore, Realtime DB
✅ Скопировать firebaseConfig в код
✅ (Опционально) Получить Steam API Key
✅ Открыть файл в Live Server, а не как file://
✅ Зарегистрироваться — и всё заработает!
