<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import { RouterLink } from 'vue-router'
import { useRouter } from 'vue-router'
import { CalendarDays, MapPin, Search, Ship, UsersRound } from '@lucide/vue'
import AdBanner from '../components/AdBanner.vue'
import AvailableDatePicker from '../components/AvailableDatePicker.vue'
import PublicBoatsSection from '../components/PublicBoatsSection.vue'
import TicketGrid from '../components/TicketGrid.vue'
import heroImage from '../assets/hero-amazonia.jpg'
import { listPublicBoats, listPublicRoutes } from '../services/customerApi'
import { cachePublicRoutes, cachePublicTickets, mapPublicRouteToTicket } from '../stores/publicRouteStore'
import { tenantState } from '../stores/tenantStore'
import { getTodayDateInputValue, normalizeApiCollection } from '../utils/formatters'
import { getAvailableDatePrices, getAvailableDates, sortRoutesByDemand } from '../utils/routeDiscovery'

const today = getTodayDateInputValue()
const router = useRouter()
const routeResults = ref(null)
const routeCatalog = ref(null)
const boats = ref([])
const loadingBoats = ref(false)
const loadingRoutes = ref(true)
const searchForm = reactive({
  origin: '',
  destination: '',
  departureDate: today,
  passengers: 1,
  embarcacaoId: '',
})

const routeSource = computed(() => routeCatalog.value?.length ? routeCatalog.value : routeResults.value ?? [])

// ---- Publicidade no topo: quando existe, substitui o hero
const temAnuncioTopo = ref(false)

// ---- Empresas vendidas no site (quando o site vende mais de uma conta)
const empresaSelecionada = ref('')
const empresasSite = computed(() => {
  const client = tenantState.client
  const parceiras = Array.isArray(client.operadores) ? client.operadores : []
  const proprias = !parceiras.length || client.vende_proprios_dados
    ? [{ uid: client.uid || tenantState.clientUid, name: client.site_titulo || client.name || 'Nossas viagens', logo: client.logo || '' }]
    : []

  return [...proprias, ...parceiras].map((empresa) => {
    const tickets = routeSource.value.filter((ticket) => getTicketEmpresaUid(ticket) === empresa.uid)
    const precos = tickets.map((ticket) => Number(ticket.value || 0)).filter((valor) => valor > 0)
    return {
      ...empresa,
      total: new Set(tickets.map((ticket) => ticket.id)).size,
      menorPreco: precos.length ? Math.min(...precos) : null,
    }
  })
})
const mostrarEmpresas = computed(() => empresasSite.value.length > 1)
const ticketsDaEmpresa = computed(() => (
  empresaSelecionada.value
    ? routeSource.value.filter((ticket) => getTicketEmpresaUid(ticket) === empresaSelecionada.value)
    : routeSource.value
))
const initialTickets = computed(() => sortRoutesByDemand(ticketsDaEmpresa.value).slice(0, 6))
const tituloTickets = computed(() => {
  if (!empresaSelecionada.value) return 'Rotas mais procuradas'
  const empresa = empresasSite.value.find((item) => item.uid === empresaSelecionada.value)
  return empresa ? `Viagens ${empresa.name}` : 'Rotas mais procuradas'
})

function getTicketEmpresaUid(ticket) {
  const raw = ticket?.raw || {}
  return raw.operador?.uid || raw.operador_client_uid || tenantState.client.uid || tenantState.clientUid
}

