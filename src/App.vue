<template>
  <div class="app-container">
    <div class="header">
      <h1>♟ Шахові інструменти ♟</h1>
      <p>Комплекс тренуючих додатків</p>
    </div>

    <div v-if="currentApp === null" class="menu-screen">
      <div class="menu-grid">
        <AppCard 
          v-for="app in apps" 
          :key="app.id"
          :app="app"
          @click="openApp(app.id)"
        />
      </div>
    </div>

    <div v-else class="content-wrapper">
      <button class="back-button" @click="goBack">← Повернутися до меню</button>
      
      <KeepAlive>
        <component :is="currentAppComponent" :key="currentApp" />
      </KeepAlive>
    </div>

    <footer>
      <p>♔ Шахові інструменти 2024 ♚</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import AppCard from './components/AppCard.vue'
import ChessNotation from './apps/ChessNotation.vue'
import RooksQueens from './apps/RooksQueens.vue'
import PieceValues from './apps/PieceValues.vue'
import ChessFifteen from './apps/ChessFifteen.vue'

const currentApp = ref(null)

const apps = [
  {
    id: 'notation',
    title: 'Шахова нотація',
    description: 'Практикуйте знаходження клітинок по нотації.',
    icon: '📝'
  },
  {
    id: 'rooks-queens',
    title: '5 ферзів + 8 ферзів',
    description: 'Розставте ферзів без конфліктів або захопіть дошку.',
    icon: '♛'
  },
  {
    id: 'piece-values',
    title: 'Цінність фігур',
    description: 'Навчіться оцінювати вартість фігур.',
    icon: '💎'
  },
  {
    id: 'fifteen',
    title: 'Загадка коня',
    description: 'Пройдіть весь маршрут коня по дошці.',
    icon: '🎮'
  }
]

const appComponents = {
  'notation': ChessNotation,
  'rooks-queens': RooksQueens,
  'piece-values': PieceValues,
  'fifteen': ChessFifteen
}

const currentAppComponent = computed(() => {
  return appComponents[currentApp.value]
})

const openApp = (appId) => {
  currentApp.value = appId
  window.scrollTo(0, 0)
}

const goBack = () => {
  currentApp.value = null
  window.scrollTo(0, 0)
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #1a472a 0%, #2d5a3d 100%);
  min-height: 100vh;
  padding: 20px;
  color: #333;
}

.app-container {
  max-width: 1400px;
  margin: 0 auto;
}

.header {
  text-align: center;
  margin-bottom: 50px;
  color: white;
}

.header h1 {
  font-size: 42px;
  margin-bottom: 10px;
  font-weight: 700;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.header p {
  font-size: 18px;
  opacity: 0.95;
}

.menu-screen {
  margin-bottom: 40px;
}

.menu-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 30px;
  max-width: 700px;
  margin: 0 auto;
}

.content-wrapper {
  background: white;
  border-radius: 16px;
  padding: 40px;
  min-height: 600px;
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
}

.back-button {
  background: #f0f0f0;
  border: 1px solid #ddd;
  padding: 12px 24px;
  border-radius: 8px;
  cursor: pointer;
  margin-bottom: 30px;
  font-weight: 600;
  color: #333;
  transition: all 0.3s ease;
  font-size: 14px;
}

.back-button:hover {
  background: #e0e0e0;
  transform: scale(1.02);
}

footer {
  text-align: center;
  color: white;
  margin-top: 40px;
  font-size: 14px;
  opacity: 0.8;
}

@media (max-width: 768px) {
  .header h1 {
    font-size: 28px;
  }

  .menu-grid {
    grid-template-columns: 1fr;
    max-width: 100%;
  }

  .content-wrapper {
    padding: 20px;
    min-height: 400px;
  }
}
</style>
