<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $frontmatter } = useSlideContext()

const style = computed(() => {
  const bg = $frontmatter.background
  if (!bg) return {}

  // optional per-slide control: overlay: 0.4 in the frontmatter
  const o = $frontmatter.overlay ?? 0.6
  // rgb(46, 52, 64) is Nord0 (#2E3440)
  const overlay = `linear-gradient(rgba(46, 52, 64, ${o}), rgba(46, 52, 64, ${o}))`

  return {
    backgroundImage: `${overlay}, url(${bg})`,
    backgroundSize: 'cover',
    backgroundPosition: 'center',
  }
})
</script>

<template>
  <div class="slidev-layout cover" :style="style">
    <slot />
  </div>
</template>