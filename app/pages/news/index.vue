<template>
  <div class="news-page">
    <section class="news-hero">
      <p class="news-hero__kicker">{{ $t('news.tag') }}</p>
      <h1 class="news-hero__title">{{ $t('news.heroTitle') }}</h1>
      <p class="news-hero__desc">{{ $t('news.heroDesc') }}</p>
    </section>

    <section class="news-list-wrapper">
      <div v-if="pending" class="news-state">{{ $t('news.loading') }}</div>
      <div v-else-if="error" class="news-state news-state--error">{{ $t('news.loadFailed') }}</div>
      <div v-else-if="items.length === 0" class="news-state">{{ $t('news.empty') }}</div>

      <div v-else class="news-grid">
        <NuxtLinkLocale
          v-for="item in items"
          :key="item.id"
          :to="`/news/${item.slug}`"
          class="news-card"
        >
          <div v-if="item.coverImage" class="news-card__cover">
            <img :src="item.coverImage" :alt="item.title" />
          </div>
          <div class="news-card__body">
            <p class="news-card__date">{{ formatDate(item.publishedAt) }}</p>
            <h2 class="news-card__title">{{ item.title }}</h2>
            <p v-if="item.excerpt" class="news-card__excerpt">{{ item.excerpt }}</p>
            <span class="news-card__cta">
              <span>{{ $t('news.readMore') }}</span>
              <Papicon name="arrow-right" :size="14" />
            </span>
          </div>
        </NuxtLinkLocale>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import Papicon from '~/components/Papicon.vue'

type NewsListItem = {
  id: string
  title: string
  slug: string
  excerpt: string | null
  coverImage: string | null
  publishedAt: string | null
}

const { t, locale } = useI18n()

useSeoMeta({
  title: () => t('news.meta.listTitle'),
  description: 'Project updates, changelog and announcements about Aeroliths.',
})

const { data, pending, error } = await useFetch<{ success: boolean; data: NewsListItem[] }>('/api/news', {
  query: { locale },
})
const items = computed(() => data.value?.data || [])

const formatDate = (iso: string | null) => {
  if (!iso) return ''
  return new Date(iso).toLocaleDateString(undefined, {
    year: 'numeric', month: 'long', day: 'numeric',
  })
}
</script>

<style scoped>
.news-page {
  max-width: var(--container-max);
  margin: 0 auto;
  padding: 0 var(--spacing-xl);
}

/* =========================================
   HERO
   ========================================= */
.news-hero {
  text-align: left;
  padding: var(--spacing-2xl) 0 var(--spacing-xl);
  margin-bottom: var(--spacing-xl);
  border-bottom: 1px solid var(--color-border-light);
}

.news-hero__kicker {
  margin: 0 0 var(--spacing-xs);
  color: var(--color-brand-primary);
  font-family: var(--font-mono);
  font-size: var(--font-xs);
  font-weight: var(--font-semibold);
}

.news-hero__title {
  font-size: clamp(2rem, 4vw, 2.75rem);
  font-weight: 700;
  color: var(--color-text-primary);
  line-height: 1.1;
  letter-spacing: -0.03em;
  margin: 0 0 var(--spacing-xs);
}

.news-hero__desc {
  font-size: var(--font-base);
  color: var(--color-text-muted);
  line-height: var(--line-height-relaxed);
  max-width: 600px;
  margin: 0;
}

/* =========================================
   STATE MESSAGES
   ========================================= */
.news-state {
  text-align: center;
  padding: var(--spacing-3xl) var(--spacing-xl);
  color: var(--color-text-muted);
  background: var(--color-bg-primary);
  border: 1px solid var(--color-border-lighter);
  border-radius: var(--radius-xl);
  font-size: var(--font-base);
}

.news-state--error {
  color: var(--color-error-light);
  background: var(--color-error-bg);
  border-color: var(--color-error-border);
}

/* =========================================
   GRID + CARDS
   ========================================= */
.news-list-wrapper {
  padding-bottom: var(--spacing-3xl);
}

.news-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: var(--spacing-lg);
}

.news-card {
  display: flex;
  flex-direction: column;
  background: var(--color-bg-primary);
  border: 1px solid var(--color-border-lighter);
  border-radius: var(--radius-xl);
  overflow: hidden;
  text-decoration: none;
  color: inherit;
  transition: border-color var(--transition-fast), background-color var(--transition-fast);
}

.news-card:hover {
  background: var(--color-bg-secondary);
  border-color: var(--color-border-brand);
}

.news-card__cover {
  position: relative;
  aspect-ratio: 16 / 9;
  overflow: hidden;
  background: var(--color-bg-dark);
  border-bottom: 1px solid var(--color-border-lighter);
}

.news-card__cover img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.news-card__body {
  padding: var(--spacing-lg);
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xs);
  flex: 1;
}

.news-card__date {
  margin: 0;
  font-family: var(--font-mono);
  font-size: var(--font-xs);
  color: var(--color-text-subtle);
  font-variant-numeric: tabular-nums;
}

.news-card__title {
  margin: var(--spacing-xxs) 0 var(--spacing-xs);
  font-size: var(--font-xl);
  font-weight: var(--font-semibold);
  color: var(--color-text-primary);
  line-height: 1.3;
}

.news-card__excerpt {
  margin: 0;
  color: var(--color-text-muted);
  font-size: var(--font-sm);
  line-height: var(--line-height-relaxed);
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.news-card__cta {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  margin-top: auto;
  padding-top: var(--spacing-md);
  font-size: var(--font-sm);
  color: var(--color-brand-primary-light);
  font-weight: var(--font-semibold);
}

/* =========================================
   RESPONSIVE
   ========================================= */
@media (max-width: 768px) {
  .news-page {
    padding: 0 var(--spacing-md);
  }

  .news-hero {
    padding: var(--spacing-xl) 0 var(--spacing-lg);
  }
}
</style>
