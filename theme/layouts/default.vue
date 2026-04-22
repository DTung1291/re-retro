<script setup lang="ts">
import { useSlots } from 'vue'
const slots = useSlots()
</script>

<template>
  <div
    class="slidev-layout note-spread"
    :class="{ 'note-spread--single': !slots.right }"
  >
    <div class="note-page note-page--left">
      <slot />
    </div>
    <div v-if="slots.right" class="note-page note-page--right">
      <slot name="right" />
    </div>
  </div>
</template>
