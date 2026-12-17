<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

const cvUrl = '/umedkhasanovCV.pdf'
const cvDownloadName = 'Umedchon-Khasanov-CV.pdf'

const skills = [
  { title: 'Design', items: ['Figma', 'UI/UX design', 'Brand identity', 'Adobe Photoshop, Illustrator', 'After Effects, Premiere Pro'] },
  { title: 'Development', items: ['HTML, CSS', 'Java, Spring Boot', 'SQL, REST APIs', 'Docker, Git'] }
]

type Category = 'Backend' | 'Design'
const filters: Array<'All' | Category> = ['All', 'Design', 'Backend']
const activeFilter = ref<'All' | Category>('All')

const projects: Array<{ name: string; category: Category; description: string; tech: string[]; link?: string; note?: string }> = [
  {
    name: 'Creato',
    category: 'Design',
    description: 'Online student gallery where students showcase creative work and employers discover talent. Group project (IDM3). I designed the brand identity and UI.',
    tech: ['Figma', 'Brand identity', 'UI/UX'],
  },
  {
    name: 'TicketStream',
    category: 'Backend',
    description: 'Secure ticket booking REST API with JWT authentication and role-based access, request validation and data access through Spring Data JPA.',
    tech: ['Java 21', 'Spring Boot 4', 'Spring Data JPA', 'Spring Security'],
    link: 'https://github.com/umed-khasanov/TicketStream-Secure-Ticket-Booking-REST-API'
  },
  {
    name: 'GradeTracker',
    category: 'Backend',
    description: 'REST API for managing student academic records: CRUD operations, validation, centralised exception handling and a clean layered architecture.',
    tech: ['Java', 'Spring Boot', 'Spring Data JPA'],
    link: 'https://github.com/umed-khasanov/gradetracker'
  }
]

const creato = {
  overview: 'Creato is a showcase platform for TUS students. Students publish their creative work and submit it to themed showcases, administrators review it, and employers browse and save the projects they like.',
  role: 'I created the brand identity and designed the whole UI, covering the student, administrator and employer flows.',
  roles: [
    { title: 'Student', text: 'Create, edit and delete projects, submit them to open showcases and follow each status from draft to approved.' },
    { title: 'Administrator', text: 'Create and manage showcases, review the submission queue, approve, reject or remove work.' },
    { title: 'Employer', text: 'Browse student projects, save the interesting ones and manage the saved list.' }
  ],
  details: 'The prototype covers the full journey in each role, including empty states, form errors, confirmation pop-ups and success messages.'
}

const visibleProjects = computed(() =>
  activeFilter.value === 'All' ? projects : projects.filter((p) => p.category === activeFilter.value)
)

const education = [
  {
    period: '2024 — 2028',
    title: 'BSc (Hons) Creative Digital Computing',
    org: 'Technological University of the Shannon (TUS)',
    location: 'Limerick',
    points: [
      'Coursework covers UI/UX design and interactive media.',
      'Also studying Java backend development: Spring Boot, Spring Data JPA and Docker.'
    ]
  }
]

const experience = [
  {
    period: 'From January 2027',
    title: 'Design Intern',
    org: 'VMotion IT Solutions',
    url: 'https://vmotionitsolutions.com/',
    location: 'Limerick',
    points: [
      'UI/UX, social media and marketing design.'
    ]
  },
  {
    period: 'May 2025 — Present',
    title: 'Commis Chef',
    org: "Rosie's Bar",
    location: 'Aghada, Co. Cork',
    points: [
      'Prep, cook and plate dishes as part of the kitchen team in a busy restaurant, keeping to food safety standards during service.'
    ]
  },
  {
    period: 'Oct 2023 — Feb 2024',
    title: 'Sales Assistant',
    org: 'Penneys',
    location: 'Killarney, Co. Kerry',
    points: [
      'Served customers on the shop floor and at the till.',
      'Kept stock replenished and the floor organised during peak trading.'
    ]
  }
]

