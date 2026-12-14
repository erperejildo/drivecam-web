<script setup lang="ts">
import { computed } from 'vue'
import SectionIntro from '../shared/SectionIntro.vue'
import { useLocale } from '@/composables/useLocale'

const { locale, site } = useLocale()

const videoId = computed(() => (locale.value === 'es' ? '44ZhdyWlMvI' : 'jBwhLguh33w'))
</script>

<template>
  <section id="video" class="section promo-video">
    <div class="shell">
      <SectionIntro
        v-reveal
        :eyebrow="site.promoVideo.eyebrow"
        :title="site.promoVideo.title"
        :description="site.promoVideo.description"
      />

      <div v-reveal="80" class="promo-video__frame">
        <iframe
          :src="`https://www.youtube-nocookie.com/embed/${videoId}?rel=0&modestbranding=1`"
          :title="site.promoVideo.title"
          loading="lazy"
          allow="
            accelerometer;
            autoplay;
            clipboard-write;
            encrypted-media;
            gyroscope;
            picture-in-picture;
            web-share;
          "
          referrerpolicy="strict-origin-when-cross-origin"
          allowfullscreen
        />
      </div>
    </div>
  </section>
</template>

<style scoped lang="scss">
@use '@/styles/breakpoints' as bp;

.promo-video {
  padding-bottom: calc(var(--section-space) * 0.75);
}

.promo-video__frame {
  position: relative;
  width: 100%;
  max-width: var(--container-narrow);
  aspect-ratio: 16 / 9;
  margin: var(--space-xl) auto 0;
  overflow: hidden;
  border: 1px solid var(--color-border-strong);
  border-radius: var(--radius-l);
  background: var(--color-surface);
  box-shadow: var(--shadow-card);

  &::after {
    content: '';
    position: absolute;
    inset: 0;
    pointer-events: none;
    border-radius: inherit;
    box-shadow: inset 0 1px rgba(255, 255, 255, 0.04);
  }

  iframe {
    width: 100%;
    height: 100%;
    border: 0;
  }

  @include bp.from(bp.$bp-lg) {
    border-radius: var(--radius-xl);
  }
}
</style>
