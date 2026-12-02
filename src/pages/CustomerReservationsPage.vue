<script setup>
import { computed, onMounted, reactive, ref, watch } from 'vue'
import { RouterLink, useRouter } from 'vue-router'
import { ArrowRight, CalendarDays, ChevronLeft, ChevronRight, ReceiptText, Search, Ship, UsersRound } from '@lucide/vue'
import PageHero from '../components/PageHero.vue'
import { listCustomerReservations } from '../services/customerApi'
import { authState } from '../stores/authStore'
import { formatDateBr } from '../utils/formatters'

const router = useRouter()
const reservations = ref([])
const loading = ref(false)
const error = ref('')
const pagination = ref(null)
const total = ref(0)
const filters = reactive({
  status: '',
  page: 1,
  perPage: 10,
})

const statusOptions = [
  { label: 'Todas', value: '' },
  { label: 'Reservada', value: 'RESERVADA' },
  { label: 'Aguardando embarque', value: 'AGUARDANDO_EMBARQUE' },
  { label: 'Cancelada', value: 'CANCELADA' },
]

const pageLabel = computed(() => {
  if (!pagination.value) {
    return `Pagina ${filters.page}`
  }

  return `Pagina ${pagination.value.current_page} de ${pagination.value.num_pages}`
})

onMounted(async () => {
  if (!authState.access) {
    await router.replace({ name: 'login', query: { redirect: '/minhas-reservas' } })
    return
  }

  await fetchReservations()
})

watch(
  () => filters.status,
  async () => {
    filters.page = 1
    await fetchReservations()
  },
)

