<template>
  <section class="about-container" id="about">
    <div class="about-content">
      <div class="about-main">
        <div class="about-text">
          <div class="section-header">
            <h2 class="section-title">
              The Woman Behind <br>
              <span class="highlight">The Vision</span>
            </h2>
          </div>

          <div class="story-section">
            <h3 class="story-title">My Philosophy?</h3>
            <p class="philosophy">
              <span class="highlight-text">We all gotta eat!</span>
              We're in a new age where everyone will have a business, but it won't succeed without proper branding and a damn good website. I want to help them give their very best look.
            </p>
          </div>

          <div class="journey-section">
            <h3 class="story-title">The Journey</h3>
            <div class="timeline">
              <div class="timeline-item">
                <div class="timeline-marker"></div>
                <div class="timeline-content">
                  <h4>2020 - "The Strategic Baddie" Era</h4>
                  <p>Started my creative design journey during COVID, creating logos for small brands to make extra cash. Sometimes you gotta hustle!</p>
                </div>
              </div>

              <div class="timeline-item">
                <div class="timeline-marker"></div>
                <div class="timeline-content">
                  <h4>Post-South Korea Teaching</h4>
                  <p>Returned from teaching abroad and dove into tech through a software engineering bootcamp. The logical next step in my creative evolution.</p>
                </div>
              </div>

              <div class="timeline-item">
                <div class="timeline-marker"></div>
                <div class="timeline-content">
                  <h4>Today - Powered By Donielle</h4>
                  <p>Combining 10+ years of experience with my broadcast production background and current MS in Software Engineering studies to help businesses truly succeed.</p>
                </div>
              </div>
            </div>
          </div>

          <div class="personal-section">
            <h3 class="story-title">Beyond The Code</h3>
            <p class="personal-text">
              When I'm not crafting digital solutions, you'll find me crocheting (yes, I make things with my hands AND code!),
              writing my book, or hitting the gym. Born and raised in Atlanta, I bring that Southern hospitality with a
              tech-savvy edge to every project.
            </p>
          </div>

          <div class="credentials">
            <div class="education">
              <h4>Education</h4>
              <p><strong>BA Mass Communications</strong> - Bethune-Cookman University</p>
              <p><strong>MS IT Software Engineering</strong> - UMGC (In Progress)</p>
            </div>

            <div class="fun-facts">
              <h4>Quick Facts</h4>
              <div class="facts-grid">
                <div class="fact-item">
                  <div class="fact-icon">🧶</div>
                  <span>Crocheting Enthusiast</span>
                </div>
                <div class="fact-item">
                  <div class="fact-icon">📚</div>
                  <span>Writing a Book</span>
                </div>
                <div class="fact-item">
                  <div class="fact-icon">💪</div>
                  <span>Gym Regular</span>
                </div>
                <div class="fact-item">
                  <div class="fact-icon">🍑</div>
                  <span>Atlanta Native</span>
                </div>
                <div class="fact-item">
                  <div class="fact-icon">🔍</div>
                  <span>True Crime TikToker</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="about-visual">
          <div class="headshot-container">
            <div class="headshot-frame">
              <div class="headshot-placeholder">
                <div class="initials">D</div>
              </div>
              <div class="frame-decoration">
                <div class="decoration-dot dot-1"></div>
                <div class="decoration-dot dot-2"></div>
                <div class="decoration-dot dot-3"></div>
              </div>
            </div>
            <div class="headshot-info">
              <h3>Donielle</h3>
              <p>Creative Strategist & Developer</p>
            </div>
          </div>

          <div class="stats-container">
            <div class="stat-item" v-for="(stat, index) in stats" :key="index">
              <div class="stat-number">{{ stat.number }}</div>
              <div class="stat-label">{{ stat.label }}</div>
            </div>
          </div>

          <div class="skills-visualization">
            <h4>What I Bring To The Table</h4>
            <div class="skill-bars">
              <div
                v-for="skill in skills"
                :key="skill.name"
                class="skill-item"
              >
                <div class="skill-info">
                  <span class="skill-name">{{ skill.name }}</span>
                  <span class="skill-level">{{ skill.level }}%</span>
                </div>
                <div class="skill-bar">
                  <div
                    class="skill-progress"
                    :style="{ width: skill.level + '%' }"
                  ></div>
                </div>
              </div>
            </div>
          </div>

          <div class="philosophy-visual">
            <div class="quote-card">
              <div class="quote-mark">"</div>
              <p>Everyone deserves to look professional online. Your website should work as hard as you do.</p>
              <div class="quote-author">- Donielle</div>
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

