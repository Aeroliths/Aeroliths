<template>
  <div>
    <HeroComponent />

    <section class="home-about">
      <div class="home-about__inner">
        <div class="home-about__prose">
          <h2>{{ $t('home.about.title') }}</h2>
          <p>{{ $t('home.about.p1') }}</p>
          <p>{{ $t('home.about.p2') }}</p>
        </div>

        <div class="home-about__specs">
          <h2>{{ $t('home.about.featuresTitle') }}</h2>
          <dl class="home-about__list">
            <div class="home-about__row">
              <dt>{{ $t('home.about.features.free.title') }}</dt>
              <dd>{{ $t('home.about.features.free.desc') }}</dd>
            </div>
            <div class="home-about__row">
              <dt>{{ $t('home.about.features.strategy.title') }}</dt>
              <dd>{{ $t('home.about.features.strategy.desc') }}</dd>
            </div>
            <div class="home-about__row">
              <dt>{{ $t('home.about.features.deckBuilding.title') }}</dt>
              <dd>{{ $t('home.about.features.deckBuilding.desc') }}</dd>
            </div>
            <div class="home-about__row">
              <dt>{{ $t('home.about.features.online.title') }}</dt>
              <dd>{{ $t('home.about.features.online.desc') }}</dd>
            </div>
            <div class="home-about__row">
              <dt>{{ $t('home.about.features.browser.title') }}</dt>
              <dd>{{ $t('home.about.features.browser.desc') }}</dd>
            </div>
          </dl>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
definePageMeta({
  layout: 'default'
})

const { t } = useI18n()

useSeoMeta({
  title: () => t('home.meta.title'),
  description: () => t('home.meta.description'),
  ogTitle: () => t('home.meta.ogTitle'),
  ogDescription: () => t('home.meta.ogDescription'),
  twitterTitle: () => t('home.meta.ogTitle'),
  twitterDescription: () => t('home.meta.ogDescription'),
})

// Structured data - WebSite + VideoGame
useHead({
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({
        '@context': 'https://schema.org',
        '@graph': [
          {
            '@type': 'WebSite',
            '@id': 'https://aeroliths.fr/#website',
            url: 'https://aeroliths.fr',
            name: 'Aeroliths',
            description: 'Free online strategy board game inspired by Skylanders Skystones.',
            inLanguage: 'en',
          },
          {
            '@type': 'VideoGame',
            name: 'Aeroliths',
            url: 'https://aeroliths.fr',
            description: 'A free fan-made online strategy board game inspired by Skylanders Skystones, where players build decks of elemental Lithos and battle on a tactical grid.',
            genre: ['Strategy', 'Board Game', 'Card Game'],
            applicationCategory: 'Game',
            operatingSystem: 'Web Browser',
            inLanguage: 'en',
            offers: { '@type': 'Offer', price: '0', priceCurrency: 'EUR' },
          },
        ],
      }),
    },
  ],
})
</script>

<style scoped>
.home-about {
  padding: var(--spacing-xl) var(--spacing-xl) var(--spacing-3xl);
  max-width: var(--container-max);
  margin: 0 auto;
}

.home-about__inner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-3xl);
  align-items: start;
}

.home-about__prose h2,
.home-about__specs h2 {
  font-size: var(--font-xl);
  font-weight: var(--font-semibold);
  color: var(--color-text-primary);
  margin: 0 0 var(--spacing-md);
}

.home-about__prose p {
  color: var(--color-text-secondary);
  font-size: var(--font-base);
  line-height: var(--line-height-relaxed);
  margin: 0 0 var(--spacing-md);
}

.home-about__prose p:last-child {
  margin-bottom: 0;
}

.home-about__list {
  margin: 0;
  border-top: 1px solid var(--color-border-light);
}

.home-about__row {
  display: grid;
  grid-template-columns: minmax(140px, 0.42fr) 1fr;
  gap: var(--spacing-md);
  padding: 0.75rem 0;
  border-bottom: 1px solid var(--color-border-lighter);
  align-items: baseline;
}

.home-about__row dt {
  font-size: var(--font-sm);
  font-weight: var(--font-semibold);
  color: var(--color-text-primary);
}

.home-about__row dd {
  margin: 0;
  font-size: var(--font-sm);
  color: var(--color-text-muted);
  line-height: var(--line-height-normal);
}

@media (max-width: 768px) {
  .home-about {
    padding: var(--spacing-md) var(--spacing-md) var(--spacing-2xl);
  }

  .home-about__inner {
    grid-template-columns: 1fr;
    gap: var(--spacing-xl);
  }

  .home-about__row {
    grid-template-columns: 1fr;
    gap: 0.2rem;
  }
}
</style>
