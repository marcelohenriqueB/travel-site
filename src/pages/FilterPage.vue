<script setup>
import { computed, onBeforeUnmount, onMounted, reactive, ref } from 'vue'
import { RouterLink, useRoute, useRouter } from 'vue-router'
import { ArrowLeft, LayoutGrid, Search } from '@lucide/vue'
import AvailableDatePicker from '../components/AvailableDatePicker.vue'
import TicketGrid from '../components/TicketGrid.vue'
import { listPublicBoats, listPublicRoutes } from '../services/customerApi'
import { cachePublicRoutes, cachePublicTickets, mapPublicRouteToTicket } from '../stores/publicRouteStore'
import { resolveTicketOperator, tenantState } from '../stores/tenantStore'
import { formatDateBr, getTodayDateInputValue, normalizeApiCollection } from '../utils/formatters'
import { getAvailableDatePrices, getAvailableDates } from '../utils/routeDiscovery'

const route = useRoute()
const router = useRouter()

const tripSearch = reactive({
  origin: route.query.origem || '',
  destination: route.query.destino || '',
  departureDate: route.query.data || getTodayDateInputValue(),
  passengers: Number(route.query.passageiros || 1),
  tripType: 'round_trip',
  embarcacaoId: route.query.embarcacao_id || '',
})

const routeResults = ref(null)
const routeCatalog = ref(null)
const boats = ref([])
const apiSummary = ref(null)
const loadingBoats = ref(false)
const loadingRoutes = ref(true)
const routesError = ref('')
let searchChangeTimer = null

const visibleTickets = computed(() => {
  const source = routeResults.value ?? []

  return source.filter((ticket) => {
    const originMatches = !tripSearch.origin || ticket.origin === tripSearch.origin
    const destinationMatches = !tripSearch.destination || ticket.destination === tripSearch.destination
    return originMatches && destinationMatches
  })
})

// ---- Filtro por empresa (quando o site vende mais de uma conta)
const empresaFiltro = ref(route.query.empresa || '')

function empresaDoTicket(ticket) {
  const operador = resolveTicketOperator(ticket)
  if (operador) return { uid: operador.uid, name: operador.name || '', logo: operador.logo || '' }
  const client = tenantState.client
  return { uid: client.uid || tenantState.clientUid, name: client.name || client.site_titulo || '', logo: client.logo || '' }
}

const empresasFiltro = computed(() => {
  const mapa = new Map()
  // Todas as empresas vendidas no site aparecem, mesmo sem viagem na data
  const client = tenantState.client
  const parceiras = Array.isArray(client.operadores) ? client.operadores : []
  if (!parceiras.length || client.vende_proprios_dados) {
    const propria = { uid: client.uid || tenantState.clientUid, name: client.name || client.site_titulo || '', logo: client.logo || '' }
    if (propria.uid) mapa.set(propria.uid, { ...propria, total: 0, menorPreco: null })
  }
  parceiras.forEach((empresa) => {
    if (empresa?.uid) mapa.set(empresa.uid, { uid: empresa.uid, name: empresa.name || '', logo: empresa.logo || '', total: 0, menorPreco: null })
  })
  visibleTickets.value.forEach((ticket) => {
    const empresa = empresaDoTicket(ticket)
    if (!empresa.uid) return
    const atual = mapa.get(empresa.uid) || { ...empresa, total: 0, menorPreco: null }
    atual.total += 1
    const preco = Number(ticket.value || 0)
    if (preco > 0 && (atual.menorPreco === null || preco < atual.menorPreco)) atual.menorPreco = preco
    mapa.set(empresa.uid, atual)
  })
  return [...mapa.values()]
})

const empresaFiltroAtual = computed(() => empresasFiltro.value.find((item) => item.uid === empresaFiltro.value))
const tituloResultado = computed(() => {
  if (empresaFiltroAtual.value) return `Viagens ${empresaFiltroAtual.value.name}`
  if (selectedBoat.value) return `Viagens · ${selectedBoat.value.nome}`
  return 'Viagens disponíveis'
})

const filteredTickets = computed(() => (
  empresaFiltro.value
    ? visibleTickets.value.filter((ticket) => empresaDoTicket(ticket).uid === empresaFiltro.value)
    : visibleTickets.value
))

