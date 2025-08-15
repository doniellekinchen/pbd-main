<template>
  <section class="services-container" id="services">
    <div class="services-content">
      <div class="section-header">
        <h2 class="section-title">
          What I Do <span class="highlight">Best</span>
        </h2>
        <p class="section-subtitle">
          Full-service digital solutions to elevate your business
        </p>
      </div>

      <div class="services-grid">
        <div
          v-for="(service, index) in services"
          :key="index"
          class="service-card"
          :class="`card-${index + 1}`"
          @mouseenter="handleCardHover(index)"
          @mouseleave="handleCardLeave(index)"
        >
          <div class="card-background"></div>
          <div class="card-content">
            <div class="service-icon">
              <component :is="service.icon" />
            </div>
            <h3 class="service-title">{{ service.title }}</h3>
            <p class="service-description">{{ service.description }}</p>
            <ul class="service-features">
              <li v-for="feature in service.features" :key="feature">
                {{ feature }}
              </li>
            </ul>
            <div class="service-cta">
              <span class="cta-text">Learn More</span>
              <div class="cta-arrow">→</div>
            </div>
          </div>
        </div>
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

// Custom icon components (simple SVG representations)
const CodeIcon = {
  template: `
    <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M8 6L2 12L8 18M16 6L22 12L16 18M14 4L10 20" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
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

const ManagementIcon = {
  template: `
    <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <rect x="3" y="4" width="18" height="18" rx="2" ry="2" stroke="currentColor" stroke-width="2"/>
      <line x1="16" y1="2" x2="16" y2="6" stroke="currentColor" stroke-width="2"/>
      <line x1="8" y1="2" x2="8" y2="6" stroke="currentColor" stroke-width="2"/>
      <line x1="3" y1="10" x2="21" y2="10" stroke="currentColor" stroke-width="2"/>
    </svg>
  `
}

const ContentIcon = {
  template: `
    <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M14 2H6C4.9 2 4 2.9 4 4V20C4 21.1 4.9 22 6 22H18C19.1 22 20 21.1 20 20V8L14 2Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <polyline points="14,2 14,8 20,8" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <line x1="16" y1="13" x2="8" y2="13" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
      <line x1="16" y1="17" x2="8" y2="17" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
    </svg>
  `
}

const VideoIcon = {
  template: `
    <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <polygon points="23 7 16 12 23 17 23 7" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <rect x="1" y="5" width="15" height="14" rx="2" ry="2" stroke="currentColor" stroke-width="2"/>
    </svg>
  `
}

const services = ref([
  {
    title: "Web & App Development",
    description: "Custom websites and applications built with modern technologies",
    features: ["Responsive Design", "Performance Optimized", "SEO Ready", "Mobile-First"],
    icon: CodeIcon
  },
  {
    title: "Logo Design",
    description: "Memorable brand identities that make your business stand out",
    features: ["Brand Strategy", "Multiple Concepts", "Vector Files", "Style Guide"],
    icon: DesignIcon
  },
  {
    title: "Project Management",
    description: "Streamlined workflows and efficient project delivery",
    features: ["Agile Methodology", "Timeline Management", "Team Coordination", "Quality Assurance"],
    icon: ManagementIcon
  },
   {
    title: "YouTube Video Editing",
    description: "Professional video editing that keeps viewers engaged",
    features: ["Motion Graphics", "Audio Enhancement", "Thumbnail Design", "YouTube Optimization"],
    icon: VideoIcon
  },
  {
    title: "Content Planning",
    description: "Strategic content that engages your audience and drives results",
    features: ["Content Strategy", "Editorial Calendar", "SEO Optimization", "Brand Voice"],
    icon: ContentIcon
  },
  {
    title: "Business Documentation",
    description: "Comprehensive planning and documentation for strategic success",
    features: ["Business Plans", "Project Documentation", "Technical Specs", "Process Workflows"],
    // icon: DocumentIcon
  }
])

const handleCardHover = (index) => {
  // Add hover effects here if needed
  console.log(`Hovering card ${index}`)
}

const handleCardLeave = (index) => {
  // Remove hover effects here if needed
  console.log(`Left card ${index}`)
}

onMounted(() => {
  // Add any initialization logic here
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('animate-in')
      }
    })
  }, { threshold: 0.2 })

  const cards = document.querySelectorAll('.service-card')
  cards.forEach((card) => observer.observe(card))
})
</script>

<style scoped>
.services-container {
  min-height: 100vh;
  padding: 8rem 2rem 4rem;
  position: relative;
  overflow: hidden;
}

.services-content {
  max-width: 1400px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}

.section-header {
  text-align: center;
  margin-bottom: 4rem;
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

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 1.5rem;
  margin-top: 4rem;
}

.service-card {
  position: relative;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(168, 85, 247, 0.1);
  border-radius: 16px;
  padding: 1.8rem;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  overflow: hidden;
  backdrop-filter: blur(10px);
  transform: translateY(20px);
  opacity: 0;
  height: fit-content;
}

.service-card.animate-in {
  transform: translateY(0);
  opacity: 1;
}

.card-1.animate-in { animation-delay: 0.1s; }
.card-2.animate-in { animation-delay: 0.2s; }
.card-3.animate-in { animation-delay: 0.3s; }
.card-4.animate-in { animation-delay: 0.4s; }
.card-5.animate-in { animation-delay: 0.5s; }
.card-6.animate-in { animation-delay: 0.6s; }

.service-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, var(--deep-purple), var(--bright-purple));
  opacity: 0;
  transition: opacity 0.3s ease;
  border-radius: 20px;
}

.service-card:hover::before {
  opacity: 0.1;
}

.service-card:hover {
  transform: translateY(-10px) scale(1.02);
  border-color: var(--magenta);
  box-shadow: 0 20px 40px rgba(236, 72, 153, 0.2);
}

.card-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, transparent, rgba(168, 85, 247, 0.05));
  border-radius: 20px;
  transition: all 0.3s ease;
}

.card-content {
  position: relative;
  z-index: 2;
}

.service-icon {
  width: 50px;
  height: 50px;
  margin-bottom: 1rem;
  background: linear-gradient(135deg, var(--deep-purple), var(--bright-purple));
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--cream);
  transition: all 0.3s ease;
}

.service-card:hover .service-icon {
  background: linear-gradient(135deg, var(--magenta), var(--bright-purple));
  transform: scale(1.1) rotate(5deg);
}

.service-icon svg {
  width: 24px;
  height: 24px;
}

.service-title {
  font-size: 1.3rem;
  font-weight: 700;
  color: var(--cream);
  margin-bottom: 0.8rem;
  transition: color 0.3s ease;
  line-height: 1.3;
}

.service-card:hover .service-title {
  color: var(--bright-purple);
}

.service-description {
  color: var(--cream);
  opacity: 0.8;
  line-height: 1.5;
  margin-bottom: 1.2rem;
  font-size: 0.95rem;
}

.service-features {
  list-style: none;
  margin-bottom: 1.5rem;
}

.service-features li {
  color: var(--cream);
  opacity: 0.7;
  padding: 0.2rem 0;
  position: relative;
  padding-left: 1.2rem;
  transition: all 0.3s ease;
  font-size: 0.9rem;
}

.service-features li::before {
  content: '→';
  position: absolute;
  left: 0;
  color: var(--magenta);
  font-weight: bold;
  transition: transform 0.3s ease;
}

.service-card:hover .service-features li::before {
  transform: translateX(5px);
}

.service-card:hover .service-features li {
  opacity: 1;
}

.service-cta {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: var(--magenta);
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.cta-arrow {
  transition: transform 0.3s ease;
}

.service-card:hover .service-cta {
  gap: 1rem;
}

.service-card:hover .cta-arrow {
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
  animation: floatSlow 8s ease-in-out infinite;
}

.element-1 {
  width: 120px;
  height: 120px;
  top: 10%;
  left: 5%;
  animation-delay: 0s;
}

.element-2 {
  width: 80px;
  height: 80px;
  bottom: 20%;
  right: 10%;
  background: var(--magenta);
  animation-delay: 3s;
}

.element-3 {
  width: 60px;
  height: 60px;
  top: 60%;
  left: 3%;
  background: linear-gradient(45deg, var(--magenta), var(--bright-purple));
  animation-delay: 6s;
}

@keyframes floatSlow {
  0%, 100% { transform: translateY(0) rotate(0deg); opacity: 0.3; }
  50% { transform: translateY(-30px) rotate(180deg); opacity: 0.6; }
}

/* Responsive Design */
@media (max-width: 768px) {
  .services-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .service-card {
    padding: 2rem;
  }

  .section-title {
    font-size: clamp(2rem, 8vw, 3rem);
  }

  .section-subtitle {
    font-size: 1.1rem;
  }
}

/* Grid variations for asymmetrical layout */
@media (min-width: 1200px) {
  .services-grid {
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    max-width: 1000px;
    margin: 4rem auto 0;
  }
}
</style>
