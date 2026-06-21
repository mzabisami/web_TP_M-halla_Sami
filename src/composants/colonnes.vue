<script setup>
// On importe le composant Card
import Card from './card.vue';

const props = defineProps(['titre', 'cartes'])
const emit = defineEmits(['terminer-carte'])
</script>

<template>
  <div class="colonne">
    <h2>{{ props.titre }}</h2>
    

    <Card 
      v-for="carte in props.cartes" 
      :key="carte.id"
      :titre="carte.titre"
      :description="carte.description"
      :priorite="carte.priorite"
      @terminer="emit('terminer-carte', carte.id)"
    />
  </div>
</template>

<style scoped>
.colonne {
  position: relative;
  min-width: 0;
  min-height: 360px;
  padding: 18px;
  overflow: hidden;
  background: rgba(241, 245, 249, 0.85);
  border: 1px solid #e2e8f0;
  border-radius: 18px;
}

.colonne::before {
  position: absolute;
  inset: 0 0 auto;
  height: 4px;
  background: #64748b;
  content: '';
}

.colonne h2 {
  margin: 2px 0 18px;
  color: #334155;
  font-size: 0.88rem;
  font-weight: 800;
  letter-spacing: 0.07em;
  text-transform: uppercase;
}

.colonne:nth-child(1)::before {
  background: #f59e0b;
}

.colonne:nth-child(2)::before {
  background: #4f46e5;
}

.colonne:nth-child(3)::before {
  background: #10b981;
}
</style>
