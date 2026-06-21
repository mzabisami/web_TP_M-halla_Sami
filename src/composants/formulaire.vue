
<script setup>
import { ref } from 'vue'

const emit = defineEmits(['ajouter-carte'])

const titre = ref('')
const description = ref('')
const priorite = ref('Moyenne')
const statut = ref('')

function envoyerformulaire() {
    emit('ajouter-carte', {
        titre: titre.value,
        priorite: priorite.value,
        description: description.value,
        statut: statut.value,
    })

    titre.value = ''
    description.value = ''
    priorite.value = 'Moyenne'
}

</script>

<template>
<form @submit.prevent="envoyerformulaire">
<input v-model="titre" placeholder="nom de la tâche">
<input v-model="description" placeholder="description">
<select v-model="statut">
    <option>À Faire</option>
    <option>En Cours</option>
    <option>Terminée</option>
</select>
<select v-model="priorite">
    <option>Haute</option>
    <option>Moyenne</option>
    <option>Basse</option>
</select>
<button type="submit">ajouter</button>
</form>

</template>

<style scoped>
form {
  display: grid;
  grid-template-columns: minmax(180px, 1.2fr) minmax(220px, 2fr) repeat(2, minmax(130px, 0.8fr)) auto;
  gap: 12px;
  align-items: center;
}

input,
select {
  width: 100%;
  height: 44px;
  padding: 0 13px;
  color: #334155;
  background: #f8fafc;
  border: 1px solid #cbd5e1;
  border-radius: 10px;
  outline: none;
  transition: border-color 160ms ease, box-shadow 160ms ease, background 160ms ease;
}

input::placeholder {
  color: #94a3b8;
}

input:focus,
select:focus {
  background: white;
  border-color: #6366f1;
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.13);
}

button {
  height: 44px;
  padding: 0 20px;
  color: white;
  background: #4f46e5;
  border: 0;
  border-radius: 10px;
  font-weight: 700;
  cursor: pointer;
  transition: background 160ms ease, transform 160ms ease, box-shadow 160ms ease;
}

button:hover {
  background: #4338ca;
  box-shadow: 0 7px 16px rgba(79, 70, 229, 0.25);
  transform: translateY(-1px);
}

@media (max-width: 1050px) {
  form {
    grid-template-columns: repeat(2, 1fr);
  }

  button {
    grid-column: span 2;
  }
}

@media (max-width: 600px) {
  form {
    grid-template-columns: 1fr;
  }

  button {
    grid-column: auto;
  }
}
</style>
