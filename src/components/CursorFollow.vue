<template>
  <div ref="cursor" class="cursor-follow"></div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const cursor = ref(null)
let mouseX = 0
let mouseY = 0
let cursorX = 0
let cursorY = 0
let animationId = null

const handleMouseMove = (e) => {
  mouseX = e.clientX
  mouseY = e.clientY
}

const animateCursor = () => {
  cursorX += (mouseX - cursorX) * 0.1
  cursorY += (mouseY - cursorY) * 0.1

  if (cursor.value) {
    cursor.value.style.left = cursorX - 10 + 'px'
    cursor.value.style.top = cursorY - 10 + 'px'
  }

  animationId = requestAnimationFrame(animateCursor)
}

onMounted(() => {
  document.addEventListener('mousemove', handleMouseMove)
  animateCursor()

  // Handle button hover effects
  const buttons = document.querySelectorAll('.btn')
  buttons.forEach(button => {
    button.addEventListener('mouseenter', () => {
      if (cursor.value) {
        cursor.value.style.transform = 'scale(2)'
        cursor.value.style.background = 'var(--bright-purple)'
      }
    })

    button.addEventListener('mouseleave', () => {
      if (cursor.value) {
        cursor.value.style.transform = 'scale(1)'
        cursor.value.style.background = 'var(--magenta)'
      }
    })
  })
})

onUnmounted(() => {
  document.removeEventListener('mousemove', handleMouseMove)
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
})
</script>

<style scoped>
.cursor-follow {
  position: fixed;
  width: 20px;
  height: 20px;
  background: var(--magenta);
  border-radius: 50%;
  pointer-events: none;
  z-index: 9999;
  mix-blend-mode: difference;
  transition: all 0.1s ease;
}
</style>
