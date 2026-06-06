<template>
  <div class="slide">
    <h2>7. Methods untuk Hitung</h2>

    <div class="slide-content">
      <div class="bullet-points">
        <ul>
          <li>Dipakai saat tombol ditekan</li>
          <li>Cocok untuk proses hitung manual</li>
          <li>Tidak caching hasilnya</li>
        </ul>
      </div>

      <div class="code-section">
        <h3>Contoh Sintaks:</h3>
        <pre class="code-block"><code>&lt;template&gt;
  &lt;div&gt;
    &lt;input v-model="panjang" placeholder="Panjang" /&gt;
    &lt;input v-model="lebar" placeholder="Lebar" /&gt;
    &lt;button @click="hitungLuas"&gt;Hitung Luas&lt;/button&gt;
    &lt;p&gt;Luas: { luas }&lt;/p&gt;
  &lt;/div&gt;
&lt;/template&gt;

&lt;script&gt;
export default {
  data() {
    return {
      panjang: 0,
      lebar: 0,
      luas: 0
    }
  },
  methods: {
    hitungLuas() {
      this.luas = this.panjang * this.lebar
    }
  }
}
&lt;/script&gt;</code></pre>
      </div>

      <div class="demo-section">
        <h3>Demo Praktik:</h3>
        <div class="demo-container">
          <div class="input-group">
            <label>Panjang:</label>
            <input
              type="number"
              v-model.number="panjang"
              placeholder="Masukkan panjang"
              class="input-box"
            />
          </div>
          <div class="input-group">
            <label>Lebar:</label>
            <input
              type="number"
              v-model.number="lebar"
              placeholder="Masukkan lebar"
              class="input-box"
            />
          </div>
          <button @click="hitungLuas" class="btn-calculate">Hitung Luas</button>
          <div class="result">
            <p>Hasil Output:</p>
            <p class="output-text">Luas Persegi Panjang = Panjang × Lebar</p>
            <p class="output-value">
              {{ panjang }} × {{ lebar }} =
              <span class="highlight">{{ luas }}</span>
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Slide7MethodsHitung",
  data() {
    return {
      panjang: 0,
      lebar: 0,
      luas: 0,
    };
  },
  methods: {
    hitungLuas() {
      this.luas = this.panjang * this.lebar;
    },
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
.slide-content {
  max-width: 1200px;
  margin: 0 auto;
}
.bullet-points {
  background: #f9f9f9;
  padding: 1.5rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
  border-left: 4px solid #42b983;
}
.bullet-points ul {
  list-style: none;
  padding: 0;
}
.bullet-points li {
  font-size: 1.1rem;
  margin: 0.75rem 0;
  padding: 0.5rem;
  color: #333;
}
.bullet-points li::before {
  content: "✓ ";
  color: #42b983;
  font-weight: bold;
  margin-right: 0.5rem;
}
.code-section {
  background: #f9f9f9;
  padding: 1.5rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
}
.code-section h3 {
  color: #42b983;
  margin-bottom: 1rem;
}
.code-block {
  background: #282c34;
  color: #abb2bf;
  padding: 1.5rem;
  border-radius: 8px;
  overflow-x: auto;
  font-size: 0.95rem;
  line-height: 1.6;
}
.code-block code {
  font-family: "Courier New", monospace;
}
.demo-section {
  background: #f9f9f9;
  padding: 1.5rem;
  border-radius: 8px;
  border-left: 4px solid #42b983;
}
.demo-section h3 {
  color: #42b983;
  margin-bottom: 1rem;
}
.demo-container {
  background: white;
  padding: 1.5rem;
  border-radius: 8px;
  border: 2px solid #ddd;
}
.input-group {
  margin-bottom: 1rem;
}
.input-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: bold;
  color: #333;
}
.input-box {
  width: 100%;
  padding: 0.75rem;
  font-size: 1rem;
  border: 2px solid #42b983;
  border-radius: 5px;
}
.btn-calculate {
  width: 100%;
  background: #42b983;
  color: white;
  border: none;
  padding: 0.75rem;
  font-size: 1rem;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.3s;
  margin-top: 1rem;
}
.btn-calculate:hover {
  background: #3aa876;
}
.result {
  margin-top: 1.5rem;
  padding: 1.5rem;
  background: #f9f9f9;
  border-radius: 5px;
  border: 2px solid #42b983;
}
.result p {
  margin: 0.5rem 0;
}
.result p:first-child {
  margin: 0 0 1rem 0;
  color: #666;
  font-size: 0.9rem;
}
.output-text {
  font-size: 1rem;
  color: #666;
}
.output-value {
  font-size: 1.3rem;
  font-weight: bold;
  color: #333;
}
.highlight {
  color: #42b983;
  font-size: 1.5rem;
}
</style>
