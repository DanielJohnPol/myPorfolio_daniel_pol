<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';

const isScrolled = ref(false);
const isMobileOpen = ref(false);
const activeSection = ref('');

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Skills', href: '#skills' },
  { label: 'Projects', href: '#projects' },
  { label: 'Experience', href: '#experience' },
  { label: 'Contact', href: '#contact' },
];

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50;
};

const closeMobile = () => {
  isMobileOpen.value = false;
};

let observer: IntersectionObserver | null = null;

onMounted(() => {
  window.addEventListener('scroll', handleScroll);

  // Active section tracking
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          activeSection.value = '#' + entry.target.id;
        }
      });
    },
    { rootMargin: '-20% 0px -60% 0px' }
  );

  // Observe each section
  const sectionIds = ['about', 'skills', 'projects', 'experience', 'certifications', 'contact'];
  sectionIds.forEach((id) => {
    const el = document.getElementById(id);
    if (el) observer!.observe(el);
  });
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
  observer?.disconnect();
});
</script>

<template>
  <nav :class="['navbar', { scrolled: isScrolled }]" role="navigation" aria-label="Main navigation">
    <div class="container nav-inner">
      <a href="#" class="nav-logo" aria-label="Home — Daniel John Pol">
        <span class="logo-bracket">&lt;</span>
        <span class="logo-text">DJP</span>
        <span class="logo-bracket"> /&gt;</span>
      </a>

      <ul class="nav-links" :class="{ open: isMobileOpen }">
        <li v-for="link in navLinks" :key="link.href">
          <a :href="link.href" :class="['nav-link', { active: activeSection === link.href }]" @click="closeMobile">{{ link.label }}</a>
        </li>
        <li>
          <a href="/resume.pdf" target="_blank" class="btn btn-primary nav-cta">Resume</a>
        </li>
      </ul>

      <button class="hamburger" :class="{ active: isMobileOpen }" @click="isMobileOpen = !isMobileOpen" aria-label="Toggle Navigation">
        <span></span>
        <span></span>
        <span></span>
      </button>
    </div>
  </nav>

  <!-- Mobile overlay -->
  <div v-if="isMobileOpen" class="mobile-overlay" @click="closeMobile"></div>
</template>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  padding: 1.25rem 0;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.navbar.scrolled {
  padding: 0.75rem 0;
  background: rgba(10, 15, 28, 0.85);
  backdrop-filter: blur(20px) saturate(180%);
  border-bottom: 1px solid rgba(148, 163, 184, 0.08);
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.3);
}

.nav-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.nav-logo {
  font-size: 1.5rem;
  font-weight: 800;
  font-family: 'JetBrains Mono', monospace;
  color: var(--text-primary);
  text-decoration: none;
  transition: all 0.3s ease;
  letter-spacing: -0.02em;
}

.logo-bracket {
  color: var(--accent-color);
}

.logo-text {
  color: var(--text-primary);
}

.nav-logo:hover {
  transform: scale(1.05);
}

.nav-logo:hover .logo-text {
  color: var(--accent-color);
}

.nav-logo:hover .logo-bracket {
  color: var(--text-primary);
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  list-style: none;
  padding: 0;
  margin: 0;
}

.nav-link {
  color: var(--text-secondary);
  font-size: 0.9rem;
  font-weight: 500;
  padding: 0.5rem 1rem;
  border-radius: 0.5rem;
  text-decoration: none;
  transition: all 0.3s ease;
  position: relative;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 2px;
  background: var(--accent-color);
  transition: width 0.3s ease;
  border-radius: 1px;
}

.nav-link:hover {
  color: var(--text-primary);
}

.nav-link:hover::after {
  width: 60%;
}

/* Active state */
.nav-link.active {
  color: var(--accent-color);
}

.nav-link.active::after {
  width: 60%;
}

.nav-cta {
  padding: 0.5rem 1.25rem !important;
  font-size: 0.85rem !important;
  margin-left: 0.5rem;
}

/* Hamburger */
.hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  cursor: pointer;
  background: none;
  border: none;
  padding: 0.5rem;
  z-index: 1001;
}

.hamburger span {
  width: 24px;
  height: 2px;
  background: var(--text-primary);
  border-radius: 2px;
  transition: all 0.3s ease;
}

.hamburger.active span:nth-child(1) {
  transform: translateY(7px) rotate(45deg);
}

.hamburger.active span:nth-child(2) {
  opacity: 0;
}

.hamburger.active span:nth-child(3) {
  transform: translateY(-7px) rotate(-45deg);
}

.mobile-overlay {
  display: none;
}

@media (max-width: 768px) {
  .hamburger {
    display: flex;
  }

  .nav-links {
    position: fixed;
    top: 0;
    right: -100%;
    width: 280px;
    height: 100vh;
    background: rgba(10, 15, 28, 0.98);
    backdrop-filter: blur(20px);
    flex-direction: column;
    justify-content: center;
    gap: 1rem;
    padding: 2rem;
    transition: right 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    border-left: 1px solid rgba(148, 163, 184, 0.1);
    z-index: 999;
  }

  .nav-links.open {
    right: 0;
  }

  .nav-link {
    font-size: 1.1rem;
    padding: 0.75rem 1.5rem;
  }

  .nav-cta {
    margin-left: 0 !important;
    margin-top: 1rem;
  }

  .mobile-overlay {
    display: block;
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.5);
    z-index: 998;
  }
}
</style>
