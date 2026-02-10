<script setup lang="ts">
import { ref, onMounted } from 'vue';

const isLoading = ref(true);

onMounted(() => {
  // Minimum display time of 800ms, then wait for fonts/images
  const minTime = new Promise(resolve => setTimeout(resolve, 800));
  const fontsReady = document.fonts?.ready || Promise.resolve();
  
  Promise.all([minTime, fontsReady]).then(() => {
    isLoading.value = false;
  });
});
</script>

<template>
  <Transition name="preloader-fade">
    <div v-if="isLoading" class="preloader">
      <div class="preloader-content">
        <div class="preloader-logo">
          <span class="bracket">&lt;</span>
          <span class="text">DJP</span>
          <span class="bracket"> /&gt;</span>
        </div>
        <div class="preloader-bar">
          <div class="preloader-bar-fill"></div>
        </div>
      </div>
    </div>
  </Transition>
</template>

<style scoped>
.preloader {
  position: fixed;
  inset: 0;
  z-index: 9999;
  background: var(--bg-color, #0a0f1c);
  display: flex;
  align-items: center;
  justify-content: center;
}

.preloader-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
}

.preloader-logo {
  font-family: 'JetBrains Mono', monospace;
  font-size: 2.5rem;
  font-weight: 800;
  animation: pulse 1.5s ease-in-out infinite;
}

.bracket {
  color: #60a5fa;
}

.text {
  color: #f1f5f9;
}

.preloader-bar {
  width: 120px;
  height: 3px;
  background: rgba(255, 255, 255, 0.08);
  border-radius: 2px;
  overflow: hidden;
}

.preloader-bar-fill {
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, #60a5fa, #818cf8);
  border-radius: 2px;
  animation: loading 0.8s ease-in-out;
  transform-origin: left;
}

@keyframes loading {
  0% { transform: scaleX(0); }
  100% { transform: scaleX(1); }
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.6; }
}

/* Fade out transition */
.preloader-fade-leave-active {
  transition: opacity 0.5s ease;
}

.preloader-fade-leave-to {
  opacity: 0;
}
</style>
