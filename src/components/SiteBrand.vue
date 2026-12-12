<script setup>
defineProps({
  name: { type: String, required: true },
  subtitle: { type: String, required: true },
  href: { type: String, required: true },
  label: { type: String, required: true },
})
</script>

<template>
  <a class="brand" :href="href" :aria-label="label">
    <span class="brand-roof" aria-hidden="true"><i></i><b></b></span>
    <span class="brand-name">{{ name }}</span>
    <span class="brand-sub">{{ subtitle }}</span>
  </a>
</template>

<style scoped lang="scss">
@use '../styles/breakpoints';

.brand {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  line-height: 1;
  width: 145px;
  flex: 0 0 145px;
  position: relative;
}

.brand-roof {
  width: 77px;
  height: 22px;
  position: relative;
  display: block;
  margin-bottom: -2px;
}

.brand-roof::before,
.brand-roof::after {
  content: '';
  position: absolute;
  height: 2px;
  background: var(--gold);
  transform-origin: left center;
}

.brand-roof::before {
  width: 43px;
  left: 7px;
  top: 15px;
  transform: rotate(-31deg);
}

.brand-roof::after {
  width: 45px;
  left: 43px;
  top: 0;
  transform: rotate(31deg);
}

.brand-roof i {
  position: absolute;
  width: 32px;
  height: 2px;
  left: 30px;
  top: 19px;
  background: var(--gold);
  transform: rotate(-31deg);
}

.brand-roof b {
  position: absolute;
  width: 34px;
  height: 2px;
  left: 47px;
  top: 10px;
  background: var(--gold);
  transform: rotate(31deg);
}

.brand-name {
  font: 700 24px/.92 var(--serif);
  letter-spacing: .04em;
}

.brand-sub {
  font-size: 8px;
  letter-spacing: .28em;
  margin-top: 5px;
}

@media (max-width: breakpoints.$tablet) {
  .brand {
    flex-basis: 125px;
    width: 125px;
  }

  .brand-name {
    font-size: 21px;
  }
}

@media (max-width: breakpoints.$mobile) {
  .brand {
    align-items: flex-start;
    width: 120px;
    flex-basis: 120px;
  }

  .brand-roof {
    transform: translateX(16px);
  }

  .brand-name {
    font-size: 21px;
  }

  .brand-sub {
    margin-left: 23px;
  }
}
</style>
