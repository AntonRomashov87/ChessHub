<template>
  <div class="trainer">
    <h2>💎 Цінність фігур</h2>
    <div class="stats-row">
      <div class="stat"><strong>Правильно:</strong> {{ correct }}</div>
      <div class="stat"><strong>Помилок:</strong> {{ wrong }}</div>
      <div class="stat"><strong>Серія:</strong> {{ streak }}</div>
    </div>
    
    <div class="question">
      <div class="question-label">Яка вартість цієї фігури?</div>
      <div class="piece-display">{{ currentPiece.symbol }}</div>
      <div class="piece-name">{{ currentPiece.name }}</div>
    </div>

    <div class="answers">
      <button 
        v-for="opt in options" 
        :key="opt"
        @click="checkAnswer(opt)"
        :disabled="answered"
        :class="{ correct: answered && opt === currentPiece.value, wrong: answered && opt !== currentPiece.value && selectedAnswer === opt }"
      >
        {{ opt }}
      </button>
    </div>

    <div class="buttons">
      <button v-if="answered" @click="nextQuestion" class="next-btn">Далі →</button>
      <button @click="resetGame" class="reset-btn">Скинути</button>
    </div>

    <div class="reference">
      <h3>Таблиця цінностей:</h3>
      <div class="pieces-grid">
        <div v-for="p in pieces" :key="p.value" class="piece-ref">
          <div class="symbol">{{ p.symbol }}</div>
          <div class="name">{{ p.name }}</div>
          <div class="value">{{ p.value }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const pieces = [
  { symbol: '♟', name: 'Пішак', value: 1 },
  { symbol: '♞', name: 'Кінь', value: 3 },
  { symbol: '♝', name: 'Слон', value: 3 },
  { symbol: '♜', name: 'Тура', value: 5 },
  { symbol: '♛', name: 'Ферзь', value: 9 }
]

const correct = ref(0)
const wrong = ref(0)
const streak = ref(0)
const currentPiece = ref(pieces[0])
const options = ref([])
const answered = ref(false)
const selectedAnswer = ref(null)

function generateQuestion() {
  currentPiece.value = pieces[Math.floor(Math.random() * pieces.length)]
  
  const vals = [1, 2, 3, 4, 5, 6, 7, 8, 9]
  const shuffled = vals.sort(() => Math.random() - 0.5).slice(0, 4)
  
  if (!shuffled.includes(currentPiece.value.value)) {
    shuffled[Math.floor(Math.random() * 4)] = currentPiece.value.value
  }
  
  options.value = shuffled.sort((a, b) => a - b)
  answered.value = false
  selectedAnswer.value = null
}

function checkAnswer(val) {
  selectedAnswer.value = val
  answered.value = true
  
  if (val === currentPiece.value.value) {
    correct.value++
    streak.value++
  } else {
    wrong.value++
    streak.value = 0
  }
}

function nextQuestion() {
  generateQuestion()
}

function resetGame() {
  correct.value = 0
  wrong.value = 0
  streak.value = 0
  generateQuestion()
}

onMounted(() => {
  generateQuestion()
})
</script>

<style scoped>
.trainer {
  padding: 20px;
  max-width: 600px;
  margin: 0 auto;
}

h2 {
  text-align: center;
  color: #1a472a;
  margin-bottom: 20px;
}

.stats-row {
  display: flex;
  gap: 15px;
  justify-content: center;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.stat {
  background: #f0f0f0;
  padding: 10px 15px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: bold;
}

.question {
  background: #f9f9f9;
  border-left: 4px solid #d4af37;
  padding: 20px;
  border-radius: 8px;
  text-align: center;
  margin-bottom: 20px;
}

.question-label {
  font-size: 12px;
  color: #666;
  text-transform: uppercase;
  margin-bottom: 10px;
}

.piece-display {
  font-size: 80px;
  margin: 10px 0;
}

.piece-name {
  font-size: 24px;
  font-weight: bold;
  color: #1a472a;
}

.answers {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-bottom: 20px;
}

.answers button {
  padding: 15px;
  border: 2px solid #ddd;
  background: white;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
  font-weight: bold;
  transition: all 0.2s;
}

.answers button:hover:not(:disabled) {
  border-color: #1a472a;
  background: #f5f5f5;
}

.answers button.correct {
  background: #4caf50;
  color: white;
  border-color: #4caf50;
}

.answers button.wrong {
  background: #f44336;
  color: white;
  border-color: #f44336;
}

.buttons {
  display: flex;
  gap: 10px;
  justify-content: center;
  margin-bottom: 20px;
}

button {
  padding: 10px 20px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
}

.next-btn {
  background: #1a472a;
  color: white;
}

.next-btn:hover {
  background: #0d2a15;
}

.reset-btn {
  background: #f44336;
  color: white;
}

.reset-btn:hover {
  background: #d32f2f;
}

.reference {
  background: #f0f0f0;
  padding: 20px;
  border-radius: 8px;
  margin-top: 20px;
}

.reference h3 {
  text-align: center;
  color: #1a472a;
  margin-bottom: 15px;
}

.pieces-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
  gap: 10px;
}

.piece-ref {
  background: white;
  padding: 10px;
  border-radius: 8px;
  text-align: center;
  border: 1px solid #ddd;
}

.symbol {
  font-size: 40px;
  margin-bottom: 5px;
}

.name {
  font-size: 12px;
  font-weight: bold;
  margin-bottom: 5px;
}

.value {
  font-size: 16px;
  font-weight: bold;
  color: #1a472a;
}
</style>
