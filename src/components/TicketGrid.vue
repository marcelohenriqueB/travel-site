<script setup>
import { computed } from 'vue'
import { Ship } from '@lucide/vue'
import { RouterLink } from 'vue-router'
import { resolveTicketOperator, tenantState } from '../stores/tenantStore'

const props = defineProps({
  title: {
    type: String,
    default: 'Rotas disponíveis',
  },
  eyebrow: {
    type: String,
    default: 'Próximas saídas',
  },
  subtitle: {
    type: String,
    default: '',
  },
  tickets: {
    type: Array,
    required: true,
  },
  loading: {
    type: Boolean,
    default: false,
  },
  totalCount: {
    type: Number,
    default: null,
  },
  embedded: {
    type: Boolean,
    default: false,
  },
})

const resultCount = computed(() => props.totalCount ?? props.tickets.length)

// Destaca o menor preço só quando há mais de uma opção para comparar
const menorPreco = computed(() => {
  const valores = props.tickets.map((ticket) => Number(ticket.value || 0)).filter((valor) => valor > 0)
  return valores.length > 1 ? Math.min(...valores) : null
})

const mostrarEmpresa = computed(() => (tenantState.client.operadores || []).length > 0)

function empresaDoTicket(ticket) {
  const operador = resolveTicketOperator(ticket)
  if (operador) return operador
  const client = tenantState.client
  return { name: client.name || client.site_titulo || '', logo: client.logo || '' }
}

function dataCurta(valor) {
  if (!valor) return ''
  const [ano, mes, dia] = String(valor).slice(0, 10).split('-').map(Number)
  if (!ano || !mes || !dia) return valor
  const data = new Date(ano, mes - 1, dia)
  const semana = data.toLocaleDateString('pt-BR', { weekday: 'short' }).replace('.', '')
  const mesCurto = data.toLocaleDateString('pt-BR', { month: 'short' }).replace('.', '')
  return `${semana.charAt(0).toUpperCase()}${semana.slice(1)}, ${String(dia).padStart(2, '0')} ${mesCurto}`
}

// Esconde o subtítulo quando ele só repete "Origem x Destino"
function mostrarDetalhe(ticket) {
  const texto = String(ticket.boat || '').trim().toLowerCase()
  if (!texto) return false
  return texto !== `${ticket.origin} x ${ticket.destination}`.toLowerCase()
}

function horaCurta(valor) {
  return valor ? String(valor).slice(0, 5) : ''
}

function vagasTexto(seats) {
  if (seats == null) return 'Vagas a confirmar'
  if (seats <= 0) return 'Esgotado'
  if (seats <= 10) return `Últimas ${seats} vaga${seats === 1 ? '' : 's'}`
  return `${seats} vagas`
}

function vagasClasse(seats) {
  if (seats == null) return 'bg-slate-100 text-slate-600'
  if (seats <= 0) return 'bg-rose-50 text-rose-700'
  if (seats <= 10) return 'bg-amber-50 text-amber-700'
  return 'bg-emerald-50 text-emerald-700'
}
</script>

