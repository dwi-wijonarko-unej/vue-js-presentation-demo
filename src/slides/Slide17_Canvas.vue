<template>
  <div class="slide">
    <h2>15. Canvas Drawing dengan Vue.js</h2>
    <div class="demo">
      <div class="canvas-controls">
        <button @click="drawAll" class="btn-draw">🎨 Gambar Semua</button>
        <button @click="clearCanvas" class="btn-clear">🗑️ Hapus Canvas</button>
      </div>

      <div class="canvas-container">
        <canvas
          ref="myCanvas"
          width="600"
          height="400"
          class="my-canvas"
        ></canvas>
      </div>

      <div class="drawing-info">
        <h4>📋 Objek yang Digambar:</h4>
        <div class="info-grid">
          <div class="info-item" @click="drawRectangle()">
            <span class="shape">⬜</span>
            <span>Kotak</span>
          </div>
          <div class="info-item" @click="drawLine()">
            <span class="shape">📏</span>
            <span>Garis</span>
          </div>
          <div class="info-item" @click="drawCircle()">
            <span class="shape">⭕</span>
            <span>Lingkaran</span>
          </div>
          <div class="info-item" @click="drawFilledCircle()">
            <span class="shape">🔵</span>
            <span>Isi Lingkaran</span>
          </div>
        </div>
      </div>
    </div>

    <div class="explanation">
      <p>
        💡 <strong>Canvas dengan Vue:</strong> Menggunakan
        <code>$refs</code> untuk mengakses elemen canvas dan
        <code>mounted()</code> hook untuk drawing.
      </p>
      <pre><code>export default {
  mounted() {
    this.canvas = this.$refs.myCanvas;
    this.ctx = this.canvas.getContext('2d');
    this.drawAll();
  },
  methods: {
    drawRectangle() {
      this.ctx.fillStyle = '#e74c3c';
      this.ctx.fillRect(50, 50, 100, 80);
    },
    drawLine() {
      this.ctx.beginPath();
      this.ctx.moveTo(200, 50);
      this.ctx.lineTo(350, 150);
      this.ctx.strokeStyle = '#3498db';
      this.ctx.lineWidth = 3;
      this.ctx.stroke();
    },
    drawCircle() {
      this.ctx.beginPath();
      this.ctx.arc(450, 100, 50, 0, Math.PI * 2);
      this.ctx.strokeStyle = '#2ecc71';
      this.ctx.lineWidth = 3;
      this.ctx.stroke();
    }
  }
}</code></pre>
    </div>
  </div>
</template>

<script>
export default {
  name: "Slide17Canvas",
  data() {
    return {
      canvas: null,
      ctx: null,
    };
  },
  mounted() {
    this.canvas = this.$refs.myCanvas;
    this.ctx = this.canvas.getContext("2d");
    this.drawAll();
  },
  methods: {
    drawAll() {
      this.clearCanvas();
      this.drawRectangle();
      this.drawLine();
      this.drawCircle();
      this.drawFilledCircle();
      this.drawText();
    },
    drawRectangle() {
      this.ctx.fillStyle = "#e74c3c";
      this.ctx.fillRect(50, 50, 100, 80);
      this.ctx.strokeStyle = "#c0392b";
      this.ctx.lineWidth = 2;
      this.ctx.strokeRect(50, 50, 100, 80);
    },
    drawLine() {
      this.ctx.beginPath();
      this.ctx.moveTo(200, 50);
      this.ctx.lineTo(350, 150);
      this.ctx.strokeStyle = "#3498db";
      this.ctx.lineWidth = 4;
      this.ctx.stroke();
    },
    drawCircle() {
      this.ctx.beginPath();
      this.ctx.arc(450, 100, 50, 0, Math.PI * 2);
      this.ctx.strokeStyle = "#2ecc71";
      this.ctx.lineWidth = 4;
      this.ctx.stroke();
    },
    drawFilledCircle() {
      this.ctx.beginPath();
      this.ctx.arc(150, 250, 60, 0, Math.PI * 2);
      this.ctx.fillStyle = "#9b59b6";
      this.ctx.fill();
      this.ctx.strokeStyle = "#8e44ad";
      this.ctx.lineWidth = 3;
      this.ctx.stroke();
    },
    drawText() {
      this.ctx.font = "bold 24px Arial";
      this.ctx.fillStyle = "#333";
      this.ctx.fillText("Vue.js + Canvas", 300, 280);

      this.ctx.font = "16px Arial";
      this.ctx.fillStyle = "#666";
      this.ctx.fillText("Drawing Demo", 300, 310);
    },
    clearCanvas() {
      this.ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);

      // Background
      this.ctx.fillStyle = "#f8f9fa";
      this.ctx.fillRect(0, 0, this.canvas.width, this.canvas.height);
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
.demo {
  background: #f9f9f9;
  padding: 1.5rem;
  border-radius: 8px;
  margin-bottom: 1rem;
}
.canvas-controls {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-bottom: 1.5rem;
}
.btn-draw {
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
.btn-draw:hover {
  background: #3aa876;
}
.btn-clear {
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
.btn-clear:hover {
  background: #c0392b;
}
.canvas-container {
  display: flex;
  justify-content: center;
  margin-bottom: 1.5rem;
}
.my-canvas {
  background: white;
  border: 2px solid #42b983;
  border-radius: 5px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}
.drawing-info {
  text-align: center;
  padding: 1rem;
  background: white;
  border-radius: 5px;
  border: 2px solid #ddd;
}
.drawing-info h4 {
  margin-bottom: 1rem;
  color: #42b983;
}
.info-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
}
.info-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 0.75rem;
  background: #f9f9f9;
  border-radius: 5px;
}
.shape {
  font-size: 2rem;
  margin-bottom: 0.5rem;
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
