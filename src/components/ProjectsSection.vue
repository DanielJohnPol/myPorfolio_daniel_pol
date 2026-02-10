<script setup lang="ts">
import { ref } from 'vue';

const hoveredProject = ref<string | null>(null);

const playVideo = (event: Event) => {
  const video = (event.currentTarget as HTMLElement).querySelector('video');
  if (video) {
    video.currentTime = 0;
    video.play();
  }
};

const pauseVideo = (event: Event) => {
  const video = (event.currentTarget as HTMLElement).querySelector('video');
  if (video) {
    video.pause();
    video.currentTime = 0;
  }
};

interface Project {
  title: string;
  problem: string;
  solution: string;
  tech: string[];
  impact: string;
  links: { github: string; live: string; };
  loomId?: string;
  driveId?: string;
  videoSrc?: string;
}

const projects: Project[] = [
  {
    title: "KBeauté Analytics Dashboard",
    problem: "Lack of visibility into sales performance across multiple channels.",
    solution: "Centralized data warehouse and interactive Tableau dashboard.",
    tech: ["Python", "PostgreSQL", "Tableau", "AWS Glue"],
    impact: "30% increase in inventory turnover efficiency.",
    links: { github: "#", live: "#" },
    loomId: "630d8e3fff884885be49c39a1fa1490e"
  },
  {
    title: "GHL Automation Pipeline",
    problem: "Manual lead qualification causing 40% drop-off rate.",
    solution: "Automated lead lifecycle using GoHighLevel API & Python.",
    tech: ["Python", "GoHighLevel API", "AWS Lambda"],
    impact: "Recovered 25% of lost leads; automated 15+ hrs/week.",
    links: { github: "#", live: "#" },
    loomId: "cddd7ac2f0404a788ed8c57e7553bf2c"
  },
  {
    title: "UGC Content Automation",
    problem: "Disjointed content creation and distribution workflows.",
    solution: "n8n workflow for tagging, storage, and posting.",
    tech: ["n8n", "Google Drive API", "Social Media APIs"],
    impact: "Reduced processing time by 70%; 2x content output.",
    links: { github: "#", live: "#" },
    driveId: "1KCw7EHTRK5rSGMvAKsReK_EmHboxI20W"
  },
  {
    title: "Adelante Visuals Analytics",
    problem: "Inconsistent data reporting for visual media agency.",
    solution: "Automated ETL pipeline integrating marketing platforms.",
    tech: ["Python", "dbt", "BigQuery", "Looker Studio"],
    impact: "Saved 10 hrs/week manual entry; Single Source of Truth.",
    links: { github: "#", live: "#" },
    driveId: "1C7pyJvLgoF2fdO2Llx-BWp7_DVl960W-"
  },
  {
    title: "AI Support Assistant (RAG)",
    problem: "Support team overwhelmed by repetitive queries.",
    solution: "RAG-based chatbot using LangChain & OpenAI.",
    tech: ["Python", "LangChain", "OpenAI", "Pinecone"],
    impact: "Deflected 40% of tier-1 support tickets.",
    links: { github: "#", live: "#" }
  }
];
</script>

<template>
  <section id="projects" class="section projects-section">
    <div class="container">
      <div class="text-center reveal-on-scroll">
        <span class="section-label" style="justify-content: center;">Portfolio</span>
        <h2>Featured Projects</h2>
        <p class="section-desc">Real-world solutions that drive measurable business outcomes</p>
      </div>
      <div class="projects-grid">
        <div v-for="(project, index) in projects" :key="project.title" class="project-card reveal-on-scroll" :class="`reveal-delay-${(index % 3) + 1}`">
          <!-- Video Preview (Loom) -->
          <div v-if="project.loomId" 
               class="video-preview"
               @mouseenter="hoveredProject = project.title"
               @mouseleave="hoveredProject = null">
            <iframe 
              v-if="hoveredProject === project.title" 
              :src="`https://www.loom.com/embed/${project.loomId}?autoplay=1&muted=1&hide_owner=true&hide_share=true&hide_title=true&hideEmbedTopBar=true`" 
              frameborder="0" 
              webkitallowfullscreen 
              mozallowfullscreen 
              allowfullscreen
              class="loom-iframe">
            </iframe>
            <div v-else class="thumbnail-container">
              <img 
                :src="`https://cdn.loom.com/mediametadata/seekpreview/${project.loomId}.jpg`" 
                :alt="`${project.title} Demo Preview`" 
                class="loom-thumbnail"
                loading="lazy"
              />
              <div class="play-overlay">
                <div class="play-icon">
                  <svg width="24" height="24" viewBox="0 0 24 24" fill="white"><polygon points="5 3 19 12 5 21 5 3"></polygon></svg>
                </div>
              </div>
            </div>
          </div>

          <!-- Video Preview (Google Drive) -->
          <div v-else-if="project.driveId"
               class="video-preview"
               @mouseenter="hoveredProject = project.title"
               @mouseleave="hoveredProject = null">
            <iframe 
              v-if="hoveredProject === project.title" 
              :src="`https://drive.google.com/file/d/${project.driveId}/preview`" 
              frameborder="0" 
              class="loom-iframe"
              allow="autoplay">
            </iframe>
            <div v-else class="thumbnail-container">
              <div class="play-overlay">
                <div class="play-icon">
                  <svg width="24" height="24" viewBox="0 0 24 24" fill="white"><polygon points="5 3 19 12 5 21 5 3"></polygon></svg>
                </div>
              </div>
            </div>
          </div>

          <!-- Video Preview (Local MP4) -->
          <div v-else-if="project.videoSrc"
               class="video-preview"
               @mouseenter="playVideo($event); hoveredProject = project.title"
               @mouseleave="pauseVideo($event); hoveredProject = null">
            <video 
              muted 
              loop 
              playsinline
              preload="auto"
              class="loom-thumbnail"
              style="object-fit: cover;"
              disablePictureInPicture
              :aria-label="`${project.title} demo video`"
            >
              <source :src="project.videoSrc" type="video/mp4">
            </video>
            <div class="play-overlay" :class="{ 'hidden': hoveredProject === project.title }">
              <div class="play-icon">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="white"><polygon points="5 3 19 12 5 21 5 3"></polygon></svg>
              </div>
            </div>
          </div>

          <!-- No video placeholder -->
          <div v-else class="no-video-header">
            <div class="no-video-icon">
              <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 18 22 12 16 6"></polyline><polyline points="8 6 2 12 8 18"></polyline></svg>
            </div>
          </div>

          <div class="card-body">
            <h3>{{ project.title }}</h3>
            <p class="card-description"><strong>Problem:</strong> {{ project.problem }}</p>
            <p class="card-description"><strong>Solution:</strong> {{ project.solution }}</p>
            <div class="tech-stack">
              <span v-for="tech in project.tech" :key="tech" class="tech-badge">{{ tech }}</span>
            </div>
            <div class="impact-box">
              <span class="impact-label">📈 Impact</span>
              <span class="impact-value">{{ project.impact }}</span>
            </div>
          </div>
          <div class="card-footer">
            <a v-if="project.links.github !== '#'" :href="project.links.github" target="_blank" rel="noopener noreferrer" class="project-link">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
              GitHub
            </a>
            <span v-else class="project-link disabled">Coming Soon</span>
            <a v-if="project.links.live !== '#'" :href="project.links.live" target="_blank" rel="noopener noreferrer" class="project-link primary-link">
              View Project →
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.projects-section {
  background: var(--bg-secondary);
  border-top: 1px solid var(--border-color);
  border-bottom: 1px solid var(--border-color);
}

