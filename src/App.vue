<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';
import PageLoader from './components/PageLoader.vue';
import NavBar from './components/NavBar.vue';
import HeroSection from './components/HeroSection.vue';
import AboutSection from './components/AboutSection.vue';
import SkillsSection from './components/SkillsSection.vue';
import ProjectsSection from './components/ProjectsSection.vue';
import ExperienceSection from './components/ExperienceSection.vue';
import CertificationsSection from './components/CertificationsSection.vue';
import ContactSection from './components/ContactSection.vue';
import BackToTop from './components/BackToTop.vue';

// Cursor spotlight
const spotlightX = ref(0);
const spotlightY = ref(0);

const onMouseMove = (e: MouseEvent) => {
  spotlightX.value = e.clientX;
  spotlightY.value = e.clientY;
};

onMounted(() => {
  // Scroll‐triggered reveal animations
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('revealed');
          observer.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.1, rootMargin: '0px 0px -50px 0px' }
  );

  document.querySelectorAll('.reveal-on-scroll').forEach((el) => {
    observer.observe(el);
  });

  // Cursor spotlight listeners
  window.addEventListener('mousemove', onMouseMove);
});

onUnmounted(() => {
  window.removeEventListener('mousemove', onMouseMove);
});
</script>

<template>
  <PageLoader />
  <div class="bg-gradient-mesh"></div>
  <div
    class="cursor-spotlight"
    :style="{ left: spotlightX + 'px', top: spotlightY + 'px' }"
  ></div>
  <NavBar />
  <main>
    <HeroSection />
    <AboutSection />
    <SkillsSection />
    <ProjectsSection />
    <ExperienceSection />
    <CertificationsSection />
    <ContactSection />
  </main>
  <BackToTop />
</template>

<style>
/* Cursor spotlight follows mouse on desktop */
.cursor-spotlight {
  position: fixed;
  width: 600px;
  height: 600px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(96, 165, 250, 0.04) 0%, transparent 70%);
  pointer-events: none;
  z-index: 0;
  transform: translate(-50%, -50%);
  transition: left 0.15s ease-out, top 0.15s ease-out;
  will-change: left, top;
}

@media (max-width: 768px) {
  .cursor-spotlight {
    display: none;
  }
}

@media (prefers-reduced-motion: reduce) {
  .cursor-spotlight {
    display: none;
  }
}
</style>
