<template>
  <div class="slide">
    <h2>8. Watcher - Pencarian Data</h2>
    <div class="demo">
      <div class="input-group">
        <label>🔍 Cari Mahasiswa:</label>
        <input
          type="text"
          v-model="keyword"
          placeholder="Ketik nama atau NIM..."
          class="input-box"
        />
      </div>

      <div class="result">
        <h3>Hasil Pencarian:</h3>
        <div v-if="hasilPencarian.length > 0" class="result-list">
          <div
            v-for="(mahasiswa, index) in hasilPencarian"
            :key="index"
            class="result-item"
          >
            <span class="nim">{{ mahasiswa.nim }}</span>
            <span class="nama">{{ mahasiswa.nama }}</span>
            <span class="jurusan">{{ mahasiswa.jurusan }}</span>
          </div>
          <p class="result-count">
            Ditemukan {{ hasilPencarian.length }} hasil
          </p>
        </div>
        <div v-else class="empty-result">
          <p v-if="keyword">Tidak ada hasil ditemukan</p>
          <p v-else>Ketik untuk mencari...</p>
        </div>
      </div>
    </div>
    <div class="explanation">
      <p>💡 <strong>Watcher untuk Pencarian:</strong> Watcher memantau keyword, lalu filter database array lokal dan menyimpan hasilnya.</p>
      <pre><code>watch: {
  keyword(newVal) {
    if (newVal) {
      this.hasilPencarian = this.database.filter(m =>
        m.nama.toLowerCase().includes(newVal.toLowerCase()) ||
        m.nim.includes(newVal)
      );
    } else {
      this.hasilPencarian = [];
    }
  }
}</code></pre>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Slide10WatcherPencarian',
  data() {
    return {
      keyword: '',
      hasilPencarian: [],
      database: [
        { nim: '2023001', nama: 'Ahmad Rizky', jurusan: 'Informatika' },
        { nim: '2023002', nama: 'Budi Santoso', jurusan: 'Sistem Informasi' },
        { nim: '2023003', nama: 'Citra Dewi', jurusan: 'Teknik Elektro' },
        { nim: '2023004', nama: 'Dimas Pratama', jurusan: 'Informatika' },
        { nim: '2023005', nama: 'Eka Putri', jurusan: 'Desain Komunikasi Visual' },
        { nim: '2023006', nama: 'Fajar Nugraha', jurusan: 'Sistem Informasi' },
        { nim: '2023007', nama: 'Gita Savitri', jurusan: 'Manajemen' },
        { nim: '2023008', nama: 'Hendra Wijaya', jurusan: 'Akuntansi' }
      ]
    }
  },
  watch: {
    keyword(newVal) {
      if (newVal) {
        this.hasilPencarian = this.database.filter(mahasiswa =>
          mahasiswa.nama.toLowerCase().includes(newVal.toLowerCase()) ||
          mahasiswa.nim.includes(newVal)
        );
      } else {
        this.hasilPencarian = [];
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
.result {
  margin-top: 1.5rem;
}
.result h3 {
  margin-bottom: 1rem;
  color: #42b983;
}
.result-list {
  max-height: 300px;
  overflow-y: auto;
}
.result-item {
  display: grid;
  grid-template-columns: 100px 1fr 120px;
  gap: 1rem;
  padding: 0.75rem;
  margin: 0.5rem 0;
  background: white;
  border-radius: 5px;
  border-left: 3px solid #42b983;
}
.nim {
  font-weight: bold;
  color: #666;
}
.nama {
  font-weight: bold;
  color: #333;
}
.jurusan {
  font-size: 0.9rem;
  color: #666;
  text-align: right;
}
.result-count {
  margin-top: 1rem;
  padding: 0.5rem;
  background: #42b983;
  color: white;
  border-radius: 3px;
  text-align: center;
  font-weight: bold;
}
.empty-result {
  padding: 2rem;
  text-align: center;
  color: #999;
  background: white;
  border-radius: 5px;
  border: 2px dashed #ddd;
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
