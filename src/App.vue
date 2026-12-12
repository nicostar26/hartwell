<script setup>
import { computed, ref } from 'vue'
import bathroomComparison from './assets/bathroom-before-after.jpg'
import BaseButton from './components/BaseButton.vue'
import SectionHeading from './components/SectionHeading.vue'
import SiteFooter from './components/SiteFooter.vue'
import SiteHeader from './components/SiteHeader.vue'

const brand = { name: 'HARTWELL', subtitle: 'REMODELING', href: '#home', label: 'Hartwell Remodeling home' }
const estimateAction = { href: '#contact', label: 'Request an Estimate' }
const home = { label: 'Home', href: '#home' }
const servicesLink = { label: 'Services', href: '#services' }
const projectsLink = { label: 'Projects', href: '#projects' }
const about = { label: 'About', href: '#about' }
const reviews = { label: 'Reviews', href: '#reviews' }
const faqLink = { label: 'FAQ', href: '#faq' }
const headerLinks = [home, about, servicesLink, projectsLink, reviews, faqLink, { label: 'Contact', href: '#contact' }]
const footerLinks = [home, about, servicesLink, reviews, projectsLink, faqLink]
const footerContact = [
  { icon: '☎', text: '(850) 555-7420', href: 'tel:+18505557420' },
  { icon: '✉', text: 'info@hartwellremodeling.com', href: 'mailto:info@hartwellremodeling.com' },
  { icon: '⌖', text: 'Niceville, FL 32578' },
]
const socialLinks = [
  { label: 'Instagram', icon: '◎', href: '#contact' },
  { label: 'Facebook', icon: 'f', href: '#contact' },
  { label: 'Pinterest', icon: '℗', href: '#contact' },
  { label: 'YouTube', icon: '▶', href: '#contact' },
]

const highlights = [
  { icon: '⚒', title: 'Quality', detail: 'Craftsmanship' },
  { icon: '▦', title: '20+ Years', detail: 'Of Experience' },
  { icon: '▱', title: 'Premium', detail: 'Materials' },
  { icon: '♧', title: 'Personalized', detail: 'Service' },
]

const services = [
  { title: 'Kitchen', second: 'Remodeling', image: 'photo-1556911220-bff31c812dba', icon: '▣' },
  { title: 'Bathroom', second: 'Remodeling', image: 'photo-1552321554-5fefe8c9ef14', icon: '▱' },
  { title: 'Whole-Home', second: 'Remodeling', image: 'photo-1600607687920-4e2a09cf159d', icon: '⌂' },
  { title: 'Home', second: 'Additions', image: 'photo-1600047509807-ba8f99d2cdde', icon: '⊕' },
  { title: 'Cabinetry', second: 'Updates', image: 'photo-1556912172-45b7abe8b7e1', icon: '▣' },
  { title: 'Shower', second: 'Upgrades', image: 'photo-1584622650111-993a426fbf0a', icon: '▱' },
  { title: 'Living Space', second: 'Updates', image: 'photo-1600210492493-0946911123ea', icon: '⌂' },
  { title: 'Room', second: 'Expansions', image: 'photo-1560448204-e02f11c3d0e2', icon: '⊕' },
]
const servicePhoto = (id) => `https://images.unsplash.com/${id}?auto=format&fit=crop&w=900&q=85`

const reveal = ref(50)
const clip = computed(() => `inset(0 ${100 - reveal.value}% 0 0)`)

