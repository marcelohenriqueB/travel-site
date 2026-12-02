<script setup>
import { computed, onMounted, reactive, ref, watch } from 'vue'
import { RouterLink } from 'vue-router'
import { useRouter } from 'vue-router'
import { ArrowRight, LayoutGrid, Search } from '@lucide/vue'
import AdBanner from '../components/AdBanner.vue'
import AvailableDatePicker from '../components/AvailableDatePicker.vue'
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
  departureDate: '',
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
    ? [{ uid: client.uid || tenantState.clientUid, name: client.name || client.site_titulo || 'Nossas viagens', logo: client.logo || '' }]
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
const totalRotasSite = computed(() => new Set(routeSource.value.map((ticket) => ticket.id)).size)
const ticketsDaEmpresa = computed(() => (
  empresaSelecionada.value
    ? routeSource.value.filter((ticket) => getTicketEmpresaUid(ticket) === empresaSelecionada.value)
    : routeSource.value
))
const initialTickets = computed(() => sortRoutesByDemand(ticketsDaEmpresa.value).slice(0, 6))
const tituloTickets = computed(() => {
  if (!empresaSelecionada.value) return mostrarEmpresas.value ? 'Viagens disponíveis' : 'Rotas mais procuradas'
  const empresa = empresasSite.value.find((item) => item.uid === empresaSelecionada.value)
  return empresa ? `Viagens ${empresa.name}` : 'Viagens disponíveis'
})

function getTicketEmpresaUid(ticket) {
  const raw = ticket?.raw || {}
  return raw.operador?.uid || raw.operador_client_uid || tenantState.client.uid || tenantState.clientUid
}

