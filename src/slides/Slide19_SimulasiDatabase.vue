<template>
  <div class="slide">
    <h2>17. Simulasi Database</h2>
    <div class="demo">
      <div class="db-controls">
        <button
          @click="ambilData"
          class="btn-fetch"
          :disabled="loading"
        >
          {{ loading ? '⏳ Loading...' : '📥 Ambil Data' }}
        </button>
        <button
          @click="resetData"
          class="btn-reset"
          :disabled="loading"
        >
          🔄 Reset
        </button>
      </div>

      <div class="db-status" v-if="loading">
        <div class="loading-spinner"></div>
        <p>Mengambil data dari database...</p>
      </div>

      <div class="db-result" v-if="data.length > 0 && !loading">
        <h3>📊 Data Mahasiswa:</h3>
        <div class="data-grid">
          <div
            v-for="(item, index) in data"
            :key="index"
            class="data-card"
          >
            <div class="card-header">
              <span class="id">{{ item.id }}</span>
              <span class="status" :class="item.status.toLowerCase()">
                {{ item.status }}
              </span>
            </div>
            <div class="card-body">
              <h4>{{ item.nama }}</h4>
              <p class="jurusan">{{ item.jurusan }}</p>
              <p class="ipk">IPK: {{ item.ipk }}</p>
            </div>
          </div>
        </div>
      </div>

      <div class="db-empty" v-if="!loading && data.length === 0 && !hasLoaded">
        <p>📭 Belum ada data. Klik tombol "Ambil Data" untuk mengambil data.</p>
      </div>
    </div>

    <div class="explanation">
      <p>💡 <strong>Simulasi Database:</strong> Menggunakan <code>setTimeout</code> untuk mensimulasikan delay jaringan dan loading state.</p>
      <pre><code>export default {
  data() {
    return {
      loading: false,
      data: [],
      database: [
        { id: '001', nama: 'Ahmad Rizky', jurusan: 'Informatika', ipk: 3.85, status: 'Aktif' },
        { id: '002', nama: 'Budi Santoso', jurusan: 'Sistem Informasi', ipk: 3.65, status: 'Aktif' },
        // ... data lainnya
      ]
    }
  },
  methods: {
    async ambilData() {
      this.loading = true;

      // Simulasi delay 1 detik
      await new Promise(resolve => setTimeout(resolve, 1000));

      this.data = [...this.database];
      this.loading = false;
      this.hasLoaded = true;
    }
  }
}</code></pre>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Slide19SimulasiDatabase',
  data() {
    return {
      loading: false,
      data: [],
      hasLoaded: false,
      database: [
        { id: '001', nama: 'Ahmad Rizky', jurusan: 'Informatika', ipk: 3.85, status: 'Aktif' },
        { id: '002', nama: 'Budi Santoso', jurusan: 'Sistem Informasi', ipk: 3.65, status: 'Aktif' },
        { id: '003', nama: 'Citra Dewi', jurusan: 'Teknik Elektro', ipk: 3.75, status: 'Cuti' },
        { id: '004', nama: 'Dimas Pratama', jurusan: 'Informatika', ipk: 3.45, status: 'Aktif' },
        { id: '005', nama: 'Eka Putri', jurusan: 'Desain Komunikasi Visual', ipk: 3.90, status: 'Aktif' },
        { id: '006', nama: 'Fajar Nugraha', jurusan: 'Sistem Informasi', ipk: 3.55, status: 'Lulus' }
      ]
    }
  },
  methods: {
    async ambilData() {
      this.loading = true;

      // Simulasi delay jaringan 1 detik
      await new Promise(resolve => setTimeout(resolve, 1000));

      // "Ambil" data dari database
      this.data = [...this.database];
      this.loading = false;
      this.hasLoaded = true;
    },
    resetData() {
      this.data = [];
      this.hasLoaded = false;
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
.db-controls {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-bottom: 2rem;
}
.btn-fetch {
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
.btn-fetch:hover:not(:disabled) {
  background: #3aa876;
}
.btn-fetch:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
.btn-reset {
  background: #e74c3c;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.3s;
}
.btn-reset:hover:not(:disabled) {
  background: #c0392b;
}
.btn-reset:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
.db-status {
  text-align: center;
  padding: 2rem;
  background: white;
  border-radius: 5px;
  border: 2px solid #ddd;
}
.loading-spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #42b983;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin: 0 auto 1rem;
}
@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
.db-result {
  margin-top: 1.5rem;
}
.db-result h3 {
  margin-bottom: 1rem;
  color: #42b983;
}
.data-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 1rem;
}
.data-card {
  background: white;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s;
}
.data-card:hover {
  transform: translateY(-5px);
}
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem;
  background: #f8f9fa;
  border-bottom: 2px solid #e9ecef;
}
.id {
  font-weight: bold;
  color: #666;
}
.status {
  padding: 0.25rem 0.75rem;
  border-radius: 12px;
  font-size: 0.85rem;
  font-weight: bold;
}
.status.aktif {
  background: #d4edda;
  color: #155724;
}
.status.cuti {
  background: #fff3cd;
  color: #856404;
}
.status.lulus {
  background: #d1ecf1;
  color: #0c5460;
}
.card-body {
  padding: 1rem;
}
.card-body h4 {
  margin: 0 0 0.5rem 0;
  color: #333;
}
.jurusan {
  color: #666;
  font-size: 0.9rem;
  margin: 0.5rem 0;
}
.ipk {
  color: #42b983;
  font-weight: bold;
  margin: 0;
}
.db-empty {
  text-align: center;
  padding: 2rem;
  color: #999;
  background: white;
  border-radius: 5px;
  border: 2px dashed #ddd;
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