const contactForm = ref({ name: '', email: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'sent' | 'error'>('idle')

const handleFormSubmit = async () => {
  formStatus.value = 'sending'
  try {
    const res = await fetch('https://formspree.io/f/meeylyrr', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', Accept: 'application/json' },
      body: JSON.stringify(contactForm.value)
    })
    if (!res.ok) throw new Error(`Formspree responded with ${res.status}`)
    formStatus.value = 'sent'
    contactForm.value = { name: '', email: '', message: '' }
  } catch (error) {
    console.error(error)
    formStatus.value = 'error'
  }
}

const activeSection = ref('top')
let observer: IntersectionObserver | null = null

onMounted(() => {
  observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) activeSection.value = entry.target.id
    })
  }, { rootMargin: '-30% 0px -60% 0px' })
  document.querySelectorAll('section[id]').forEach((section) => observer?.observe(section))
})

onUnmounted(() => observer?.disconnect())
</script>

<template>
  <div class="page">
    <header class="topbar">
      <a href="#top" class="brand">Umedchon Khasanov<span class="brand-dot" aria-hidden="true"></span></a>
      <nav class="nav" aria-label="Sections">
        <a href="#work" :class="{ active: activeSection === 'work' }">Work</a>
        <a href="#skills" :class="{ active: activeSection === 'skills' }">Skills</a>
        <a href="#resume" :class="{ active: activeSection === 'resume' }">Resume</a>
        <a href="#contact" :class="{ active: activeSection === 'contact' }">Contact</a>
      </nav>
    </header>

    <main class="content">
      <section id="top" class="hero">
        <p class="eyebrow">Creative Digital Computing / TUS Midwest / Limerick</p>
        <h1 class="hero-name">Umedchon<br />Khasanov<span class="hero-dot" aria-hidden="true">.</span></h1>
        <div class="hero-grid">
          <p class="hero-text">
            I design interfaces and brand identities that are clear and easy to use. I also write Java and Spring Boot code, so my designs take into account how software is actually built.
          </p>
          <div class="hero-side">
            <p class="availability">
              <span class="availability-dot" aria-hidden="true"></span>
              Design intern at VMotion IT Solutions from January 2027
            </p>
            <div class="hero-links">
              <a :href="cvUrl" target="_blank" rel="noopener noreferrer" class="btn btn--solid">View CV</a>
              <a href="https://github.com/umed-khasanov" target="_blank" rel="noopener noreferrer" class="btn">GitHub</a>
              <a href="https://www.linkedin.com/in/umed-khasanov-6b5770303" target="_blank" rel="noopener noreferrer" class="btn">LinkedIn</a>
              <a href="https://www.behance.net/umedkhasanov" target="_blank" rel="noopener noreferrer" class="btn">Behance</a>
            </div>
          </div>
        </div>
      </section>

      <section id="work" class="block">
        <div class="block-head">
          <h2 class="block-title">Selected work</h2>
          <div class="filters" role="group" aria-label="Filter projects">
            <button
              v-for="f in filters"
              :key="f"
              type="button"
              class="filter"
              :class="{ active: activeFilter === f }"
              @click="activeFilter = f"
            >{{ f }}</button>
          </div>
        </div>

        <ol class="projects">
          <li v-for="(project, i) in visibleProjects" :key="project.name" class="project">
            <span class="project-no">{{ String(i + 1).padStart(2, '0') }}</span>
            <div class="project-main">
              <h3 class="project-name">{{ project.name }}</h3>
              <p class="project-desc">{{ project.description }}</p>
              <p class="project-tech">{{ project.tech.join(' / ') }}</p>
              <details v-if="project.name === 'Creato'" class="case">
                <summary>View case study</summary>
                <p>{{ creato.overview }}</p>
                <p><strong>My role.</strong> {{ creato.role }}</p>
                <dl>
                  <template v-for="role in creato.roles" :key="role.title">
                    <dt>{{ role.title }}</dt>
                    <dd>{{ role.text }}</dd>
                  </template>
                </dl>
                <p>{{ creato.details }}</p>
              </details>
            </div>
            <div class="project-side">
              <span class="project-cat">{{ project.category }}</span>
              <a v-if="project.link" :href="project.link" target="_blank" rel="noopener noreferrer" class="project-link">Source code ↗</a>
              <template v-else-if="project.name === 'Creato'">
                <a href="https://www.behance.net/gallery/258414033/Creato-Brand-Identity" target="_blank" rel="noopener noreferrer" class="project-link">Brand identity ↗</a>
                <a href="https://www.behance.net/gallery/258403921/Online-Showcase-Platform-for-Student-Creative-Work" target="_blank" rel="noopener noreferrer" class="project-link">Platform design ↗</a>
              </template>
              <span v-else class="project-note">{{ project.note }}</span>
            </div>
          </li>
        </ol>
      </section>

      <section id="skills" class="block">
        <h2 class="block-title">Skills</h2>
        <div class="skills">
          <div v-for="group in skills" :key="group.title" class="skill-col">
            <h3 class="skill-title">{{ group.title }}</h3>
            <ul class="skill-list">
              <li v-for="item in group.items" :key="item">{{ item }}</li>
            </ul>
          </div>
        </div>
      </section>

      <section id="resume" class="block">
        <div class="block-head">
          <h2 class="block-title">Resume</h2>
          <a :href="cvUrl" :download="cvDownloadName" class="btn btn--solid">Download CV (PDF)</a>
        </div>

        <h3 class="sub-title">Education</h3>
        <ol class="timeline">
          <li v-for="item in education" :key="item.title" class="timeline-item">
            <span class="timeline-date">{{ item.period }}</span>
            <div>
              <h4 class="timeline-title">{{ item.title }}</h4>
              <p class="timeline-org">{{ item.org }}, {{ item.location }}</p>
              <ul class="timeline-points">
                <li v-for="point in item.points" :key="point">{{ point }}</li>
              </ul>
            </div>
          </li>
        </ol>

        <h3 class="sub-title">Experience</h3>
        <ol class="timeline">
          <li v-for="job in experience" :key="job.title + job.org" class="timeline-item">
            <span class="timeline-date">{{ job.period }}</span>
            <div>
              <h4 class="timeline-title">{{ job.title }}</h4>
              <p class="timeline-org">
                <a v-if="job.url" :href="job.url" target="_blank" rel="noopener noreferrer" class="inline-link">{{ job.org }}</a>
                <template v-else>{{ job.org }}</template>, {{ job.location }}
              </p>
              <ul class="timeline-points">
                <li v-for="point in job.points" :key="point">{{ point }}</li>
              </ul>
            </div>
          </li>
        </ol>
      </section>

      <section id="contact" class="block">
        <h2 class="block-title">Contact</h2>
        <div class="contact-grid">
          <p class="contact-text">
            From January 2027 I'm on a design placement at VMotion IT Solutions. If you want to talk about a design project or a future opportunity, send me a message or email
            <a href="mailto:humed256@gmail.com" class="inline-link">humed256@gmail.com</a>.
          </p>

          <form @submit.prevent="handleFormSubmit" class="form">
            <label class="label" for="name">Name</label>
            <input v-model="contactForm.name" class="input" id="name" name="name" type="text" autocomplete="name" required />

            <label class="label" for="email">Email</label>
            <input v-model="contactForm.email" class="input" id="email" name="email" type="email" autocomplete="email" required />

            <label class="label" for="message">Message</label>
            <textarea v-model="contactForm.message" class="input" id="message" name="message" rows="5" required></textarea>

            <button type="submit" class="btn btn--solid submit" :disabled="formStatus === 'sending'">
              {{ formStatus === 'sending' ? 'Sending…' : 'Send message' }}
            </button>

            <p v-if="formStatus === 'sent'" class="status" role="status">Message sent. I'll reply to the email address you gave.</p>
            <p v-else-if="formStatus === 'error'" class="status status--error" role="alert">
              Your message didn't send. Try again, or email me at
              <a href="mailto:humed256@gmail.com" class="inline-link">humed256@gmail.com</a>.
            </p>
          </form>
        </div>
      </section>
    </main>

    <footer class="footer">
      <p>Umedchon Khasanov, Limerick and Cork, Ireland</p>
      <p>Designed in Figma, built with Vue.js, deployed on Vercel.</p>
    </footer>
  </div>