const discoveryRoutes = computed(() => routeCatalog.value?.length ? routeCatalog.value : routeResults.value ?? [])
// Com empresa escolhida, calendário, origens e destinos usam só as rotas dela
const rotasDaEmpresa = computed(() => (
  empresaFiltro.value
    ? discoveryRoutes.value.filter((ticket) => empresaDoTicket(ticket).uid === empresaFiltro.value)
    : discoveryRoutes.value
))
const originOptions = computed(() => getUniqueOptions(rotasDaEmpresa.value, 'origin'))
const destinationOptions = computed(() => getUniqueOptions(rotasDaEmpresa.value, 'destination'))
const selectedBoat = computed(() => boats.value.find((boat) => String(boat.id) === String(tripSearch.embarcacaoId)))
const availableDates = computed(() => getAvailableDates(rotasDaEmpresa.value, {
  origin: tripSearch.origin,
  destination: tripSearch.destination,
  embarcacaoId: tripSearch.embarcacaoId,
}))
const availableDatePrices = computed(() => getAvailableDatePrices(rotasDaEmpresa.value, {
  origin: tripSearch.origin,
  destination: tripSearch.destination,
  embarcacaoId: tripSearch.embarcacaoId,
}))

onMounted(async () => {
  await loadBoats()
  await fetchRouteCatalog()
  syncDateWithAvailability()
  await fetchRoutes()
})

onBeforeUnmount(() => {
  window.clearTimeout(searchChangeTimer)
})

function getUniqueOptions(items, key) {
  return [...new Set(items.map((item) => item[key]).filter(Boolean))]
}

async function loadBoats() {
  if (!tenantState.clientUid) {
    return
  }

  loadingBoats.value = true

  try {
    const response = await listPublicBoats({ client_uid: tenantState.clientUid })
    boats.value = normalizeApiCollection(response, 'embarcacoes')
  } catch {
    boats.value = []
  } finally {
    loadingBoats.value = false
  }
}

async function submitSearch() {
  syncDateWithAvailability()

  await router.replace({
    name: 'filter',
    query: {
      data: tripSearch.departureDate,
      passageiros: tripSearch.passengers,
      ...(tripSearch.origin ? { origem: tripSearch.origin } : {}),
      ...(tripSearch.destination ? { destino: tripSearch.destination } : {}),
      ...(tripSearch.embarcacaoId ? { embarcacao_id: tripSearch.embarcacaoId } : {}),
      ...(empresaFiltro.value ? { empresa: empresaFiltro.value } : {}),
    },
  })
  await fetchRoutes()
}

function searchAfterFilterChange() {
  syncDateWithAvailability()
  window.clearTimeout(searchChangeTimer)
  searchChangeTimer = window.setTimeout(() => {
    submitSearch()
  }, 200)
}

async function escolherEmpresa(uid) {
  if (empresaFiltro.value === uid) return
  empresaFiltro.value = uid
  if (tripSearch.origin && !originOptions.value.includes(tripSearch.origin)) tripSearch.origin = ''
  if (tripSearch.destination && !destinationOptions.value.includes(tripSearch.destination)) tripSearch.destination = ''
  syncDateWithAvailability()
  await submitSearch()
}

async function selectBoat(boatId) {
  tripSearch.embarcacaoId = boatId
  syncDateWithAvailability()
  await submitSearch()
}

function syncDateWithAvailability() {
  if (!availableDates.value.length || availableDates.value.includes(tripSearch.departureDate)) {
    return
  }

  tripSearch.departureDate = availableDates.value[0]
}

async function fetchRouteCatalog() {
  if (!tenantState.clientUid) {
    return
  }

  try {
    const response = await listPublicRoutes({
      client_uid: tenantState.clientUid,
    })
    const routes = normalizeApiCollection(response, 'rotas')
    routeCatalog.value = cachePublicTickets(routes.map((item) => mapPublicRouteToTicket(item, tripSearch.departureDate)))
  } catch {
    routeCatalog.value = null
  }
}

