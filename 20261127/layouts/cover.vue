<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $frontmatter } = useSlideContext()

// Leave full URLs and data URIs alone, prefix the base on local paths
function withBase(path: string) {
  if (/^(https?:)?\/\/|^data:/.test(path)) return path
  const base = import.meta.env.BASE_URL.replace(/\/$/, '')
  return `${base}/${path.replace(/^\//, '')}`
}

const style = computed(() => {
  const bg = $frontmatter.background
  if (!bg) return {}

  // optional per-slide control: overlay: 0.4 in the frontmatter
  const o = $frontmatter.overlay ?? 0.6
  // rgb(46, 52, 64) is Nord0 (#2E3440)
  const overlay = `linear-gradient(rgba(46, 52, 64, ${o}), rgba(46, 52, 64, ${o}))`

  return {
    backgroundImage: `${overlay}, url("${withBase(bg)}")`,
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