</template>

<style scoped>
.page { max-width: 1120px; margin: 0 auto; padding: 0 32px; }

.topbar {
  position: sticky; top: 0; z-index: 10;
  display: flex; justify-content: space-between; align-items: center;
  padding: 20px 0; background: var(--paper); border-bottom: 1px solid var(--ink);
}
.brand { font-family: var(--font-head); font-weight: 700; font-size: 17px; letter-spacing: -0.01em; }
.brand-dot { display: inline-block; width: 8px; height: 8px; margin-left: 4px; border-radius: 50%; background: var(--orange); }
.nav { display: flex; gap: 28px; font-size: 14px; }
.nav a { color: var(--muted); padding-bottom: 2px; border-bottom: 1px solid transparent; }
.nav a:hover, .nav a.active { color: var(--ink); border-bottom-color: var(--orange); }

.hero { padding: 88px 0 72px; }
.eyebrow { font-size: 12px; letter-spacing: 0.14em; text-transform: uppercase; color: var(--muted); margin-bottom: 28px; }
.hero-name {
  font-family: var(--font-head); font-weight: 700;
  font-size: clamp(52px, 11vw, 132px); line-height: 0.95; letter-spacing: -0.04em;
}
.hero-dot { color: var(--orange); }
.hero-grid { display: grid; grid-template-columns: 1.2fr 1fr; gap: 56px; margin-top: 56px; align-items: start; }
.hero-text { font-size: 20px; line-height: 1.55; max-width: 560px; }
.availability { display: flex; align-items: center; gap: 10px; font-size: 14px; margin-bottom: 22px; }
.availability-dot { width: 9px; height: 9px; border-radius: 50%; background: var(--orange); flex-shrink: 0; }
.hero-links { display: flex; flex-wrap: wrap; gap: 10px; }

