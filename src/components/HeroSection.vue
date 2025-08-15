<template>
  <section class="hero-container" id="home">
    <div class="floating-shapes">
      <div class="shape shape-1"></div>
      <div class="shape shape-2"></div>
      <div class="shape shape-3"></div>
    </div>

    <div class="hero-content">
      <div class="hero-main">
        <div class="hero-text">
          <h1 class="hero-title">
            From <span class="highlight">vision</span><br>
            to launch,<br>
            I build what <span class="highlight">works</span>
          </h1>
          <p class="hero-subtitle">
            Digital solutions that deliver results for growing businesses
          </p>
          <div class="cta-buttons">
            <button class="btn btn-primary" @click="scrollToPortfolio">View My Work</button>
            <button class="btn btn-secondary" @click="scrollToContact">Let's Talk Business</button>
          </div>
        </div>
        <div class="hero-visual">
          <div class="geometric-art">
            <div class="geo-shape geo-1"></div>
            <div class="geo-shape geo-2"></div>
            <div class="geo-shape geo-3"></div>
          </div>
        </div>
      </div>
    </div>

    <div class="scroll-indicator">
      <div class="mouse"></div>
      <span>Scroll to explore</span>
    </div>

    <div class="interaction-hint">
      Hover and move around to see the magic ✨
    </div>
  </section>
</template>

<script setup>
import { onMounted, onUnmounted } from 'vue'

const scrollToPortfolio = () => {
  const portfolioSection = document.getElementById('portfolio')
  if (portfolioSection) {
    portfolioSection.scrollIntoView({ behavior: 'smooth' })
  }
}

const scrollToContact = () => {
  const contactSection = document.getElementById('contact')
  if (contactSection) {
    contactSection.scrollIntoView({ behavior: 'smooth' })
  }
}

let mouseInteractionHandler = null
let scrollHandler = null

onMounted(() => {
  // Interactive geometric shapes
  const geoShapes = document.querySelectorAll('.geo-shape')
  const floatingShapes = document.querySelectorAll('.shape')

  mouseInteractionHandler = (e) => {
    const mouseXPercent = e.clientX / window.innerWidth
    const mouseYPercent = e.clientY / window.innerHeight

    geoShapes.forEach((shape, index) => {
      const speed = 0.5 + (index * 0.2)
      const rotationSpeed = 10 + (index * 5)

      shape.style.transform += ` translate(${mouseXPercent * speed * 20}px, ${mouseYPercent * speed * 20}px) rotate(${mouseXPercent * rotationSpeed}deg)`
    })

    floatingShapes.forEach((shape, index) => {
      const speed = 0.3 + (index * 0.1)
      shape.style.transform += ` translate(${mouseXPercent * speed * 15}px, ${mouseYPercent * speed * 15}px)`
    })
  }

  // Parallax scrolling effect
  scrollHandler = () => {
    const scrolled = window.pageYOffset
    const parallax = scrolled * 0.5

    const heroVisual = document.querySelector('.hero-visual')
    if (heroVisual) {
      heroVisual.style.transform = `translateY(${parallax}px)`
    }

    // Add subtle rotation to shapes on scroll
    geoShapes.forEach((shape, index) => {
      const rotationSpeed = 0.5 + (index * 0.2)
      shape.style.transform += ` rotate(${scrolled * rotationSpeed}deg)`
    })
  }

  document.addEventListener('mousemove', mouseInteractionHandler)
  window.addEventListener('scroll', scrollHandler)

  // Click ripple effect
  document.addEventListener('click', (e) => {
    const ripple = document.createElement('div')
    ripple.style.position = 'fixed'
    ripple.style.left = e.clientX - 25 + 'px'
    ripple.style.top = e.clientY - 25 + 'px'
    ripple.style.width = '50px'
    ripple.style.height = '50px'
    ripple.style.borderRadius = '50%'
    ripple.style.background = 'rgba(168, 85, 247, 0.3)'
    ripple.style.transform = 'scale(0)'
    ripple.style.animation = 'rippleExpand 0.6s ease-out forwards'
    ripple.style.pointerEvents = 'none'
    ripple.style.zIndex = '10000'

    document.body.appendChild(ripple)

    setTimeout(() => {
      document.body.removeChild(ripple)
    }, 600)
  })
})

onUnmounted(() => {
  if (mouseInteractionHandler) {
    document.removeEventListener('mousemove', mouseInteractionHandler)
  }
  if (scrollHandler) {
    window.removeEventListener('scroll', scrollHandler)
  }
})
</script>

