<template>
  <section id="journey" class="journey-section">
    <div class="journey-container">

      <!-- HEADER -->
      <div class="section-heading journey-heading">
        <span class="section-label">MY JOURNEY</span>

        <h2>
          From learning
          <em>to creating.</em>
        </h2>

        <p>
          A journey of learning, experimenting, and building
          digital projects along the way.
        </p>
      </div>


      <!-- JOURNEY + TECH -->
      <div class="journey-grid">

        <!-- JOURNEY -->
        <div class="journey-card">

          <div class="journey-card-header">
            <span>01 — EXPERIENCE</span>
            <i class="bi bi-arrow-down-right"></i>
          </div>

          <div class="timeline">

            <div
              v-for="(level, index) in journey"
              :key="index"
              class="timeline-item"
            >

              <div class="timeline-number">
                {{ level.level }}
              </div>

              <div class="timeline-line">
                <span></span>
              </div>

              <div class="timeline-content">
                <small>STEP {{ level.level }}</small>

                <h3>
                  {{ level.title }}
                </h3>

                <p>
                  {{ level.description }}
                </p>
              </div>

            </div>

          </div>

        </div>


        <!-- TECH STACK -->
        <div class="tech-card">

          <div class="tech-card-header">
            <span>02 — TECHNOLOGY</span>
            <i class="bi bi-code-slash"></i>
          </div>

          <div
            v-for="(stack, key) in techStacks"
            :key="key"
            class="tech-category"
          >

            <div class="tech-category-title">
              <span>{{ key }}</span>
              <small>{{ stack.length }} skills</small>
            </div>

            <div class="tech-items">

              <span
                v-for="item in stack"
                :key="item"
                class="tech-chip"
              >
                {{ item }}
              </span>

            </div>

          </div>

        </div>

      </div>

    </div>
  </section>
</template>


<script setup>
import { ref } from 'vue'

const journey = ref([
  {
    level: '01',
    title: 'Start Learning',
    description: 'Started exploring programming and digital technology.'
  },
  {
    level: '02',
    title: 'Web Development',
    description: 'Learned HTML, CSS, JavaScript, PHP, and basic web development.'
  },
  {
    level: '03',
    title: 'Building Projects',
    description: 'Started creating websites and small digital projects.'
  },
  {
    level: '04',
    title: 'Portfolio Development',
    description: 'Built a personal portfolio to showcase skills and projects.'
  },
  {
    level: '05',
    title: 'Professional Experience',
    description: 'Continuing to improve skills and prepare for professional work.'
  }
])

const techStacks = ref({
  Frontend: ['HTML', 'CSS', 'JavaScript', 'Vue.js'],
  Backend: ['PHP Native', 'node,js',],
  Database: ['MySQL'],
  Tools: ['VS Code', 'Git', 'GitHub', 'Vercel', 'Canva']
})
</script>