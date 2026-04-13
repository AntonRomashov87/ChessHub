<template>
  <div class="knight">
    <h2>🎮 Загадка коня</h2>
    <div class="controls">
      <span>Дошка:</span>
      <button v-for="size in [6, 7, 8]" :key="size" @click="setSize(size)" :class="{ active: N === size }">
        {{ size }}×{{ size }}
      </button>
      <button class="hint" @click="showHint">💡 Підказка</button>
      <button class="auto" @click="autoSolve">⚡ Авто</button>
      <button class="reset" @click="resetBoard">↺ Скинути</button>
    </div>
    <div class="status">{{ statusText }}</div>
    <div class="board-container">
      <table class="board" id="board"></table>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const N = ref(6)
const board = ref([])
const visited = ref([])
const moveCount = ref(0)
const knightPos = ref(null)
const hintOn = ref(false)
const solving = ref(false)
const statusText = ref('Клацніть на клітинку, щоб поставити коня')

const dx = [2, 2, -2, -2, 1, 1, -1, -1]
const dy = [1, -1, 1, -1, 2, -2, 2, -2]

function setSize(n) {
  N.value = n
  resetBoard()
}

function resetBoard() {
  board.value = Array(N.value).fill(0).map(() => Array(N.value).fill(0))
  visited.value = Array(N.value).fill(0).map(() => Array(N.value).fill(false))
  moveCount.value = 0
  knightPos.value = null
  hintOn.value = false
  solving.value = false
  statusText.value = 'Клацніть на клітинку, щоб поставити коня'
  render()
}

function inBounds(r, c) {
  return r >= 0 && r < N.value && c >= 0 && c < N.value
}

function getMoves(r, c) {
  const m = []
  for (let i = 0; i < 8; i++) {
    const nr = r + dx[i], nc = c + dy[i]
    if (inBounds(nr, nc) && !visited.value[nr][nc]) m.push([nr, nc])
  }
  return m
}

function getDegree(r, c) {
  return getMoves(r, c).length
}

function warnsdorffBest(moves) {
  if (moves.length === 0) return null
  let best = moves[0], bestDeg = getDegree(moves[0][0], moves[0][1])
  for (let i = 1; i < moves.length; i++) {
    const d = getDegree(moves[i][0], moves[i][1])
    if (d < bestDeg) { bestDeg = d; best = moves[i] }
  }
  return best
}

function clickCell(r, c) {
  if (solving.value) return
  
  if (knightPos.value === null) {
    knightPos.value = [r, c]
    visited.value[r][c] = true
    moveCount.value = 1
    board.value[r][c] = 1
    updateStatus()
    render()
    return
  }
  
  const [kr, kc] = knightPos.value
  const possible = getMoves(kr, kc)
  const ok = possible.some(([pr, pc]) => pr === r && pc === c)
  
  if (!ok) {
    statusText.value = '❌ Недопустимий хід!'
    return
  }
  
  knightPos.value = [r, c]
  visited.value[r][c] = true
  moveCount.value++
  board.value[r][c] = moveCount.value
  updateStatus()
  render()
}

function updateStatus() {
  const remaining = N.value * N.value - moveCount.value
  if (remaining === 0) {
    statusText.value = '🎉 Вітаємо! Всі ' + (N.value * N.value) + ' клітинок!'
    return
  }
  const moves = getMoves(knightPos.value[0], knightPos.value[1])
  if (moves.length === 0 && remaining > 0) {
    statusText.value = '❌ Заглухли! Пройдено ' + moveCount.value + '/' + (N.value * N.value)
    return
  }
  statusText.value = 'Хід ' + moveCount.value + ' / ' + (N.value * N.value) + ' | Залишилось: ' + remaining
}

function showHint() {
  if (knightPos.value === null) return
  hintOn.value = !hintOn.value
  render()
}