<style scoped>
.hero-container {
  min-height: 100vh;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.floating-shapes {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
}

.shape {
  position: absolute;
  background: linear-gradient(45deg, var(--deep-purple), var(--bright-purple));
  animation: float 6s ease-in-out infinite;
}

.shape-1 {
  width: 100px;
  height: 100px;
  top: 15%;
  right: 25%;
  border-radius: 50%;
  animation-delay: 0s;
}

.shape-2 {
  width: 60px;
  height: 60px;
  top: 60%;
  right: 15%;
  transform: rotate(45deg);
  animation-delay: 2s;
}

.shape-3 {
  width: 80px;
  height: 80px;
  bottom: 20%;
  right: 35%;
  border-radius: 30%;
  background: linear-gradient(45deg, var(--magenta), var(--bright-purple));
  animation-delay: 4s;
}

@keyframes float {
  0%, 100% { transform: translateY(0px) rotate(0deg); }
  50% { transform: translateY(-20px) rotate(10deg); }
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 1200px;
  width: 100%;
  padding: 0 2rem;
}

.hero-main {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  min-height: 80vh;
}

.hero-text {
  position: relative;
}

.hero-title {
  font-size: clamp(3rem, 8vw, 6rem);
  font-weight: 900;
  line-height: 0.9;
  margin-bottom: 2rem;
  position: relative;
}

.hero-title .highlight {
  background: linear-gradient(135deg, var(--bright-purple), var(--magenta));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  position: relative;
}

.hero-title .highlight::after {
  content: '';
  position: absolute;
  bottom: -10px;
  left: 0;
  width: 100%;
  height: 4px;
  background: var(--magenta);
  transform: scaleX(0);
  transform-origin: left;
  animation: underlineGrow 2s ease-out 0.5s forwards;
}

@keyframes underlineGrow {
  to { transform: scaleX(1); }
}

.hero-subtitle {
  font-size: 1.5rem;
  font-weight: 400;
  color: var(--cream);
  opacity: 0.8;
  margin-bottom: 3rem;
  transform: translateY(30px);
  opacity: 0;
  animation: slideUp 1s ease-out 0.8s forwards;
}

@keyframes slideUp {
  to {
    transform: translateY(0);
    opacity: 0.8;
  }
}

.cta-buttons {
  display: flex;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.btn {
  padding: 1rem 2rem;
  border: none;
  border-radius: 0;
  font-family: inherit;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  transform: translateY(30px);
  opacity: 0;
}

.btn-primary {
  background: linear-gradient(135deg, var(--deep-purple), var(--bright-purple));
  color: var(--cream);
  animation: slideUp 1s ease-out 1.2s forwards;
}

.btn-secondary {
  background: transparent;
  color: var(--cream);
  border: 2px solid var(--magenta);
  animation: slideUp 1s ease-out 1.4s forwards;
}

.btn::before {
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

.btn:hover::before {
  left: 0;
}

.btn:hover {
  color: var(--cream);
  transform: translateY(-2px);
  box-shadow: 0 10px 30px rgba(236, 72, 153, 0.3);
}

.hero-visual {
  position: relative;
  height: 600px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.geometric-art {
  position: relative;
  width: 100%;
  height: 100%;
}

.geo-shape {
  position: absolute;
  background: linear-gradient(45deg, var(--deep-purple), var(--bright-purple));
  transition: all 0.3s ease;
}

.geo-1 {
  width: 200px;
  height: 200px;
  top: 10%;
  right: 20%;
  border-radius: 50%;
  animation: pulse 3s ease-in-out infinite;
}

.geo-2 {
  width: 150px;
  height: 150px;
  bottom: 20%;
  left: 10%;
  transform: rotate(45deg);
  background: var(--magenta);
  animation: rotate 8s linear infinite;
}

.geo-3 {
  width: 100px;
  height: 300px;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) skew(20deg);
  background: linear-gradient(135deg, var(--bright-purple), var(--magenta));
  animation: skew 4s ease-in-out infinite alternate;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 0.7; }
  50% { transform: scale(1.1); opacity: 1; }
}

@keyframes rotate {
  from { transform: rotate(45deg); }
  to { transform: rotate(405deg); }
}

@keyframes skew {
  0% { transform: translate(-50%, -50%) skew(20deg); }
  100% { transform: translate(-50%, -50%) skew(-10deg); }
}

.scroll-indicator {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  color: var(--cream);
  opacity: 0.7;
  animation: bounce 2s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateX(-50%) translateY(0); }
  50% { transform: translateX(-50%) translateY(-10px); }
}

.mouse {
  width: 30px;
  height: 50px;
  border: 2px solid var(--magenta);
  border-radius: 15px;
  position: relative;
}

.mouse::before {
  content: '';
  position: absolute;
  top: 8px;
  left: 50%;
  transform: translateX(-50%);
  width: 3px;
  height: 10px;
  background: var(--magenta);
  border-radius: 2px;
  animation: mouseScroll 2s ease-in-out infinite;
}

@keyframes mouseScroll {
  0% { opacity: 1; transform: translateX(-50%) translateY(0); }
  100% { opacity: 0; transform: translateX(-50%) translateY(15px); }
}

.interaction-hint {
  position: absolute;
  bottom: 1rem;
  right: 2rem;
  color: var(--magenta);
  font-size: 0.9rem;
  opacity: 0.6;
  font-style: italic;
}

/* Responsive Design */
@media (max-width: 768px) {
  .hero-main {
    grid-template-columns: 1fr;
    gap: 2rem;
    text-align: center;
  }

  .hero-title {
    font-size: clamp(2rem, 10vw, 4rem);
  }

  .hero-subtitle {
    font-size: 1.2rem;
  }

  .cta-buttons {
    justify-content: center;
  }

  .hero-visual {
    height: 400px;
  }
}
</style>

<style>
@keyframes rippleExpand {
  to {
    transform: scale(4);
    opacity: 0;
  }
}
</style>