function selecionarEmpresa(uid, rolar = false) {
  empresaSelecionada.value = uid
  if (rolar) {
    document.getElementById('viagens')?.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
}

function formatarPreco(valor) {
  return Number(valor).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' })
}
const originOptions = computed(() => getUniqueOptions(routeSource.value, 'origin'))
const destinationOptions = computed(() => getUniqueOptions(routeSource.value, 'destination'))
const availableDates = computed(() => getAvailableDates(routeSource.value, {
  origin: searchForm.origin,
  destination: searchForm.destination,
  embarcacaoId: searchForm.embarcacaoId,
}))
const availableDatePrices = computed(() => getAvailableDatePrices(routeSource.value, {
  origin: searchForm.origin,
  destination: searchForm.destination,
  embarcacaoId: searchForm.embarcacaoId,
}))
const homeHeroImage = computed(() => tenantState.client.banner_site || tenantState.client.capa || heroImage)
const siteTitle = computed(() => tenantState.client.site_titulo || tenantState.client.name || '')
const siteSubtitle = computed(() => tenantState.client.site_subtitulo || 'Viagens fluviais com reserva simples e segura')
const siteDescription = computed(() => tenantState.client.site_descricao || 'Consulte rotas por data, embarcacao, origem e destino em uma pagina de busca completa.')

onMounted(async () => {
  await loadBoats()
  await fetchRouteCatalog()
  syncSearchDateWithAvailability()
  await fetchInitialRoutes()
})

async function loadBoats() {
  if (!tenantState.clientUid) {
    return
  }

  loadingBoats.value = true

  try {
    const response = await listPublicBoats({
      client_uid: tenantState.clientUid,
    })
    boats.value = normalizeApiCollection(response, 'embarcacoes')
  } catch {
    boats.value = []
  } finally {
    loadingBoats.value = false
  }
}

async function fetchInitialRoutes() {
  if (!tenantState.clientUid) {
    loadingRoutes.value = false
    return
  }

  loadingRoutes.value = true

  try {
    const response = await listPublicRoutes({
      client_uid: tenantState.clientUid,
      data: searchForm.departureDate || today,
    })
    const routes = normalizeApiCollection(response, 'rotas')
    routeResults.value = cachePublicRoutes(routes, searchForm.departureDate || today)
    if (routeCatalog.value?.length) {
      cachePublicTickets([...routeCatalog.value, ...routeResults.value])
    }
  } catch {
    routeResults.value = []
  } finally {
    loadingRoutes.value = false
  }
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
    routeCatalog.value = cachePublicTickets(routes.map((route) => mapPublicRouteToTicket(route, today)))
  } catch {
    routeCatalog.value = null
  }
}

function getUniqueOptions(items, key) {
  return [...new Set(items.map((item) => item[key]).filter(Boolean))]
}

function syncSearchDateWithAvailability() {
  if (!availableDates.value.length || availableDates.value.includes(searchForm.departureDate)) {
    return
  }

  searchForm.departureDate = availableDates.value[0]
}

async function submitHomeSearch() {
  syncSearchDateWithAvailability()

  await router.push({
    name: 'filter',
    query: {
      data: searchForm.departureDate,
      passageiros: searchForm.passengers,
      ...(searchForm.origin ? { origem: searchForm.origin } : {}),
      ...(searchForm.destination ? { destino: searchForm.destination } : {}),
      ...(searchForm.embarcacaoId ? { embarcacao_id: searchForm.embarcacaoId } : {}),
    },
  })
}
</script>

