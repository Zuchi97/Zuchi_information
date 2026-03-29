<template>
  <section id="about" class="section-about">
    <div class="secondary-content wrapper-content">
      <h2 class="secondary__title section__title">About</h2>
      <div class="wrapper-about">
        <img class="about__img" src="@/assets/images/me.png" alt="關於我圖片" />
        <div class="wrapper-about-text">
          <p>
            專長為網頁設計、影像辨識與資料庫系統，證照備有AI-900 AI 人工智慧基礎與電子工業丙級。</br>
            曾參加機器人商務開發競賽獲取獎項，最近正在學習Vue的開發以及AI輔助工具。
          </p>
          <div class="about__title">Used Technologies</div>
          <ul class="about__skill-list">
            <li v-for="(skill, index) in skills" :key="index" class="about__skill-item">{{ skill }}</li>
          </ul>
          <div class="about__title">Learning now</div>
          <ul class="about__skill-list">
            <li v-for="(learn, index) in learning" :key="index" class="about__skill-item">{{ learn }}</li>
          </ul>
          <a href="#" class="about__link-button link-button">More About Me</a>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: "AboutSection",
  data() {
    return {
      skills: ["Git/Github", "HTML", "CSS", "JavaScript"],
      learning: ["Vue", "UI/UX", "AI Tools"]
    }
  }
}
</script>
