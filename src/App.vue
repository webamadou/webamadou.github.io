<template>
  <a class="skip-link" href="#content">{{ copy.skip }}</a>
  <header class="masthead">
    <div class="wrap masthead-inner">
      <a class="brand" href="#hero" :aria-label="copy.home">
        <span class="monogram" aria-hidden="true">ab</span><span>webamadou</span>
      </a>
      <nav :aria-label="copy.navigation">
        <a href="#portfolio">{{ copy.work }}</a><a href="#about">{{ copy.about }}</a><a href="#resume">{{ copy.experience }}</a>
        <a class="nav-contact" href="#contact">Contact <span aria-hidden="true">↗</span></a>
      </nav>
      <div class="language-switch" role="group" :aria-label="copy.language">
        <button v-for="(label, code) in languageNames" :key="code" type="button"
          :lang="code" :aria-label="label" :title="label" :aria-pressed="language === code"
          @click="selectLanguage(code)">{{ code.toUpperCase() }}</button>
      </div>
    </div>
  </header>

  <main id="content">
    <section id="hero" aria-labelledby="name">
      <div class="hero-scene">
        <img class="hero-art" src="./assets/img/amadou-at-desk.webp" :alt="copy.portrait" width="1448" height="1086" fetchpriority="high">
        <div class="wrap hero-inner">
          <div class="hero-copy">
            <p class="location mono"><span aria-hidden="true"></span>{{ copy.location }}</p>
            <h1 id="name">Papa Amadou<br><em>A. Ba</em></h1>
            <p class="role">{{ copy.role }}</p>
            <p class="intro">{{ copy.intro }}</p>
            <div class="hero-actions">
              <a class="button" href="#portfolio">{{ copy.explore }} <span aria-hidden="true">↓</span></a>
              <a class="quiet-link" href="#about">{{ copy.aboutLink }} <span aria-hidden="true">↗</span></a>
            </div>
          </div>
        </div>
      </div>
      <div class="hero-foot">
        <div class="wrap utility-row">
          <span class="availability"><i aria-hidden="true"></i>{{ copy.availability }}</span>
          <div class="profiles">
            <a href="https://github.com/webamadou">GitHub <span aria-hidden="true">↗</span></a>
            <a href="https://linkedin.com/in/webamadou">LinkedIn <span aria-hidden="true">↗</span></a>
          </div>
        </div>
      </div>
    </section>

    <section id="portfolio" class="paper section">
      <div class="wrap">
        <h2>{{ copy.workTitle.main }} <em>{{ copy.workTitle.accent }}</em></h2>
        <div class="projects">
          <details v-for="project in projects" :key="project.name" class="project">
            <summary>
              <span class="plate" :class="project.cover" aria-hidden="true">{{ project.mark }}</span>
              <span class="project-title"><span class="mono">{{ project.kind }}</span><strong>{{ project.name }}</strong></span>
              <span class="project-blurb">{{ project.description }}</span>
              <span class="toggle" aria-hidden="true"></span>
            </summary>
            <div class="project-notes">
              <ul><li v-for="note in project.notes" :key="note">{{ note }}</li></ul>
              <p v-if="project.stack" class="stack">{{ project.stack }}</p>
              <a v-if="project.url" class="project-link" :href="project.url">{{ copy.visit }} {{ project.name }} <span aria-hidden="true">↗</span></a>
            </div>
          </details>
        </div>
      </div>
    </section>

    <section id="about" class="section profile-section">
      <div class="wrap profile-grid">
        <figure class="profile-photo"><img :src="profilePhoto" width="320" height="360" :alt="copy.photo" loading="lazy"></figure>
        <div class="about-copy">
          <h2>{{ copy.aboutTitle.main }} <em>{{ copy.aboutTitle.accent }}</em></h2>
          <p class="lead">{{ copy.lead }}</p>
          <p>{{ copy.bio }}</p>
          <p>{{ copy.teams }}</p>
        </div>
      </div>
    </section>

    <section id="resume" class="section paper">
      <div class="wrap resume-grid">
        <div><h2>{{ copy.experience }}</h2>
          <div class="education"><h3 class="mono">{{ copy.education }}</h3><p>{{ copy.degree }}</p><small>Université Alioune Diop, Bambey<br>2006 – 2011</small></div>
        </div>
        <div class="jobs">
          <article v-for="job in copy.jobs" :key="job.title">
            <p class="mono">{{ job.dates }}</p><h3>{{ job.title }}</h3>
            <p>{{ job.detail }}</p>
          </article>
        </div>
      </div>
    </section>

    <footer id="contact" class="contact section">
      <div class="wrap">
        <h2>{{ copy.contactTitle.main }} <em>{{ copy.contactTitle.accent }}</em></h2>
        <p>{{ copy.contactIntro }}</p>
        <a class="email" href="mailto:paab26@live.fr">paab26@live.fr <span aria-hidden="true">↗</span></a>
        <div class="footer-row">
          <a href="tel:+221772693516">+221 77 269 35 16</a>
          <a href="https://www.google.com/maps/search/?api=1&amp;query=Dakar%2C+Senegal">{{ copy.location }} ↗</a>
          <div class="profiles"><a href="https://github.com/webamadou">GitHub</a><a href="https://gitlab.com/webamadou">GitLab</a><a href="https://linkedin.com/in/webamadou">LinkedIn</a><a href="https://x.com/webamadou">X</a></div>
          <a href="#hero">{{ copy.top }} ↑</a>
        </div>
      </div>
    </footer>
  </main>