const stats = ref([
  { number: '10+', label: 'Years Experience' },
  { number: '50+', label: 'Projects Completed' },
  { number: '100%', label: 'Client Satisfaction' },
  { number: '24/7', label: 'Hustle Mode' }
])

const skills = ref([
  { name: 'Creative Design', level: 95 },
  { name: 'Web Development', level: 88 },
  { name: 'Brand Strategy', level: 92 },
  { name: 'Video Production', level: 90 },
  { name: 'Project Management', level: 85 },
  { name: 'Business Understanding', level: 93 }
])

onMounted(() => {
  // Animate skill bars
  setTimeout(() => {
    const skillBars = document.querySelectorAll('.skill-progress')
    skillBars.forEach((bar, index) => {
      setTimeout(() => {
        bar.classList.add('animate')
      }, index * 200)
    })
  }, 500)

  // Intersection observer for animations
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('animate-in')
      }
    })
  }, { threshold: 0.1 })

  const elements = document.querySelectorAll('.timeline-item, .stat-item, .quote-card')
  elements.forEach((el) => observer.observe(el))
})
</script>

<style scoped>
.about-container {
  min-height: 100vh;
  padding: 8rem 2rem 4rem;
  position: relative;
  overflow: hidden;
}

.about-content {
  max-width: 1400px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}

.about-main {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 4rem;
  align-items: start;
}

.section-title {
  font-size: clamp(3rem, 6vw, 5rem);
  font-weight: 900;
  line-height: 1.1;
  margin-bottom: 3rem;
  color: var(--cream);
}

.section-title .highlight {
  background: linear-gradient(135deg, var(--bright-purple), var(--magenta));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.story-section {
  margin-bottom: 3rem;
}

.story-title {
  font-size: 1.8rem;
  font-weight: 700;
  color: var(--bright-purple);
  margin-bottom: 1rem;
}

.philosophy {
  font-size: 1.3rem;
  line-height: 1.6;
  color: var(--cream);
  opacity: 0.9;
}

.highlight-text {
  color: var(--magenta);
  font-weight: 700;
  font-size: 1.4rem;
}

.journey-section {
  margin-bottom: 3rem;
}

.timeline {
  margin-top: 2rem;
}

.timeline-item {
  display: flex;
  gap: 1.5rem;
  margin-bottom: 2rem;
  transform: translateX(-30px);
  opacity: 0;
  transition: all 0.6s ease;
}

.timeline-item.animate-in {
  transform: translateX(0);
  opacity: 1;
}

.timeline-marker {
  width: 20px;
  height: 20px;
  background: linear-gradient(135deg, var(--deep-purple), var(--bright-purple));
  border-radius: 50%;
  margin-top: 0.5rem;
  position: relative;
  flex-shrink: 0;
}

.timeline-marker::after {
  content: '';
  position: absolute;
  top: 20px;
  left: 50%;
  transform: translateX(-50%);
  width: 2px;
  height: 40px;
  background: linear-gradient(to bottom, var(--bright-purple), transparent);
}

.timeline-item:last-child .timeline-marker::after {
  display: none;
}

.timeline-content h4 {
  color: var(--cream);
  font-size: 1.2rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.timeline-content p {
  color: var(--cream);
  opacity: 0.8;
  line-height: 1.6;
}

.personal-section {
  margin-bottom: 3rem;
}

.personal-text {
  font-size: 1.1rem;
  line-height: 1.7;
  color: var(--cream);
  opacity: 0.9;
}

.credentials {
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(168, 85, 247, 0.1);
  border-radius: 16px;
  padding: 2rem;
  backdrop-filter: blur(10px);
}

.education {
  margin-bottom: 2rem;
}

.education h4 {
  color: var(--magenta);
  font-size: 1.2rem;
  font-weight: 600;
  margin-bottom: 1rem;
}

.education p {
  color: var(--cream);
  opacity: 0.8;
  margin-bottom: 0.5rem;
}

.education strong {
  color: var(--bright-purple);
}

.fun-facts h4 {
  color: var(--magenta);
  font-size: 1.2rem;
  font-weight: 600;
  margin-bottom: 1.5rem;
}

.about-visual {
  display: flex;
  flex-direction: column;
  gap: 3rem;
}

.headshot-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 1rem;
}

.headshot-frame {
  position: relative;
  width: 200px;
  height: 200px;
  margin-bottom: 1.5rem;
}

.headshot-placeholder {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--deep-purple), var(--bright-purple), var(--magenta));
  display: flex;
  align-items: center;
  justify-content: center;
  border: 4px solid transparent;
  background-clip: padding-box;
  position: relative;
  overflow: hidden;
}

