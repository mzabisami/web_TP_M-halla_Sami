<script setup>

const props = defineProps([
  'titre',
  'description',
  'priorite'
])

const emit = defineEmits(['terminer'])
</script>

<template>
  <article class="card" :data-priorite="props.priorite">
    <h3>{{ props.titre }}</h3>
    <p>{{ props.description }}</p>
    <span class="badge">{{ props.priorite }}</span>
    <button @click="emit('terminer')">
      Terminer
    </button>
  </article>
</template>

<style scoped>
.card {
  position: relative;
  background: white;
  padding: 18px;
  margin-bottom: 14px;
  border: 1px solid #e2e8f0;
  border-left: 4px solid #64748b;
  border-radius: 13px;
  box-shadow: 0 4px 12px rgba(15, 23, 42, 0.05);
  transition: transform 180ms ease, box-shadow 180ms ease;
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 24px rgba(15, 23, 42, 0.1);
}

.card[data-priorite='Haute'] {
  border-left-color: #ef4444;
}

.card[data-priorite='Moyenne'] {
  border-left-color: #f59e0b;
}

.card[data-priorite='Basse'] {
  border-left-color: #10b981;
}

.card h3 {
  margin: 0 0 8px;
  color: #172033;
  font-size: 1rem;
  line-height: 1.35;
}

.card p {
  margin: 0 0 16px;
  color: #64748b;
  font-size: 0.86rem;
  line-height: 1.55;
}

.badge {
  display: inline-flex;
  padding: 5px 9px;
  color: #475569;
  background: #f1f5f9;
  border-radius: 999px;
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
}

.card[data-priorite='Haute'] .badge {
  color: #b91c1c;
  background: #fee2e2;
}

.card[data-priorite='Moyenne'] .badge {
  color: #a16207;
  background: #fef3c7;
}

.card[data-priorite='Basse'] .badge {
  color: #047857;
  background: #d1fae5;
}

button {
  display: flex;
  width: 100%;
  justify-content: center;
  margin-top: 16px;
  padding: 9px 12px;
  border: none;
  border-radius: 9px;
  background: #172033;
  color: white;
  font-size: 0.8rem;
  font-weight: 700;
  cursor: pointer;
  transition: background 160ms ease, transform 160ms ease;
}

button:hover {
  background: #4f46e5;
}

button:active {
  transform: scale(0.98);
}
</style>
