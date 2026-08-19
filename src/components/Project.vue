<template>
  <section id="projects" class="projects-section">
    <div class="projects-container">

      <!-- HEADER -->
      <div class="projects-heading">
        <span class="projects-number">02</span>

        <span class="projects-label">
          SELECTED WORK
        </span>

        <h2>
          Things I've<br />
          <em>built.</em>
        </h2>
      </div>


      <!-- PROJECT GRID -->
      <div class="projects-grid">

        <article
          v-for="project in projects"
          :key="project.id"
          class="project-card"
        >

          <!-- PROJECT IMAGE -->
          <div class="project-image">
            <img
              :src="project.image"
              :alt="project.title"
            />
          </div>


          <!-- PROJECT CONTENT -->
          <div class="project-content">

            <!-- TITLE -->
            <div class="project-title-row">

              <div>
                <span class="project-number">
                  {{ project.id }}
                </span>

                <h3>
                  {{ project.title }}
                </h3>
              </div>

              <span class="project-year">
                {{ project.year }}
              </span>

            </div>


            <!-- DESCRIPTION -->
            <p class="project-description">
              {{ project.desc }}
            </p>


            <!-- TECHNOLOGY -->
            <div class="tech-tags">

              <span
                v-for="tech in project.tools"
                :key="tech"
              >
                {{ tech }}
              </span>

            </div>


            <!-- BOTTOM -->
            <div class="project-bottom">

              <a
                :href="project.link"
                target="_blank"
                rel="noopener noreferrer"
                class="project-link"
              >
                <span>VIEW PROJECT</span>
                <span class="arrow">↗</span>
              </a>

            </div>

          </div>

        </article>

      </div>

    </div>
  </section>
</template>


<script setup>

import { ref } from 'vue'

const projects = ref([

  {
    id: '01',
    image: '/perpus.png', // Hapus kata "public"
    title: 'MyPerpus Yadika',
    desc: 'Sistem perpustakaan berbasis web untuk membantu pengelolaan dan akses informasi perpustakaan.',
    tools: [
      'HTML',
      'CSS',
      'JavaScript',
      'Git',
      'GitHub',
      'Vercel'
    ],
    year: '2026',
    link: 'https://myperpus-yadika.vercel.app/'
  },

  {
    id: '02',
    image: '/download.png', // Hapus kata "public"
    title: 'Presensi Siswa Dashboard',
    desc: 'Sistem absensi dan dashboard manajemen siswa dengan interface yang clean dan mudah digunakan.',
    tools: [
      'PHP Native',
      'Bootstrap',
      'MySQL'
    ],
    year: '2026',
    link: '#'
  },

  {
    id: '03',
    image: '/projects/tera.png', // Ini sudah benar asalkan file tera.png ada di dalam folder public/projects/
    title: 'Tera Mobile Branding',
    desc: 'Brand identity dan desain logo untuk merk handphone fiktif "Tera".',
    tools: [
      'Canva',
      'UI/UX',
      'Graphic Design'
    ],
    year: '2026',
    link: '#'
  }

])

</script>


<style scoped>

/* =====================================
   PROJECT SECTION
===================================== */

.projects-section {
  position: relative;
  padding: 120px 30px;

  background:
    linear-gradient(
      rgba(239, 225, 198, 0.45),
      rgba(239, 225, 198, 0.45)
    ),
    #f6eddb;

  color: #704b32;

  font-family:
    Georgia,
    'Times New Roman',
    serif;
}


/* =====================================
   CONTAINER
===================================== */

.projects-container {
  width: min(1200px, 100%);
  margin: auto;
}


/* =====================================
   HEADER
===================================== */

.projects-heading {
  margin-bottom: 60px;
  position: relative;
}

.projects-number {
  display: block;

  font-size: 14px;
  letter-spacing: 4px;

  color: #a56e48;

  margin-bottom: 12px;
}

.projects-label {
  display: inline-block;

  font-size: 13px;
  font-weight: bold;

  letter-spacing: 3px;

  color: #8c674b;

  margin-bottom: 15px;
}

.projects-heading h2 {
  margin: 0;

  font-size: clamp(45px, 7vw, 85px);

  line-height: 0.95;

  font-weight: 500;

  letter-spacing: -3px;

  color: #6f4b32;
}

.projects-heading h2 em {
  font-weight: normal;

  color: #a76e47;
}


/* =====================================
   PROJECT GRID
===================================== */

