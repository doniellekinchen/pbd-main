<template>
  <section class="portfolio-container" id="portfolio">
    <div class="portfolio-content">
      <div class="section-header">
        <h2 class="section-title">
          My <span class="highlight">Work</span>
        </h2>
        <p class="section-subtitle">
          A showcase of projects that deliver real results
        </p>
      </div>

      <div class="filter-tabs">
        <button
          v-for="category in categories"
          :key="category.id"
          :class="['filter-btn', { active: activeFilter === category.id }]"
          @click="setActiveFilter(category.id)"
        >
          {{ category.label }}
        </button>
      </div>

      <div class="portfolio-grid">
        <div
          v-for="(project, index) in projects"
          :key="project.id"
          class="project-card"
          :class="[`card-${index + 1}`, { 'hidden': !isProjectVisible(project) }]"
          @mouseenter="handleCardHover"
          @mouseleave="handleCardLeave"
        >
          <div class="project-image">
            <div class="image-placeholder" :style="{ background: project.gradientBg }">
              <div class="placeholder-icon">
                <component :is="project.icon" />
              </div>
              <div class="project-overlay">
                <div class="overlay-content">
                  <button class="view-btn">
                    <span>View Project</span>
                    <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                      <path d="M7 17L17 7M17 7H7M17 7V17" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                    </svg>
                  </button>
                  <button class="live-btn" v-if="project.liveLink">
                    <span>Live Site</span>
                    <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                      <path d="M18 13V19C18 19.5304 17.7893 20.0391 17.4142 20.4142C17.0391 20.7893 16.5304 21 16 21H5C4.46957 21 3.96086 20.7893 3.58579 20.4142C3.21071 20.0391 3 19.5304 3 19V8C3 7.46957 3.21071 6.96086 3.58579 6.58579C3.96086 6.21071 4.46957 6 5 6H11M15 3H21V9M10 14L21 3" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                    </svg>
                  </button>
                </div>
              </div>
            </div>
          </div>

          <div class="project-info">
            <div class="project-category">{{ project.category }}</div>
            <h3 class="project-title">{{ project.title }}</h3>
            <p class="project-description">{{ project.description }}</p>

            <div class="tech-stack" v-if="project.technologies">
              <span
                v-for="tech in project.technologies"
                :key="tech"
                class="tech-tag"
              >
                {{ tech }}
              </span>
            </div>
          </div>
        </div>
      </div>

      <div class="portfolio-cta">
        <h3>Like what you see?</h3>
        <p>Let's create something amazing together</p>
        <button class="cta-button" @click="scrollToContact">
          Start Your Project
          <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M5 12H19M19 12L12 5M19 12L12 19" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
      </div>
    </div>

    <div class="floating-elements">
      <div class="element element-1"></div>
      <div class="element element-2"></div>
      <div class="element element-3"></div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// Icons for different project types
const WebIcon = {
  template: `
    <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <rect x="2" y="3" width="20" height="14" rx="2" ry="2" stroke="currentColor" stroke-width="2"/>
      <line x1="8" y1="21" x2="16" y2="21" stroke="currentColor" stroke-width="2"/>
      <line x1="12" y1="17" x2="12" y2="21" stroke="currentColor" stroke-width="2"/>
    </svg>
  `
}

const AppIcon = {
  template: `
    <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <rect x="5" y="2" width="14" height="20" rx="2" ry="2" stroke="currentColor" stroke-width="2"/>
      <line x1="12" y1="18" x2="12.01" y2="18" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>
  `
}

const DesignIcon = {
  template: `
    <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <circle cx="12" cy="12" r="3" stroke="currentColor" stroke-width="2"/>
      <path d="M12 1V3M12 21V23M4.22 4.22L5.64 5.64M18.36 18.36L19.78 19.78M1 12H3M21 12H23M4.22 19.78L5.64 18.36M18.36 5.64L19.78 4.22" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
    </svg>
  `
}

const VideoIcon = {
  template: `
    <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <polygon points="5 3 19 12 5 21 5 3" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>
  `
}

const activeFilter = ref('all')

const categories = [
  { id: 'all', label: 'All Projects' },
  { id: 'web', label: 'Web Development' },
  { id: 'app', label: 'Apps' },
  { id: 'design', label: 'Logo Design' },
  { id: 'video', label: 'Video Projects' }
]