<template>
  <main>
    <AdBanner posicao="TOPO" variant="full" @loaded="(total) => (temAnuncioTopo = total > 0)" />

    <section v-if="!temAnuncioTopo" class="relative overflow-hidden border-b-4 border-[var(--brand-primary)]">
      <div class="absolute inset-0 bg-cover bg-center" :style="{ backgroundImage: `url(${homeHeroImage})` }"></div>
      <div class="absolute inset-0 bg-gradient-to-b from-sky-950/20 via-sky-950/25 to-sky-950/80"></div>

      <div class="relative z-10 mx-auto flex min-h-[560px] max-w-6xl flex-col justify-center px-4 py-16 text-white sm:px-6">
        <p v-if="siteTitle" class="text-sm font-black uppercase tracking-wide text-sky-100">{{ siteTitle }}</p>
        <h1 class="mt-2 max-w-3xl text-3xl font-black leading-tight sm:text-5xl">{{ siteSubtitle }}</h1>
        <p class="mt-3 max-w-2xl text-lg font-bold text-white/90 sm:text-2xl">{{ siteDescription }}</p>

        <div class="mt-8 flex flex-wrap gap-3">
          <RouterLink
            class="inline-flex h-12 items-center justify-center gap-2 rounded-full bg-[var(--brand-primary)] px-6 text-sm font-black text-white shadow-lg transition hover:brightness-95"
            :to="{ name: 'filter', query: { data: today } }"
          >
            <Search class="size-4" />
            Buscar passagens
          </RouterLink>
        </div>
      </div>
    </section>

    <section :class="temAnuncioTopo ? 'relative z-10 -mt-12 sm:-mt-16' : 'border-b border-slate-200 bg-white'">
      <div class="mx-auto max-w-6xl px-4 sm:px-6" :class="temAnuncioTopo ? 'pb-6' : 'py-6'">
        <form class="rounded-lg border border-slate-200 bg-white p-4 shadow-xl shadow-slate-200/70" @submit.prevent="submitHomeSearch">
          <div class="grid gap-3 lg:grid-cols-[1fr_1fr_1fr_0.8fr_auto]">
            <label class="flex h-12 items-center gap-2 rounded border border-slate-300 px-3 text-slate-600">
              <MapPin class="size-4 text-[var(--brand-primary)]" />
              <select v-model="searchForm.origin" class="w-full bg-transparent text-sm font-semibold outline-none" @change="syncSearchDateWithAvailability">
                <option value="">Origem</option>
                <option v-for="origin in originOptions" :key="origin" :value="origin">{{ origin }}</option>
              </select>
            </label>

            <label class="flex h-12 items-center gap-2 rounded border border-slate-300 px-3 text-slate-600">
              <MapPin class="size-4 text-[var(--brand-primary)]" />
              <select v-model="searchForm.destination" class="w-full bg-transparent text-sm font-semibold outline-none" @change="syncSearchDateWithAvailability">
                <option value="">Destino</option>
                <option v-for="destination in destinationOptions" :key="destination" :value="destination">
                  {{ destination }}
                </option>
              </select>
            </label>

            <label class="flex h-12 items-center gap-2 rounded border border-slate-300 px-3 text-slate-600">
              <CalendarDays class="size-4 text-[var(--brand-primary)]" />
              <AvailableDatePicker v-model="searchForm.departureDate" :available-dates="availableDates" :date-prices="availableDatePrices" />
            </label>

            <label class="flex h-12 items-center gap-2 rounded border border-slate-300 px-3 text-slate-600">
              <UsersRound class="size-4 text-[var(--brand-primary)]" />
              <select v-model.number="searchForm.passengers" class="w-full bg-transparent text-sm font-semibold outline-none">
                <option :value="1">1 Passageiro</option>
                <option :value="2">2 Passageiros</option>
                <option :value="3">3 Passageiros</option>
                <option :value="4">4 Passageiros</option>
                <option :value="5">5 Passageiros</option>
              </select>
            </label>

            <button
              class="inline-flex h-12 items-center justify-center gap-2 rounded bg-[var(--brand-primary)] px-6 text-sm font-black uppercase text-white transition hover:brightness-95"
              type="submit"
            >
              <Search class="size-4" />
              Buscar
            </button>
          </div>

          <div class="mt-3 grid gap-3 md:grid-cols-[1fr_auto]">
            <label class="flex h-12 items-center gap-2 rounded border border-slate-300 px-3 text-slate-600">
              <Ship class="size-4 text-[var(--brand-primary)]" />
              <select v-model="searchForm.embarcacaoId" class="w-full bg-transparent text-sm font-semibold outline-none" @change="syncSearchDateWithAvailability">
                <option value="">Todas as embarcacoes</option>
                <option v-for="boat in boats" :key="boat.id" :value="boat.id">{{ boat.nome }}</option>
              </select>
            </label>

            <RouterLink class="inline-flex h-12 items-center justify-center rounded border border-slate-300 px-5 text-sm font-black text-sky-950" :to="{ name: 'filter', query: { data: searchForm.departureDate || today } }">
              Busca avancada
            </RouterLink>
          </div>

          <div v-if="mostrarEmpresas" class="mt-3 flex flex-wrap items-center gap-2 border-t border-slate-100 pt-3 text-xs font-bold">
            <span class="mr-1 text-slate-400">Empresa</span>
            <button
              type="button"
              class="rounded-full px-3.5 py-1.5 transition"
              :class="!empresaSelecionada ? 'bg-sky-950 text-white' : 'bg-white text-slate-700 ring-1 ring-slate-200 hover:ring-slate-300'"
              @click="selecionarEmpresa('')"
            >
              Todas
            </button>
            <button
              v-for="empresa in empresasSite"
              :key="`chip-${empresa.uid}`"
              type="button"
              class="flex items-center gap-1.5 rounded-full px-3 py-1.5 transition"
              :class="empresaSelecionada === empresa.uid ? 'bg-sky-950 text-white' : 'bg-white text-slate-700 ring-1 ring-slate-200 hover:ring-slate-300'"
              @click="selecionarEmpresa(empresa.uid)"
            >
              <img v-if="empresa.logo" :src="empresa.logo" :alt="empresa.name" class="size-4 rounded-full object-contain" />
              <span v-else class="grid size-4 place-items-center rounded-full bg-sky-100 text-[9px] text-sky-900">{{ empresa.name.charAt(0).toUpperCase() }}</span>
              {{ empresa.name }}
            </button>
          </div>
        </form>
      </div>
    </section>

    <PublicBoatsSection
      :boats="boats"
      :loading="loadingBoats"
      link-mode
      :base-query="{ data: today }"
    />

    <section v-if="mostrarEmpresas" class="mx-auto max-w-6xl px-4 pt-12 sm:px-6">
      <p class="text-xs font-black uppercase tracking-widest text-[var(--brand-primary)]">Empresas parceiras</p>
      <h2 class="mt-1 text-2xl font-black text-sky-950">Escolha com quem viajar</h2>
      <div class="mt-6 grid gap-5 md:grid-cols-2">
        <article
          v-for="empresa in empresasSite"
          :key="`empresa-${empresa.uid}`"
          class="relative overflow-hidden rounded-2xl bg-white p-5 shadow-sm ring-1 transition"
          :class="empresaSelecionada === empresa.uid ? 'ring-2 ring-[var(--brand-primary)]' : 'ring-slate-200'"
        >
          <div class="flex items-center gap-4">
            <img v-if="empresa.logo" :src="empresa.logo" :alt="empresa.name" class="size-14 shrink-0 rounded-2xl bg-slate-50 object-contain p-1" />
            <span v-else class="grid size-14 shrink-0 place-items-center rounded-2xl bg-sky-100 text-2xl font-black text-sky-900">{{ empresa.name.charAt(0).toUpperCase() }}</span>
            <div class="min-w-0">
              <p class="truncate text-lg font-black text-sky-950">{{ empresa.name }}</p>
              <p class="text-sm font-semibold text-slate-500">{{ empresa.total }} rota{{ empresa.total === 1 ? '' : 's' }} disponíve{{ empresa.total === 1 ? 'l' : 'is' }}</p>
            </div>
          </div>
          <div class="mt-5 flex items-end justify-between gap-3">
            <p v-if="empresa.menorPreco" class="text-xs font-bold text-slate-400">
              a partir de<br />
              <span class="text-2xl font-black text-sky-950">{{ formatarPreco(empresa.menorPreco) }}</span>
            </p>
            <span v-else></span>
            <button
              type="button"
              class="rounded-xl bg-sky-950 px-4 py-2.5 text-xs font-black text-white transition hover:brightness-110"
              @click="selecionarEmpresa(empresa.uid, true)"
            >
              Ver viagens →
            </button>
          </div>
        </article>
      </div>
    </section>

    <div class="pt-12">
      <AdBanner posicao="MEIO" variant="contained" />
    </div>

    <div id="viagens" class="scroll-mt-20">
      <TicketGrid
        :title="tituloTickets"
        :tickets="initialTickets"
        :total-count="initialTickets.length"
        :loading="loadingRoutes"
      />
    </div>

    <section class="mx-auto max-w-6xl px-4 pb-12 sm:px-6">
      <RouterLink
        class="inline-flex h-12 items-center justify-center gap-2 rounded bg-[var(--brand-primary)] px-6 text-sm font-black uppercase text-white transition hover:brightness-95"
        :to="{ name: 'filter', query: { data: searchForm.departureDate || today } }"
      >
        <Ship class="size-4" />
        Ver todas as rotas e filtros
      </RouterLink>
    </section>
  </main>
</template>
