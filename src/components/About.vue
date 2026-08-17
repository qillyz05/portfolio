<template>
  <section id="about" class="about-section">
    <div class="about-container">

      <div class="about-heading">
        <span class="about-number">01</span>

        <span class="about-label">
          ABOUT ME
        </span>

        <h2>
          A little bit<br />
          <em>about me.</em>
        </h2>
      </div>
      <div class="about-grid">

        <!-- PROFILE -->
        <div class="profile-text">

          <p class="intro">
            Halo! Saya <strong>Aqila Syakir</strong>, seorang
            web developer yang memiliki ketertarikan pada
            pengembangan website, UI design, dan teknologi modern.
          </p>

          <p>
            Saya senang membuat website yang tidak hanya
            berfungsi dengan baik, tetapi juga memiliki tampilan
            yang menarik, sederhana, dan nyaman digunakan.
          </p>

          <ul class="interest-list">
            <li>
              <span>01</span>
              Web Development
            </li>

            <li>
              <span>02</span>
              UI/UX & Graphic Design
            </li>

            <li>
              <span>03</span>
              Problem Solving
            </li>

            <li>
              <span>04</span>
              Modern Technology
            </li>
          </ul>

        </div>

        <!-- SKILLS -->
        <div class="skills-card">

          <div class="skills-header">
            <span>MY SKILLS</span>
            <span>08 ITEMS</span>
          </div>

          <div
            v-for="(skill, index) in skills"
            :key="index"
            class="skill-item"
          >

            <div class="skill-info">
              <span class="skill-number">
                0{{ index + 1 }}
              </span>

              <span class="skill-name">
                {{ skill.name }}
              </span>
            </div>

            <div class="skill-bar">
              <div
                class="skill-fill"
                :style="{ width: skill.percent + '%' }"
              ></div>
            </div>

            <span class="skill-percent">
              {{ skill.percent }}%
            </span>

          </div>

        </div>

      </div>

    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const skills = ref([
  { name: 'HTML', percent: 90 },
  { name: 'CSS', percent: 85 },
  { name: 'JavaScript', percent: 75 },
  { name: 'Vue.js', percent: 75 },
  { name: 'PHP', percent: 75 },
  { name: 'MySQL', percent: 75 },
  { name: 'Git', percent: 80 },
  { name: 'Canva', percent: 90 }
])
</script>