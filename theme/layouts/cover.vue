<script setup lang="ts">
import { useSlots } from 'vue'
defineProps<{
  title?: string
  info?: string
}>()
const slots = useSlots()
</script>

<template>
  <div class="slidev-layout cover">
    <div class="cover-inner">
      <slot />
    </div>
    <div v-if="$frontmatter?.author || $frontmatter?.date" class="cover-meta">
      <span v-if="$frontmatter?.author">{{ $frontmatter.author }}</span>
      <span v-if="$frontmatter?.author && $frontmatter?.date"> · </span>
      <span v-if="$frontmatter?.date">{{ $frontmatter.date }}</span>
    </div>
  </div>
</template>
