<script setup lang="ts">
defineProps<{
  title: string;
}>();
</script>

<template>
  <!-- BC Design System callout: https://www2.gov.bc.ca/gov/content/digital/design-system/components/callout -->
  <section class="my-10 border-l-4 border-[var(--bc-link)] bg-[var(--bc-surface-light-blue)] px-6 py-6">
    <h2 class="callout-title my-0">{{ title }}</h2>
    <slot />
  </section>
</template>

<style scoped>
.callout-title {
  color: var(--bc-blue);
  font-size: var(--bcds-typography-font-size-large-body);
  line-height: var(--bcds-typography-line-heights-dense);
}
</style>