.projects-grid {
  display: grid;

  grid-template-columns:
    repeat(2, minmax(0, 1fr));

  gap: 30px;
}


/* =====================================
   PROJECT CARD
===================================== */

.project-card {
  background: #f8f0df;

  border: 1px solid #b98760;

  box-shadow:
    6px 6px 0 rgba(126, 81, 51, 0.12);

  overflow: hidden;

  transition:
    transform 0.3s ease,
    box-shadow 0.3s ease;
}

.project-card:hover {
  transform: translateY(-7px);

  box-shadow:
    10px 12px 0 rgba(126, 81, 51, 0.14);
}


/* =====================================
   PROJECT IMAGE
===================================== */

.project-image {
  position: relative;
  width: 100%;
  
  /* aspect-ratio dihapus agar kotak tidak memaksakan tinggi tertentu */
  /* padding dan background dihapus agar gambar full menyentuh garis tepi */
  
  overflow: hidden;
  border-bottom: 1px solid #b98760;
}

.project-image img {
  display: block;
  width: 100%;
  height: auto; /* Mengubah jadi auto agar tinggi proporsional dengan gambar asli */
  object-fit: cover; /* Gambar akan terisi penuh dari ujung ke ujung */
  transition: transform 0.5s ease;
}

.project-card:hover .project-image img {
  transform: scale(1.03);
}


/* =====================================
   PROJECT CONTENT
===================================== */

.project-content {
  padding: 28px;
}


/* =====================================
   TITLE
===================================== */

.project-title-row {
  display: flex;

  justify-content: space-between;

  align-items: flex-start;

  gap: 20px;

  margin-bottom: 18px;
}

.project-title-row .project-number {
  display: block;

  font-size: 12px;

  letter-spacing: 3px;

  color: #a96f48;

  margin-bottom: 7px;
}

.project-title-row h3 {
  margin: 0;

  font-size: 28px;

  font-weight: 500;

  color: #6e4930;

  line-height: 1.1;
}

.project-year {
  padding: 8px 12px;

  border: 1px solid #b98760;

  font-size: 12px;

  letter-spacing: 2px;

  color: #80573b;

  white-space: nowrap;
}


/* =====================================
   DESCRIPTION
===================================== */

.project-description {
  margin: 0 0 22px;

  font-family:
    Arial,
    Helvetica,
    sans-serif;

  font-size: 14px;

  line-height: 1.7;

  color: #87664f;
}


/* =====================================
   TECHNOLOGY TAGS
===================================== */

.tech-tags {
  display: flex;

  flex-wrap: wrap;

  gap: 8px;

  margin-bottom: 28px;
}

.tech-tags span {
  display: inline-block;

  padding: 9px 13px;

  border: 1px solid #bd8a62;

  background: #f4e8d2;

  color: #81573c;

  font-size: 11px;

  letter-spacing: 1px;

  text-transform: uppercase;

  transition:
    background 0.2s ease,
    color 0.2s ease;
}

.tech-tags span:hover {
  background: #805638;

  color: #f8edda;
}


/* =====================================
   BOTTOM
===================================== */

.project-bottom {
  display: flex;

  align-items: center;

  justify-content: flex-end;

  padding-top: 20px;

  border-top: 1px solid #d1b18d;
}


/* =====================================
   PROJECT LINK
===================================== */

.project-link {
  display: inline-flex;

  align-items: center;

  gap: 8px;

  color: #70472e;

  text-decoration: none;

  font-size: 12px;

  font-weight: bold;

  letter-spacing: 1.5px;

  transition:
    color 0.2s ease,
    gap 0.2s ease;
}

.project-link:hover {
  color: #b36d42;

  gap: 13px;
}

.arrow {
  font-size: 18px;

  line-height: 1;
}


/* =====================================
   TABLET
===================================== */

@media (max-width: 850px) {

  .projects-section {
    padding: 90px 20px;
  }

  .projects-grid {
    grid-template-columns: 1fr;
  }

}


/* =====================================
   MOBILE
===================================== */

@media (max-width: 600px) {

  .projects-section {
    padding: 70px 15px;
  }

  .projects-heading {
    margin-bottom: 40px;
  }

  .projects-heading h2 {
    font-size: 50px;

    letter-spacing: -2px;
  }

  .project-content {
    padding: 20px;
  }

  .project-title-row {
    flex-direction: column;
  }

  .project-title-row h3 {
    font-size: 24px;
  }

  .project-year {
    align-self: flex-start;
  }

  .project-bottom {
    justify-content: flex-start;
  }

}

</style>