.btn {
  display: inline-block; padding: 10px 18px; font-size: 14px; font-weight: 500; font-family: var(--font-body);
  border: 1px solid var(--ink); background: transparent; color: var(--ink); cursor: pointer;
  transition: background 0.15s, color 0.15s;
}
.btn:hover { background: var(--ink); color: var(--paper); }
.btn--solid { background: var(--ink); color: var(--paper); }
.btn--solid:hover { background: var(--cobalt); border-color: var(--cobalt); }
.btn:disabled { opacity: 0.6; cursor: default; }

.block { padding: 72px 0; border-top: 1px solid var(--ink); }
.block-head { display: flex; justify-content: space-between; align-items: center; gap: 16px; flex-wrap: wrap; margin-bottom: 40px; }
.block-title { font-family: var(--font-head); font-weight: 600; font-size: 14px; letter-spacing: 0.14em; text-transform: uppercase; }
.block > .block-title { margin-bottom: 40px; }
.block-head .block-title { margin-bottom: 0; }

.filters { display: flex; gap: 6px; }
.filter {
  padding: 6px 14px; font-size: 13px; font-family: var(--font-body);
  background: transparent; border: 1px solid var(--line); color: var(--muted); cursor: pointer;
}
.filter:hover { border-color: var(--ink); color: var(--ink); }
.filter.active { background: var(--ink); border-color: var(--ink); color: var(--paper); }

