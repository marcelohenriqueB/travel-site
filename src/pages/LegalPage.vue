<script setup>
import { computed } from 'vue'
import { RouterLink, useRoute } from 'vue-router'
import { FileText, ShieldCheck } from '@lucide/vue'
import PageHero from '../components/PageHero.vue'
import { tenantState } from '../stores/tenantStore'

const route = useRoute()

const isPrivacy = computed(() => route.name === 'privacy')
const tenantName = computed(() => tenantState.client.site_titulo || tenantState.client.name || '')
const title = computed(() => isPrivacy.value ? 'Política de privacidade' : 'Termos de uso')
const icon = computed(() => isPrivacy.value ? ShieldCheck : FileText)
const defaultTerms = 'Ao finalizar a reserva, o cliente confirma que as informações fornecidas são verdadeiras e aceita as regras de compra, embarque, remarcação e cancelamento informadas pelo operador.'
const defaultPrivacy = 'Os dados informados serão usados para identificar passageiros, processar a reserva, gerar cobrança e prestar atendimento relacionado à viagem.'
const body = computed(() => (
  isPrivacy.value
    ? tenantState.client.site_politica_privacidade?.trim() || defaultPrivacy
    : tenantState.client.site_termos_uso?.trim() || defaultTerms
))
const paragraphs = computed(() => String(body.value || '').split(/\n+/).map((item) => item.trim()).filter(Boolean))
</script>

<template>
  <main class="min-h-screen bg-slate-50 pb-16">
    <PageHero width="max-w-3xl" :eyebrow="tenantName" :title="title" back-to="/" back-label="Página inicial" />

    <section class="relative z-10 mx-auto -mt-16 max-w-3xl px-4 sm:px-6">
      <article class="rounded-2xl bg-white p-6 shadow-sm ring-1 ring-slate-200 sm:p-10">
        <span class="grid size-12 place-items-center rounded-2xl bg-[var(--brand-primary)] text-white shadow-lg">
          <component :is="icon" class="size-6" />
        </span>
        <div class="mt-6 space-y-4 text-[15px] font-medium leading-7 text-slate-700">
          <p v-for="(paragraph, index) in paragraphs" :key="index">{{ paragraph }}</p>
        </div>
        <div class="mt-8 flex flex-wrap gap-2 border-t border-slate-100 pt-6 text-sm font-bold">
          <RouterLink v-if="isPrivacy" class="rounded-xl px-4 py-2.5 text-slate-700 ring-1 ring-slate-200 transition hover:bg-slate-50" :to="{ name: 'terms' }">Ler os termos de uso</RouterLink>
          <RouterLink v-else class="rounded-xl px-4 py-2.5 text-slate-700 ring-1 ring-slate-200 transition hover:bg-slate-50" :to="{ name: 'privacy' }">Ler a política de privacidade</RouterLink>
          <RouterLink class="rounded-xl bg-[var(--brand-primary)] px-4 py-2.5 text-white transition hover:brightness-95" :to="{ name: 'filter' }">Ver viagens</RouterLink>
        </div>
      </article>
    </section>
  </main>
</template>