.headshot-placeholder::before {
  content: '';
  position: absolute;
  top: -4px;
  left: -4px;
  right: -4px;
  bottom: -4px;
  background: linear-gradient(45deg, var(--magenta), var(--bright-purple), var(--deep-purple), var(--magenta));
  border-radius: 50%;
  z-index: -1;
  animation: rotateBorder 3s linear infinite;
}

@keyframes rotateBorder {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.initials {
  font-size: 4rem;
  font-weight: 900;
  color: var(--cream);
  text-shadow: 0 0 20px rgba(255, 255, 255, 0.3);
}

.frame-decoration {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
}

.decoration-dot {
  position: absolute;
  width: 12px;
  height: 12px;
  background: var(--magenta);
  border-radius: 50%;
  animation: floatDot 4s ease-in-out infinite;
}

.dot-1 {
  top: 20%;
  right: 10%;
  animation-delay: 0s;
}

.dot-2 {
  bottom: 30%;
  left: 15%;
  background: var(--bright-purple);
  animation-delay: 1.3s;
}

.dot-3 {
  top: 60%;
  right: 20%;
  background: linear-gradient(45deg, var(--magenta), var(--bright-purple));
  animation-delay: 2.6s;
}

@keyframes floatDot {
  0%, 100% { transform: translateY(0) scale(1); }
  50% { transform: translateY(-15px) scale(1.2); }
}

.headshot-info {
  text-align: center;
}

.headshot-info h3 {
  font-size: 1.8rem;
  font-weight: 700;
  color: var(--cream);
  margin-bottom: 0.5rem;
}

.headshot-info p {
  color: var(--bright-purple);
  font-weight: 500;
  font-size: 1.1rem;
}

.stats-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
}

.stat-item {
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(168, 85, 247, 0.1);
  border-radius: 16px;
  padding: 1.5rem;
  text-align: center;
  backdrop-filter: blur(10px);
  transform: translateY(20px);
  opacity: 0;
  transition: all 0.6s ease;
}

.stat-item.animate-in {
  transform: translateY(0);
  opacity: 1;
}

.stat-number {
  font-size: 2.5rem;
  font-weight: 900;
  background: linear-gradient(135deg, var(--bright-purple), var(--magenta));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 0.5rem;
}

.stat-label {
  color: var(--cream);
  opacity: 0.8;
  font-weight: 500;
}

.skills-visualization {
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(168, 85, 247, 0.1);
  border-radius: 16px;
  padding: 2rem;
  backdrop-filter: blur(10px);
}

.skills-visualization h4 {
  color: var(--cream);
  font-size: 1.3rem;
  font-weight: 600;
  margin-bottom: 1.5rem;
  text-align: center;
}

