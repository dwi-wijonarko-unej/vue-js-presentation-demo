<template>
  <div class="slide">
    <h2>18. HTTP Request dengan Axios</h2>
    <div class="demo">
      <div class="axios-controls">
        <button
          @click="getUsers"
          class="btn-fetch"
          :disabled="loading"
        >
          {{ loading ? '⏳ Loading...' : '🌐 Fetch Users' }}
        </button>
        <button
          @click="resetUsers"
          class="btn-reset"
          :disabled="loading"
        >
          🔄 Reset
        </button>
      </div>

      <div class="api-info">
        <p><strong>Endpoint:</strong> <code>https://jsonplaceholder.typicode.com/users</code></p>
        <p><strong>Method:</strong> GET</p>
      </div>

      <div class="loading-state" v-if="loading">
        <div class="spinner"></div>
        <p>Mengambil data dari API...</p>
      </div>

      <div class="error-state" v-if="error">
        <p>❌ {{ error }}</p>
      </div>

      <div class="users-grid" v-if="users.length > 0 && !loading && !error">
        <h3>👥 Users Data:</h3>
        <div class="users-list">
          <div
            v-for="user in users"
            :key="user.id"
            class="user-card"
          >
            <div class="user-avatar">
              {{ user.name.charAt(0) }}
            </div>
            <div class="user-info">
              <h4>{{ user.name }}</h4>
              <p class="email">{{ user.email }}</p>
              <p class="company">{{ user.company.name }}</p>
            </div>
          </div>
        </div>
        <p class="result-count">Menampilkan {{ users.length }} user</p>
      </div>

      <div class="empty-state" v-if="!loading && !error && users.length === 0">
        <p>📭 Klik tombol "Fetch Users" untuk mengambil data dari API.</p>
      </div>
    </div>

    <div class="explanation">
      <p>💡 <strong>Axios HTTP Client:</strong> Library untuk membuat HTTP request dengan Promise-based API.</p>
      <pre><code>import axios from 'axios'

export default {
  data() {
    return {
      users: [],
      loading: false,
      error: null
    }
  },
  methods: {
    async getUsers() {
      this.loading = true;
      this.error = null;

      try {
        const response = await axios.get(
          'https://jsonplaceholder.typicode.com/users'
        );
        this.users = response.data;
      } catch (err) {
        this.error = 'Gagal mengambil data: ' + err.message;
      } finally {
        this.loading = false;
      }
    }
  }
}</code></pre>
    </div>
  </div>
</template>

<script>
// Note: Dalam implementasi nyata, Anda perlu menginstall axios:
// npm install axios
// import axios from 'axios'

export default {
  name: 'Slide20Axios',
  data() {
    return {
      users: [],
      loading: false,
      error: null
    }
  },
  methods: {
    async getUsers() {
      this.loading = true;
      this.error = null;

      try {
        // Simulasi axios request (karena axios belum diinstall)
        // Dalam implementasi nyata, gunakan:
        // const response = await axios.get('https://jsonplaceholder.typicode.com/users');

        const response = await fetch('https://jsonplaceholder.typicode.com/users');
        const data = await response.json();
        this.users = data;
      } catch (err) {
        this.error = 'Gagal mengambil data: ' + err.message;
      } finally {
        this.loading = false;
      }
    },
    resetUsers() {
      this.users = [];
      this.error = null;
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
.axios-controls {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-bottom: 1.5rem;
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
.api-info {
  background: white;
  padding: 1rem;
  border-radius: 5px;
  margin-bottom: 1.5rem;
  border-left: 4px solid #3498db;
}
.api-info p {
  margin: 0.25rem 0;
  color: #666;
}
.api-info code {
  background: #e9ecef;
  padding: 0.2rem 0.4rem;
  border-radius: 3px;
  font-family: monospace;
  color: #e74c3c;
}
.loading-state, .error-state, .empty-state {
  text-align: center;
  padding: 2rem;
  background: white;
  border-radius: 5px;
  border: 2px dashed #ddd;
}
.spinner {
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
.error-state {
  border-color: #e74c3c;
  background: #fde8e8;
}
.error-state p {
  color: #e74c3c;
  font-weight: bold;
}
.users-grid {
  margin-top: 1.5rem;
}
.users-grid h3 {
  margin-bottom: 1rem;
  color: #42b983;
}
.users-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1rem;
  max-height: 400px;
  overflow-y: auto;
}
.user-card {
  display: flex;
  align-items: center;
  gap: 1rem;
  background: white;
  padding: 1rem;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s;
}
.user-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}
.user-avatar {
  width: 50px;
  height: 50px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  font-weight: bold;
  flex-shrink: 0;
}
.user-info {
  flex: 1;
  min-width: 0;
}
.user-info h4 {
  margin: 0 0 0.25rem 0;
  color: #333;
  font-size: 1rem;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.email {
  color: #666;
  font-size: 0.85rem;
  margin: 0.25rem 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.company {
  color: #42b983;
  font-size: 0.85rem;
  margin: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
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
