<template>
  <div id="app">
    <AppHeader />
    <main>
      <HeroSection />
      <!-- <WorksSection /> -->
      <AboutSection />
    </main>
  </div>
</template>

<script>
import AppHeader from "./components/AppHeader.vue"
import HeroSection from "./components/HeroSection.vue"
import AboutSection from "./components/AboutSection.vue"

export default {
  name: "App",
  components: { AppHeader, AboutSection, HeroSection }
}
</script>