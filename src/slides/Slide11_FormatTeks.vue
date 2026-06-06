<template>
  <div class="slide">
    <h2>9. Computed - Format Teks</h2>
    <div class="demo">
      <div class="input-group">
        <label>Input Teks:</label>
        <input
          type="text"
          v-model="teks"
          placeholder="Ketik teks yang akan diformat..."
          class="input-box"
        />
      </div>

      <div class="result-section">
        <div class="result-item">
          <h4>Teks Asli:</h4>
          <p>{{ teksAsli }}</p>
        </div>
        <div class="result-item">
          <h4>Uppercase:</h4>
          <p class="uppercase">{{ teksUppercase }}</p>
        </div>
        <div class="result-item">
          <h4>Lowercase:</h4>
          <p class="lowercase">{{ teksLowercase }}</p>
        </div>
        <div class="result-item">
          <h4>Dislice (0-10):</h4>
          <p class="slice">{{ teksSlice }}</p>
        </div>
        <div class="result-item">
          <h4>Panjang Karakter:</h4>
          <p class="length">{{ teksLength }} karakter</p>
        </div>
        <div class="result-item">
          <h4>Reverse:</h4>
          <p class="reverse">{{ teksReverse }}</p>
        </div>
      </div>
    </div>
    <div class="explanation">
      <p>💡 <strong>Computed Property:</strong> Menggunakan berbagai metode string untuk memformat teks secara otomatis.</p>
      <pre><code>computed: {
  teksUppercase() {
    return this.teks.toUpperCase();
  },
  teksLowercase() {
    return this.teks.toLowerCase();
  },
  teksSlice() {
    return this.teks.length > 10
      ? this.teks.slice(0, 10) + '...'
      : this.teks;
  },
  teksReverse() {
    return this.teks.split('').reverse().join('');
  }
}</code></pre>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Slide11FormatTeks',
  data() {
    return {
      teks: ''
    }
  },
  computed: {
    teksAsli() {
      return this.teks || '(kosong)';
    },
    teksUppercase() {
      return this.teks.toUpperCase() || '(kosong)';
    },
    teksLowercase() {
      return this.teks.toLowerCase() || '(kosong)';
    },
    teksSlice() {
      if (this.teks.length > 10) {
        return this.teks.slice(0, 10) + '...';
      }
      return this.teks || '(kosong)';
    },
    teksLength() {
      return this.teks.length;
    },
    teksReverse() {
      return this.teks.split('').reverse().join('') || '(kosong)';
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
.result-section {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
}
.result-item {
  padding: 1rem;
  background: white;
  border-radius: 5px;
  border-left: 3px solid #42b983;
}
.result-item h4 {
  margin: 0 0 0.5rem 0;
  color: #666;
  font-size: 0.9rem;
}
.result-item p {
  margin: 0;
  font-size: 1.1rem;
  font-weight: bold;
  word-break: break-all;
}
.uppercase {
  color: #e74c3c;
}
.lowercase {
  color: #3498db;
}
.slice {
  color: #9b59b6;
}
.length {
  color: #1abc9c;
}
.reverse {
  color: #e67e22;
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
