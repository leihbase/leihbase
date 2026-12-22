<template>
  <div :class="{ 'loading-spinner': true, [size]: true }">
    <div class="spinner"></div>
  </div>
</template>

<script lang="ts" setup>
withDefaults(defineProps<{ size?: "md" | "sm" }>(), { size: "md" });
</script>

<style scoped>
.loading-spinner {
  --size: 2rem;
  display: inline-flex;
  justify-content: center;
  align-items: center;
  height: 100%;
}
.loading-spinner.sm {
  --size: 1em;
}

.spinner {
  border: calc(2px + var(--size) * 0.0625) solid var(--spinner-track-color);
  border-top: calc(2px + var(--size) * 0.0625) solid var(--spinner-color);
  border-radius: 50%;
  width: var(--size);
  height: var(--size);
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}
</style>
