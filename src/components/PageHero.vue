<script setup>
import { ArrowLeft } from '@lucide/vue'
import { RouterLink } from 'vue-router'

defineProps({
  eyebrow: {
    type: String,
    default: '',
  },
  title: {
    type: String,
    required: true,
  },
  subtitle: {
    type: String,
    default: '',
  },
  backTo: {
    type: [String, Object],
    default: null,
  },
  backLabel: {
    type: String,
    default: 'Voltar',
  },
  width: {
    type: String,
    default: 'max-w-6xl',
  },
})
</script>

<template>
  <section class="relative overflow-hidden bg-[var(--brand-secondary)] pb-24 pt-8 text-white">
    <div class="pointer-events-none absolute -right-24 -top-24 size-96 rounded-full bg-[var(--brand-primary)] opacity-20 blur-3xl"></div>
    <div class="relative mx-auto px-4 sm:px-6" :class="width">
      <RouterLink
        v-if="backTo"
        class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-white/70 transition hover:text-white"
        :to="backTo"
      >
        <ArrowLeft class="size-4" />
        {{ backLabel }}
      </RouterLink>

      <div class="flex flex-wrap items-end justify-between gap-5" :class="backTo ? 'mt-4' : 'mt-2'">
        <div class="min-w-0">
          <p v-if="eyebrow" class="text-xs font-extrabold uppercase tracking-[.2em] text-white/60">{{ eyebrow }}</p>
          <h1 class="mt-2 text-3xl font-extrabold tracking-tight sm:text-4xl">{{ title }}</h1>
          <p v-if="subtitle" class="mt-2 max-w-2xl text-sm font-semibold text-white/70">{{ subtitle }}</p>
        </div>
        <slot name="actions" />
      </div>
    </div>
  </section>
</template>
