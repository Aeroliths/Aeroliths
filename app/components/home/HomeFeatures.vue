<template>
  <section class="features">
    <div class="feature" v-for="(feature, idx) in features" :key="feature.titleKey">
      <div class="feature-head">
        <span class="feature-index">0{{ idx + 1 }}</span>
        <h3 class="feature-title">{{ $t(feature.titleKey) }}</h3>
      </div>
      <p class="feature-desc">{{ $t(feature.descKey) }}</p>
    </div>
  </section>
</template>

<script setup lang="ts">
const features: { titleKey: string; descKey: string }[] = [
  {
    titleKey: 'home.features.fastMatches.title',
    descKey: 'home.features.fastMatches.desc',
  },
  {
    titleKey: 'home.features.deepStrategy.title',
    descKey: 'home.features.deepStrategy.desc',
  },
  {
    titleKey: 'home.features.rankedPlay.title',
    descKey: 'home.features.rankedPlay.desc',
  },
]
</script>