function autoSolve() {
  if (solving.value) return
  solving.value = true
  
  if (knightPos.value === null) {
    knightPos.value = [0, 0]
    visited.value[0][0] = true
    moveCount.value = 1
    board.value[0][0] = 1
    render()
  }
  
  const step = () => {
    if (!solving.value) return
    const moves = getMoves(knightPos.value[0], knightPos.value[1])
    if (moves.length === 0) {
      solving.value = false
      updateStatus()
      render()
      return
    }
    const best = warnsdorffBest(moves)
    knightPos.value = best
    visited.value[best[0]][best[1]] = true
    moveCount.value++
    board.value[best[0]][best[1]] = moveCount.value
    render()
    if (moveCount.value === N.value * N.value) {
      solving.value = false
      updateStatus()
      return
    }
    setTimeout(step, 150)
  }
  setTimeout(step, 150)
}

function render() {
  const t = document.getElementById('board')
  t.innerHTML = ''
  
  let possible = []
  let hintCell = null
  
  if (knightPos.value) {
    possible = getMoves(knightPos.value[0], knightPos.value[1])
    if (hintOn.value && possible.length > 0) hintCell = warnsdorffBest(possible)
  }
  
  for (let r = 0; r < N.value; r++) {
    const tr = document.createElement('tr')
    for (let c = 0; c < N.value; c++) {
      const td = document.createElement('td')
      const isLight = (r + c) % 2 === 0
      td.className = isLight ? 'light' : 'dark'
      td.style.cursor = 'pointer'
      
      if (visited.value[r][c]) td.classList.add('visited')
      const isKnight = knightPos.value && knightPos.value[0] === r && knightPos.value[1] === c
      if (isKnight) { td.classList.add('current'); td.textContent = '♞' }
      
      const isPossible = possible.some(([pr, pc]) => pr === r && pc === c)
      if (isPossible) td.classList.add('possible')
      
      if (hintCell && hintCell[0] === r && hintCell[1] === c) td.classList.add('hint')
      
      if (board.value[r][c] > 0 && !isKnight) {
        td.textContent = board.value[r][c]
        td.style.fontSize = '12px'
      }
      
      td.onclick = () => clickCell(r, c)
      tr.appendChild(td)
    }
    t.appendChild(tr)
  }
}

onMounted(() => {
  resetBoard()
})
</script>

<style scoped>
.knight {
  padding: 20px;
}

h2 {
  text-align: center;
  color: #1a472a;
  margin-bottom: 20px;
}

.controls {
  display: flex;
  gap: 10px;
  justify-content: center;
  margin-bottom: 15px;
  flex-wrap: wrap;
  align-items: center;
}

button {
  padding: 8px 14px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 8px;
  cursor: pointer;
  font-size: 12px;
  font-weight: bold;
  transition: all 0.2s;
}

button:hover {
  background: #f0f0f0;
}

button.active {
  background: #1a472a;
  color: white;
  border-color: #1a472a;
}

button.hint {
  background: #faeeda;
  border-color: #ba7517;
}

button.auto {
  background: #faeeda;
  border-color: #ba7517;
}

button.reset {
  background: #fcebeb;
  border-color: #a32d2d;
  color: #791f1f;
}

.status {
  text-align: center;
  background: #f9f9f9;
  padding: 10px;
  border-radius: 8px;
  margin-bottom: 15px;
  font-size: 14px;
  color: #666;
  min-height: 20px;
}

.board-container {
  display: flex;
  justify-content: center;
  margin: 20px 0;
}

.board {
  border-collapse: collapse;
  border: 2px solid #333;
}

td {
  width: 50px;
  height: 50px;
  text-align: center;
  vertical-align: middle;
  font-weight: bold;
  position: relative;
  user-select: none;
}

td.light {
  background: #f0d9b5;
}

td.dark {
  background: #b58863;
}

td.visited {
  opacity: 0.7;
}

td.current {
  outline: 3px solid #2563eb;
  outline-offset: -3px;
  font-size: 28px;
}

td.possible::after {
  content: '';
  position: absolute;
  width: 12px;
  height: 12px;
  background: rgba(37, 99, 235, 0.4);
  border-radius: 50%;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

td.hint {
  outline: 3px solid #d97706;
  outline-offset: -3px;
}
</style>
