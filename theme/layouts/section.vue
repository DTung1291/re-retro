<script setup lang="ts">
defineProps<{
  sectionNumber?: string | number
}>()
</script>

<template>
  <div class="slidev-layout section">
    <div class="section-inner">
      <span v-if="$props.sectionNumber" class="section-marker">
        {{ $props.sectionNumber }}
      </span>
      <div class="section-content">
        <slot />
      </div>
    </div>
  </div>
</template>