.section-desc {
  max-width: 520px;
  margin: 0 auto 1rem;
  color: var(--text-secondary);
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
  gap: 2rem;
  padding-top: 3rem;
}

.project-card {
  background: rgba(17, 24, 39, 0.5);
  backdrop-filter: blur(10px);
  border-radius: var(--radius-lg);
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  border: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  position: relative;
}

.project-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 20px 40px -12px rgba(0, 0, 0, 0.5), 0 0 30px rgba(96, 165, 250, 0.08);
  border-color: rgba(96, 165, 250, 0.25);
}

/* Video Preview */
.video-preview {
  position: relative;
  width: 100%;
  aspect-ratio: 16/9;
  background: rgba(0, 0, 0, 0.3);
  overflow: hidden;
  cursor: pointer;
}

.loom-iframe {
  width: 100%;
  height: 100%;
  border: none;
}

.thumbnail-container {
  width: 100%;
  height: 100%;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.loom-thumbnail {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.video-preview:hover .loom-thumbnail {
  transform: scale(1.05);
}

.play-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.3);
  transition: all 0.3s ease;
}

.play-icon {
  width: 56px;
  height: 56px;
  background: rgba(96, 165, 250, 0.9);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  box-shadow: 0 4px 20px rgba(96, 165, 250, 0.3);
}

.play-icon svg {
  margin-left: 3px;
}

.video-preview:hover .play-overlay {
  background: rgba(0, 0, 0, 0.15);
}

.video-preview:hover .play-icon {
  transform: scale(1.1);
  box-shadow: 0 4px 30px rgba(96, 165, 250, 0.5);
}

.hidden {
  opacity: 0;
  pointer-events: none;
}

/* No Video Header */
.no-video-header {
  aspect-ratio: 16/9;
  background: linear-gradient(135deg, rgba(96, 165, 250, 0.05) 0%, rgba(129, 140, 248, 0.05) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.no-video-icon {
  color: rgba(96, 165, 250, 0.3);
}

/* Card Body */
.card-body {
  padding: 1.5rem;
  flex-grow: 1;
}

.card-body h3 {
  font-size: 1.2rem;
  color: var(--text-primary);
  margin-bottom: 1rem;
}

.card-description {
  font-size: 0.9rem;
  margin-bottom: 0.5rem;
  color: var(--text-secondary);
  line-height: 1.6;
}

.card-description strong {
  color: var(--text-primary);
  font-weight: 600;
}

.tech-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  margin: 1rem 0;
}

.tech-badge {
  background: rgba(96, 165, 250, 0.08);
  color: var(--accent-color);
  padding: 0.25rem 0.625rem;
  border-radius: 9999px;
  font-size: 0.7rem;
  font-weight: 600;
  border: 1px solid rgba(96, 165, 250, 0.12);
  letter-spacing: 0.02em;
}

.impact-box {
  background: rgba(16, 185, 129, 0.06);
  border: 1px solid rgba(16, 185, 129, 0.12);
  padding: 0.75rem 1rem;
  border-radius: var(--radius-sm);
  margin-top: 1rem;
}

.impact-label {
  display: block;
  font-size: 0.7rem;
  color: #34d399;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  margin-bottom: 0.25rem;
}

.impact-value {
  color: var(--text-primary);
  font-weight: 600;
  font-size: 0.875rem;
}

.card-footer {
  padding: 1rem 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-top: 1px solid var(--border-color);
}

.project-link {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--text-secondary);
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.25s ease;
}

.project-link:hover {
  color: var(--accent-color);
}

.primary-link {
  color: var(--accent-color);
}

.project-link.disabled {
  opacity: 0.4;
  cursor: default;
  pointer-events: none;
  font-size: 0.8rem;
}

@media (max-width: 640px) {
  .projects-grid {
    grid-template-columns: 1fr;
  }
}
</style>
