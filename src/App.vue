<script setup>
import Board from './composants/board.vue';

</script>

<template>
  <div id="app">
    <header class="app-header">
      <p class="eyebrow">Gestionnaire de projet</p>
      <h1>Mon tableau des taches</h1>
      <p class="subtitle">Organisez vos idees, avancez et gardez le cap.</p>
    </header>
    <Board />
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');

:root {
  font-family: 'Inter', system-ui, sans-serif;
  color: #172033;
  background: #f4f7fb;
  font-synthesis: none;
}

* {
  box-sizing: border-box;
}

body {
  min-width: 320px;
  min-height: 100vh;
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(79, 70, 229, 0.12), transparent 32rem),
    #f4f7fb;
}

button,
input,
select {
  font: inherit;
}

#app {
  width: min(1280px, 100%);
  min-height: 100vh;
  margin: 0 auto;
  padding: 48px 32px 64px;
}

.app-header {
  margin-bottom: 30px;
}

.eyebrow {
  margin: 0 0 8px;
  color: #4f46e5;
  font-size: 0.75rem;
  font-weight: 800;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

h1 {
  margin: 0;
  color: #111827;
  font-size: clamp(2rem, 5vw, 3.4rem);
  letter-spacing: -0.055em;
  line-height: 1.05;
}

.subtitle {
  margin: 12px 0 0;
  color: #64748b;
  font-size: 1rem;
}

@media (max-width: 700px) {
  #app {
    padding: 30px 16px 48px;
  }
}
</style>
