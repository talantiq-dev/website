<!-- Store buttons for Things Told; the addresses are in app.config.ts -->
<script setup lang="ts">
const { thingsTold } = useAppConfig()
const stores = computed(() => [
  { name: 'App Store', url: thingsTold.appStoreUrl },
  { name: 'Google Play', url: thingsTold.playStoreUrl },
].filter(store => store.url))
</script>

<template>
  <div class="stores">
    <a v-for="store in stores" :key="store.name" :href="store.url" target="_blank" rel="noopener" class="store">
      Get it on {{ store.name === 'App Store' ? 'the App Store' : store.name }}
    </a>
    <p v-if="!stores.length" class="store soon">
      Coming soon to iPhone and Android
    </p>
  </div>
</template>

<style scoped>
.stores { display: flex; flex-wrap: wrap; gap: 0.75rem; }

.store {
  display: inline-flex;
  align-items: center;
  min-height: 3.75rem;
  padding: 0.75rem 2.75rem 0.75rem 1.75rem;
  background: url('/thingstold/img/ink.webp') center / 100% 100% no-repeat;
  color: #fffdf8;
  font-family: 'Playfair Display', Georgia, serif;
  font-size: 1.1875rem;
  font-weight: 600;
}

@media (max-width: 479px) {
  .store { padding: 0.75rem 2.25rem 0.75rem 1.25rem; font-size: 1.0625rem; }
}

a.store:hover { filter: brightness(1.15); }
a.store:focus-visible { outline: 3px solid #b0713a; outline-offset: 3px; }
</style>
