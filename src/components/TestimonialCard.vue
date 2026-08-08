<script setup>
defineProps({
  name: { type: String, required: true },
  role: { type: String, default: "" },
  photo: { type: String, required: true },
  comment: { type: String, required: true },
  rotation: { type: Number, default: 0 },
});
</script>

<template>
  <figure
    class="card"
    :style="{ '--rot': rotation + 'deg' }"
  >
    <span class="pin" aria-hidden="true"></span>
    <img class="photo" :src="photo" :alt="`Photo de ${name}`" loading="lazy" />
    <figcaption class="caption">
      <p class="name">{{ name }}</p>
      <p v-if="role" class="role">{{ role }}</p>
      <p class="comment">{{ comment }}</p>
    </figcaption>
  </figure>
</template>

<style scoped>
.card {
  --rot: 0deg;
  background: var(--cream);
  padding: 14px 14px 20px;
  width: 100%;
  max-width: 300px;
  margin: 0;
  box-shadow: 0 14px 24px var(--shadow);
  transform: rotate(var(--rot));
  transition: transform 0.25s ease, box-shadow 0.25s ease;
  position: relative;
}

.card:hover,
.card:focus-within {
  transform: rotate(0deg) translateY(-4px) scale(1.03);
  box-shadow: 0 20px 32px var(--shadow);
  z-index: 2;
}

.pin {
  position: absolute;
  top: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: radial-gradient(circle at 35% 30%, #f2d27a, var(--pin-gold) 70%);
  box-shadow: 0 3px 4px var(--shadow);
}

.photo {
  display: block;
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  filter: sepia(8%) saturate(105%);
}

.caption {
  padding-top: 12px;
  text-align: left;
}

.name {
  font-family: 'Caveat', cursive;
  font-size: 1.7rem;
  font-weight: 700;
  color: var(--ink);
  margin: 0;
  line-height: 1.1;
}

.role {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--pin-teal);
  margin: 2px 0 8px;
  font-weight: 600;
}

.comment {
  font-size: 0.95rem;
  line-height: 1.45;
  margin: 0;
  color: #45362a;
}
</style>