const projects = ref([
  {
    id: 1,
    title: "E-Commerce Platform",
    description: "Modern online store with payment integration and admin dashboard",
    category: "Web Development",
    type: "web",
    technologies: ["Vue.js", "Node.js", "Stripe", "MongoDB"],
    icon: WebIcon,
    gradientBg: "linear-gradient(135deg, #6B46C1, #A855F7)",
    liveLink: true
  },
  {
    id: 2,
    title: "Task Management App",
    description: "Cross-platform mobile app for team collaboration and productivity",
    category: "Mobile App",
    type: "app",
    technologies: ["React Native", "Firebase", "TypeScript"],
    icon: AppIcon,
    gradientBg: "linear-gradient(135deg, #EC4899, #A855F7)",
    liveLink: false
  },
  {
    id: 3,
    title: "TechStart Logo Suite",
    description: "Complete brand identity for innovative startup including logo variations",
    category: "Brand Design",
    type: "design",
    technologies: ["Illustrator", "Figma", "Brand Strategy"],
    icon: DesignIcon,
    gradientBg: "linear-gradient(135deg, #A855F7, #EC4899)"
  },
  {
    id: 4,
    title: "SaaS Dashboard",
    description: "Analytics dashboard with real-time data visualization and reporting",
    category: "Web Application",
    type: "web",
    technologies: ["React", "D3.js", "Node.js", "PostgreSQL"],
    icon: WebIcon,
    gradientBg: "linear-gradient(135deg, #6B46C1, #EC4899)",
    liveLink: true
  },
  {
    id: 5,
    title: "YouTube Channel Rebrand",
    description: "Complete video series with motion graphics and channel optimization",
    category: "Video Production",
    type: "video",
    technologies: ["After Effects", "Premiere Pro", "YouTube SEO"],
    icon: VideoIcon,
    gradientBg: "linear-gradient(135deg, #EC4899, #6B46C1)"
  },
  {
    id: 6,
    title: "Restaurant Website",
    description: "Responsive website with online ordering and reservation system",
    category: "Web Development",
    type: "web",
    technologies: ["Vue.js", "Express", "Square API", "MySQL"],
    icon: WebIcon,
    gradientBg: "linear-gradient(135deg, #A855F7, #6B46C1)",
    liveLink: true
  },
  {
    id: 7,
    title: "Fitness Tracking App",
    description: "iOS/Android app with workout plans and progress tracking",
    category: "Mobile App",
    type: "app",
    technologies: ["Flutter", "Firebase", "HealthKit"],
    icon: AppIcon,
    gradientBg: "linear-gradient(135deg, #6B46C1, #A855F7)"
  },
  {
    id: 8,
    title: "Creative Agency Rebrand",
    description: "Modern logo design and brand guidelines for creative agency",
    category: "Brand Design",
    type: "design",
    technologies: ["Illustrator", "Photoshop", "Brand Guidelines"],
    icon: DesignIcon,
    gradientBg: "linear-gradient(135deg, #EC4899, #A855F7)"
  }
])

const isProjectVisible = (project) => {
  if (activeFilter.value === 'all') {
    return true
  }
  return project.type === activeFilter.value
}

const setActiveFilter = (filter) => {
  activeFilter.value = filter
}

const handleCardHover = () => {
  // Add any specific hover logic here
}

const handleCardLeave = () => {
  // Add any specific leave logic here
}

const scrollToContact = () => {
  const contactSection = document.getElementById('contact')
  if (contactSection) {
    contactSection.scrollIntoView({ behavior: 'smooth' })
  }
}

onMounted(() => {
  // Intersection Observer for animations
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('animate-in')
      }
    })
  }, { threshold: 0.1 })

  const cards = document.querySelectorAll('.project-card')
  cards.forEach((card) => observer.observe(card))
})
</script>

<style scoped>
.portfolio-container {
  min-height: 100vh;
  padding: 8rem 2rem 4rem;
  position: relative;
  overflow: hidden;
}

.portfolio-content {
  max-width: 1400px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}

.section-header {
  text-align: center;
  margin-bottom: 3rem;
}

.section-title {
  font-size: clamp(3rem, 6vw, 5rem);
  font-weight: 900;
  line-height: 1.1;
  margin-bottom: 1.5rem;
  color: var(--cream);
}

.section-title .highlight {
  background: linear-gradient(135deg, var(--bright-purple), var(--magenta));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.section-subtitle {
  font-size: 1.3rem;
  color: var(--cream);
  opacity: 0.8;
  max-width: 600px;
  margin: 0 auto;
}

.filter-tabs {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 4rem;
  flex-wrap: wrap;
}

.filter-btn {
  padding: 0.8rem 1.5rem;
  border: 2px solid rgba(168, 85, 247, 0.3);
  background: transparent;
  color: var(--cream);
  border-radius: 25px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.filter-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, var(--deep-purple), var(--bright-purple));
  transition: left 0.3s ease;
  z-index: -1;
}

.filter-btn:hover::before,
.filter-btn.active::before {
  left: 0;
}

.filter-btn:hover,
.filter-btn.active {
  border-color: var(--magenta);
  color: var(--cream);
  transform: translateY(-2px);
}

.portfolio-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
  margin-bottom: 6rem;
}

.project-card.hidden {
  display: none;
}