.skill-item {
  margin-bottom: 1.5rem;
}

.skill-info {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.5rem;
}

.skill-name {
  color: var(--cream);
  font-weight: 500;
}

.skill-level {
  color: var(--magenta);
  font-weight: 600;
}

.skill-bar {
  height: 8px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 4px;
  overflow: hidden;
}

.skill-progress {
  height: 100%;
  background: linear-gradient(135deg, var(--deep-purple), var(--bright-purple));
  border-radius: 4px;
  width: 0;
  transition: width 1s ease-out 0.5s;
}

.skill-progress.animate {
  animation: skillGrow 1s ease-out forwards;
}

@keyframes skillGrow {
  from { width: 0; }
}

.quote-card {
  background: linear-gradient(135deg, rgba(107, 70, 193, 0.1), rgba(168, 85, 247, 0.1));
  border: 1px solid var(--magenta);
  border-radius: 20px;
  padding: 2rem;
  text-align: center;
  position: relative;
  backdrop-filter: blur(10px);
  transform: scale(0.9);
  opacity: 0;
  transition: all 0.6s ease;
}

.quote-card.animate-in {
  transform: scale(1);
  opacity: 1;
}

.quote-mark {
  font-size: 4rem;
  color: var(--magenta);
  font-family: serif;
  line-height: 1;
  margin-bottom: 1rem;
}

.quote-card p {
  color: var(--cream);
  font-size: 1.1rem;
  font-style: italic;
  line-height: 1.6;
  margin-bottom: 1rem;
}

.quote-author {
  color: var(--bright-purple);
  font-weight: 600;
}

.fun-facts {
  border-top: 1px solid rgba(168, 85, 247, 0.2);
  padding-top: 2rem;
}

.fun-facts h4 {
  color: var(--magenta);
  font-size: 1.2rem;
  font-weight: 600;
  margin-bottom: 1.5rem;
}

.facts-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 1rem;
}

.fact-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: 1rem;
  border-radius: 12px;
  background: rgba(168, 85, 247, 0.05);
  transition: all 0.3s ease;
}

.fact-item:hover {
  background: rgba(168, 85, 247, 0.1);
  transform: translateY(-2px);
}

.fact-icon {
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
}

.fact-item span {
  color: var(--cream);
  font-size: 0.9rem;
  font-weight: 500;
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
  animation: floatGentle 12s ease-in-out infinite;
}

.element-1 {
  width: 80px;
  height: 80px;
  top: 15%;
  right: 10%;
  animation-delay: 0s;
}

.element-2 {
  width: 60px;
  height: 60px;
  bottom: 25%;
  left: 5%;
  background: var(--magenta);
  animation-delay: 4s;
}

.element-3 {
  width: 100px;
  height: 100px;
  top: 60%;
  right: 5%;
  background: linear-gradient(45deg, var(--magenta), var(--bright-purple));
  animation-delay: 8s;
}

@keyframes floatGentle {
  0%, 100% { transform: translateY(0) rotate(0deg); opacity: 0.4; }
  50% { transform: translateY(-25px) rotate(180deg); opacity: 0.7; }
}

/* Responsive Design */
@media (max-width: 768px) {
  .about-main {
    grid-template-columns: 1fr;
    gap: 3rem;
  }

  .headshot-frame {
    width: 150px;
    height: 150px;
  }

  .initials {
    font-size: 3rem;
  }

  .headshot-info h3 {
    font-size: 1.5rem;
  }

  .headshot-info p {
    font-size: 1rem;
  }

  .stats-container {
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }

  .facts-grid {
    grid-template-columns: 1fr;
    gap: 0.8rem;
  }

  .timeline-item {
    gap: 1rem;
  }

  .section-title {
    font-size: clamp(2rem, 8vw, 3rem);
    margin-bottom: 2rem;
  }

  .philosophy {
    font-size: 1.1rem;
  }

  .highlight-text {
    font-size: 1.2rem;
  }
}
</style>
