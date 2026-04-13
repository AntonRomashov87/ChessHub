<template>
  <div class="queens">
    <h2>♛ 5 ферзів + 8 ферзів</h2>
    <div class="controls">
      <select v-model="n" @change="initBoard">
        <option value="4">4x4</option>
        <option value="5">5x5</option>
        <option value="6">6x6</option>
        <option value="7">7x7</option>
        <option value="8">8x8</option>
      </select>
      <div class="stat">Ферзі: {{ queens.length }} / {{ n }}</div>
      <button @click="initBoard">Скинути</button>
    </div>
    <div class="board-container">
      <div class="board" id="board"></div>
    </div>
    <div v-if="won" class="win-message">
      🎉 Вітаємо! Ви вирішили задачу!
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const n = ref(8)
const queens = ref([])
const won = ref(false)

function initBoard() {
  const intN = parseInt(n.value)
  queens.value = []
  won.value = false
  
  const board = document.getElementById('board')
  board.innerHTML = ''
  const cellSize = Math.floor(400 / intN)
  board.style.gridTemplateColumns = `repeat(${intN}, ${cellSize}px)`
  
  for (let r = 0; r < intN; r++) {
    for (let c = 0; c < intN; c++) {
      const cell = document.createElement('div')
      cell.className = 'cell'
      cell.style.width = cellSize + 'px'
      cell.style.height = cellSize + 'px'
      cell.style.fontSize = cellSize * 0.6 + 'px'
      cell.style.backgroundColor = (r + c) % 2 === 0 ? '#f0d9b5' : '#b58863'
      cell.onclick = () => toggleQueen(r, c, intN)
      board.appendChild(cell)
    }
  }
}

function toggleQueen(r, c, intN) {
  const idx = queens.value.findIndex(q => q.r === r && q.c === c)
  if (idx !== -1) {
    queens.value.splice(idx, 1)
  } else {
    if (queens.value.length < intN) {
      queens.value.push({ r, c })
    }
  }
  render(intN)
}

function render(intN) {
  const cells = document.querySelectorAll('.cell')
  cells.forEach(cell => {
    cell.innerHTML = ''
    cell.style.backgroundColor = ''
  })
  
  let conflicts = 0
  for (let r = 0; r < intN; r++) {
    for (let c = 0; c < intN; c++) {
      const cellIdx = r * intN + c
      const cell = cells[cellIdx]
      cell.style.backgroundColor = (r + c) % 2 === 0 ? '#f0d9b5' : '#b58863'
      
      const isQueen = queens.value.some(q => q.r === r && q.c === c)
      if (isQueen) {
        cell.innerHTML = '♛'
        const attacks = queens.value.filter(q => 
          (q.r === r || q.c === c || Math.abs(q.r - r) === Math.abs(q.c - c)) && !(q.r === r && q.c === c)
        )
        if (attacks.length > 0) {
          cell.style.backgroundColor = '#f44336'
          conflicts++
        }
      }
    }
  }
  
  if (queens.value.length === intN && conflicts === 0) {
    won.value = true
  }
}

onMounted(() => {
  initBoard()
})
</script>

<style scoped>
.queens {
  padding: 20px;
}

h2 {
  text-align: center;
  color: #1a472a;
  margin-bottom: 20px;
}

.controls {
  display: flex;
  gap: 15px;
  justify-content: center;
  margin-bottom: 20px;
  flex-wrap: wrap;
  align-items: center;
}

select {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  cursor: pointer;
}

.stat {
  background: #f0f0f0;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: bold;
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

.board-container {
  display: flex;
  justify-content: center;
  margin: 20px 0;
}

.board {
  display: grid;
  gap: 0;
  border: 2px solid #333;
}

.cell {
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  user-select: none;
  transition: all 0.2s;
}

.cell:hover {
  filter: brightness(1.1);
}

.win-message {
  text-align: center;
  background: #4caf50;
  color: white;
  padding: 15px;
  border-radius: 8px;
  margin-top: 20px;
  font-weight: bold;
  font-size: 18px;
}
</style>
