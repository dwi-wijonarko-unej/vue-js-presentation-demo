<template>
  <div class="slide">
    <h2>14. Custom Directives</h2>
    <div class="demo">
      <div class="directive-section">
        <h3>🎨 v-color Directive</h3>
        <p>Mengubah warna elemen saat didefinisikan</p>

        <div class="color-demo">
          <div v-color="'red'" class="color-box">
            Merah
          </div>
          <div v-color="'blue'" class="color-box">
            Biru
          </div>
          <div v-color="'green'" class="color-box">
            Hijau
          </div>
          <div v-color="'purple'" class="color-box">
            Ungu
          </div>
        </div>
      </div>

      <div class="directive-section">
        <h3>🎯 v-focus Directive</h3>
        <p>Auto-focus pada input saat component di-mount</p>

        <div class="focus-demo">
          <input
            v-focus
            type="text"
            placeholder="Input ini otomatis ter-fokus"
            class="focus-input"
          />
          <input
            type="text"
            placeholder="Input ini tidak ter-fokus"
            class="focus-input"
          />
        </div>
      </div>
    </div>

    <div class="explanation">
      <p>💡 <strong>Custom Directives:</strong> Vue memungkinkan kita membuat directive sendiri dengan mendefinisikan hooks lifecycle seperti mounted, updated, dll.</p>
      <pre><code>// Definisi Custom Directive
const app = createApp(App)

// v-color directive
app.directive('color', {
  mounted(el, binding) {
    el.style.color = binding.value
    el.style.border = `2px solid ${binding.value}`
  }
})

// v-focus directive
app.directive('focus', {
  mounted(el) {
    el.focus()
  }
})</code></pre>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Slide16CustomDirective',
  directives: {
    color: {
      mounted(el, binding) {
        el.style.color = binding.value
        el.style.border = `3px solid ${binding.value}`
      },
      updated(el, binding) {
        el.style.color = binding.value
        el.style.border = `3px solid ${binding.value}`
      }
    },
    focus: {
      mounted(el) {
        el.focus()
      }
    }
  }
}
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
.directive-section {
  margin-bottom: 2rem;
}
.directive-section h3 {
  color: #42b983;
  margin-bottom: 0.5rem;
}
.directive-section p {
  color: #666;
  margin-bottom: 1rem;
}
.color-demo {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
}
.color-box {
  padding: 1.5rem;
  text-align: center;
  font-weight: bold;
  background: white;
  border-radius: 8px;
  font-size: 1.1rem;
  transition: transform 0.3s;
}
.color-box:hover {
  transform: translateY(-5px);
}
.focus-demo {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
.focus-input {
  padding: 0.75rem;
  font-size: 1rem;
  border: 2px solid #ddd;
  border-radius: 5px;
  transition: border-color 0.3s;
}
.focus-input:focus {
  outline: none;
  border-color: #42b983;
}
.explanation {
  background: #e7f3ff;
  padding: 1rem;
  border-radius: 5px;
  border-left: 4px solid #007bff;
}
.explanation pre {
  margin-top: 0.5rem;
  background: #282c34;
  color: #abb2bf;
  padding: 1rem;
  border-radius: 5px;
  overflow-x: auto;
}
</style>
