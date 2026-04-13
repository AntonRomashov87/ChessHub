<template>
  <div class="app-card" @click="$emit('click')">
    <span class="card-icon">{{ app.icon }}</span>
    <h3 class="card-title">{{ app.title }}</h3>
    <p class="card-description">{{ app.description }}</p>
    <button class="card-button">Відкрити</button>
  </div>
</template>

<script setup>
defineProps({
  app: {
    type: Object,
    required: true
  }
})

defineEmits(['click'])
</script>

<style scoped>
.app-card {
  background: white;
  border-radius: 16px;
  padding: 30px 25px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
  border: 2px solid transparent;
  position: relative;
  overflow: hidden;
}

.app-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 16px 32px rgba(0, 0, 0, 0.25);
  border-color: #d4af37;
}

.app-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #d4af37, #c19a1b);
}

.card-icon {
  font-size: 48px;
  margin-bottom: 15px;
  display: block;
}

.card-title {
  font-size: 22px;
  font-weight: 700;
  margin-bottom: 10px;
  color: #1a472a;
}

.card-description {
  font-size: 15px;
  color: #666;
  line-height: 1.6;
  margin-bottom: 20px;
}

.card-button {
  display: inline-block;
  background: linear-gradient(135deg, #1a472a 0%, #2d5a3d 100%);
  color: white;
  padding: 12px 24px;
  border-radius: 8px;
  text-decoration: none;
  font-weight: 600;
  transition: all 0.3s ease;
  border: none;
  cursor: pointer;
  font-size: 14px;
}

.card-button:hover {
  background: linear-gradient(135deg, #0d2a15 0%, #1a472a 100%);
  transform: scale(1.05);
}
</style>
