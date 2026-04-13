# 🚀 Інструкція по запуску проєкту

## Що я створив?

**Vue 3 + Vite** повнофункціональний проект з:
- ✅ **Меню на 2x2 сітці** (красиво по центру)
- ✅ **Модульна архітектура** (кожен додаток = окремий Vue компонент)
- ✅ **Готово до Netlify** (просто залити на GitHub + підключити Netlify)
- ✅ **Легко розширювати** (просто додавайте файли в `src/apps/`)

---

## 📥 Як встановити?

### 1. Розпакуйте архів
```bash
tar -xzf chess-hub-project.tar.gz
cd chess-hub
```

### 2. Установіть залежності
```bash
npm install
```

### 3. Запустіть локально
```bash
npm run dev
```

Переходьте на `http://localhost:5173` — у вас повинно бути меню з 4 карточками!

---

## 🎨 Структура проєкту

```
chess-hub/
├── src/
│   ├── App.vue                 ← ГОЛОВНИЙ компонент (маршрутизація)
│   ├── main.js                 ← Точка входу Vue
│   ├── components/
│   │   └── AppCard.vue         ← Компонент карточки
│   └── apps/                   ← ПАПКА З ДОДАТКАМИ ("пазли")
│       ├── ChessNotation.vue   ← Додаток 1
│       ├── RooksQueens.vue     ← Додаток 2
│       ├── PieceValues.vue     ← Додаток 3
│       └── ChessFifteen.vue    ← Додаток 4
├── index.html
├── vite.config.js
├── package.json
├── netlify.toml                ← Для Netlify!
└── README.md
```

---

## ✏️ Як додати свій код?

### Варіант 1: Замінити весь контент у додатку

Відкрийте наприклад `src/apps/ChessNotation.vue` та замініть весь блок:

```vue
<!-- Вставляйте сюди ваш контент -->
<div class="placeholder">
  <p>📄 Місце для вашого HTML/Vue компонента</p>
</div>
```

На ваш **Vue код**, **HTML**, **JavaScript** і т.д.

### Варіант 2: Імпортувати окремий компонент

Якщо у вас вже є готовий Vue компонент, просто замініть весь файл `ChessNotation.vue` на ваш.

### Варіант 3: Додати новий додаток

1. Створіть новий файл `src/apps/MyApp.vue`
2. Заповніть його вашим кодом
3. Відкрийте `src/App.vue` і:
   - Імпортуйте компонент: `import MyApp from './apps/MyApp.vue'`
   - Додайте в `appComponents`: `'my-app': MyApp`
   - Додайте в масив `apps`:
   ```javascript
   {
     id: 'my-app',
     title: 'Моя гра',
     description: 'Опис...',
     icon: '🎮'
   }
   ```

---

## 🌐 Деплой на Netlify

### Метод 1: GitHub + Netlify Connect (найпростіший)

1. Закомітьте весь код в GitHub:
```bash
git init
git add .
git commit -m "Initial commit"
git push -u origin main
```

2. Перейдіть на https://app.netlify.com
3. Натисніть "New site from Git"
4. Виберіть GitHub репозиторій
5. Netlify автоматично розпізнає `netlify.toml` і задеплоїть
6. Ваш сайт буде на `https://your-site.netlify.app` 🎉

### Метод 2: Netlify CLI

```bash
npm install -g netlify-cli
netlify deploy --prod
```

---

## 🎯 Що далі?

1. **Розробка локально**: `npm run dev`
2. **Додавайте свій код** в папку `src/apps/`
3. **Тестуйте в браузері**
4. **Деплойте** коли готово

---

## 🔧 Корисні команди

```bash
npm run dev      # Локальна розробка
npm run build    # Build для production
npm run preview  # Перегляд production версії
```

---

## ⚡ Ключові особливості

- **Hot Module Replacement (HMR)** — зміни в коді миттєво видно в браузері
- **Vite** — дуже швидкий build
- **Vue 3 Composition API** — сучасний синтаксис
- **Модульна архітектура** — просто додавайте нові компоненти
- **KeepAlive** — зберігає стан компонентів при переключенні

---

## 💡 Приклад: Додаємо тестовий контент

Відкрийте `src/apps/ChessNotation.vue`:

```vue
<template>
  <div class="content-section">
    <div class="content-header">
      <span class="icon">📝</span>
      <h2>Шахова нотація</h2>
    </div>
    
    <!-- ЗАМІНІТЬ ВЕСЬ БЛОК НИЖЧЕ -->
    <div>
      <h3>Алгебраїчна нотація</h3>
      <p>a1, a2, ... h8 — поля шахівниці</p>
      <p>Приклад ходу: e4, Nf3, Bxc6, O-O (рокування)</p>
      
      <h3>Практика:</h3>
      <ul>
        <li>e4 e5 — гра королем</li>
        <li>Nf3 Nc6 — розвиток</li>
      </ul>
    </div>
  </div>
</template>
```

Зберегти → Сайт оновиться автоматично!

---

## ✨ Радимо!

Ця структура дуже проста і гнучка. Ви можете:
- Змінювати стилі (CSS)
- Додавати нові компоненти
- Мінювати логіку в JavaScript
- Все залишається модульним і чистим

**Приємної розробки! 🚀**

