<script setup lang="ts">
defineProps<{
  source?: string
}>()
</script>

<template>
  <div class="slidev-layout quote">
    <div class="quote-body">
      <slot />
    </div>
    <span v-if="$props.source" class="quote-source">{{ $props.source }}</span>
  </div>
</template>