.projects { list-style: none; }
.project {
  display: grid; grid-template-columns: 56px 1fr 180px; gap: 24px;
  padding: 32px 0; border-top: 1px solid var(--line);
}
.project:last-child { border-bottom: 1px solid var(--line); }
.project-no { font-family: var(--font-head); font-size: 14px; color: var(--muted); padding-top: 6px; }
.project-name { font-family: var(--font-head); font-weight: 600; font-size: 30px; letter-spacing: -0.02em; line-height: 1.15; }
.project-desc { margin-top: 10px; max-width: 620px; color: var(--ink); }
.project-tech { margin-top: 14px; font-size: 13px; color: var(--muted); }
.project-side { display: flex; flex-direction: column; align-items: flex-end; gap: 12px; padding-top: 8px; }
.project-cat { font-size: 12px; letter-spacing: 0.1em; text-transform: uppercase; color: var(--muted); }
.project-link { font-size: 14px; border-bottom: 1px solid var(--orange); padding-bottom: 1px; }
.project-link:hover { color: var(--cobalt); border-bottom-color: var(--cobalt); }
.project-note { font-size: 13px; color: var(--muted); }

.case { margin-top: 18px; max-width: 620px; }
.case summary { cursor: pointer; width: fit-content; font-size: 14px; border-bottom: 1px solid var(--orange); }
.case p, .case dl { margin-top: 14px; font-size: 15px; }
.case dt { font-weight: 600; margin-top: 10px; }

.skills { display: grid; grid-template-columns: repeat(2, 1fr); gap: 40px; }
.skill-title { font-family: var(--font-head); font-weight: 600; font-size: 20px; margin-bottom: 16px; }
.skill-list { list-style: none; }
.skill-list li { padding: 8px 0; border-top: 1px solid var(--line); font-size: 15px; }

.sub-title { font-family: var(--font-head); font-weight: 600; font-size: 20px; margin: 8px 0 18px; }
.timeline { list-style: none; margin-bottom: 40px; }
.timeline-item { display: grid; grid-template-columns: 200px 1fr; gap: 24px; padding: 20px 0; border-top: 1px solid var(--line); }
.timeline-date { font-size: 14px; color: var(--muted); }
.timeline-title { font-size: 17px; font-weight: 600; }
.timeline-org { font-size: 14px; color: var(--muted); margin: 2px 0 10px; }
.timeline-points { padding-left: 18px; font-size: 15px; }
.timeline-points li { margin-bottom: 4px; }

.contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 56px; align-items: start; }
.contact-text { font-size: 20px; line-height: 1.55; max-width: 480px; }
.inline-link { border-bottom: 1px solid var(--orange); }
.inline-link:hover { color: var(--cobalt); }
.form { display: flex; flex-direction: column; }
.label { font-size: 12px; letter-spacing: 0.1em; text-transform: uppercase; color: var(--muted); margin: 16px 0 6px; }
.label:first-of-type { margin-top: 0; }
.input {
  width: 100%; padding: 12px 14px; font-family: var(--font-body); font-size: 15px;
  background: transparent; border: 1px solid var(--ink); color: var(--ink); border-radius: 0; resize: vertical;
}
.input:focus { border-color: var(--cobalt); }
.submit { align-self: flex-start; margin-top: 22px; }
.status { margin-top: 14px; font-size: 14px; }
.status--error { color: #B3261E; }

.footer {
  display: flex; justify-content: space-between; gap: 16px; flex-wrap: wrap;
  padding: 28px 0 40px; border-top: 1px solid var(--ink); font-size: 13px; color: var(--muted);
}

@media (max-width: 860px) {
  .page { padding: 0 20px; }
  .hero { padding: 56px 0 48px; }
  .hero-grid, .contact-grid { grid-template-columns: 1fr; gap: 32px; }
  .skills { grid-template-columns: 1fr; gap: 32px; }
  .project { grid-template-columns: 36px 1fr; }
  .project-side { grid-column: 2; flex-direction: row; align-items: center; gap: 18px; padding-top: 0; }
  .timeline-item { grid-template-columns: 1fr; gap: 6px; }
  .nav { gap: 16px; }
  .block { padding: 48px 0; }
}
@media (max-width: 520px) {
  .nav a:nth-child(2) { display: none; }
  .brand { font-size: 15px; }
  .hero-text, .contact-text { font-size: 18px; }
}
</style>
