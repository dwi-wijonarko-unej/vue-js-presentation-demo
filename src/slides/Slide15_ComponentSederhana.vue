<template>
  <div class="slide">
    <h2>13. Component Sederhana dengan State</h2>
    <div class="demo">
      <div class="component-demo">
        <h3>🎯 Demo Component</h3>
        <div class="card">
          <h4>{{ judul }}</h4>
          <p>Ini adalah contoh component sederhana dengan data() yang mengembalikan state.</p>
          <button
            @click="ubahJudul"
            class="btn-change"
          >
            🔄 Ubah Judul
          </button>
        </div>
      </div>

      <div class="info-section">
        <div class="info-box">
          <h4>📋 Struktur Component:</h4>
          <pre><code>export default {
  name: 'Slide15ComponentSederhana',
  data() {
    return {
      judul: 'Judul Awal'
    }
  },
  methods: {
    ubahJudul() {
      const judulBaru = [
        'Judul Awal',
        'Judul Berubah!',
        'Vue.js Mantap!',
        'Component Interaktif',
        'Coding Menyenangkan'
      ];

      const currentIndex = judulBaru.indexOf(this.judul);
      const nextIndex = (currentIndex + 1) % judulBaru.length;
      this.judul = judulBaru[nextIndex];
    }
  }
}</code></pre>
        </div>

        <div class="info-box">
          <h4>💡 Poin Penting:</h4>
          <ul>
            <li>✅ Component harus punya <strong>name</strong> yang unik</li>
            <li>✅ <strong>data()</strong> harus return object, bukan object langsung</li>
            <li>✅ Setiap instance component punya data tersendiri</li>
            <li>✅ <strong>methods</strong> untuk menangani interaksi</li>
            <li>✅ Component bisa diimpor dan digunakan berkali-kali</li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Slide15ComponentSederhana',
  data() {
    return {
      judul: 'Judul Awal'
    }
  },
  methods: {
    ubahJudul() {
      const judulBaru = [
        'Judul Awal',
        'Judul Berubah!',
        'Vue.js Mantap!',
        'Component Interaktif',
        'Coding Menyenangkan'
      ];

      const currentIndex = judulBaru.indexOf(this.judul);
      const nextIndex = (currentIndex + 1) % judulBaru.length;
      this.judul = judulBaru[nextIndex];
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
.component-demo {
  text-align: center;
  margin-bottom: 2rem;
}
.component-demo h3 {
  color: #42b983;
  margin-bottom: 1rem;
}
.card {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  max-width: 400px;
  margin: 0 auto;
}
.card h4 {
  color: #333;
  font-size: 1.5rem;
  margin-bottom: 1rem;
}
.card p {
  color: #666;
  margin-bottom: 1.5rem;
}
.btn-change {
  background: #42b983;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
  font-weight: bold;
}
.btn-change:hover {
  background: #3aa876;
}
.info-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
}
.info-box {
  background: white;
  padding: 1.5rem;
  border-radius: 5px;
  border-left: 4px solid #3498db;
}
.info-box h4 {
  margin-bottom: 1rem;
  color: #3498db;
}
.info-box ul {
  list-style: none;
  padding: 0;
}
.info-box li {
  margin: 0.5rem 0;
  padding: 0.5rem;
  background: #f9f9f9;
  border-radius: 3px;
}
.info-box pre {
  background: #282c34;
  color: #abb2bf;
  padding: 1rem;
  border-radius: 5px;
  overflow-x: auto;
  font-size: 0.85rem;
  margin: 0;
}
</style>
