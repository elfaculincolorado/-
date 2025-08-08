<template>
  <div class="app">
    <header class="header">
      <div class="logo">LOGO</div>
      <nav class="nav">
        <button v-for="item in navItems" :key="item.label" class="nav-btn">
          <span>{{ item.icon }}</span>
        </button>
      </nav>
    </header>
    <main class="main">
    </main>
  </div>
</template>

<script>
export default {
  data() {
    return {
      navItems: [
        { label: "N", icon: "🔔" },
        { label: "P", icon: "📋" },
        { label: "V", icon: "📊" },
        { label: "B", icon: "📈" },
        { label: "U", icon: "👤" },
      ],
    };
  },
};
</script>

<style scoped>
.app {
  background-color: white;
  color: #0a3d62;
  font-family: sans-serif;
  height: 100vh;
  display: flex;
  flex-direction: column;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #0a3d62;
  color: white;
  padding: 10px;
}

.logo {
  font-weight: bold;
  font-size: 18px;
}

.nav {
  display: flex;
  gap: 10px;
}

.nav-btn {
  background-color: #3c6382;
  border: none;
  color: white;
  padding: 10px;
  border-radius: 4px;
  cursor: pointer;
}

.nav-btn:hover {
  background-color: #60a3bc;
}

.main {
  flex-grow: 1;
  background-color: #f5f6fa;
}
</style>
