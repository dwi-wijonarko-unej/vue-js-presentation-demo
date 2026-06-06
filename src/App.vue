<template>
  <div id="app">
    <div class="presentation-container">
      <!-- Slide Counter -->
      <div class="slide-counter">
        Slide {{ currentSlide + 1 }} dari {{ totalSlides }}
      </div>

      <!-- Dynamic Component for Slides -->
      <div class="slide-content">
        <component :is="currentSlideComponent" />
      </div>

      <!-- Navigation Buttons -->
      <div class="navigation">
        <button
          @click="prevSlide"
          class="nav-btn prev-btn"
          :disabled="currentSlide === 0"
        >
          ←
        </button>

        <div class="slide-indicators">
          <div
            v-for="(slide, index) in slides"
            :key="index"
            :class="['indicator', { active: currentSlide === index }]"
            @click="goToSlide(index)"
          >
            {{ index + 1 }}
          </div>
        </div>

        <button
          @click="nextSlide"
          class="nav-btn next-btn"
          :disabled="currentSlide === totalSlides - 1"
        >
          →
        </button>
      </div>

      <!-- Keyboard Shortcuts Info -->
      <div class="shortcuts-info">
        <p>
          ⌨️ Gunakan tombol <kbd>←</kbd> dan <kbd>→</kbd> untuk navigasi
          keyboard
        </p>
      </div>
    </div>
  </div>
</template>

<script>
import Slide01Judul from "./slides/Slide01_Judul.vue";
import Slide02Tujuan from "./slides/Slide02_Tujuan.vue";
import Slide03GambaranUmum from "./slides/Slide03_GambaranUmum.vue";
import Slide4ComputedProperty from "./slides/Slide4_ComputedProperty.vue";
import Slide5ComputedNilai from "./slides/Slide5_ComputedNilai.vue";
import Slide6MethodsProperty from "./slides/Slide6_MethodsProperty.vue";
import Slide7MethodsHitung from "./slides/Slide7_MethodsHitung.vue";
import Slide8ComputedVsMethods from "./slides/Slide8_ComputedVsMethods.vue";
import Slide9Watcher from "./slides/Slide9_Watcher.vue";
import Slide10WatcherPencarian from "./slides/Slide10_WatcherPencarian.vue";
import Slide11FormatTeks from "./slides/Slide11_FormatTeks.vue";
import Slide12EventHandling from "./slides/Slide12_EventHandling.vue";
import Slide13EventKeyboard from "./slides/Slide13_EventKeyboard.vue";
import Slide14ParentComponent from "./slides/Slide14_ParentComponent.vue";
import Slide15ComponentSederhana from "./slides/Slide15_ComponentSederhana.vue";
import Slide16CustomDirective from "./slides/Slide16_CustomDirective.vue";
import Slide17Canvas from "./slides/Slide17_Canvas.vue";
import Slide18Animasi from "./slides/Slide18_Animasi.vue";
import Slide19SimulasiDatabase from "./slides/Slide19_SimulasiDatabase.vue";
import Slide20Axios from "./slides/Slide20_Axios.vue";
import Slide21Ringkasan from "./slides/Slide21_Ringkasan.vue";

