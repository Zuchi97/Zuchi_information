<template>
  <header class="header">
    <div class="header-content wrapper-content">
      <!-- Logo -->
      <h1 class="logo">宇軒的個人簡介</h1>

      <!-- 漢堡按鈕 -->
      <div
        class="hamburger"
        :class="{ active: isMenuOpen }"
        @click="toggleMenu"
      >
        <span></span>
        <span></span>
        <span></span>
      </div>

      <!-- 導覽選單 -->
      <nav class="header-nav" :class="{ open: isMenuOpen }">
        <a href="#home" class="link-text" @click="closeMenu">HOME</a>
        <a href="#about" class="link-text" @click="closeMenu">ABOUT</a>
        <a href="#contact" class="link-text" @click="closeMenu">CONTACT</a>
      </nav>
    </div>
  </header>
</template>

<script>
export default {
  name: "HeaderSection",
  data() {
    return {
      isMenuOpen: false
    }
  },
  methods: {
    toggleMenu() {
      this.isMenuOpen = !this.isMenuOpen
    },
    closeMenu() {
      this.isMenuOpen = false
    }
  }
}
</script>

<style scoped>
/* 全局修正 */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.header {
  width: 100%;
  background: #fff5da;
  border-bottom: 1px solid #fff5da;
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 1200px;
  margin: 0 auto;
  padding: 1rem;
}

.logo {
  font-family: "Noto Serif TC", serif;
  font-size: 1.25rem;
  font-weight: 700;
  letter-spacing: 4px;
  color: #000;
}

/* 導覽列 (桌機版) */
.header-nav {
  display: flex;
  gap: 1rem;
}

.link-text {
  text-decoration: none;
  color: #333;
  font-weight: 500;
}

/* 漢堡按鈕 */
.hamburger {
  display: none;
  flex-direction: column;
  cursor: pointer;
  gap: 5px;
}

.hamburger span {
  width: 25px;
  height: 3px;
  background: #333;
  border-radius: 2px;
  transition: all 0.3s ease;
}

/* 點擊動畫 */
.hamburger.active span:nth-child(1) {
  transform: rotate(45deg) translate(5px, 5px);
}
.hamburger.active span:nth-child(2) {
  opacity: 0;
}
.hamburger.active span:nth-child(3) {
  transform: rotate(-45deg) translate(6px, -6px);
}

/* === 手機版 RWD === */
@media (max-width: 768px) {
  /* 顯示漢堡按鈕 */
  .hamburger {
    display: flex;
  }

  /* 預設隱藏選單 */
  .header-nav {
    display: none;
    flex-direction: column;
    align-items: center;
    position: absolute;
    top: 60px;
    left: 0;
    width: 100%; /* ✅ 全螢幕寬度 */
    background: #ffd86e;
    padding: 1rem 0;
    box-shadow: 0 4px 6px rgba(0,0,0,0.1);
    z-index: 999;
  }

  /* 展開選單 */
  .header-nav.open {
    display: flex;
  }
}
</style>