const projects = [
  { image: 'photo-1600607687939-ce8a6c25118c', alt: 'Open-plan living room with glass doors and a wood accent wall' },
  { image: 'photo-1556912172-45b7abe8b7e1', alt: 'White kitchen with a wood-paneled island and three stools' },
  { image: 'photo-1584622650111-993a426fbf0a', alt: 'Bathroom with a glass shower and a dark double vanity' },
  { image: 'photo-1600607687920-4e2a09cf159d', alt: 'Sunlit dining area beside an open staircase' },
  { image: 'photo-1600047509807-ba8f99d2cdde', alt: 'Contemporary home exterior with wood cladding and stepping stones' },
  { image: 'photo-1600210492493-0946911123ea', alt: 'Living room with a vaulted wood ceiling and tall windows' },
  { image: 'photo-1556911220-bff31c812dba', alt: 'Modern kitchen with white cabinets and a marble countertop' },
  { image: 'photo-1552321554-5fefe8c9ef14', alt: 'White bathroom with a pedestal sink and plants by the window' },
  { image: 'photo-1600566753086-00f18fb6b3ea', alt: 'Living room with blue sofas and an open-riser wood staircase' },
  { image: 'photo-1583847268964-b28dc8f51f92', alt: 'Gray sofa beside a window with round wood tables' },
  { image: 'photo-1556912998-c57cc6b63cd7', alt: 'Kitchen with a skylight, wood worktop, and open shelving' },
  { image: 'photo-1600210492486-724fe5c67fb0', alt: 'Sunny sitting room with a leather sofa and a gallery wall' },
  { image: 'photo-1560448204-e02f11c3d0e2', alt: 'Open living and dining area with large picture windows' },
  { image: 'photo-1618221195710-dd6b41faaea6', alt: 'Living room with a long horizontal window and an arched floor lamp' },
  { image: 'photo-1616486338812-3dadae4b4ace', alt: 'Family room with a cream sectional and a round wood coffee table' },
]

const steps = [
  { number: '1.', icon: '☏', title: 'Consult', copy: 'We listen, discuss your goals and explore options.' },
  { number: '2.', icon: '✎', title: 'Design', copy: 'Bring your vision to life with a custom plan.' },
  { number: '3.', icon: '▣', title: 'Build', copy: 'Expert construction with clear communication.' },
  { number: '4.', icon: '⌂', title: 'Enjoy', copy: 'Step into your beautifully remodeled space.' },
]

const faqs = [
  { q: 'How long does a remodeling project typically take?', a: 'Timelines vary by scope. During your consultation, we’ll outline a realistic schedule and keep you updated at every step.' },
  { q: 'Do you provide design services?', a: 'Yes. We work with you to plan a design that fits your home, priorities and budget.' },
  { q: 'Will I need to move out during the renovation?', a: 'Most homeowners stay home during smaller renovations. We’ll talk through the disruption and best plan for your project.' },
  { q: 'How do I get a project estimate?', a: 'Tell us a little about your project using the form. We’ll reach out to schedule a conversation.' },
  { q: 'Are you licensed and insured?', a: 'Yes. Hartwell Remodeling is properly licensed and insured for residential remodeling work.' },
  { q: 'How should I prepare for my consultation?', a: 'Think about what you’d like to change, which features matter most, and your budget range. Photos of your space and examples you like can help guide the conversation.' },
]
const faqColumns = [faqs.slice(0, 3), faqs.slice(3)]
const sent = ref(false)
function submitRequest() { sent.value = true }
</script>

