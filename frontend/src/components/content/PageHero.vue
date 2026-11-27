<script setup lang="ts">
defineProps<{
  title: string;
}>();
</script>

<template>
  <section class="page-hero">
    <div>
      <h1 class="mt-0">{{ title }}</h1>
      <p class="page-hero-lead mb-0">
        <slot />
      </p>
      <div
        v-if="$slots.actions"
        class="mt-4 flex flex-wrap gap-4"
      >
        <slot name="actions" />
      </div>
    </div>
  </section>
</template>

<style scoped>
.page-hero {
  margin-top: -1.5rem;
  padding: 3rem 0;
  background-color: var(--bc-surface-light);
  box-shadow: 0 0 0 100vmax var(--bc-surface-light);
  clip-path: inset(0 -100vmax);
}
.page-hero-lead {
  max-width: 50rem;
  color: var(--bc-text-secondary);
  line-height: var(--bcds-typography-line-heights-dense);
}
h1 {
  font-size: var(--bcds-typography-font-size-h2);
  color: var(--bc-blue);
}
</style>
