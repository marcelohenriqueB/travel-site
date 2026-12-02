<script setup>
import { computed } from 'vue'
import { Ship } from '@lucide/vue'
import { RouterLink } from 'vue-router'
import { tenantState } from '../stores/tenantStore'

defineProps({
  boats: {
    type: Array,
    default: () => [],
  },
  selectedBoatId: {
    type: [String, Number],
    default: '',
  },
  loading: {
    type: Boolean,
    default: false,
  },
  linkMode: {
    type: Boolean,
    default: false,
  },
  baseQuery: {
    type: Object,
    default: () => ({}),
  },
})

const emit = defineEmits(['select'])

const mostrarEmpresa = computed(() => (tenantState.client.operadores || []).length > 0)

function empresaDoBarco(boat) {
  if (boat.operador) return boat.operador
  return { name: tenantState.client.name || tenantState.client.site_titulo || '', logo: tenantState.client.logo || '' }
}

function totalRotas(boat) {
  return boat.rotas_nomes?.length || boat.rotas_ids?.length || 0
}
</script>

<template>
  <section id="embarcacoes" class="mx-auto max-w-6xl scroll-mt-20 px-4 py-12 sm:px-6">
    <div class="flex flex-wrap items-end justify-between gap-4">
      <div>
        <p class="text-xs font-extrabold uppercase tracking-[.2em] text-[var(--brand-primary)]">Frota</p>
        <h2 class="mt-1 text-2xl font-extrabold tracking-tight text-slate-900 sm:text-3xl">Embarcações</h2>
      </div>

      <RouterLink
        v-if="linkMode"
        :to="{ name: 'filter', query: baseQuery }"
        class="rounded-full border px-4 py-2 text-xs font-bold"
        :class="!selectedBoatId ? 'border-[var(--brand-primary)] bg-[var(--brand-primary)] text-white' : 'border-slate-300 bg-white text-slate-600'"
      >
        Todas
      </RouterLink>
      <button
        v-else
        class="rounded-full border px-4 py-2 text-xs font-bold"
        :class="!selectedBoatId ? 'border-[var(--brand-primary)] bg-[var(--brand-primary)] text-white' : 'border-slate-300 bg-white text-slate-600'"
        @click="emit('select', '')"
      >
        Todas
      </button>
    </div>

    <div v-if="loading" class="mt-6 grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
      <div v-for="item in 4" :key="item" class="h-44 animate-pulse rounded-2xl bg-slate-200"></div>
    </div>

    <div v-else-if="!boats.length" class="mt-6 rounded-2xl border border-dashed border-slate-300 bg-white p-8 text-center">
      <Ship class="mx-auto size-9 text-slate-400" />
      <h3 class="mt-3 text-lg font-extrabold text-slate-900">Nenhuma embarcação publicada</h3>
      <p class="mt-1 text-sm font-semibold text-slate-500">As embarcações cadastradas aparecem aqui.</p>
    </div>

    <div v-else class="mt-6 grid gap-5 sm:grid-cols-2 lg:grid-cols-4">
      <RouterLink
        v-if="linkMode"
        v-for="boat in boats"
        :key="boat.id"
        class="overflow-hidden rounded-2xl bg-white text-left shadow-sm ring-1 transition hover:-translate-y-1 hover:shadow-lg"
        :class="String(selectedBoatId) === String(boat.id) ? 'ring-2 ring-[var(--brand-primary)]' : 'ring-slate-200'"
        :to="{ name: 'filter', query: { ...baseQuery, embarcacao_id: boat.id } }"
      >
        <img v-if="boat.foto_url || boat.foto" class="h-28 w-full object-cover" :src="boat.foto_url || boat.foto" :alt="boat.nome" />
        <div v-else class="grid h-28 place-items-center bg-slate-100 text-[var(--brand-primary)]">
          <Ship class="size-10" />
        </div>
        <div class="p-4">
          <h3 class="truncate font-extrabold text-slate-900">{{ boat.nome }}</h3>
          <p class="mt-0.5 flex items-center gap-1.5 text-xs font-semibold text-slate-500">
            <template v-if="mostrarEmpresa && empresaDoBarco(boat).name">
              <img v-if="empresaDoBarco(boat).logo" :src="empresaDoBarco(boat).logo" alt="" class="size-4 shrink-0 rounded-full object-contain" />
              <span v-else class="grid size-4 shrink-0 place-items-center rounded-full bg-sky-100 text-[9px] font-extrabold text-sky-900">{{ empresaDoBarco(boat).name.charAt(0).toUpperCase() }}</span>
              <span class="truncate">{{ empresaDoBarco(boat).name }} ·</span>
            </template>
            <span class="shrink-0">{{ totalRotas(boat) }} rota{{ totalRotas(boat) === 1 ? '' : 's' }}</span>
          </p>
        </div>
      </RouterLink>

      <button
        v-else
        v-for="boat in boats"
        :key="boat.id"
        class="overflow-hidden rounded-2xl bg-white text-left shadow-sm ring-1 transition hover:-translate-y-1 hover:shadow-lg"
        :class="String(selectedBoatId) === String(boat.id) ? 'ring-2 ring-[var(--brand-primary)]' : 'ring-slate-200'"
        @click="emit('select', boat.id)"
      >
        <img v-if="boat.foto_url || boat.foto" class="h-28 w-full object-cover" :src="boat.foto_url || boat.foto" :alt="boat.nome" />
        <div v-else class="grid h-28 place-items-center bg-slate-100 text-[var(--brand-primary)]">
          <Ship class="size-10" />
        </div>
        <div class="p-4">
          <h3 class="truncate font-extrabold text-slate-900">{{ boat.nome }}</h3>
          <p class="mt-0.5 flex items-center gap-1.5 text-xs font-semibold text-slate-500">
            <template v-if="mostrarEmpresa && empresaDoBarco(boat).name">
              <img v-if="empresaDoBarco(boat).logo" :src="empresaDoBarco(boat).logo" alt="" class="size-4 shrink-0 rounded-full object-contain" />
              <span v-else class="grid size-4 shrink-0 place-items-center rounded-full bg-sky-100 text-[9px] font-extrabold text-sky-900">{{ empresaDoBarco(boat).name.charAt(0).toUpperCase() }}</span>
              <span class="truncate">{{ empresaDoBarco(boat).name }} ·</span>
            </template>
            <span class="shrink-0">{{ totalRotas(boat) }} rota{{ totalRotas(boat) === 1 ? '' : 's' }}</span>
          </p>
        </div>
      </button>
    </div>
  </section>
</template>