async function fetchRoutes() {
  if (!tenantState.clientUid) {
    routeResults.value = []
    loadingRoutes.value = false
    return
  }

  loadingRoutes.value = true
  routesError.value = ''

  try {
    const params = {
      client_uid: tenantState.clientUid,
      data: tripSearch.departureDate,
    }

    if (tripSearch.embarcacaoId) {
      params.embarcacao_id = tripSearch.embarcacaoId
    }

    const response = await listPublicRoutes(params)
    const routes = normalizeApiCollection(response, 'rotas')
    const responseBoat = response?.embarcacao || selectedBoat.value || null

    apiSummary.value = {
      date: response?.data || tripSearch.departureDate,
      weekday: response?.dia_semana || '',
      total: response?.total ?? routes.length,
      boat: responseBoat,
    }
    routeResults.value = cachePublicRoutes(routes, tripSearch.departureDate, responseBoat)
    if (routeCatalog.value?.length) {
      cachePublicTickets([...routeCatalog.value, ...routeResults.value])
    }
  } catch (error) {
    routesError.value = error.message
    routeResults.value = []
    apiSummary.value = {
      date: tripSearch.departureDate,
      weekday: '',
      total: 0,
      boat: selectedBoat.value || null,
    }
  } finally {
    loadingRoutes.value = false
  }
}
</script>

