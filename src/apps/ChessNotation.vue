<template>
  <div class="notation">
    <h2>♟ Знавець шахової нотації</h2>
    <div class="stats-row">
      <div class="stat"><strong>Рахунок:</strong> {{ score }}</div>
      <div class="stat"><strong>Серія:</strong> {{ streak }}</div>
      <div class="stat"><strong>Помилки:</strong> {{ errors }}</div>
    </div>
    <div class="target-box">
      <div class="target-label">Знайди клітинку:</div>
      <div class="target-text">{{ target }}</div>
    </div>
    <div class="board" id="board"></div>
    <div class="buttons">
      <button @click="newQuestion">Новий</button>
      <button @click="resetStats">Скинути</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const score = ref(0)
const streak = ref(0)
const errors = ref(0)
const target = ref('—')

function newQuestion() {
  const files = 'abcdefgh'
  const ranks = '12345678'
  const f = files[Math.floor(Math.random() * 8)]
  const r = ranks[Math.floor(Math.random() * 8)]
  target.value = f.toUpperCase() + r
}

function clickSquare(sq, pos) {
  if (pos === target.value.toLowerCase()) {
    score.value++
    streak.value++
    sq.style.background = '#4caf50'
    setTimeout(() => {
      newQuestion()
      renderBoard()
    }, 500)
  } else {
    errors.value++
    streak.value = 0
    sq.style.background = '#f44336'
    setTimeout(() => renderBoard(), 500)
  }
}

function renderBoard() {
  const board = document.getElementById('board')
  board.innerHTML = ''
  
  for (let r = 0; r < 8; r++) {
    for (let c = 0; c < 8; c++) {
      const sq = document.createElement('div')
      sq.className = 'square'
      sq.style.background = (r + c) % 2 === 0 ? '#f0d9b5' : '#b58863'
      
      const file = String.fromCharCode(97 + c)
      const rank = 8 - r
      sq.textContent = file + rank
      
      sq.onclick = () => clickSquare(sq, file + rank)
      board.appendChild(sq)
    }
  }
}

function resetStats() {
  score.value = 0
  streak.value = 0
  errors.value = 0
  newQuestion()
  renderBoard()
}

onMounted(() => {
  newQuestion()
  renderBoard()
})
</script>

<style scoped>
.notation {
  padding: 20px;
}

h2 {
  text-align: center;
  color: #1a472a;
  margin-bottom: 20px;
}

.stats-row {
  display: flex;
  gap: 20px;
  justify-content: center;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.stat {
  background: #f0f0f0;
  padding: 10px 20px;
  border-radius: 8px;
  font-size: 14px;
}

.target-box {
  text-align: center;
  background: #f9f9f9;
  border-left: 4px solid #d4af37;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 20px;
}

.target-label {
  font-size: 12px;
  color: #666;
  text-transform: uppercase;
  margin-bottom: 10px;
}

.target-text {
  font-size: 48px;
  font-weight: bold;
  color: #1a472a;
}

.board {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  gap: 1px;
  max-width: 400px;
  margin: 20px auto;
  background: #333;
  border: 2px solid #333;
}

.square {
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-size: 12px;
  font-weight: bold;
  color: #333;
  transition: all 0.2s;
}

.square:hover {
  filter: brightness(0.9);
}

.buttons {
  display: flex;
  gap: 10px;
  justify-content: center;
  margin-top: 20px;
}

button {
  padding: 10px 20px;
  background: #1a472a;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
}

button:hover {
  background: #0d2a15;
}
</style>