<template>
  <SiteHeader :brand="brand" :links="headerLinks" :active-href="home.href" :action="estimateAction" />

  <main>
    <section id="home" class="hero">
      <div class="hero-image" role="img" aria-label="Bright remodeled kitchen with a large marble island"></div>
      <div class="hero-content">
        <p class="eyebrow eyebrow-line">Remodel <span>•</span> Renovate <span>•</span> Add Space</p>
        <h1>Beautiful Spaces.<br /><em>Built Around You.</em></h1>
        <p class="hero-copy">Expert remodeling solutions that enhance comfort, functionality and the value of your home.</p>
        <div class="hero-actions">
          <BaseButton v-bind="estimateAction" arrow />
          <BaseButton href="#projects" variant="outline">View Our Work</BaseButton>
        </div>
      </div>
    </section>

    <section class="quality-strip" aria-label="Our commitments">
      <div v-for="item in highlights" :key="item.title" class="quality-item">
        <span class="quality-icon" aria-hidden="true">{{ item.icon }}</span>
        <p><strong>{{ item.title }}</strong><span>{{ item.detail }}</span></p>
      </div>
    </section>

    <section id="about" class="story-section">
      <div class="story-image" role="img" aria-label="Custom home surrounded by mature trees"></div>
      <div class="story-copy">
        <p class="eyebrow eyebrow-line">About Hartwell</p>
        <h2>A Remodeling Partner<br />You Can Trust</h2>
        <p>Hartwell Remodeling is a locally owned and operated company with a passion for transforming houses into beautiful, functional homes. We combine expert craftsmanship, thoughtful design and a client-first approach to bring your vision to life.</p>
        <BaseButton href="#contact" arrow>Our Story</BaseButton>
      </div>
    </section>

    <section id="services" class="services-section section-pad">
      <SectionHeading eyebrow="Our Services" title="Comprehensive Remodeling Solutions" centered />
      <div class="service-grid">
        <a v-for="service in services" :key="service.title" href="#contact" class="service-card" :style="{ '--card-image': `url(${servicePhoto(service.image)})` }">
          <span class="service-icon" aria-hidden="true">{{ service.icon }}</span>
          <span class="service-title">{{ service.title }}<br />{{ service.second }}</span>
          <span class="service-arrow" aria-hidden="true">→</span>
        </a>
      </div>
      <div class="services-actions">
        <BaseButton v-bind="estimateAction" arrow />
      </div>
    </section>

    <section class="before-after section-pad">
      <div class="before-copy">
        <p class="eyebrow eyebrow-line">Before &amp; After</p>
        <h2>See the Transformation</h2>
        <p>Drag the slider to see how new tile, fixtures, and finishes can refresh a bathroom while keeping the same layout. This is an illustrative remodel.</p>
        <BaseButton href="#projects" arrow>View Before &amp; After</BaseButton>
      </div>
      <div class="comparison" role="group" aria-label="Illustrative bathroom remodel before and after">
        <div class="comparison-image comparison-after">
          <img :src="bathroomComparison" alt="After: sage vanity, brass fixtures, and light shower tile" loading="lazy" />
        </div>
        <div class="comparison-image comparison-before" :style="{ clipPath: clip }">
          <img :src="bathroomComparison" alt="Before: oak vanity, chrome fixtures, and beige shower tile" loading="lazy" />
        </div>
        <span class="compare-label label-before">Before</span><span class="compare-label label-after">After</span>
        <div class="compare-handle" :style="{ left: `${reveal}%` }" aria-hidden="true"><span>‹</span><span>›</span></div>
        <input v-model="reveal" class="compare-range" type="range" min="10" max="90" aria-label="Drag to compare before and after" />
      </div>
    </section>

    <section id="projects" class="projects-section section-pad">
      <SectionHeading eyebrow="Featured Projects" title="Recent Renovations" centered>
        <p class="project-description">Explore remodeling ideas for modern kitchens, refreshed bathrooms, and inviting living spaces.</p>
      </SectionHeading>

      <ul class="project-images" role="list">
        <li v-for="project in projects" :key="project.image">
          <img
            :src="`https://images.unsplash.com/${project.image}?auto=format&fit=crop&w=640&h=480&q=80`"
            :alt="project.alt"
            width="640"
            height="480"
            loading="lazy"
            decoding="async"
          />
        </li>
      </ul>

      <BaseButton href="#contact" arrow>View Projects</BaseButton>
    </section>

    <section class="process-section">
      <div class="process-photo" role="img" aria-label="Tools ready for a remodeling project"></div>
      <div class="process-intro"><p class="eyebrow">Our Process</p><h2>A Simple, <em>Stress-Free Experience</em></h2></div>
      <div class="process-steps">
        <div v-for="(step, index) in steps" :key="step.title" class="process-step">
          <span class="step-icon" aria-hidden="true">{{ step.icon }}</span>
          <h3><span>{{ step.number }}</span> {{ step.title }}</h3><p>{{ step.copy }}</p>
          <span v-if="index < steps.length - 1" class="step-chevron" aria-hidden="true">»</span>
        </div>
      </div>
    </section>

    <section id="reviews" class="testimonial-section">
      <div class="testimonial-image" role="img" aria-label="Comfortable living room with a vase of flowers"></div>
      <div class="testimonial-content">
        <SectionHeading eyebrow="What Homeowners Say" title="Trusted by Homeowners Like You" italic />
        <div class="quote-mark" aria-hidden="true">“</div>
        <blockquote>“Hartwell Remodeling completely transformed our kitchen! The process was smooth, the team was professional, and the results exceeded our expectations. We love our new space!”</blockquote>
        <p class="review-meta"><span class="stars" aria-label="5 out of 5 stars">★★★★★</span><span>— Melissa T.</span></p>
      </div>
    </section>

    <section id="faq" class="faq-section section-pad" aria-label="Frequently Asked Questions">
      <SectionHeading eyebrow="FAQ" title="Frequently Asked Questions" centered italic />
      <div class="faq-columns section-columns">
        <div v-for="column in faqColumns" :key="column[0].q" class="faq-list">
          <details v-for="faq in column" :key="faq.q" class="faq-item" name="homepage-faq">
            <summary>{{ faq.q }}<span aria-hidden="true">⌄</span></summary>
            <p>{{ faq.a }}</p>
          </details>
        </div>
      </div>
      <div class="faq-actions">
        <BaseButton href="#contact" arrow>Ask a Question</BaseButton>
      </div>
    </section>

    <section id="contact" class="section-pad section-columns" aria-label="Request an Estimate">
      <div class="contact-card">
        <SectionHeading eyebrow="Get in Touch" title="Request an Estimate" italic />
        <p>Tell us about your project and we’ll get back to you soon.</p>
        <form @submit.prevent="submitRequest">
          <div class="form-row"><label>Full Name *<input required autocomplete="name" name="name" /></label><label>Phone *<input required autocomplete="tel" type="tel" name="phone" /></label></div>
          <label>Email *<input required autocomplete="email" type="email" name="email" /></label>
          <label>Project Type *<select required name="project"><option value="" disabled selected>Select a project type</option><option>Kitchen remodeling</option><option>Bathroom remodeling</option><option>Whole-home remodeling</option><option>Home addition</option><option>Other</option></select></label>
          <label>Tell Us About Your Project *<textarea required name="message" rows="3"></textarea></label>
          <BaseButton type="submit" arrow>Submit Request</BaseButton>
          <p v-if="sent" class="form-success" role="status">Thanks! Your request is ready. We’ll be in touch soon.</p>
        </form>
      </div>
      <div class="contact-photo">
        <img
          src="https://images.unsplash.com/photo-1556912172-45b7abe8b7e1?auto=format&fit=crop&w=1200&q=85"
          alt="White kitchen with a wood-paneled island and bar stools"
          loading="lazy"
          decoding="async"
        />
      </div>
    </section>
  </main>

  <SiteFooter
    :brand="brand"
    :links="footerLinks"
    :contact="footerContact"
    :social-links="socialLinks"
    cta-title="Ready to Remodel?"
    cta-copy="Let’s create a space you’ll love for years to come."
    :action="estimateAction"
    copyright="© 2026 Hartwell Remodeling. All rights reserved."
  />
</template>

<style scoped lang="scss">
@use './styles/home/layout';
@use './styles/home/hero';
@use './styles/home/quality';
@use './styles/home/services';
@use './styles/home/story';
@use './styles/home/comparison';
@use './styles/home/projects';
@use './styles/home/process';
@use './styles/home/testimonials';
@use './styles/home/faq';
@use './styles/home/contact';
</style>
