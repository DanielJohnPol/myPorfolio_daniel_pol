<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';

// Counter animation
const statsRef = ref<HTMLElement | null>(null);
const animated = ref(false);

interface StatItem {
  target: number;
  suffix: string;
  label: string;
  current: number;
}

const stats = ref<StatItem[]>([
  { target: 4, suffix: '+', label: 'Years Experience', current: 0 },
  { target: 1, suffix: ' TB+', label: 'Daily Data Processed', current: 0 },
  { target: 60, suffix: '%', label: 'Latency Reduction', current: 0 },
  { target: 200, suffix: '+', label: 'Hours Saved Annually', current: 0 },
]);

const animateCounters = () => {
  if (animated.value) return;
  animated.value = true;

  const duration = 2000; // 2 seconds for a smoother feel
  const startTime = performance.now();

  const update = (currentTime: number) => {
    const elapsed = currentTime - startTime;
    const progress = Math.min(elapsed / duration, 1);
    
    // Ease out expo for a premium feel
    const easeOutQuad = (t: number) => t * (2 - t);
    const easedProgress = easeOutQuad(progress);

    stats.value.forEach((stat) => {
      stat.current = Math.floor(easedProgress * stat.target);
    });

    if (progress < 1) {
      requestAnimationFrame(update);
    } else {
      // Ensure final values are exact
      stats.value.forEach((stat) => {
        stat.current = stat.target;
      });
    }
  };

  requestAnimationFrame(update);
};

let observer: IntersectionObserver | null = null;

onMounted(() => {
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          animateCounters();
          // We don't disconnect immediately if we want it to re-animate 
          // but usually for stats once is enough.
          observer?.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.1 } // Lower threshold so it starts as soon as seen
  );

  if (statsRef.value) {
    observer.observe(statsRef.value);
  }
});

onUnmounted(() => {
  observer?.disconnect();
});
</script>

<template>
  <section id="about" class="section about-section">
    <div class="container">
      <div class="about-grid">
        <div class="about-content reveal-on-scroll">
          <span class="section-label">About Me</span>
          <h2>Building the bridge between <span class="gradient-text">data & impact</span></h2>
          <blockquote class="personal-quote">
            "Every new technology I encounter reminds me how far I still have to go — and that's exactly what keeps me going. The gap between where I am and where I want to be is the most exciting part of this journey."
          </blockquote>
          <p class="story">
            I'm a Data Engineer and Automation Specialist with 4+ years of expertise in bridging the gap between raw data and actionable business intelligence.
          </p>
          <p>
            My journey started as a Data Analyst, where I quickly realized that the real bottleneck wasn't just analyzing data—it was ensuring its reliable, automated flow. This drove my transition into Data Engineering, where I now architect robust pipelines and deploy AI solutions.
          </p>
          <p>
            I don't just write code; I design systems that save hours of manual work and unlock new capabilities for businesses. Whether optimizing ETL processes or integrating cutting-edge LLMs, my goal is always efficiency, scalability, and impact.
          </p>
        </div>
        <div ref="statsRef" class="about-stats reveal-on-scroll reveal-delay-2">
          <div v-for="stat in stats" :key="stat.label" class="stat-card">
            <div class="stat-number">{{ stat.current }}{{ stat.suffix }}</div>
            <div class="stat-label">{{ stat.label }}</div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about-section {
  background: var(--bg-secondary);
  border-top: 1px solid var(--border-color);
  border-bottom: 1px solid var(--border-color);
}

.about-grid {
  display: grid;
  grid-template-columns: 1.3fr 0.7fr;
  gap: 4rem;
  align-items: start;
}

.about-content {
  max-width: 600px;
}

.personal-quote {
  font-size: 0.92rem;
  font-style: italic;
  color: var(--text-secondary);
  border-left: 2px solid rgba(96, 165, 250, 0.4);
  padding: 0.5rem 0 0.5rem 1.25rem;
  margin: 0 0 2rem 0;
  line-height: 1.7;
  opacity: 0.85;
}

.about-content h2 {
  font-size: clamp(1.75rem, 3vw, 2.25rem);
  margin-bottom: 2rem;
  line-height: 1.3;
}

.story {
  font-size: 1.1rem;
  line-height: 1.85;
  color: var(--text-secondary);
}

.about-stats {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.25rem;
}

.stat-card {
  background: rgba(255, 255, 255, 0.03);
  padding: 1.75rem;
  border-radius: var(--radius-lg);
  text-align: center;
  border: 1px solid var(--border-color);
  transition: all 0.35s ease;
  position: relative;
  overflow: hidden;
}

.stat-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: var(--accent-gradient);
  opacity: 0;
  transition: opacity 0.3s ease;
}

.stat-card:hover {
  transform: translateY(-4px);
  border-color: rgba(96, 165, 250, 0.2);
  box-shadow: var(--shadow-glow);
}

.stat-card:hover::before {
  opacity: 1;
}

.stat-number {
  font-size: 2.25rem;
  font-weight: 800;
  background: var(--accent-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 0.25rem;
  line-height: 1.2;
  font-family: var(--font-mono);
}

.stat-label {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--text-secondary);
  letter-spacing: 0.02em;
}

@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: 2.5rem;
  }

  .about-stats {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>
