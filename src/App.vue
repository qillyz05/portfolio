<template>
  <div class="retro-container">
    <Navbar />

    <main class="content-wrapper">
      <Hero />
      <About />
      <Projects />
      <JourneyTech />
      <DesignStats />
      <Contact />
    </main>
  </div>
</template>

<script setup>
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import About from './components/About.vue'
import Projects from './components/Project.vue'
import JourneyTech from './components/JourneyTech.vue'
import DesignStats from './components/DesignStats.vue'
import Contact from './components/Contact.vue'
</script>