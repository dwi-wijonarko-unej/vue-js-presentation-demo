<template>
  <div class="slide">
    <h2>19. Ringkasan Materi</h2>
    <div class="summary">
      <div class="summary-sections">
        <div class="section">
          <h3>📚 Reactivity & Data Binding</h3>
          <ul>
            <li>✅ v-model untuk two-way binding</li>
            <li>✅ Data reaktif otomatis terupdate</li>
          </ul>
        </div>

        <div class="section">
          <h3>🔢 Computed Properties</h3>
          <ul>
            <li>✅ Menghitung nilai secara otomatis</li>
            <li>✅ Hasil dicaching untuk performa</li>
            <li>✅ Tergantung pada data reaktif</li>
          </ul>
        </div>

        <div class="section">
          <h3>⚡ Methods</h3>
          <ul>
            <li>✅ Fungsi yang dipanggil manual</li>
            <li>✅ Tidak dicaching</li>
            <li>✅ Cocok untuk event handlers</li>
          </ul>
        </div>

        <div class="section">
          <h3>👀 Watchers</h3>
          <ul>
            <li>✅ Memantau perubahan data</li>
            <li>✅ Menjalankan aksi saat data berubah</li>
            <li>✅ Cocok untuk side effects</li>
          </ul>
        </div>

        <div class="section">
          <h3>🎯 Event Handling</h3>
          <ul>
            <li>✅ @click, @mouseover, @keyup</li>
            <li>✅ Modifiers: .enter, .esc, .prevent</li>
            <li>✅ Akses event object dengan $event</li>
          </ul>
        </div>

        <div class="section">
          <h3>🧩 Components</h3>
          <ul>
            <li>✅ Memecah UI menjadi komponen</li>
            <li>✅ Reusable dan maintainable</li>
            <li>✅ Data() harus return object</li>
          </ul>
        </div>

        <div class="section">
          <h3>🎨 Custom Directives</h3>
          <ul>
            <li>✅ Membuat directive sendiri</li>
            <li>✅ Hooks: mounted, updated</li>
            <li>✅ Access elemen dengan el</li>
          </ul>
        </div>

        <div class="section">
          <h3>🖼️ Canvas</h3>
          <ul>
            <li>✅ Akses canvas dengan $refs</li>
            <li>✅ Drawing di mounted() hook</li>
            <li>✅ Context 2D API</li>
          </ul>
        </div>

        <div class="section">
          <h3>✨ Animasi</h3>
          <ul>
            <li>✅ &lt;Transition&gt; component</li>
            <li>✅ CSS classes: enter, leave</li>
            <li>✅ Keyframe animations</li>
          </ul>
        </div>

        <div class="section">
          <h3>💾 Database & API</h3>
          <ul>
            <li>✅ Simulasi dengan setTimeout</li>
            <li>✅ Async/await untuk async operations</li>
            <li>✅ Axios untuk HTTP requests</li>
            <li>✅ Error handling dengan try-catch</li>
          </ul>
        </div>
      </div>

      <div class="conclusion">
        <h3>🎉 Kesimpulan</h3>
        <p>Vue.js menyediakan fitur lengkap untuk membangun aplikasi web interaktif dengan performa tinggi dan developer experience yang excellent.</p>
        <div class="key-points">
          <div class="point">
            <span class="icon">🚀</span>
            <span>Reactivity System</span>
          </div>
          <div class="point">
            <span class="icon">⚡</span>
            <span>Performance Optimized</span>
          </div>
          <div class="point">
            <span class="icon">🎯</span>
            <span>Easy to Learn</span>
          </div>
          <div class="point">
            <span class="icon">🔧</span>
            <span>Rich Ecosystem</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Slide21Ringkasan'
}
</script>

<style scoped>
.slide {
  padding: 2rem;
}
h2 {
  color: #42b983;
  margin-bottom: 2rem;
  text-align: center;
}
.summary {
  background: #f9f9f9;
  padding: 2rem;
  border-radius: 8px;
}
.summary-sections {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
  margin-bottom: 2rem;
}
.section {
  background: white;
  padding: 1.5rem;
  border-radius: 5px;
  border-left: 4px solid #42b983;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}
.section h3 {
  margin: 0 0 1rem 0;
  color: #42b983;
  font-size: 1.1rem;
}
.section ul {
  list-style: none;
  padding: 0;
  margin: 0;
}
.section li {
  padding: 0.5rem 0;
  color: #666;
  font-size: 0.95rem;
}
.conclusion {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 2rem;
  border-radius: 10px;
  text-align: center;
}
.conclusion h3 {
  margin: 0 0 1rem 0;
  font-size: 1.5rem;
}
.conclusion p {
  margin: 0 0 2rem 0;
  font-size: 1.1rem;
  opacity: 0.95;
}
.key-points {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
}
.point {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 1rem;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 8px;
  backdrop-filter: blur(5px);
}
.point .icon {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
}
.point span:last-child {
  font-weight: bold;
  font-size: 0.9rem;
}
</style>
