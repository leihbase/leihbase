<template>
  <div :class="{ padding }">
    <slot />
  </div>
</template>

<script lang="ts" setup>
withDefaults(
  defineProps<{
    padding?: boolean;
  }>(),
  {
    padding: true,
  }
);
</script>

<style scoped>
div {
  background-color: var(--card-color);
  border-radius: calc(var(--border-radius) * 2);
  border-color: var(--card-border-color);
  border-width: 1px;
  border-style: solid;
  &.padding {
    padding: var(--fluid-spacing-12);
  }
}
</style>
