<!-- The address for questions about Things Told: runtimeConfig.public.supportEmail in nuxt.config.ts -->
<script setup lang="ts">
const { supportEmail } = useRuntimeConfig().public
</script>

<template>
  <a v-if="supportEmail" :href="`mailto:${supportEmail}`">{{ supportEmail }}</a>
  <strong v-else>[contact address]</strong>
</template>