async function fetchReservations() {
  if (!authState.access) {
    return
  }

  loading.value = true
  error.value = ''

  try {
    const response = await listCustomerReservations(
      {
        page: filters.page,
        per_page: filters.perPage,
        ...(filters.status ? { status: filters.status } : {}),
      },
      authState.access,
    )

    reservations.value = response?.reservas || []
    pagination.value = response?.pagination || null
    total.value = response?.total || reservations.value.length
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

async function goToPage(page) {
  filters.page = page
  await fetchReservations()
}

function statusClasse(reservation) {
  if (reservation.pago) return 'bg-emerald-50 text-emerald-700'
  const status = String(reservation.status_reserva || '').toLowerCase()
  if (status.includes('cancel') || status.includes('expir')) return 'bg-rose-50 text-rose-700'
  if (status.includes('pend') || status.includes('aguard')) return 'bg-amber-50 text-amber-700'
  return 'bg-sky-50 text-sky-700'
}

function formatMoney(value) {
  const numberValue = Number(String(value || '0').replace(',', '.'))
  return numberValue.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' })
}
</script>

<template>
  <main class="min-h-screen bg-slate-50 pb-16">
    <PageHero eyebrow="Área do cliente" title="Minhas reservas" subtitle="Acompanhe suas viagens, pagamentos e passagens.">
      <template #actions>
        <label class="flex h-11 items-center gap-2 rounded-full bg-white/10 pl-4 pr-3 text-sm font-bold text-white ring-1 ring-white/15 backdrop-blur">
          <Search class="size-4 text-white/70" />
          <select v-model="filters.status" class="bg-transparent outline-none [&>option]:text-slate-900">
            <option v-for="option in statusOptions" :key="option.value" :value="option.value">{{ option.label }}</option>
          </select>
        </label>
      </template>
    </PageHero>

    <section class="relative z-10 mx-auto -mt-16 max-w-6xl px-4 sm:px-6">
      <div class="overflow-hidden rounded-2xl bg-white shadow-sm ring-1 ring-slate-200">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 px-5 py-4">
          <p class="text-sm font-extrabold text-slate-900">{{ total }} reserva{{ total === 1 ? '' : 's' }}</p>
          <p class="text-xs font-bold text-slate-400">{{ pageLabel }}</p>
        </div>

        <div v-if="loading" class="grid gap-3 p-5">
          <div v-for="item in 4" :key="item" class="h-24 animate-pulse rounded-xl bg-slate-100"></div>
        </div>

        <div v-else-if="error" class="p-5">
          <p class="rounded-xl bg-rose-50 p-3 text-sm font-bold text-rose-700 ring-1 ring-rose-200">{{ error }}</p>
        </div>

        <div v-else-if="!reservations.length" class="px-6 py-14 text-center">
          <span class="mx-auto grid size-16 place-items-center rounded-2xl bg-slate-100 text-slate-400">
            <ReceiptText class="size-8" />
          </span>
          <h2 class="mt-4 text-xl font-extrabold text-slate-900">Nenhuma reserva por aqui</h2>
          <p class="mt-1 text-sm font-semibold text-slate-500">Quando você reservar uma viagem, ela aparece nesta página.</p>
          <RouterLink class="mt-6 inline-flex h-11 items-center gap-2 rounded-xl bg-[var(--brand-primary)] px-6 text-sm font-extrabold text-white shadow-lg shadow-black/10" :to="{ name: 'filter' }">
            Procurar viagens
            <ArrowRight class="size-4" />
          </RouterLink>
        </div>

        <ul v-else class="divide-y divide-slate-100">
          <li v-for="reservation in reservations" :key="reservation.id">
            <RouterLink
              class="group grid gap-4 px-5 py-4 transition hover:bg-slate-50 md:grid-cols-[minmax(0,1fr)_auto] md:items-center"
              :to="{ name: 'reservation-detail', params: { id: reservation.id } }"
            >
              <div class="flex min-w-0 gap-4">
                <img
                  v-if="reservation.embarcacao?.foto_url"
                  class="hidden size-16 shrink-0 rounded-xl object-cover sm:block"
                  :src="reservation.embarcacao.foto_url"
                  :alt="reservation.embarcacao.nome"
                />
                <span v-else class="hidden size-16 shrink-0 place-items-center rounded-xl bg-slate-100 text-slate-400 sm:grid">
                  <Ship class="size-7" />
                </span>
                <div class="min-w-0">
                  <div class="flex flex-wrap items-center gap-2">
                    <h2 class="flex items-center gap-2 text-base font-extrabold text-slate-900">
                      {{ reservation.rota?.saindo_de || 'Origem' }}
                      <ArrowRight class="size-4 text-[var(--brand-primary)]" />
                      {{ reservation.rota?.indo_para || 'Destino' }}
                    </h2>
                    <span class="rounded-full px-2.5 py-0.5 text-[11px] font-extrabold" :class="statusClasse(reservation)">
                      {{ reservation.pago ? 'Pago' : reservation.status_reserva }}
                    </span>
                  </div>
                  <p class="mt-0.5 truncate text-xs font-semibold text-slate-500">{{ reservation.embarcacao?.nome || reservation.rota?.nome }} · Reserva #{{ reservation.id }}</p>
                  <div class="mt-2 flex flex-wrap gap-x-4 gap-y-1 text-xs font-bold text-slate-600">
                    <span class="inline-flex items-center gap-1.5">
                      <CalendarDays class="size-3.5 text-[var(--brand-primary)]" />
                      {{ formatDateBr(reservation.data_reserva) }}
                    </span>
                    <span class="inline-flex items-center gap-1.5">
                      <UsersRound class="size-3.5 text-[var(--brand-primary)]" />
                      {{ reservation.passageiros?.length || 0 }} passageiro{{ reservation.passageiros?.length === 1 ? '' : 's' }}
                    </span>
                    <span v-if="reservation.forma_pagamento">{{ reservation.forma_pagamento }}</span>
                  </div>
                </div>
              </div>

              <div class="flex items-center justify-between gap-4 md:justify-end">
                <p class="text-xl font-extrabold text-slate-900">{{ formatMoney(reservation.valor_total) }}</p>
                <span class="grid size-9 place-items-center rounded-full bg-slate-100 text-slate-500 transition group-hover:bg-[var(--brand-primary)] group-hover:text-white">
                  <ChevronRight class="size-4" />
                </span>
              </div>
            </RouterLink>
          </li>
        </ul>

        <div v-if="pagination?.has_previous || pagination?.has_next" class="flex items-center justify-between gap-3 border-t border-slate-100 px-5 py-4">
          <button
            class="inline-flex h-10 items-center gap-1.5 rounded-xl px-4 text-sm font-bold text-slate-600 ring-1 ring-slate-200 transition hover:bg-slate-50 disabled:opacity-40"
            :disabled="!pagination?.has_previous"
            @click="goToPage(pagination.previous_page)"
          >
            <ChevronLeft class="size-4" />
            Anterior
          </button>
          <button
            class="inline-flex h-10 items-center gap-1.5 rounded-xl px-4 text-sm font-bold text-slate-600 ring-1 ring-slate-200 transition hover:bg-slate-50 disabled:opacity-40"
            :disabled="!pagination?.has_next"
            @click="goToPage(pagination.next_page)"
          >
            Próxima
            <ChevronRight class="size-4" />
          </button>
        </div>
      </div>
    </section>
  </main>
</template>
