<script setup>
import Colonnes from './colonnes.vue';
import { ref } from 'vue';
import Formulaire from './formulaire.vue';

const mesCartes = ref([
  { id: 1, titre: 'Apprendre Vue.js', description: 'Comprendre les props', priorite: 'Haute', statut: 'À Faire' },
  { id: 2, titre: 'Faire le TP', description: 'Avancer sur le gestionnaire', priorite: 'Moyenne', statut: 'En Cours' },
  { id: 3, titre: 'Installer Node', description: 'Installer node.js sur le PC', priorite: 'Basse', statut: 'Terminée' }
])

const mesColonnes = [
  'À Faire',
  'En Cours',
  'Terminée'
]


function filtrerCartesPour(statutDeLaColonne) {
  return mesCartes.value.filter(carte => carte.statut === statutDeLaColonne)
}
// cet fonction sert a filtrer quand on clique sur terminer elle passe à l'etat suivant
function terminerCarte(idCarte) {
  const carte = mesCartes.value.find(carte => carte.id === idCarte)

  if (!carte) {
    return
  }

  if (carte.statut === 'À Faire') {
    carte.statut = 'En Cours'
  } else if (carte.statut === 'En Cours') {
    carte.statut = 'Terminée'
  } else {
    mesCartes.value = mesCartes.value.filter(carte => carte.id !== idCarte)
  }
}
function ajoutercarte(nouv){
  mesCartes.value.push({
    id: Date.now(),
    titre: nouv.titre,
    description: nouv.description,
    priorite:nouv.priorite,
    statut: nouv.statut,
  })

}

</script>

<template>
  <div>
    <section class="form-panel">
       <Formulaire @ajouter-carte="ajoutercarte" />
    </section>

    <div class="board">
      <Colonnes 
        v-for="(titreColonne, index) in mesColonnes" 
        :key="index"
        :titre="titreColonne"
        :cartes="filtrerCartesPour(titreColonne)"
        @terminer-carte="terminerCarte"
    
        
      />
  
     
    </div>
  </div>
</template>

<style>
.board {
  display: grid;
  grid-template-columns: repeat(3, minmax(250px, 1fr));
  align-items: start;
  gap: 18px;
}

.form-panel {
  margin-bottom: 28px;
  padding: 22px;
  background: rgba(255, 255, 255, 0.88);
  border: 1px solid #e2e8f0;
  border-radius: 18px;
  box-shadow: 0 12px 35px rgba(15, 23, 42, 0.07);
  backdrop-filter: blur(10px);
}

@media (max-width: 900px) {
  .board {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 600px) {
  .form-panel {
    padding: 16px;
  }
}
</style>
