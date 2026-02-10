<script setup lang="ts">
const skillCategories = [
  {
    title: "Data & Analytics",
    icon: "📊",
    skills: ["Python", "Pandas", "NumPy", "SQL (PostgreSQL, BigQuery)", "dbt", "Tableau", "Power BI", "Excel"]
  },
  {
    title: "Cloud & Infrastructure",
    icon: "☁️",
    skills: ["AWS (Lambda, S3, Glue)", "Google Cloud", "Docker", "Terraform", "Git/GitHub", "CI/CD"]
  },
  {
    title: "Automation & AI",
    icon: "🤖",
    skills: ["n8n", "Zapier", "LangChain", "OpenAI API", "Hugging Face", "RAG Architectures", "Airflow"]
  },
  {
    title: "Web & Development",
    icon: "🌐",
    skills: ["FastAPI", "Flask", "React/Vue", "JSON/APIs", "Web Scraping", "TypeScript"]
  }
];
</script>

<template>
  <section id="skills" class="section skills-section">
    <div class="container">
      <div class="text-center reveal-on-scroll">
        <span class="section-label" style="justify-content: center;">Core Skills</span>
        <h2>Technologies I work with</h2>
      </div>
      <div class="skill-grid">
        <div v-for="(category, index) in skillCategories" :key="category.title" class="skill-card reveal-on-scroll" :class="`reveal-delay-${index + 1}`">
          <div class="skill-header">
            <span class="skill-icon">{{ category.icon }}</span>
            <h3 class="skill-title">{{ category.title }}</h3>
          </div>
          <div class="skill-tags">
            <span v-for="skill in category.skills" :key="skill" class="skill-tag">
              {{ skill }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.skills-section {
  background: var(--bg-color);
}

.skill-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5rem;
  padding-top: 3rem;
}

.skill-card {
  background: rgba(17, 24, 39, 0.5);
  backdrop-filter: blur(8px);
  padding: 2rem;
  border-radius: var(--radius-lg);
  border: 1px solid var(--border-color);
  transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

.skill-card::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(96, 165, 250, 0.03) 0%, transparent 60%);
  opacity: 0;
  transition: opacity 0.3s ease;
}

.skill-card:hover {
  transform: translateY(-4px);
  border-color: rgba(96, 165, 250, 0.2);
  box-shadow: var(--shadow-glow);
}

.skill-card:hover::after {
  opacity: 1;
}

.skill-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 1.5rem;
  position: relative;
  z-index: 1;
}

.skill-icon {
  font-size: 1.5rem;
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(96, 165, 250, 0.1);
  border-radius: var(--radius-md);
  flex-shrink: 0;
}

.skill-title {
  font-size: 1.125rem;
  color: var(--text-primary);
  margin: 0;
  font-weight: 700;
}

.skill-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  position: relative;
  z-index: 1;
}

.skill-tag {
  background: rgba(255, 255, 255, 0.04);
  color: var(--text-secondary);
  padding: 0.375rem 0.875rem;
  border-radius: 9999px;
  font-size: 0.8rem;
  font-weight: 500;
  border: 1px solid rgba(255, 255, 255, 0.06);
  transition: all 0.25s ease;
}

.skill-tag:hover {
  background: rgba(96, 165, 250, 0.1);
  color: var(--accent-color);
  border-color: rgba(96, 165, 250, 0.2);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(96, 165, 250, 0.15);
}

@media (max-width: 640px) {
  .skill-grid {
    grid-template-columns: 1fr;
  }
}
</style>