.project-card {
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(168, 85, 247, 0.1);
  border-radius: 20px;
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  transform: translateY(30px);
  opacity: 0;
  backdrop-filter: blur(10px);
}

.project-card.animate-in {
  transform: translateY(0);
  opacity: 1;
}

.project-card:hover {
  transform: translateY(-10px) scale(1.02);
  border-color: var(--magenta);
  box-shadow: 0 25px 50px rgba(236, 72, 153, 0.2);
}

.project-image {
  position: relative;
  height: 250px;
  overflow: hidden;
}

.image-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.placeholder-icon {
  width: 80px;
  height: 80px;
  color: rgba(255, 255, 255, 0.8);
  transition: all 0.3s ease;
}

.placeholder-icon svg {
  width: 100%;
  height: 100%;
}

.project-card:hover .placeholder-icon {
  transform: scale(1.1);
  color: white;
}

.project-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: all 0.3s ease;
}

.project-card:hover .project-overlay {
  opacity: 1;
}

.overlay-content {
  display: flex;
  gap: 1rem;
  flex-direction: column;
  align-items: center;
}

.view-btn,
.live-btn {
  padding: 0.8rem 1.5rem;
  background: linear-gradient(135deg, var(--magenta), var(--bright-purple));
  color: var(--cream);
  border: none;
  border-radius: 25px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.3s ease;
}

.view-btn svg,
.live-btn svg {
  width: 16px;
  height: 16px;
}

.view-btn:hover,
.live-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(236, 72, 153, 0.3);
}

.live-btn {
  background: transparent;
  border: 2px solid var(--cream);
}

.project-info {
  padding: 2rem;
}

.project-category {
  font-size: 0.9rem;
  color: var(--magenta);
  font-weight: 600;
  margin-bottom: 0.5rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.project-title {
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--cream);
  margin-bottom: 1rem;
  line-height: 1.3;
}

.project-description {
  color: var(--cream);
  opacity: 0.8;
  line-height: 1.6;
  margin-bottom: 1.5rem;
}

.tech-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tech-tag {
  padding: 0.3rem 0.8rem;
  background: rgba(168, 85, 247, 0.2);
  color: var(--bright-purple);
  border-radius: 15px;
  font-size: 0.8rem;
  font-weight: 500;
}

.portfolio-cta {
  text-align: center;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(168, 85, 247, 0.1);
  border-radius: 20px;
  padding: 3rem 2rem;
  backdrop-filter: blur(10px);
}

.portfolio-cta h3 {
  font-size: 2rem;
  font-weight: 700;
  color: var(--cream);
  margin-bottom: 1rem;
}

.portfolio-cta p {
  font-size: 1.1rem;
  color: var(--cream);
  opacity: 0.8;
  margin-bottom: 2rem;
}

.cta-button {
  padding: 1rem 2rem;
  background: linear-gradient(135deg, var(--deep-purple), var(--bright-purple));
  color: var(--cream);
  border: none;
  border-radius: 50px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 0.8rem;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.cta-button::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: var(--magenta);
  transition: left 0.3s ease;
  z-index: -1;
}

.cta-button:hover::before {
  left: 0;
}

.cta-button:hover {
  transform: translateY(-3px);
  box-shadow: 0 15px 30px rgba(236, 72, 153, 0.3);
}

.cta-button svg {
  width: 20px;
  height: 20px;
  transition: transform 0.3s ease;
}

.cta-button:hover svg {
  transform: translateX(5px);
}

.floating-elements {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 1;
}

.element {
  position: absolute;
  background: linear-gradient(45deg, var(--deep-purple), var(--bright-purple));
  border-radius: 50%;
  animation: floatSlow 10s ease-in-out infinite;
}

.element-1 {
  width: 100px;
  height: 100px;
  top: 20%;
  left: 5%;
  animation-delay: 0s;
}

.element-2 {
  width: 60px;
  height: 60px;
  bottom: 30%;
  right: 8%;
  background: var(--magenta);
  animation-delay: 5s;
}

.element-3 {
  width: 80px;
  height: 80px;
  top: 70%;
  left: 3%;
  background: linear-gradient(45deg, var(--magenta), var(--bright-purple));
  animation-delay: 8s;
}

@keyframes floatSlow {
  0%, 100% { transform: translateY(0) rotate(0deg); opacity: 0.3; }
  50% { transform: translateY(-40px) rotate(180deg); opacity: 0.6; }
}

/* Responsive Design */
@media (max-width: 768px) {
  .portfolio-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .project-card {
    margin: 0 1rem;
  }

  .filter-tabs {
    gap: 0.5rem;
  }

  .filter-btn {
    padding: 0.6rem 1rem;
    font-size: 0.9rem;
  }

  .overlay-content {
    flex-direction: row;
    gap: 0.8rem;
  }
}
</style>
