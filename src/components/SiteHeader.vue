<script setup>
import { ref } from 'vue'
import BaseButton from './BaseButton.vue'
import SiteBrand from './SiteBrand.vue'

defineProps({
  brand: { type: Object, required: true },
  links: { type: Array, required: true },
  activeHref: String,
  action: Object,
})

const menuOpen = ref(false)
</script>

<template>
  <header class="site-header">
    <SiteBrand v-bind="brand" @click="menuOpen = false" />
    <span class="header-rule" aria-hidden="true"></span>
    <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-label="Toggle navigation" @click="menuOpen = !menuOpen">
      <span></span><span></span><span></span>
    </button>
    <nav class="main-nav" :class="{ 'is-open': menuOpen }" aria-label="Main navigation">
      <a
        v-for="link in links"
        :key="link.href"
        :href="link.href"
        :class="{ active: link.href === activeHref }"
        @click="menuOpen = false"
      >{{ link.label }}</a>
      <BaseButton v-if="action" v-bind="action" class="nav-cta" @click="menuOpen = false" />
    </nav>
  </header>
</template>

<style scoped lang="scss">
@use '../styles/breakpoints';

.site-header {
  height: 68px;
  padding: 0 clamp(22px, 4vw, 64px);
  background: var(--navy);
  color: #fff;
  display: flex;
  align-items: center;
  gap: clamp(14px, 2vw, 30px);
  position: sticky;
  top: 0;
  z-index: 20;
}

.header-rule {
  height: 40px;
  width: 1px;
  background: #b8c4c5;
  margin-left: 8px;
}

.main-nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: clamp(10px, 1.25vw, 24px);
  flex: 1;
}

.main-nav > a:not(.button) {
  font-size: .8125rem;
  text-transform: uppercase;
  font-weight: 700;
  padding: 10px 0;
  position: relative;
  white-space: nowrap;
}

.main-nav > a:not(.button)::after {
  content: '';
  height: 2px;
  position: absolute;
  bottom: 2px;
  left: 0;
  right: 100%;
  background: var(--gold);
  transition: right .2s;
}

.main-nav > a:not(.button):hover::after,
.main-nav > a.active::after {
  right: 0;
}

.main-nav > a.active {
  color: var(--gold);
}

.menu-toggle {
  display: none;
}

@media (max-width: breakpoints.$navigation) {
  .site-header {
    height: 62px;
    padding: 0 18px;
    justify-content: space-between;
  }

  .header-rule {
    display: none;
  }

  .menu-toggle {
    display: flex;
    width: 44px;
    height: 44px;
    background: transparent;
    border: 1px solid #ffffff55;
    border-radius: 4px;
    flex-direction: column;
    justify-content: center;
    gap: 5px;
    align-items: center;
  }

  .menu-toggle span {
    height: 2px;
    width: 19px;
    background: white;
  }

  .main-nav {
    position: absolute;
    top: 100%;
    max-height: calc(100dvh - 62px);
    overflow-y: auto;
    left: 0;
    right: 0;
    background: #062a35;
    display: none;
    flex-direction: column;
    align-items: stretch;
    padding: 10px 20px 18px;
    gap: 0;
    box-shadow: 0 12px 18px #0003;
  }

  .main-nav.is-open {
    display: flex;
  }

  .main-nav > a:not(.button) {
    font-size: 1rem;
    padding: 11px 4px;
    border-bottom: 1px solid #ffffff20;
  }

  .main-nav > a:not(.button)::after {
    display: none;
  }

  .main-nav > a.active {
    color: #ef953b;
  }

  .main-nav .nav-cta {
    margin-top: 12px;
  }
}
</style>
