<script setup>
import BaseButton from './BaseButton.vue'
import SiteBrand from './SiteBrand.vue'

defineProps({
  brand: { type: Object, required: true },
  contact: { type: Array, required: true },
  links: { type: Array, required: true },
  socialLinks: { type: Array, required: true },
  ctaTitle: String,
  ctaCopy: String,
  action: Object,
  copyright: String,
})
</script>

<template>
  <footer>
    <div v-if="action" class="closing-cta">
      <h2>{{ ctaTitle }}</h2>
      <span class="cta-divider"></span>
      <p>{{ ctaCopy }}</p>
      <BaseButton v-bind="action" arrow />
    </div>
    <div class="footer-main">
      <SiteBrand v-bind="brand" class="footer-brand" />
      <div class="footer-contact">
        <component v-for="item in contact" :is="item.href ? 'a' : 'span'" :key="item.text" :href="item.href">
          {{ item.icon }} &nbsp; {{ item.text }}
        </component>
      </div>
      <div class="footer-links">
        <strong>Quick Links</strong>
        <div>
          <a v-for="link in links" :key="link.href" :href="link.href">{{ link.label }}</a>
        </div>
      </div>
      <div class="footer-social">
        <strong>Follow Us</strong>
        <div>
          <a v-for="link in socialLinks" :key="link.label" :href="link.href" :aria-label="link.label">{{ link.icon }}</a>
        </div>
      </div>
    </div>
    <div class="copyright">{{ copyright }}</div>
  </footer>
</template>

<style scoped lang="scss">
@use '../styles/breakpoints';

.closing-cta {
  min-height: 72px;
  padding: 20px clamp(30px, 8vw, 105px);
  background: linear-gradient(90deg, #805d35, #ad8553 50%, #54432e);
  color: white;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

.closing-cta h2 {
  font-size: clamp(2rem, 3vw, 2.5rem);
  font-style: italic;
  margin: 0;
}

.closing-cta p {
  margin: 0;
  flex: 1;
}

.cta-divider {
  height: 30px;
  width: 1px;
  background: #ffffff80;
}

.footer-main {
  background: var(--navy);
  color: #fff;
  padding: 25px clamp(28px, 7vw, 92px);
  display: grid;
  grid-template-columns: auto minmax(0, 1.25fr) minmax(0, 1fr) auto;
  gap: 28px;
  align-items: center;
}

.footer-main .footer-brand {
  border-right: 1px solid #ffffff80;
  width: 175px;
  padding-right: 28px;
  align-items: center;
}

.footer-main .footer-brand :deep(.brand-name) {
  font-size: 28px;
}

.footer-main .footer-brand :deep(.brand-sub) {
  font-size: 9px;
}

.footer-contact {
  display: flex;
  flex-direction: column;
  gap: 9px;
  font-size: .875rem;
  border-right: 1px solid #ffffff80;
  min-height: 70px;
  justify-content: center;
  overflow-wrap: anywhere;
}

.footer-contact a:hover,
.footer-links a:hover {
  color: #f2a353;
}

.footer-links {
  border-right: 1px solid #ffffff80;
  min-height: 70px;
}

.footer-links strong,
.footer-social strong {
  display: block;
  color: #e88732;
  text-transform: uppercase;
  font-size: .875rem;
  margin-bottom: 8px;
}

.footer-links > div {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 5px 16px;
  font-size: .875rem;
}

.footer-social > div {
  display: flex;
  gap: 15px;
  align-items: center;
  font-size: 22px;
  font-weight: 700;
}

.footer-social a:hover {
  color: #e88732;
}

.copyright {
  background: #05242d;
  text-align: center;
  color: #b4c3c5;
  font-size: .8125rem;
  padding: 10px;
}

@media (max-width: breakpoints.$tablet) {
  .closing-cta {
    padding: 24px 20px;
    flex-direction: column;
    align-items: flex-start;
    gap: 10px;
  }

  .cta-divider {
    display: none;
  }

  .footer-main {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    padding: 24px 20px;
    gap: 22px 14px;
  }

  .footer-main .footer-brand {
    grid-column: 1 / -1;
    border-right: 0;
    border-bottom: 1px solid #ffffff55;
    width: 100%;
    padding: 0 0 17px;
    align-items: center;
  }

  .footer-contact {
    border: 0;
  }

  .footer-links {
    border: 0;
  }

  .footer-social {
    grid-column: 1 / -1;
    border-top: 1px solid #ffffff45;
    padding-top: 13px;
  }
}
</style>