export default {
  name: "App",
  components: {
    Slide01Judul,
    Slide02Tujuan,
    Slide03GambaranUmum,
    Slide4ComputedProperty,
    Slide5ComputedNilai,
    Slide6MethodsProperty,
    Slide7MethodsHitung,
    Slide8ComputedVsMethods,
    Slide9Watcher,
    Slide10WatcherPencarian,
    Slide11FormatTeks,
    Slide12EventHandling,
    Slide13EventKeyboard,
    Slide14ParentComponent,
    Slide15ComponentSederhana,
    Slide16CustomDirective,
    Slide17Canvas,
    Slide18Animasi,
    Slide19SimulasiDatabase,
    Slide20Axios,
    Slide21Ringkasan,
  },
  data() {
    return {
      currentSlide: 0,
      slides: [
        "Slide01Judul",
        "Slide02Tujuan",
        "Slide03GambaranUmum",
        "Slide4ComputedProperty",
        "Slide5ComputedNilai",
        "Slide6MethodsProperty",
        "Slide7MethodsHitung",
        "Slide8ComputedVsMethods",
        "Slide9Watcher",
        "Slide10WatcherPencarian",
        "Slide11FormatTeks",
        "Slide12EventHandling",
        "Slide13EventKeyboard",
        "Slide14ParentComponent",
        "Slide15ComponentSederhana",
        "Slide16CustomDirective",
        "Slide17Canvas",
        "Slide18Animasi",
        "Slide19SimulasiDatabase",
        "Slide20Axios",
        "Slide21Ringkasan",
      ],
    };
  },
  computed: {
    totalSlides() {
      return this.slides.length;
    },
    currentSlideComponent() {
      return this.slides[this.currentSlide];
    },
  },
  methods: {
    nextSlide() {
      if (this.currentSlide < this.totalSlides - 1) {
        this.currentSlide++;
      }
    },
    prevSlide() {
      if (this.currentSlide > 0) {
        this.currentSlide--;
      }
    },
    goToSlide(index) {
      this.currentSlide = index;
    },
    handleKeydown(event) {
      // Check if user is typing in an input field, textarea, or other editable element
      const activeElement = event.target;
      const isInputFocused =
        activeElement.tagName === "INPUT" ||
        activeElement.tagName === "TEXTAREA" ||
        activeElement.isContentEditable ||
        activeElement.getAttribute("contenteditable") === "true";

      // Don't handle navigation if user is typing in an input field
      if (isInputFocused) {
        return;
      }

      if (event.key === "ArrowRight" || event.key === " ") {
        event.preventDefault();
        this.nextSlide();
      } else if (event.key === "ArrowLeft") {
        event.preventDefault();
        this.prevSlide();
      }
    },
  },
  mounted() {
    // Add keyboard event listener
    window.addEventListener("keydown", this.handleKeydown);
  },
  beforeUnmount() {
    // Remove keyboard event listener
    window.removeEventListener("keydown", this.handleKeydown);
  },
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
}

.presentation-container {
  background: white;
  border-radius: 15px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  max-width: 1200px;
  width: 100%;
  max-height: 90vh;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.slide-counter {
  background: #42b983;
  color: white;
  padding: 1rem;
  text-align: center;
  font-weight: bold;
  font-size: 1.1rem;
}

.slide-content {
  flex: 1;
  overflow-y: auto;
  padding: 0;
  max-height: calc(90vh - 120px);
}

.navigation {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.5rem;
  background: #f8f9fa;
  border-top: 2px solid #e9ecef;
  gap: 1rem;
}

.nav-btn {
  background: #42b983;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  transition: all 0.3s;
  white-space: nowrap;
}

.nav-btn:hover:not(:disabled) {
  background: #3aa876;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(66, 185, 131, 0.3);
}

.nav-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

.slide-indicators {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
  justify-content: center;
  flex: 1;
}

.indicator {
  width: 35px;
  height: 35px;
  border-radius: 50%;
  background: #e9ecef;
  color: #666;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-weight: bold;
  font-size: 0.9rem;
  transition: all 0.3s;
}

.indicator:hover {
  background: #dee2e6;
  transform: scale(1.1);
}

.indicator.active {
  background: #42b983;
  color: white;
  transform: scale(1.15);
}

.shortcuts-info {
  background: #e9ecef;
  padding: 0.75rem;
  text-align: center;
  font-size: 0.85rem;
  color: #666;
}

.shortcuts-info kbd {
  background: white;
  padding: 0.2rem 0.5rem;
  border-radius: 3px;
  border: 1px solid #ccc;
  font-family: monospace;
  margin: 0 0.2rem;
}

/* Responsive */
@media (max-width: 768px) {
  .navigation {
    flex-direction: column;
    gap: 1rem;
  }

  .slide-indicators {
    order: -1;
    margin-bottom: 0.5rem;
  }

  .indicator {
    width: 30px;
    height: 30px;
    font-size: 0.8rem;
  }

  .nav-btn {
    width: 100%;
    padding: 0.75rem;
  }
}

/* Scrollbar styling */
.slide-content::-webkit-scrollbar {
  width: 10px;
}

.slide-content::-webkit-scrollbar-track {
  background: #f1f1f1;
}

.slide-content::-webkit-scrollbar-thumb {
  background: #42b983;
  border-radius: 5px;
}

.slide-content::-webkit-scrollbar-thumb:hover {
  background: #3aa876;
}
</style>