</template>

<script setup>
import { computed, onMounted, onUnmounted, ref, watchEffect } from 'vue'
import en from './locales/en.json'
import fr from './locales/fr.json'

const translations = { en, fr }
const languageNames = { en: 'English', fr: 'Français' }
const preferenceKey = 'webamadou-language'
const profilePhoto = process.env.BASE_URL + 'assets/img/my-profile-img.jpeg'
const projectIndex = [
  { name: 'Comparek', mark: 'Ck', cover: 'comparek', url: 'https://comparek.sn/' },
  { name: 'Ndawli', mark: 'N', cover: 'ndawli' },
  { name: 'GuideCV', mark: 'G', cover: 'guidecv', url: 'https://guidecv.com/' },
  { name: 'Immoplus Sablux', mark: 'Is', cover: 'immoplus', url: 'https://immoplussablux.com/' },
]

function initialLanguage() {
  const requested = new URL(window.location.href).searchParams.get('lang')
  if (requested === 'fr' || requested === 'en') return requested

  try {
    if (localStorage.getItem(preferenceKey) === 'fr') return 'fr'
  } catch {
    // Storage can be disabled while the language switch is still available.
  }
  return 'en'
}

const language = ref(initialLanguage())
const copy = computed(() => translations[language.value])
const projects = computed(() => projectIndex.map(project => ({
  ...project,
  ...copy.value.projects[project.cover]
})))

function selectLanguage(code) {
  language.value = code
  const url = new URL(window.location.href)
  url.searchParams.set('lang', code)
  window.history.replaceState(window.history.state, '', url)
  try {
    localStorage.setItem(preferenceKey, code)
  } catch {
    // The URL retains the choice when storage is unavailable.
  }
}

function syncLanguageFromUrl() {
  language.value = initialLanguage()
}

onMounted(() => window.addEventListener('popstate', syncLanguageFromUrl))
onUnmounted(() => window.removeEventListener('popstate', syncLanguageFromUrl))

watchEffect(() => {
  document.documentElement.lang = language.value
  document.title = 'Papa Amadou A. BA — ' + copy.value.role
  document.querySelector('meta[name="description"]').content = copy.value.metaDescription
})
</script>

<style src="./assets/css/main.css"></style>
