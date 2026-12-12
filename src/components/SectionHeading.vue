<script setup>
defineProps({ eyebrow: String, title: String, centered: Boolean, italic: Boolean })
</script>

<template>
  <div class="section-heading" :class="{ centered, italic }">
    <p class="eyebrow eyebrow-line">{{ eyebrow }}</p>
    <h2>{{ title }}</h2>
    <slot />
  </div>
</template>

<style scoped lang="scss">
@use '../styles/headings';

@include headings.eyebrow;

.section-heading h2 {
  @include headings.section-title;
}

.section-heading.centered {
  text-align: center;
}

.section-heading.centered .eyebrow {
  justify-content: center;
}

.section-heading.italic h2 {
  font-style: italic;
}

</style>
