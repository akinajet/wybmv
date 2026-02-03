<script setup lang="ts">
import { ref } from 'vue'
import confetti from 'canvas-confetti'

const noButtonStyle = ref({
  position: 'relative' as const,
  top: '0px',
  left: '0px',
  transition: 'all 0.3s ease'
})

const yesPressed = ref(false)

const moveNoButton = () => {
  const x = Math.random() * 200 - 100 // -100 to 100
  const y = Math.random() * 200 - 100 // -100 to 100
  noButtonStyle.value = {
    ...noButtonStyle.value,
    transform: `translate(${x}px, ${y}px)`
  }

  const audio = new Audio('/Recording.m4a')
  audio.play().catch(e => console.error('Audio play failed', e))
}

const handleYesClick = () => {
  yesPressed.value = true
  confetti({
    particleCount: 150,
    spread: 70,
    origin: { y: 0.6 },
    colors: ['#ff6b6b', '#feca57', '#ff9ff3', '#54a0ff', '#5f27cd']
  })
  const audio = new Audio('/yes-mess.m4a')
  audio.play().catch(e => console.error('Audio play failed', e))
}
</script>

<template>
  <div class="container">
    <div class="floating-hearts">
      <div v-for="n in 15" :key="n" class="heart">💖</div>
    </div>

    <div class="content">
      <h1 class="headline">Hey Akinyemi’s Baby 💖</h1>

      <div v-if="!yesPressed">
        <h2 class="subheading">You go like be my Valentine?</h2>
        <p class="message">
          You make my world brighter.
          I can’t imagine a day without your smile.
          Will you make me the happiest person and be my Valentine?
        </p>

        <div class="buttons">
          <button class="btn yes-btn" @click="handleYesClick">Yes 💘</button>
          <button class="btn no-btn" :style="noButtonStyle" @mouseover="moveNoButton" @click="moveNoButton">
            No 🙈
          </button>
        </div>

        <p class="microcopy">Correct choice 😌</p>
      </div>

      <div v-else class="celebration">
        <h2 class="celebration-text">I don know say nah yes you go talk, you no get choice 😍</h2>
        <div class="image-placeholder" style="font-size: 5rem; margin-top: 2rem;">
          🥰💏🌹
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Pacifico&family=Quicksand:wght@400;600;700&display=swap');

.container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #fce4ec 0%, #f8bbd0 100%);
  font-family: 'Quicksand', sans-serif;
  overflow: hidden;
  position: relative;
  text-align: center;
  padding: 20px;
}

.floating-hearts {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 0;
}

.heart {
  position: absolute;
  top: -10vh;
  font-size: 2rem;
  animation: float 10s linear infinite;
  opacity: 0.7;
}

.heart:nth-child(2n) {
  left: 10%;
  animation-duration: 12s;
  animation-delay: 1s;
}

.heart:nth-child(3n) {
  left: 30%;
  animation-duration: 8s;
  animation-delay: 2s;
}

.heart:nth-child(4n) {
  left: 50%;
  animation-duration: 15s;
  animation-delay: 0.5s;
}

.heart:nth-child(5n) {
  left: 70%;
  animation-duration: 11s;
  animation-delay: 3s;
}

.heart:nth-child(6n) {
  left: 90%;
  animation-duration: 9s;
  animation-delay: 1.5s;
}

@keyframes float {
  0% {
    transform: translateY(110vh) rotate(0deg);
    opacity: 1;
  }

  100% {
    transform: translateY(-10vh) rotate(360deg);
    opacity: 0;
  }
}

.content {
  background: rgba(255, 255, 255, 0.85);
  padding: 3rem;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(255, 105, 180, 0.2);
  backdrop-filter: blur(5px);
  z-index: 1;
  max-width: 600px;
  width: 100%;
  border: 2px solid #fff;
}

.headline {
  font-family: 'Pacifico', cursive;
  color: #e91e63;
  font-size: 3rem;
  margin-bottom: 0.5rem;
  text-shadow: 2px 2px 0px rgba(233, 30, 99, 0.1);
}

.subheading {
  color: #880e4f;
  font-size: 1.8rem;
  margin-bottom: 1.5rem;
  font-weight: 700;
}

.message {
  color: #4a4a4a;
  font-size: 1.2rem;
  line-height: 1.6;
  margin-bottom: 2.5rem;
}

.buttons {
  display: flex;
  justify-content: center;
  gap: 2rem;
  margin-bottom: 1rem;
  position: relative;
  /* For absolute positioning of No button if needed, though transform works well */
}

.btn {
  padding: 12px 30px;
  font-size: 1.2rem;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  font-weight: 600;
  transition: transform 0.2s, box-shadow 0.2s;
  font-family: 'Quicksand', sans-serif;
}

.btn:active {
  transform: scale(0.95);
}

.yes-btn {
  background: #ff4081;
  color: white;
  box-shadow: 0 4px 15px rgba(255, 64, 129, 0.4);
}

.yes-btn:hover {
  background: #f50057;
  transform: scale(1.05);
  box-shadow: 0 6px 20px rgba(255, 64, 129, 0.6);
}

.no-btn {
  background: #e0e0e0;
  color: #333;
}

.no-btn:hover {
  background: #d5d5d5;
}

.microcopy {
  font-size: 0.9rem;
  color: #888;
  margin-top: 1rem;
  font-style: italic;
}

.celebration-text {
  color: #e91e63;
  font-size: 2rem;
  margin-bottom: 1rem;
}

.celebration-sub {
  color: #880e4f;
  font-size: 1.5rem;
}

@media (max-width: 600px) {
  .headline {
    font-size: 2.2rem;
  }

  .content {
    padding: 2rem 1.5rem;
  }

  .buttons {
    flex-direction: column;
    gap: 1rem;
    position: relative;
    height: 120px;
    /* Space for buttons to move around */
  }

  .no-btn {
    position: absolute;
    /* easier to dodge on mobile if intended, but let's stick to transform for now */
    bottom: 0;
  }
}
</style>
