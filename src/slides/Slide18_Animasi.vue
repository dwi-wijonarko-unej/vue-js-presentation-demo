<template>
  <div class="slide">
    <h2>16. Animasi dengan Transition</h2>
    <div class="demo">
      <div class="animation-controls">
        <button @click="show = !show" class="btn-toggle">
          {{ show ? "🙈 Sembunyikan" : "👀 Tampilkan" }}
        </button>
      </div>

      <div class="animation-demo">
        <Transition name="bounce">
          <div v-if="show" class="animated-box">
            <h3>🎉 Box Animasi!</h3>
            <p>Box ini muncul dengan animasi bounce</p>
          </div>
        </Transition>
      </div>

      <div class="animation-types">
        <h4>📋 Jenis Animasi:</h4>
        <div class="type-grid">
          <div class="type-item">
            <span class="badge bounce">Bounce</span>
            <p>Animasi membal</p>
          </div>
          <div class="type-item">
            <span class="badge fade">Fade</span>
            <p>Animasi fade in/out</p>
          </div>
          <div class="type-item">
            <span class="badge slide">Slide</span>
            <p>Animasi geser</p>
          </div>
          <div class="type-item">
            <span class="badge zoom">Zoom</span>
            <p>Animasi perbesar</p>
          </div>
        </div>
      </div>
    </div>

    <div class="explanation">
      <p>
        💡 <strong>Vue Transition:</strong> Component
        <code>&lt;Transition&gt;</code> menyediakan hooks untuk animasi masuk
        dan keluar.
      </p>
      <pre><code>// Template
&lt;Transition name="bounce"&gt;
  &lt;div v-if="show" class="animated-box"&gt;
    Konten yang di-animasi
  &lt;/div&gt;
&lt;/Transition&gt;

// CSS
.bounce-enter-active,
.bounce-leave-active {
  animation: bounce-in 0.5s;
}

.bounce-enter-from,
.bounce-leave-to {
  opacity: 0;
}

@keyframes bounce-in {
  0% {
    transform: scale(0);
  }
  50% {
    transform: scale(1.2);
  }
  100% {
    transform: scale(1);
  }
}</code></pre>
    </div>
  </div>
</template>

<script>
export default {
  name: "Slide18Animasi",
  data() {
    return {
      show: true,
    };
  },
};
</script>

<style scoped>
.slide {
  padding: 2rem;
}
h2 {
  color: #42b983;
  margin-bottom: 1.5rem;
}
.demo {
  background: #f9f9f9;
  padding: 1.5rem;
  border-radius: 8px;
  margin-bottom: 1rem;
}
.animation-controls {
  display: flex;
  justify-content: center;
  margin-bottom: 2rem;
}
.btn-toggle {
  background: #42b983;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.3s;
}
.btn-toggle:hover {
  background: #3aa876;
}
.animation-demo {
  display: flex;
  justify-content: center;
  min-height: 200px;
  align-items: center;
}
.animated-box {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 2rem;
  border-radius: 10px;
  text-align: center;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
}
.animated-box h3 {
  margin: 0 0 0.5rem 0;
  font-size: 1.5rem;
}
.animated-box p {
  margin: 0;
  opacity: 0.9;
}
.animation-types {
  margin-top: 2rem;
  padding: 1.5rem;
  background: white;
  border-radius: 5px;
  border: 2px solid #ddd;
}
.animation-types h4 {
  margin-bottom: 1rem;
  color: #42b983;
  text-align: center;
}
.type-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
}
.type-item {
  text-align: center;
  padding: 1rem;
  background: #f9f9f9;
  border-radius: 5px;
}
.badge {
  display: inline-block;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-weight: bold;
  margin-bottom: 0.5rem;
}
.badge.bounce {
  background: #e74c3c;
  color: white;
}
.badge.fade {
  background: #3498db;
  color: white;
}
.badge.slide {
  background: #2ecc71;
  color: white;
}
.badge.zoom {
  background: #f39c12;
  color: white;
}
.type-item p {
  margin: 0;
  color: #666;
  font-size: 0.9rem;
}

/* Bounce Animation */
.bounce-enter-active,
.bounce-leave-active {
  animation: bounce-in 0.5s;
}

.bounce-enter-from,
.bounce-leave-to {
  opacity: 0;
}

@keyframes bounce-in {
  0% {
    transform: scale(0);
  }
  50% {
    transform: scale(1.2);
  }
  100% {
    transform: scale(1);
  }
}
</style>
