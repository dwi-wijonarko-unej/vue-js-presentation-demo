<template>
  <div class="slide">
    <h2>10. Event Handling - Click & Mouseover</h2>
    <div class="demo">
      <div class="button-group">
        <button
          @click="handleClick"
          class="btn btn-click"
        >
          🖱️ Click Me
        </button>
        <button
          @mouseover="handleMouseover"
          class="btn btn-mouseover"
        >
          👆 Hover Me
        </button>
      </div>

      <div class="result">
        <h3>Event Terdeteksi:</h3>
        <div class="message-container">
          <p :class="['message', messageType]">
            {{ pesan }}
          </p>
          <p class="timestamp" v-if="timestamp">
            Waktu: {{ timestamp }}
          </p>
        </div>
        <div class="event-log">
          <h4>Log Event:</h4>
          <div class="log-list">
            <div
              v-for="(log, index) in eventLogs"
              :key="index"
              :class="['log-item', log.type]"
            >
              <span class="time">{{ log.time }}</span>
              <span class="event">{{ log.event }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="explanation">
      <p>💡 <strong>Event Handling:</strong> Vue menyediakan directives untuk menangani berbagai event seperti @click, @mouseover, @mouseleave, dll.</p>
      <pre><code>methods: {
  handleClick() {
    this.pesan = 'Tombol Click diklik!';
    this.messageType = 'click';
    this.addLog('click', 'Tombol Click');
  },
  handleMouseover() {
    this.pesan = 'Mouse di atas tombol Hover!';
    this.messageType = 'mouseover';
    this.addLog('mouseover', 'Tombol Hover');
  }
}</code></pre>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Slide12EventHandling',
  data() {
    return {
      pesan: 'Silakan klik atau hover tombol...',
      messageType: '',
      timestamp: '',
      eventLogs: []
    }
  },
  methods: {
    handleClick() {
      this.pesan = '🖱️ Tombol Click diklik!';
      this.messageType = 'click';
      this.timestamp = new Date().toLocaleTimeString();
      this.addLog('click', 'Tombol Click');
    },
    handleMouseover() {
      this.pesan = '👆 Mouse di atas tombol Hover!';
      this.messageType = 'mouseover';
      this.timestamp = new Date().toLocaleTimeString();
      this.addLog('mouseover', 'Tombol Hover');
    },
    addLog(type, eventName) {
      this.eventLogs.unshift({
        time: new Date().toLocaleTimeString(),
        event: eventName,
        type: type
      });

      // Keep only last 5 logs
      if (this.eventLogs.length > 5) {
        this.eventLogs.pop();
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
.button-group {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-bottom: 2rem;
}
.btn {
  padding: 1rem 2rem;
  font-size: 1.1rem;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
  font-weight: bold;
}
.btn-click {
  background: #42b983;
  color: white;
}
.btn-click:hover {
  background: #3aa876;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(66, 185, 131, 0.3);
}
.btn-mouseover {
  background: #3498db;
  color: white;
}
.btn-mouseover:hover {
  background: #2980b9;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(52, 152, 219, 0.3);
}
.result {
  text-align: center;
}
.result h3 {
  margin-bottom: 1rem;
  color: #42b983;
}
.message-container {
  margin-bottom: 2rem;
}
.message {
  font-size: 1.3rem;
  font-weight: bold;
  padding: 1rem;
  border-radius: 5px;
  margin-bottom: 0.5rem;
}
.message.click {
  background: #d4edda;
  color: #155724;
}
.message.mouseover {
  background: #d1ecf1;
  color: #0c5460;
}
.timestamp {
  color: #666;
  font-size: 0.9rem;
}
.event-log {
  text-align: left;
}
.event-log h4 {
  margin-bottom: 0.5rem;
  color: #666;
}
.log-list {
  max-height: 200px;
  overflow-y: auto;
}
.log-item {
  display: flex;
  gap: 1rem;
  padding: 0.5rem;
  margin: 0.25rem 0;
  background: white;
  border-radius: 3px;
}
.log-item.click {
  border-left: 3px solid #42b983;
}
.log-item.mouseover {
  border-left: 3px solid #3498db;
}
.time {
  color: #999;
  font-size: 0.85rem;
}
.event {
  flex: 1;
  font-weight: bold;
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
