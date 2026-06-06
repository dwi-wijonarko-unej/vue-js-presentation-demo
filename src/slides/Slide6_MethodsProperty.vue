<template>
  <div class="slide">
    <h2>6. Methods Property</h2>

    <div class="slide-content">
      <div class="bullet-points">
        <ul>
          <li>Fungsi yang dipanggil saat dibutuhkan</li>
          <li>Cocok untuk aksi tombol dan proses manual</li>
          <li>Selalu dijalankan saat dipanggil</li>
        </ul>
      </div>

      <div class="code-section">
        <h3>Contoh Sintaks:</h3>
        <pre class="code-block"><code>&lt;template&gt;
  &lt;div&gt;
    &lt;button @click="sayHello"&gt;Klik Saya&lt;/button&gt;
    &lt;p&gt;{{ message }}&lt;/p&gt;
  &lt;/div&gt;
&lt;/template&gt;

&lt;script&gt;
export default {
  data() {
    return {
      message: ''
    }
  },
  methods: {
    sayHello() {
      this.message = 'Halo! Selamat datang di Vue.js'
    }
  }
}
&lt;/script&gt;</code></pre>
      </div>

      <div class="demo-section">
        <h3>Demo Praktik:</h3>
        <div class="demo-container">
          <button @click="sayHello" class="btn-primary">Klik Saya</button>
          <div class="result">
            <p>Hasil Output:</p>
            <h3 class="output-display">{{ message }}</h3>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Slide6MethodsProperty",
  data() {
    return {
      message: "Belum ada tombol ditekan",
    };
  },
  methods: {
    sayHello() {
      this.message = "Halo! Selamat datang di Vue.js";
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
  text-align: center;
}
.btn-primary {
  background: #42b983;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.3s;
  margin-bottom: 1.5rem;
}
.btn-primary:hover {
  background: #3aa876;
}
.result {
  text-align: center;
  padding: 1rem;
  background: #f9f9f9;
  border-radius: 5px;
}
.result p {
  margin: 0 0 0.5rem 0;
  color: #666;
  font-size: 0.9rem;
}
.output-display {
  color: #42b983;
  margin: 0;
  font-size: 1.5rem;
  font-weight: bold;
}
</style>
