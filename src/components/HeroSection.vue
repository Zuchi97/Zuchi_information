<template>
  <section id="home" class="section-primary">
    <div class="primary-content wrapper-content">
      <div class="wrapper-primary-text">
        <h2 class="primary__title section__title hero-animate hero-animate--1">
          Hi,there!<br><span class="section__title">我是</span><br>蔡宇軒
        </h2>
        <p class="primary__text hero-animate hero-animate--2">
          我是蔡宇軒，畢業於高雄科技大學資訊管理系。<br>
          專長為網頁設計、影像辨識與資料庫系統，<br>
          證照備有AI-900 AI 人工智慧基礎與電子工業丙級。<br>
          曾參加機器人商務開發競賽獲取獎項。
        </p>
        <a href="#works" class="primary__link-button link-button hero-animate hero-animate--3">View Works</a>
        <div class="primary__social hero-animate hero-animate--4">
          <a href="https://github.com/Zuchi97/" target="_blank" rel="noopener noreferrer">
            <img class="social-icon" src="@/assets/images/github.png" alt="Github" />
          </a>
          <img class="social-icon" src="@/assets/images/codepen.png" alt="Codepen" />
          <img class="social-icon" src="@/assets/images/facebook.png" alt="Facebook" />
          <img class="social-icon" src="@/assets/images/medium.png" alt="Medium" />
        </div>
      </div>
      <img class="primary__main-img hero-float" src="@/assets/images/headerimg.png" alt="主圖" />
    </div>
  </section>
</template>

<script>
export default {
  name: "HeroSection"
}
</script>

<style scoped>
/* 入場動畫 */
@keyframes fadeSlideUp {
  from {
    opacity: 0;
    transform: translateY(28px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.hero-animate {
  opacity: 0;
  animation: fadeSlideUp 0.7s ease forwards;
}

.hero-animate--1 { animation-delay: 0.15s; }
.hero-animate--2 { animation-delay: 0.4s; }
.hero-animate--3 { animation-delay: 0.65s; }
.hero-animate--4 { animation-delay: 0.85s; }

/* 圖片浮動 */
@keyframes float {
  0%, 100% { transform: translateY(0); }
  50%       { transform: translateY(-14px); }
}

.hero-float {
  animation: float 4s ease-in-out infinite;
}

/* 社群圖示 hover */
.social-icon {
  transition: transform 0.25s ease, filter 0.25s ease;
  cursor: pointer;
}

.social-icon:hover {
  transform: translateY(-5px) scale(1.15);
  filter: brightness(0.6);
}
</style>
