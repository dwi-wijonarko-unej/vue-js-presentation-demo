<template>
  <div class="slide">
    <h2>5. Contoh Computed - Nilai Akademik</h2>

    <div class="slide-content">
      <div class="bullet-points">
        <ul>
          <li>Total nilai</li>
          <li>Status lulus</li>
          <li>Total harga</li>
        </ul>
      </div>

      <div class="code-section">
        <h3>Contoh Sintaks:</h3>
        <pre class="code-block"><code>&lt;template&gt;
  &lt;div&gt;
    &lt;p&gt;Nilai Tugas: {{ tugas }}&lt;/p&gt;
    &lt;p&gt;Nilai Kuis: {{ kuis }}&lt;/p&gt;
    &lt;p&gt;Nilai Ujian: {{ ujian }}&lt;/p&gt;
    &lt;p&gt;Total Nilai: {{ totalNilai }}&lt;/p&gt;
    &lt;p&gt;Status: {{ statusLulus }}&lt;/p&gt;
  &lt;/div&gt;
&lt;/template&gt;

&lt;script&gt;
export default {
  data() {
    return {
      tugas: 80,
      kuis: 85,
      ujian: 90
    }
  },
  computed: {
    totalNilai() {
      return (this.tugas + this.kuis + this.ujian) / 3
    },
    statusLulus() {
      return this.totalNilai >= 75 ? 'Lulus' : 'Tidak Lulus'
    }
  }
}
&lt;/script&gt;</code></pre>
      </div>

      <div class="demo-section">
        <h3>Demo Praktik:</h3>
        <div class="demo-container">
          <div class="input-group">
            <label>Nilai Tugas:</label>
            <input
              type="number"
              v-model.number="tugas"
              placeholder="0-100"
              class="input-box"
            />
          </div>
          <div class="input-group">
            <label>Nilai Kuis:</label>
            <input
              type="number"
              v-model.number="kuis"
              placeholder="0-100"
              class="input-box"
            />
          </div>
          <div class="input-group">
            <label>Nilai Ujian:</label>
            <input
              type="number"
              v-model.number="ujian"
              placeholder="0-100"
              class="input-box"
            />
          </div>
          <div class="result">
            <p>Hasil Output:</p>
            <div class="result-items">
              <p class="output-item">
                Total Nilai: <span class="value">{{ totalNilai }}</span>
              </p>
              <p class="output-item">
                Status:
                <span :class="['status', statusLulus.toLowerCase()]">{{
                  statusLulus
                }}</span>
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Slide5ComputedNilai",
  data() {
    return {
      tugas: 0,
      kuis: 0,
      ujian: 0,
    };
  },
  computed: {
    totalNilai() {
      return (this.tugas + this.kuis + this.ujian) / 3;
    },
    statusLulus() {
      return this.totalNilai >= 75 ? "Lulus" : "Tidak Lulus";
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
.result {
  text-align: center;
  padding: 1rem;
  background: #f9f9f9;
  border-radius: 5px;
  margin-top: 1.5rem;
}
.result p {
  margin: 0 0 1rem 0;
  color: #666;
  font-size: 0.9rem;
}
.result-items {
  background: white;
  padding: 1rem;
  border-radius: 5px;
}
.output-item {
  margin: 0.5rem 0;
  font-size: 1.1rem;
}
.value {
  color: #42b983;
  font-weight: bold;
  font-size: 1.3rem;
}
.status {
  font-weight: bold;
  padding: 0.3rem 0.8rem;
  border-radius: 3px;
}
.status.lulus {
  background: #d4edda;
  color: #155724;
}
.status.tidak-lulus {
  background: #f8d7da;
  color: #721c24;
}
</style>
