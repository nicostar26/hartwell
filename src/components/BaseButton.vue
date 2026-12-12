<script setup>
defineProps({
  href: String,
  label: String,
  type: { type: String, default: 'button' },
  variant: { type: String, default: 'orange' },
  arrow: Boolean,
})
</script>

<template>
  <component
    :is="href ? 'a' : 'button'"
    :href="href"
    :type="href ? undefined : type"
    class="button"
    :class="`button-${variant}`"
  >
    <slot>{{ label }}</slot>
    <span v-if="arrow" aria-hidden="true">→</span>
  </component>
</template>

<style scoped lang="scss">
.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  flex-shrink: 0;
  inline-size: 14rem;
  max-inline-size: 100%;
  min-block-size: 44px;
  padding: 6px 16px;
  text-align: center;
  border-radius: 3px;
  text-transform: uppercase;
  font-weight: 800;
  font-size: .8125rem;
  line-height: 1.25;
  letter-spacing: .01em;
  transition: transform .2s, background .2s, color .2s;
  cursor: pointer;
}

.button:hover {
  transform: translateY(-2px);
}

.button-orange {
  background: linear-gradient(115deg, #d96c15, #bc5007);
  color: white;
  box-shadow: 0 5px 13px #612a1125;
  border: 1px solid #d66c1c;
}

.button-orange:hover {
  background: #a94406;
}

.button-outline {
  border: 1px solid white;
  color: white;
}

.button-outline:hover {
  background: white;
  color: var(--navy);
}
</style>
