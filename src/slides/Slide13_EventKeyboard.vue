<template>
  <div class="slide">
    <h2>11. Event Keyboard - Enter & Escape</h2>
    <div class="demo">
      <div class="input-group">
        <label>Nama:</label>
        <input
          type="text"
          v-model="nama"
          placeholder="Ketik nama lalu tekan Enter..."
          class="input-box"
          @keyup.enter="simpanNama"
          @keydown.esc="resetForm"
        />
        <div class="hints">
          <span class="hint">💡 Tekan <kbd>Enter</kbd> untuk simpan</span>
          <span class="hint">💡 Tekan <kbd>Escape</kbd> untuk reset</span>
        </div>
      </div>

      <div class="result">
        <div class="status-message" v-if="status">
          <p :class="['status', statusType]">{{ status }}</p>
        </div>

        <div class="saved-names" v-if="namaTersimpan.length > 0">
          <h3>✅ Nama yang Tersimpan:</h3>
          <div class="names-list">
            <div
              v-for="(item, index) in namaTersimpan"
              :key="index"
              class="name-item"
            >
              <span class="name">{{ item.nama }}</span>
              <span class="time">{{ item.waktu }}</span>
            </div>
          </div>
        </div>

        <div class="keyboard-events">
          <h3>⌨️ Event Keyboard Terdeteksi:</h3>
          <div class="event-log">
            <div
              v-for="(event, index) in keyboardEvents"
              :key="index"
              class="event-item"
            >
              <span class="key">{{ event.key }}</span>
              <span class="action">{{ event.action }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="explanation">
      <p>💡 <strong>Keyboard Events:</strong> Menggunakan @keyup.enter dan @keydown.esc untuk menangani keyboard events.</p>
      <pre><code>// Di template
@keyup.enter="simpanNama"
@keydown.esc="resetForm"

// Di methods
methods: {
  simpanNama() {
    if (this.nama) {
      this.namaTersimpan.push({
        nama: this.nama,
        waktu: new Date().toLocaleTimeString()
      });
      this.status = '✅ Nama berhasil disimpan!';
      this.statusType = 'success';
      this.nama = '';
    }
  },
  resetForm() {
    this.nama = '';
    this.status = '🔄 Form di-reset!';
    this.statusType = 'reset';
  }
}</code></pre>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Slide13EventKeyboard',
  data() {
    return {
      nama: '',
      status: '',
      statusType: '',
      namaTersimpan: [],
      keyboardEvents: []
    }
  },
  methods: {
    simpanNama() {
      if (this.nama) {
        this.namaTersimpan.push({
          nama: this.nama,
          waktu: new Date().toLocaleTimeString()
        });
        this.status = '✅ Nama berhasil disimpan!';
        this.statusType = 'success';
        this.logKeyboardEvent('Enter', 'Simpan Nama');
        this.nama = '';
      }
    },
    resetForm() {
      this.nama = '';
      this.status = '🔄 Form di-reset!';
      this.statusType = 'reset';
      this.logKeyboardEvent('Escape', 'Reset Form');
    },
    logKeyboardEvent(key, action) {
      this.keyboardEvents.unshift({
        key: key,
        action: action,
        time: new Date().toLocaleTimeString()
      });

      // Keep only last 5 events
      if (this.keyboardEvents.length > 5) {
        this.keyboardEvents.pop();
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
  margin-bottom: 1.5rem;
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
.hints {
  display: flex;
  gap: 1rem;
  margin-top: 0.5rem;
  flex-wrap: wrap;
}
.hint {
  font-size: 0.85rem;
  color: #666;
}
kbd {
  background: #eee;
  border: 1px solid #ccc;
  border-radius: 3px;
  padding: 0.2rem 0.4rem;
  font-family: monospace;
  font-size: 0.9rem;
}
.result {
  margin-top: 1.5rem;
}
.status-message {
  margin-bottom: 1.5rem;
}
.status {
  padding: 0.75rem;
  border-radius: 5px;
  font-weight: bold;
  text-align: center;
}
.status.success {
  background: #d4edda;
  color: #155724;
}
.status.reset {
  background: #fff3cd;
  color: #856404;
}
.saved-names {
  margin-bottom: 2rem;
  padding: 1rem;
  background: white;
  border-radius: 5px;
  border: 2px solid #42b983;
}
.saved-names h3 {
  margin-bottom: 1rem;
  color: #42b983;
}
.names-list {
  max-height: 200px;
  overflow-y: auto;
}
.name-item {
  display: flex;
  justify-content: space-between;
  padding: 0.75rem;
  margin: 0.5rem 0;
  background: #f9f9f9;
  border-radius: 5px;
  border-left: 3px solid #42b983;
}
.name {
  font-weight: bold;
  color: #333;
}
.time {
  color: #666;
  font-size: 0.85rem;
}
.keyboard-events {
  padding: 1rem;
  background: white;
  border-radius: 5px;
  border: 2px solid #3498db;
}
.keyboard-events h3 {
  margin-bottom: 1rem;
  color: #3498db;
}
.event-log {
  max-height: 150px;
  overflow-y: auto;
}
.event-item {
  display: flex;
  gap: 1rem;
  padding: 0.5rem;
  margin: 0.25rem 0;
  background: #f9f9f9;
  border-radius: 3px;
}
.key {
  font-weight: bold;
  color: #e74c3c;
  min-width: 80px;
}
.action {
  color: #666;
}
.explanation {
  background: #fff3cd;
  padding: 1rem;
  border-radius: 5px;
  border-left: 4px solid #ffc107;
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
