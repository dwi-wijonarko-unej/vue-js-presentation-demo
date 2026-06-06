<template>
  <div class="slide">
    <h2>6. Computed vs Methods</h2>
    <div class="demo">
      <div class="input-group">
        <label>Nama Depan:</label>
        <input
          type="text"
          v-model="namaDepan"
          placeholder="John"
          class="input-box"
        />
      </div>
      <div class="input-group">
        <label>Nama Belakang:</label>
        <input
          type="text"
          v-model="namaBelakang"
          placeholder="Doe"
          class="input-box"
        />
      </div>

      <div class="result-section">
        <div class="result-computed">
          <h3>Computed (Otomatis):</h3>
          <p class="result-text">{{ namaLengkapComputed }}</p>
          <p class="description">✅ Otomatis update, hasil dicached</p>
        </div>

        <div class="result-methods">
          <h3>Methods (Manual):</h3>
          <p class="result-text">{{ namaLengkapMethods }}</p>
          <button
            @click="getNamaLengkap"
            class="btn-update"
          >
            Update Methods
          </button>
          <p class="description">⚠️ Harus klik tombol, tidak dicached</p>
        </div>
      </div>
    </div>
    <div class="explanation">
      <p>💡 <strong>Perbedaan:</strong> Computed otomatis reaktif dan mencaching, methods harus dipanggil manual dan selalu dieksekusi.</p>
      <pre><code>// Computed - Otomatis & Cached
computed: {
  namaLengkapComputed() {
    return `${this.namaDepan} ${this.namaBelakang}`;
  }
}

// Methods - Manual & Tidak Cached
methods: {
  getNamaLengkap() {
    this.namaLengkapMethods = `${this.namaDepan} ${this.namaBelakang}`;
  }
}</code></pre>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Slide8ComputedVsMethods',
  data() {
    return {
      namaDepan: '',
      namaBelakang: '',
      namaLengkapMethods: 'Klik tombol Update Methods'
    }
  },
  computed: {
    namaLengkapComputed() {
      return this.namaDepan && this.namaBelakang
        ? `${this.namaDepan} ${this.namaBelakang}`
        : 'Menunggu input...';
    }
  },
  methods: {
    getNamaLengkap() {
      this.namaLengkapMethods = `${this.namaDepan} ${this.namaBelakang}`;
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
.input-group {
  margin-bottom: 1rem;
}
.input-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: bold;
}
.input-box {
  width: 100%;
  padding: 0.75rem;
  font-size: 1rem;
  border: 2px solid #42b983;
  border-radius: 5px;
}
.result-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  margin-top: 1.5rem;
}
.result-computed, .result-methods {
  padding: 1.5rem;
  border-radius: 5px;
  text-align: center;
}
.result-computed {
  background: #d4edda;
  border: 2px solid #28a745;
}
.result-methods {
  background: #fff3cd;
  border: 2px solid #ffc107;
}
.result-computed h3, .result-methods h3 {
  margin-bottom: 1rem;
  color: #333;
}
.result-text {
  font-size: 1.2rem;
  font-weight: bold;
  margin: 1rem 0;
  min-height: 1.5rem;
}
.btn-update {
  background: #ffc107;
  color: #333;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.3s;
}
.btn-update:hover {
  background: #e0a800;
}
.description {
  font-size: 0.9rem;
  margin-top: 1rem;
  color: #666;
}
.explanation {
  background: #d1ecf1;
  padding: 1rem;
  border-radius: 5px;
  border-left: 4px solid #17a2b8;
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
