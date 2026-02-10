<script setup lang="ts">
const jobs = [
  {
    role: "Data Engineer",
    company: "Qualfon Inc.",
    period: "2022 – Present",
    highlights: [
      "Designing and maintaining ETL pipelines processing 1TB+ daily data.",
      "Reduced data latency by 60% through optimized SQL queries and partitioning strategies.",
      "Leading the implementation of automated reporting systems using Python and Airflow."
    ]
  },
  {
    role: "Data Analyst",
    company: "OfficePartners360",
    period: "2019 – 2022",
    highlights: [
      "Developed operational dashboards that identified key efficiency bottlenecks.",
      "Automated weekly reporting tasks using VBA and Python, saving 200+ hours annually.",
      "Collaborated with cross-functional teams to define KPIs and data requirements."
    ]
  }
];
</script>

<template>
  <section id="experience" class="section experience-section">
    <div class="container">
      <div class="text-center reveal-on-scroll">
        <span class="section-label" style="justify-content: center;">Career</span>
        <h2>Experience Snapshot</h2>
      </div>
      <div class="timeline">
        <div v-for="(job, index) in jobs" :key="index" class="timeline-item reveal-on-scroll" :class="[`reveal-delay-${index + 1}`, { 'current-job': index === 0 }]">
          <div class="timeline-dot">
            <div class="dot-inner"></div>
          </div>
          <div class="timeline-content">
            <div class="content-header">
              <div>
                <h3 class="role">{{ job.role }}</h3>
                <span class="company">{{ job.company }}</span>
              </div>
              <span class="period">{{ job.period }}</span>
            </div>
            <ul class="highlights">
              <li v-for="highlight in job.highlights" :key="highlight">{{ highlight }}</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.experience-section {
  background: var(--bg-color);
}

.timeline {
  position: relative;
  max-width: 780px;
  margin: 3rem auto 0;
  padding-left: 40px;
}

.timeline::before {
  content: '';
  position: absolute;
  left: 15px;
  top: 0;
  bottom: 0;
  width: 2px;
  background: linear-gradient(to bottom, var(--accent-color), rgba(96, 165, 250, 0.1));
  border-radius: 1px;
}

.timeline-item {
  position: relative;
  margin-bottom: 2.5rem;
}

.timeline-item:last-child {
  margin-bottom: 0;
}

.timeline-dot {
  position: absolute;
  left: -33px;
  top: 1.75rem;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.dot-inner {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--accent-color);
  box-shadow: 0 0 0 4px rgba(96, 165, 250, 0.15), 0 0 20px rgba(96, 165, 250, 0.2);
}

.current-job .dot-inner {
  animation: pulse-dot 2s ease-in-out infinite;
}

.current-job .timeline-content {
  border-left: 2px solid var(--accent-color);
}

@keyframes pulse-dot {
  0%, 100% { box-shadow: 0 0 0 4px rgba(96, 165, 250, 0.15), 0 0 20px rgba(96, 165, 250, 0.2); }
  50% { box-shadow: 0 0 0 8px rgba(96, 165, 250, 0.1), 0 0 30px rgba(96, 165, 250, 0.3); }
}

.timeline-content {
  background: rgba(17, 24, 39, 0.5);
  padding: 2rem;
  border-radius: var(--radius-lg);
  border: 1px solid var(--border-color);
  transition: all 0.35s ease;
}

.timeline-content:hover {
  border-color: rgba(96, 165, 250, 0.15);
  box-shadow: var(--shadow-glow);
}

.content-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1.25rem;
  gap: 1rem;
}

.role {
  font-size: 1.35rem;
  color: var(--text-primary);
  margin-bottom: 0.25rem;
}

.company {
  color: var(--accent-color);
  font-weight: 500;
  font-size: 1rem;
}

.period {
  font-size: 0.8rem;
  color: var(--text-secondary);
  font-family: var(--font-mono);
  white-space: nowrap;
  background: rgba(96, 165, 250, 0.08);
  padding: 0.25rem 0.75rem;
  border-radius: 9999px;
  border: 1px solid rgba(96, 165, 250, 0.1);
}

.highlights {
  list-style: none;
  padding-left: 0;
}

.highlights li {
  position: relative;
  margin-bottom: 0.875rem;
  padding-left: 1.5rem;
  color: var(--text-secondary);
  font-size: 0.95rem;
  line-height: 1.6;
}

.highlights li:last-child {
  margin-bottom: 0;
}

.highlights li::before {
  content: "▹";
  color: var(--accent-color);
  position: absolute;
  left: 0;
  font-weight: bold;
  font-size: 0.9rem;
}

@media (max-width: 640px) {
  .content-header {
    flex-direction: column;
  }
}
</style>
