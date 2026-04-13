# ♟ Шахові інструменти

Модульна Vue 3 + Vite програма для управління шаховими додатками.

## 📁 Структура проєкту

```
chess-hub/
├── src/
│   ├── App.vue                 # Головний компонент з маршрутизацією
│   ├── main.js                 # Точка входу Vue
│   ├── components/
│   │   └── AppCard.vue         # Компонент карточки додатку
│   └── apps/
│       ├── ChessNotation.vue   # Додаток: Шахова нотація
│       ├── RooksQueens.vue     # Додаток: 5 фрезів + 8 ферзів
│       ├── PieceValues.vue     # Додаток: Цінність фігур
│       └── ChessFifteen.vue    # Додаток: Шахові пятнашки
├── index.html                  # HTML точка входу
├── vite.config.js              # Конфігурація Vite
├── package.json                # Залежності проєкту
├── netlify.toml                # Конфігурація для Netlify
└── README.md                   # Цей файл
```

## 🚀 Встановлення і запуск

### 1. Установка залежностей
```bash
npm install
```

### 2. Локальна розробка
```bash
npm run dev
```
Відкрийте браузер на `http://localhost:5173`

### 3. Build для production
```bash
npm run build
```
Файли буватимуться в папку `dist/`

### 4. Запуск preview production версії
```bash
npm run preview
```

## 📦 Додавання нових додатків

Кожен додаток — це Vue компонент в папці `src/apps/`.

### Приклад: Додаємо новий додаток

1. **Створіть новий файл** `src/apps/MyGame.vue`:
```vue
<template>
  <div class="content-section">
    <div class="content-header">
      <span class="icon">🎯</span>
      <h2>Моя гра</h2>
    </div>
    
    <!-- Ваш контент тут -->
    <div>
      <p>Це моя розумна гра</p>
    </div>
  </div>
</template>

<script setup>
// Ваш JavaScript тут
</script>

<style scoped>
/* Ваші стилі тут */
</style>
```

2. **Імпортуйте в** `src/App.vue`:
```javascript
import MyGame from './apps/MyGame.vue'
```

3. **Добавте в масив** `appComponents`:
```javascript
const appComponents = {
  'notation': ChessNotation,
  'rooks-queens': RooksQueens,
  'piece-values': PieceValues,
  'fifteen': ChessFifteen,
  'my-game': MyGame  // ← НОВИЙ ДОДАТОК
}
```

4. **Добавте в масив** `apps`:
```javascript
const apps = [
  // ... інші додатки
  {
    id: 'my-game',
    title: 'Моя гра',
    description: 'Опис мої гри...',
    icon: '🎯'
  }
]
```

## 🌐 Деплой на Netlify

### Автоматичний деплой через GitHub:

1. Закомітьте весь код в GitHub
2. Перейдіть на [Netlify](https://app.netlify.com)
3. Натисніть "New site from Git"
4. Виберіть GitHub репозиторій
5. Netlify автоматично розпізнає конфіг і задеплоїть
6. Сайт буде доступний на `your-site.netlify.app`

### Вручну:
```bash
# Установка Netlify CLI
npm install -g netlify-cli

# Деплой
netlify deploy --prod
```

## 🎨 Налаштування стилів

Головні кольори в `src/App.vue`:
- Основна зелень: `#1a472a`
- Світліша зелень: `#2d5a3d`
- Золотий акцент: `#d4af37`

## 📝 Корисні команди

```bash
npm run dev      # Розробка локально
npm run build    # Build для production
npm run preview  # Перегляд production версії
```

## ✨ Особливості

✅ Vue 3 Composition API
✅ Vite (швидкий build)
✅ Модульна архітектура (легко додавати нові додатки)
✅ Адаптивний дизайн (мобіль + ПК)
✅ Готово до Netlify
✅ Hot Module Replacement (HMR)
✅ KeepAlive для збереження стану компонентів

## 🤝 Потрібна допомога?

Кожен файл містить коментарі для навігації. Структура дуже простий — просто додавайте нові компоненти в папку `apps/`!

---

**Автор:** Anton Romashov  
**Стан:** 🚀 Готово до розробки
