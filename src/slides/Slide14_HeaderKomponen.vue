<template>
  <div class="header-component">
    <div class="header-content">
      <h1>🎯 Header Component</h1>
      <p>Ini adalah child component yang diimpor oleh parent</p>
      <div class="badge">
        <span>Child Component</span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Slide14HeaderKomponen'
}
</script>

<style scoped>
.header-component {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 2rem;
  border-radius: 10px;
  margin-bottom: 2rem;
  text-align: center;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
}
.header-content h1 {
  margin: 0 0 0.5rem 0;
  font-size: 2rem;
  font-weight: bold;
}
.header-content p {
  margin: 0 0 1rem 0;
  opacity: 0.9;
}
.badge {
  display: inline-block;
  background: rgba(255, 255, 255, 0.2);
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.9rem;
  backdrop-filter: blur(5px);
}
.badge span {
  font-weight: bold;
}
</style>
