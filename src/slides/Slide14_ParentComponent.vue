<template>
  <div class="slide">
    <h2>12. Component Composition</h2>
    <div class="demo">
      <div class="parent-container">
        <h3>🏠 Parent Component</h3>
        <p>Ini adalah parent component yang mengimpor child component.</p>

        <!-- Menggunakan child component -->
        <Slide14HeaderKomponen />

        <div class="parent-content">
          <div class="info-box">
            <h4>📋 Informasi:</h4>
            <ul>
              <li>✅ Parent: <strong>Slide14_ParentComponent.vue</strong></li>
              <li>✅ Child: <strong>Slide14_HeaderKomponen.vue</strong></li>
              <li>✅ Diimpor dengan: <code>import Slide14HeaderKomponen from './Slide14_HeaderKomponen.vue'</code></li>
              <li>✅ Ditampilkan dengan: <code>&lt;Slide14HeaderKomponen /&gt;</code></li>
            </ul>
          </div>

          <div class="structure-diagram">
            <h4>🔗 Struktur Component:</h4>
            <div class="diagram">
              <div class="component parent">
                <strong>Parent Component</strong>
                <p>Slide14_ParentComponent.vue</p>
              </div>
              <div class="arrow">↓</div>
              <div class="component child">
                <strong>Child Component</strong>
                <p>Slide14_HeaderKomponen.vue</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="explanation">
      <p>💡 <strong>Component Composition:</strong> Vue memungkinkan kita memecah UI menjadi komponen-komponen kecil yang dapat diimpor dan digunakan kembali.</p>
      <pre><code>// Parent Component (Slide14_ParentComponent.vue)
import Slide14HeaderKomponen from './Slide14_HeaderKomponen.vue'

export default {
  components: {
    Slide14HeaderKomponen
  }
}

// Child Component (Slide14_HeaderKomponen.vue)
export default {
  name: 'Slide14HeaderKomponen'
}</code></pre>
    </div>
  </div>
</template>

<script>
import Slide14HeaderKomponen from './Slide14_HeaderKomponen.vue'

export default {
  name: 'Slide14ParentComponent',
  components: {
    Slide14HeaderKomponen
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
.parent-container {
  text-align: center;
}
.parent-container h3 {
  color: #42b983;
  margin-bottom: 1rem;
}
.parent-container > p {
  color: #666;
  margin-bottom: 1.5rem;
}
.parent-content {
  margin-top: 2rem;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
  text-align: left;
}
.info-box {
  background: white;
  padding: 1.5rem;
  border-radius: 5px;
  border-left: 4px solid #42b983;
}
.info-box h4 {
  margin-bottom: 1rem;
  color: #42b983;
}
.info-box ul {
  list-style: none;
  padding: 0;
}
.info-box li {
  margin: 0.5rem 0;
  padding: 0.5rem;
  background: #f9f9f9;
  border-radius: 3px;
}
.info-box code {
  background: #e9ecef;
  padding: 0.2rem 0.4rem;
  border-radius: 3px;
  font-family: monospace;
}
.structure-diagram {
  background: white;
  padding: 1.5rem;
  border-radius: 5px;
  border-left: 4px solid #3498db;
}
.structure-diagram h4 {
  margin-bottom: 1rem;
  color: #3498db;
}
.diagram {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}
.component {
  padding: 1rem;
  border-radius: 5px;
  text-align: center;
  min-width: 200px;
}
.component.parent {
  background: #42b983;
  color: white;
}
.component.child {
  background: #3498db;
  color: white;
}
.component strong {
  display: block;
  font-size: 1rem;
}
.component p {
  margin: 0.5rem 0 0 0;
  font-size: 0.85rem;
  opacity: 0.9;
}
.arrow {
  font-size: 1.5rem;
  color: #666;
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