<template>
  <section :class="embedded ? 'py-0' : 'mx-auto max-w-6xl px-4 py-12 sm:px-6'">
    <div class="flex flex-wrap items-end justify-between gap-4">
      <div>
        <p v-if="eyebrow" class="text-xs font-extrabold uppercase tracking-[.2em] text-[var(--brand-primary)]">{{ eyebrow }}</p>
        <h2 class="mt-1 text-2xl font-extrabold tracking-tight text-slate-900 sm:text-3xl">{{ title }}</h2>
        <p v-if="subtitle" class="mt-1 text-sm font-semibold text-slate-500">{{ subtitle }}</p>
      </div>
      <slot name="actions">
        <span class="rounded-full bg-white px-4 py-2 text-xs font-bold text-slate-600 shadow-sm ring-1 ring-slate-200">
          {{ resultCount }} resultado{{ resultCount === 1 ? '' : 's' }}
        </span>
      </slot>
    </div>

    <slot name="filters" />

    <div v-if="loading" class="mt-7 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
      <div v-for="item in 3" :key="item" class="h-[360px] animate-pulse rounded-2xl bg-slate-200"></div>
    </div>

    <div v-else-if="!tickets.length" class="mt-7 rounded-2xl border border-dashed border-slate-300 bg-white p-10 text-center">
      <Ship class="mx-auto size-9 text-slate-300" />
      <h3 class="mt-3 text-xl font-extrabold text-slate-900">Nenhuma viagem encontrada</h3>
      <p class="mt-1 text-sm font-semibold text-slate-500">Tente outra data, embarcação, origem ou destino.</p>
    </div>

    <div v-else class="mt-7 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
      <article
        v-for="ticket in tickets"
        :key="ticket.cacheKey || `${ticket.id}-${ticket.departure || ''}`"
        class="group flex flex-col overflow-hidden rounded-2xl bg-white shadow-sm ring-1 ring-slate-200 transition hover:-translate-y-1 hover:shadow-xl"
      >
        <div class="relative h-40 overflow-hidden">
          <img class="size-full object-cover transition duration-500 group-hover:scale-105" :src="ticket.image" :alt="ticket.boat" loading="lazy" />
          <div class="absolute inset-0 bg-gradient-to-t from-black/55 to-transparent"></div>
          <span
            v-if="mostrarEmpresa && empresaDoTicket(ticket).name"
            class="absolute left-3 top-3 flex max-w-[70%] items-center gap-1.5 rounded-full bg-white/95 px-2.5 py-1 text-[11px] font-extrabold text-slate-800 shadow"
          >
            <img v-if="empresaDoTicket(ticket).logo" :src="empresaDoTicket(ticket).logo" alt="" class="size-4 shrink-0 rounded-full object-contain" />
            <span v-else class="grid size-4 shrink-0 place-items-center rounded-full bg-sky-100 text-[9px] text-sky-900">{{ empresaDoTicket(ticket).name.charAt(0).toUpperCase() }}</span>
            <span class="truncate">{{ empresaDoTicket(ticket).name }}</span>
          </span>
          <span
            v-if="menorPreco && Number(ticket.value) === menorPreco"
            class="absolute right-3 top-3 rounded-full bg-emerald-500 px-2.5 py-1 text-[11px] font-extrabold text-white shadow"
          >
            Menor preço
          </span>
          <p class="absolute bottom-3 left-4 text-xs font-bold text-white/95">
            {{ dataCurta(ticket.departure) }}<template v-if="ticket.departureTime"> · {{ horaCurta(ticket.departureTime) }}</template>
          </p>
        </div>

        <div class="flex flex-1 flex-col p-5">
          <div class="flex items-center gap-2 text-lg font-extrabold text-slate-900">
            <span class="truncate">{{ ticket.origin }}</span>
            <span class="h-px min-w-6 flex-1 border-t border-dashed border-slate-300"></span>
            <span class="truncate">{{ ticket.destination }}</span>
          </div>
          <p v-if="mostrarDetalhe(ticket)" class="mt-1 truncate text-xs font-semibold text-slate-500">{{ ticket.boat }}</p>

          <div class="mt-auto pt-4">
            <div class="flex items-end justify-between gap-3">
              <p class="min-w-0 text-[11px] font-bold text-slate-400">
                por pessoa<br />
                <span class="block truncate text-2xl font-extrabold text-slate-900">{{ ticket.price }}</span>
              </p>
              <span class="shrink-0 whitespace-nowrap rounded-full px-2.5 py-1 text-[11px] font-extrabold" :class="vagasClasse(ticket.seats)">
                {{ vagasTexto(ticket.seats) }}
              </span>
            </div>

            <RouterLink
              :data-testid="`reserve-ticket-${ticket.id}`"
              class="mt-4 flex h-11 w-full items-center justify-center rounded-xl bg-[var(--brand-primary)] text-sm font-extrabold text-white shadow-lg shadow-black/10 transition hover:brightness-95"
              :to="{ name: 'reservation', params: { id: ticket.id }, query: { data: ticket.departure } }"
            >
              Reservar
            </RouterLink>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>
