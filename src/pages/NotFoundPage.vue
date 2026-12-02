<script setup>
import { computed } from 'vue'
import { Compass } from '@lucide/vue'
import { RouterLink } from 'vue-router'
import { tenantState } from '../stores/tenantStore'

const title = computed(() => (tenantState.notFound ? 'Domínio não encontrado' : 'Página não encontrada'))
const description = computed(() =>
  tenantState.notFound
    ? 'Não encontramos uma empresa vinculada a este domínio.'
    : 'O endereço acessado não existe ou não está mais disponível.',
)
</script>

<template>
  <main class="relative grid min-h-[calc(100svh-4rem)] place-items-center overflow-hidden bg-slate-50 px-4 py-16">
    <div class="pointer-events-none absolute -right-24 -top-24 size-96 rounded-full bg-[var(--brand-primary)] opacity-15 blur-3xl"></div>
    <section class="relative w-full max-w-lg text-center">
      <p class="text-8xl font-extrabold tracking-tighter text-slate-200 sm:text-9xl">404</p>
      <span class="mx-auto -mt-8 grid size-16 place-items-center rounded-2xl bg-white text-[var(--brand-primary)] shadow-lg ring-1 ring-slate-200">
        <Compass class="size-8" />
      </span>
      <h1 class="mt-6 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">{{ title }}</h1>
      <p class="mx-auto mt-3 max-w-md text-base font-semibold text-slate-500">{{ description }}</p>
      <div v-if="!tenantState.notFound" class="mt-8 flex flex-wrap justify-center gap-2 text-sm font-extrabold">
        <RouterLink class="rounded-xl bg-[var(--brand-primary)] px-6 py-3 text-white shadow-lg shadow-black/10 transition hover:brightness-95" to="/">Página inicial</RouterLink>
        <RouterLink class="rounded-xl px-6 py-3 text-slate-700 ring-1 ring-slate-300 transition hover:bg-white" :to="{ name: 'filter' }">Ver viagens</RouterLink>
      </div>
    </section>
  </main>
</template>
