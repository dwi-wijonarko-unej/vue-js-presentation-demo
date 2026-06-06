<template>
  <div class="slide">
    <h2>7. Watcher - Pantau Perubahan Data</h2>
    <div class="demo">
      <div class="input-group">
        <label>Nama:</label>
        <input
          type="text"
          v-model="nama"
          placeholder="Ketik nama Anda..."
          class="input-box"
        />
      </div>
      <div class="result">
        <h3>Pesan Notifikasi:</h3>
        <p class="message">{{ pesan }}</p>
        <div class="console-log" v-if="logTerakhir">
          <p><strong>Console Log:</strong></p>
          <pre>{{ logTerakhir }}</pre>
        </div>
      </div>
    </div>
    <div class="explanation">
      <p>💡 <strong>Watcher:</strong> Memantau perubahan data dan menjalankan aksi saat data berubah. Berguna untuk side effects.</p>
      <pre><code>watch: {
  nama(newVal, oldVal) {
    this.pesan = `Halo ${newVal}!`;
    console.log(`Nama berubah dari "${oldVal}" ke "${newVal}"`);
    this.logTerakhir = `Nama berubah dari "${oldVal}" ke "${newVal}"`;
  }
}</code></pre>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Slide9Watcher',
  data() {
    return {
      nama: '',
      pesan: 'Menunggu input nama...',
      logTerakhir: ''
    }
  },
  watch: {
    nama(newVal, oldVal) {
      if (newVal) {
        this.pesan = `Halo ${newVal}!`;
      } else {
        this.pesan = 'Menunggu input nama...';
      }

      console.log(`Nama berubah dari "${oldVal}" ke "${newVal}"`);
      this.logTerakhir = `Nama berubah dari "${oldVal}" ke "${newVal}"`;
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
  padding: 1.5rem;
  background: white;
  border-radius: 5px;
  border: 2px solid #42b983;
}
.result h3 {
  margin-bottom: 1rem;
  color: #42b983;
}
.message {
  font-size: 1.3rem;
  color: #42b983;
  font-weight: bold;
  margin-bottom: 1rem;
}
.console-log {
  margin-top: 1rem;
  padding: 1rem;
  background: #282c34;
  color: #abb2bf;
  border-radius: 5px;
}
.console-log pre {
  margin: 0.5rem 0 0 0;
  font-size: 0.9rem;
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
