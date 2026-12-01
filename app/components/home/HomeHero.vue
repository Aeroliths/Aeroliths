<template>
  <section class="hero">
    <div class="hero-content">
      <p class="hero-kicker">{{ $t('home.hero.tag') }}</p>
      <h1 class="hero-title">Aeroliths</h1>
      <p class="hero-tagline">{{ $t('home.hero.tagline') }}</p>
      <p class="hero-desc">{{ $t('home.hero.desc') }}</p>

      <div class="hero-buttons">
        <NuxtLinkLocale to="/play" class="btn btn--primary">
          <Papicon name="play" :size="16" />
          <span>{{ $t('home.hero.playNow') }}</span>
        </NuxtLinkLocale>
        <NuxtLinkLocale to="/rules" class="btn btn--ghost">
          <span>{{ $t('home.hero.rules') }}</span>
        </NuxtLinkLocale>
      </div>

      <p class="hero-wip" role="note">
        <strong>{{ $t('home.hero.wip.title') }}.</strong> {{ $t('home.hero.wip.desc') }}
      </p>
    </div>

    <div class="hero-visual">
      <HomeBoardPreview />
    </div>
  </section>
</template>

<script setup lang="ts">
import Papicon from '~/components/Papicon.vue'
import HomeBoardPreview from '~/components/home/HomeBoardPreview.vue'
</script>