<template>
  <main class="min-h-screen bg-slate-50 pb-16">
    <section class="relative overflow-hidden bg-[var(--brand-secondary)] pb-28 pt-10 text-white">
      <div class="absolute -right-24 -top-24 size-96 rounded-full bg-[var(--brand-primary)] opacity-20 blur-3xl"></div>
      <div class="relative mx-auto flex max-w-6xl flex-wrap items-end justify-between gap-5 px-4 sm:px-6">
        <div>
          <RouterLink class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-white/70 transition hover:text-white" to="/">
            <ArrowLeft class="size-4" />
            Página inicial
          </RouterLink>
          <h1 class="mt-4 text-3xl font-extrabold tracking-tight sm:text-5xl">Encontre sua passagem</h1>
          <p class="mt-2 max-w-xl text-sm font-semibold text-white/75 sm:text-base">
            Escolha a data, a origem e o destino para ver as viagens disponíveis.
          </p>
        </div>
        <div class="flex flex-wrap gap-2 text-xs font-bold">
          <span class="rounded-full bg-white/10 px-4 py-2 ring-1 ring-white/15 backdrop-blur">{{ formatDateBr(apiSummary?.date || tripSearch.departureDate) }}</span>
          <span class="rounded-full bg-white/10 px-4 py-2 ring-1 ring-white/15 backdrop-blur">{{ filteredTickets.length }} viage{{ filteredTickets.length === 1 ? 'm' : 'ns' }}</span>
        </div>
      </div>
    </section>

    <section class="relative z-10 -mt-16">
      <div class="mx-auto max-w-6xl px-4 sm:px-6">
        <form class="rounded-2xl bg-white p-4 shadow-[0_20px_60px_-15px_rgba(8,20,34,.35)] ring-1 ring-black/5 sm:p-5" @submit.prevent="submitSearch">
          <div v-if="empresasFiltro.length > 1" class="mb-4 border-b border-slate-100 pb-4">
            <p class="text-[10px] font-bold uppercase tracking-wide text-slate-400">1. Escolha a empresa</p>
            <div class="-mx-1 mt-2 flex gap-2 overflow-x-auto px-1 pb-1">
              <button
                type="button"
                class="flex shrink-0 items-center gap-2.5 rounded-xl py-2 pl-2 pr-4 text-left transition"
                :class="!empresaFiltro ? 'bg-slate-900 text-white shadow-md' : 'bg-slate-50 text-slate-700 ring-1 ring-slate-200 hover:ring-slate-300'"
                @click="escolherEmpresa('')"
              >
                <span class="grid size-8 shrink-0 place-items-center rounded-lg" :class="!empresaFiltro ? 'bg-white/15' : 'bg-white ring-1 ring-slate-200'">
                  <LayoutGrid class="size-4" />
                </span>
                <span class="text-sm font-extrabold">Todas</span>
              </button>
              <button
                v-for="empresa in empresasFiltro"
                :key="`topo-${empresa.uid}`"
                type="button"
                class="flex shrink-0 items-center gap-2.5 rounded-xl py-2 pl-2 pr-4 text-left transition"
                :class="empresaFiltro === empresa.uid ? 'bg-slate-900 text-white shadow-md' : 'bg-slate-50 text-slate-700 ring-1 ring-slate-200 hover:ring-slate-300'"
                @click="escolherEmpresa(empresa.uid)"
              >
                <img v-if="empresa.logo" :src="empresa.logo" alt="" class="size-8 shrink-0 rounded-lg bg-white object-contain p-0.5" />
                <span v-else class="grid size-8 shrink-0 place-items-center rounded-lg bg-[var(--brand-primary)] text-xs font-extrabold text-white">{{ empresa.name.charAt(0).toUpperCase() }}</span>
                <span class="max-w-48 truncate text-sm font-extrabold">{{ empresa.name }}</span>
              </button>
            </div>
            <p v-if="empresaFiltroAtual" class="mt-2 text-xs font-semibold text-slate-500">
              O calendário mostra só os dias com saída de <span class="font-extrabold text-slate-700">{{ empresaFiltroAtual.name }}</span>.
            </p>
          </div>

          <div class="mb-4 inline-flex rounded-full bg-slate-100 p-1 text-xs font-bold">
            <button
              type="button"
              class="rounded-full px-5 py-2 transition"
              :class="tripSearch.tripType === 'one_way' ? 'bg-white text-slate-900 shadow' : 'text-slate-500'"
              @click="tripSearch.tripType = 'one_way'"
            >
              Somente ida
            </button>
            <button
              type="button"
              class="rounded-full px-5 py-2 transition"
              :class="tripSearch.tripType === 'round_trip' ? 'bg-white text-slate-900 shadow' : 'text-slate-500'"
              @click="tripSearch.tripType = 'round_trip'"
            >
              Ida e volta
            </button>
          </div>

          <div class="grid gap-3 sm:grid-cols-2 lg:grid-cols-[1fr_1fr_1fr_.8fr_auto]">
            <label class="rounded-xl bg-slate-50 px-4 py-2 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
              <span class="block text-[10px] font-bold uppercase tracking-wide text-slate-400">Saindo de</span>
              <select v-model="tripSearch.origin" class="-ml-1 w-full bg-transparent text-sm font-bold text-slate-900 outline-none" @change="searchAfterFilterChange">
                <option value="">Qualquer origem</option>
                <option v-for="origin in originOptions" :key="origin" :value="origin">{{ origin }}</option>
              </select>
            </label>

            <label class="rounded-xl bg-slate-50 px-4 py-2 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
              <span class="block text-[10px] font-bold uppercase tracking-wide text-slate-400">Indo para</span>
              <select v-model="tripSearch.destination" class="-ml-1 w-full bg-transparent text-sm font-bold text-slate-900 outline-none" @change="searchAfterFilterChange">
                <option value="">Qualquer destino</option>
                <option v-for="destination in destinationOptions" :key="destination" :value="destination">{{ destination }}</option>
              </select>
            </label>

            <div class="relative h-[52px] rounded-xl bg-slate-50 px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
              <AvailableDatePicker v-model="tripSearch.departureDate" label="Data da ida" :available-dates="availableDates" :date-prices="availableDatePrices" @change="searchAfterFilterChange" />
            </div>

            <label class="rounded-xl bg-slate-50 px-4 py-2 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
              <span class="block text-[10px] font-bold uppercase tracking-wide text-slate-400">Passageiros</span>
              <select v-model.number="tripSearch.passengers" class="-ml-1 w-full bg-transparent text-sm font-bold text-slate-900 outline-none" @change="searchAfterFilterChange">
                <option v-for="n in 5" :key="n" :value="n">{{ n }} passageiro{{ n === 1 ? '' : 's' }}</option>
              </select>
            </label>

            <button
              class="inline-flex h-[52px] items-center justify-center gap-2 rounded-xl bg-[var(--brand-primary)] px-7 text-sm font-extrabold text-white shadow-lg shadow-black/15 transition hover:brightness-95 disabled:opacity-60 sm:col-span-2 lg:col-span-1"
              :disabled="loadingRoutes"
            >
              <Search class="size-4" />
              {{ loadingRoutes ? 'Buscando...' : 'Buscar' }}
            </button>
          </div>
        </form>
      </div>
    </section>

    <section class="mx-auto max-w-6xl px-4 pt-10 sm:px-6">
      <div class="min-w-0">
        <p v-if="routesError" class="mb-4 rounded-xl bg-amber-50 p-4 text-sm font-bold text-amber-800 ring-1 ring-amber-200">
          Não foi possível carregar as viagens agora. Tente novamente em instantes.
        </p>

        <TicketGrid
          eyebrow="Resultado da busca"
          :title="tituloResultado"
          :tickets="filteredTickets"
          :total-count="filteredTickets.length"
          :loading="loadingRoutes"
          embedded
        >
        </TicketGrid>
      </div>
    </section>
  </main>
</template>
