<script setup>
import TestimonialCard from "./components/TestimonialCard.vue";
import testimonials from "./data/testimonials.js";
</script>

<template>
  <div class="page">
    <header class="hero">
      <p class="eyebrow">Franck le pervers</p>
      <h1>Regardez ça</h1>
      <p class="subtitle">
        Voici ce que je peux faire avec tes quelques photos et tu ne pourras rien faire
      </p>
    </header>

    <main class="board">
      <TestimonialCard
        v-for="t in testimonials"
        :key="t.id"
        :name="t.name"
        :photo="t.photo"
        :comment="t.comment"
        :rotation="t.rotation"
      />
    </main>
  </div>
</template>

<style scoped>
.page {
  max-width: 1180px;
  margin: 0 auto;
  padding: 64px 24px 40px;
}

.hero {
  text-align: center;
  color: var(--cream);
  margin-bottom: 56px;
}

.eyebrow {
  font-family: 'Caveat', cursive;
  font-size: 1.3rem;
  color: var(--pin-gold);
  margin: 0 0 4px;
}

.hero h1 {
  font-family: 'Work Sans', sans-serif;
  font-weight: 600;
  font-size: clamp(2rem, 5vw, 3rem);
  margin: 0 0 12px;
  letter-spacing: -0.01em;
}

.subtitle {
  max-width: 520px;
  margin: 0 auto;
  color: #e6d8bf;
  font-size: 1rem;
  line-height: 1.5;
}

.board {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 40px 28px;
  justify-items: center;
}

.footer {
  text-align: center;
  margin-top: 64px;
  color: #c9b896;
  font-size: 0.85rem;
}
</style>