function selecionarEmpresa(uid, rolar = false) {
  empresaSelecionada.value = uid
  // calendário, origens e destinos passam a usar só as rotas da empresa
  if (searchForm.origin && !originOptions.value.includes(searchForm.origin)) searchForm.origin = ''
  if (searchForm.destination && !destinationOptions.value.includes(searchForm.destination)) searchForm.destination = ''
  syncSearchDateWithAvailability()
  if (rolar) {
    document.getElementById('viagens')?.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
}

function formatarPreco(valor) {
  return Number(valor).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' })
}
const originOptions = computed(() => getUniqueOptions(ticketsDaEmpresa.value, 'origin'))
const destinationOptions = computed(() => getUniqueOptions(ticketsDaEmpresa.value, 'destination'))
const availableDates = computed(() => getAvailableDates(ticketsDaEmpresa.value, {
  origin: searchForm.origin,
  destination: searchForm.destination,
  embarcacaoId: searchForm.embarcacaoId,
}))
const availableDatePrices = computed(() => getAvailableDatePrices(ticketsDaEmpresa.value, {
  origin: searchForm.origin,
  destination: searchForm.destination,
  embarcacaoId: searchForm.embarcacaoId,
}))
const homeHeroImage = computed(() => tenantState.client.banner_site || tenantState.client.capa || heroImage)
const siteTitle = computed(() => tenantState.client.site_titulo || tenantState.client.name || '')
const siteSubtitle = computed(() => tenantState.client.site_subtitulo || 'Viagens fluviais com reserva simples e segura')
const siteDescription = computed(() => tenantState.client.site_descricao || 'Consulte rotas por data, embarcação, origem e destino em uma página de busca completa.')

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

const erroData = ref(false)

// A data começa em branco para o cliente escolher; só é limpa quando deixa
// de ter saída (troca de empresa, origem, destino ou embarcação)
function syncSearchDateWithAvailability() {
  if (!searchForm.departureDate || !availableDates.value.length) return
  if (!availableDates.value.includes(searchForm.departureDate)) searchForm.departureDate = ''
}

watch(() => searchForm.departureDate, (valor) => {
  if (valor) erroData.value = false
})

async function submitHomeSearch() {
  syncSearchDateWithAvailability()
  if (!searchForm.departureDate) {
    erroData.value = true
    return
  }

  await router.push({
    name: 'filter',
    query: {
      data: searchForm.departureDate,
      passageiros: searchForm.passengers,
      ...(searchForm.origin ? { origem: searchForm.origin } : {}),
      ...(searchForm.destination ? { destino: searchForm.destination } : {}),
      ...(searchForm.embarcacaoId ? { embarcacao_id: searchForm.embarcacaoId } : {}),
      ...(empresaSelecionada.value ? { empresa: empresaSelecionada.value } : {}),
    },
  })
}
</script>

<template>
  <main class="pb-16">
    <AdBanner posicao="TOPO" variant="full" @loaded="(total) => (temAnuncioTopo = total > 0)" />

    <section v-if="!temAnuncioTopo" class="relative overflow-hidden">
      <div class="absolute inset-0 bg-cover bg-center" :style="{ backgroundImage: `url(${homeHeroImage})` }"></div>
      <div class="absolute inset-0 bg-gradient-to-r from-slate-950/80 via-slate-950/45 to-slate-950/10"></div>

      <div class="relative z-10 mx-auto flex min-h-[440px] max-w-6xl flex-col justify-center px-4 pb-24 pt-14 text-white sm:px-6">
        <p v-if="siteTitle" class="text-xs font-extrabold uppercase tracking-[.25em] text-white/80">{{ siteTitle }}</p>
        <h1 class="mt-3 max-w-3xl text-4xl font-extrabold leading-[1.05] tracking-tight sm:text-6xl">{{ siteSubtitle }}</h1>
        <p class="mt-4 max-w-xl text-base font-semibold text-white/85 sm:text-lg">{{ siteDescription }}</p>
      </div>
    </section>

    <section class="relative z-10 -mt-12 sm:-mt-16">
      <div class="mx-auto max-w-5xl px-4 sm:px-6">
        <form class="rounded-2xl bg-white/95 p-4 shadow-[0_20px_60px_-15px_rgba(8,20,34,.35)] ring-1 ring-black/5 backdrop-blur" @submit.prevent="submitHomeSearch">
          <div v-if="mostrarEmpresas" class="mb-3 flex flex-wrap items-center gap-2 border-b border-slate-100 pb-3 text-xs font-bold">
            <span class="mr-1 text-[10px] uppercase tracking-wide text-slate-400">Empresa</span>
              <button
                type="button"
                class="rounded-full px-3.5 py-1.5 transition"
                :class="!empresaSelecionada ? 'bg-slate-900 text-white' : 'bg-white text-slate-700 ring-1 ring-slate-200 hover:ring-slate-300'"
                @click="selecionarEmpresa('')"
              >
                Todas
              </button>
              <button
                v-for="empresa in empresasSite"
                :key="`chip-${empresa.uid}`"
                type="button"
                class="flex items-center gap-1.5 rounded-full px-3 py-1.5 transition"
                :class="empresaSelecionada === empresa.uid ? 'bg-slate-900 text-white' : 'bg-white text-slate-700 ring-1 ring-slate-200 hover:ring-slate-300'"
                @click="selecionarEmpresa(empresa.uid)"
              >
                <img v-if="empresa.logo" :src="empresa.logo" alt="" class="size-4 rounded-full object-contain" />
                <span v-else class="grid size-4 place-items-center rounded-full bg-sky-100 text-[9px] text-sky-900">{{ empresa.name.charAt(0).toUpperCase() }}</span>
                {{ empresa.name }}
              </button>
            <span v-if="empresaSelecionada" class="ml-1 font-semibold text-slate-400">Calendário com os dias desta empresa</span>
          </div>
          <div class="grid gap-3 sm:grid-cols-2 lg:grid-cols-[1fr_1fr_1fr_.8fr_auto]">
            <label class="rounded-xl bg-slate-50 px-4 py-2 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
              <span class="block text-[10px] font-bold uppercase tracking-wide text-slate-400">Saindo de</span>
              <select v-model="searchForm.origin" class="-ml-1 w-full bg-transparent text-sm font-bold text-slate-900 outline-none" @change="syncSearchDateWithAvailability">
                <option value="">Qualquer origem</option>
                <option v-for="origin in originOptions" :key="origin" :value="origin">{{ origin }}</option>
              </select>
            </label>

            <label class="rounded-xl bg-slate-50 px-4 py-2 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
              <span class="block text-[10px] font-bold uppercase tracking-wide text-slate-400">Indo para</span>
              <select v-model="searchForm.destination" class="-ml-1 w-full bg-transparent text-sm font-bold text-slate-900 outline-none" @change="syncSearchDateWithAvailability">
                <option value="">Qualquer destino</option>
                <option v-for="destination in destinationOptions" :key="destination" :value="destination">{{ destination }}</option>
              </select>
            </label>

            <div class="relative h-[52px] rounded-xl bg-slate-50 px-4 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]" :class="erroData ? 'ring-2 ring-rose-400' : 'ring-1 ring-slate-200'">
              <AvailableDatePicker v-model="searchForm.departureDate" label="Data da ida" :available-dates="availableDates" :date-prices="availableDatePrices" />
              <p v-if="erroData" class="absolute -bottom-5 left-1 text-[11px] font-bold text-rose-600">Escolha a data da viagem</p>
            </div>

            <label class="rounded-xl bg-slate-50 px-4 py-2 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
              <span class="block text-[10px] font-bold uppercase tracking-wide text-slate-400">Passageiros</span>
              <select v-model.number="searchForm.passengers" class="-ml-1 w-full bg-transparent text-sm font-bold text-slate-900 outline-none">
                <option v-for="n in 5" :key="n" :value="n">{{ n }} passageiro{{ n === 1 ? '' : 's' }}</option>
              </select>
            </label>

            <button
              class="inline-flex h-[52px] items-center justify-center gap-2 rounded-xl bg-[var(--brand-primary)] px-7 text-sm font-extrabold text-white shadow-lg shadow-black/15 transition hover:brightness-95 sm:col-span-2 lg:col-span-1"
              type="submit"
            >
              <Search class="size-4" />
              Buscar
            </button>
          </div>

          <div class="mt-3 flex flex-wrap items-center gap-2 border-t border-slate-100 pt-3 text-xs font-bold">
            <select
              v-if="boats.length"
              v-model="searchForm.embarcacaoId"
              class="ml-auto rounded-full bg-white px-3 py-1.5 font-bold text-slate-700 outline-none ring-1 ring-slate-200"
              aria-label="Embarcação"
              @change="syncSearchDateWithAvailability"
            >
              <option value="">Todas as embarcações</option>
              <option v-for="boat in boats" :key="boat.id" :value="boat.id">{{ boat.nome }}</option>
            </select>
            <RouterLink
              class="rounded-full px-3 py-1.5 text-slate-500 transition hover:text-slate-900"
              :class="boats.length ? '' : 'ml-auto'"
              :to="{ name: 'filter', query: { data: searchForm.departureDate || today } }"
            >
              Busca avançada →
            </RouterLink>
          </div>
        </form>
      </div>
    </section>

    <section v-if="mostrarEmpresas" id="empresas" class="mx-auto max-w-6xl scroll-mt-20 px-4 pt-16 sm:px-6">
      <p class="text-xs font-extrabold uppercase tracking-[.2em] text-[var(--brand-primary)]">Empresas parceiras</p>
      <h2 class="mt-1 text-2xl font-extrabold tracking-tight text-slate-900 sm:text-3xl">Escolha com quem viajar</h2>
      <div class="mt-6 grid gap-6 md:grid-cols-2">
        <article
          v-for="empresa in empresasSite"
          :key="`empresa-${empresa.uid}`"
          class="group relative overflow-hidden rounded-3xl bg-white p-6 shadow-sm ring-1 transition hover:shadow-xl"
          :class="empresaSelecionada === empresa.uid ? 'ring-2 ring-[var(--brand-primary)]' : 'ring-slate-200'"
        >
          <div class="absolute -right-10 -top-10 size-40 rounded-full bg-[var(--brand-primary)] opacity-10 transition group-hover:scale-110"></div>
          <div class="relative flex items-center gap-4">
            <img v-if="empresa.logo" :src="empresa.logo" :alt="empresa.name" class="size-16 shrink-0 rounded-2xl bg-slate-50 object-contain p-1.5 ring-1 ring-slate-100" />
            <span v-else class="grid size-16 shrink-0 place-items-center rounded-2xl bg-[var(--brand-primary)] text-2xl font-extrabold text-white shadow-lg">{{ empresa.name.charAt(0).toUpperCase() }}</span>
            <div class="min-w-0">
              <p class="truncate text-xl font-extrabold text-slate-900">{{ empresa.name }}</p>
              <p v-if="loadingRoutes && !empresa.total" class="mt-1 h-4 w-28 animate-pulse rounded bg-slate-200"></p>
              <p v-else class="text-sm font-semibold text-slate-500">{{ empresa.total }} rota{{ empresa.total === 1 ? '' : 's' }} disponíve{{ empresa.total === 1 ? 'l' : 'is' }}</p>
            </div>
          </div>
          <div class="relative mt-6 flex items-end justify-between gap-3">
            <p v-if="empresa.menorPreco" class="text-xs font-bold text-slate-400">
              a partir de<br />
              <span class="text-3xl font-extrabold tracking-tight text-slate-900">{{ formatarPreco(empresa.menorPreco) }}</span>
            </p>
            <span v-else></span>
            <button
              type="button"
              class="inline-flex items-center gap-1.5 rounded-xl bg-slate-900 px-5 py-3 text-sm font-extrabold text-white transition hover:bg-slate-700"
              @click="selecionarEmpresa(empresa.uid, true)"
            >
              Ver viagens
              <ArrowRight class="size-4" />
            </button>
          </div>
        </article>
      </div>
    </section>

    <div class="pt-16">
      <AdBanner posicao="MEIO" variant="contained" />
    </div>

    <div id="viagens" class="scroll-mt-20">
      <TicketGrid
        eyebrow="Próximas saídas"
        :title="tituloTickets"
        :tickets="initialTickets"
        :total-count="initialTickets.length"
        :loading="loadingRoutes"
      >
        <template v-if="mostrarEmpresas" #actions>
          <span></span>
        </template>
        <template v-if="mostrarEmpresas" #filters>
          <div class="-mx-4 mt-6 flex gap-3 overflow-x-auto px-4 pb-2 sm:mx-0 sm:px-0">
            <button
              type="button"
              class="flex shrink-0 items-center gap-3 rounded-2xl px-4 py-3 text-left transition"
              :class="!empresaSelecionada ? 'bg-slate-900 text-white shadow-lg' : 'bg-white text-slate-700 ring-1 ring-slate-200 hover:ring-slate-300'"
              @click="selecionarEmpresa('')"
            >
              <span class="grid size-10 shrink-0 place-items-center rounded-xl" :class="!empresaSelecionada ? 'bg-white/15' : 'bg-slate-100'">
                <LayoutGrid class="size-5" />
              </span>
              <span>
                <span class="block text-sm font-extrabold">Todas as empresas</span>
                <span class="block text-xs font-semibold opacity-70">{{ totalRotasSite }} rota{{ totalRotasSite === 1 ? '' : 's' }}</span>
              </span>
            </button>
            <button
              v-for="empresa in empresasSite"
              :key="`filtro-${empresa.uid}`"
              type="button"
              class="flex shrink-0 items-center gap-3 rounded-2xl px-4 py-3 text-left transition"
              :class="empresaSelecionada === empresa.uid ? 'bg-slate-900 text-white shadow-lg' : 'bg-white text-slate-700 ring-1 ring-slate-200 hover:ring-slate-300'"
              @click="selecionarEmpresa(empresa.uid)"
            >
              <img v-if="empresa.logo" :src="empresa.logo" alt="" class="size-10 shrink-0 rounded-xl bg-white object-contain p-0.5 ring-1 ring-slate-100" />
              <span v-else class="grid size-10 shrink-0 place-items-center rounded-xl bg-[var(--brand-primary)] text-sm font-extrabold text-white">{{ empresa.name.charAt(0).toUpperCase() }}</span>
              <span class="min-w-0">
                <span class="block max-w-52 truncate text-sm font-extrabold">{{ empresa.name }}</span>
                <span class="block text-xs font-semibold opacity-70">
                  {{ empresa.total }} rota{{ empresa.total === 1 ? '' : 's' }}<template v-if="empresa.menorPreco"> · a partir de {{ formatarPreco(empresa.menorPreco) }}</template>
                </span>
              </span>
            </button>
          </div>
        </template>
      </TicketGrid>

      <div class="mx-auto -mt-4 flex max-w-6xl justify-center px-4 sm:px-6">
        <RouterLink
          class="inline-flex h-12 items-center justify-center gap-2 rounded-full px-6 text-sm font-extrabold text-slate-800 ring-1 ring-slate-300 transition hover:bg-white hover:ring-slate-400"
          :to="{ name: 'filter', query: { data: searchForm.departureDate || today } }"
        >
          Ver todas as viagens
          <ArrowRight class="size-4" />
        </RouterLink>
      </div>
    </div>

  </main>
</template>
