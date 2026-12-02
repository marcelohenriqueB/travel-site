<script setup>
import { computed, onMounted, reactive, ref, watch } from 'vue'
import { RouterLink, useRoute } from 'vue-router'
import { ArrowLeft, ArrowRight, BadgeCheck, Bed, Check, CheckCircle2, CreditCard, LockKeyhole, Mail, MapPin, Phone, Plus, QrCode, ShieldCheck, Ship, Trash2, UserRound, UsersRound } from '@lucide/vue'
import CheckoutAuthPanel from '../components/CheckoutAuthPanel.vue'
import OperatorCard from '../components/OperatorCard.vue'
import { buildReservationPayload, calculatePublicReservationValue, createCustomerReservation, listPublicAdicionais, listPublicRoutes, listPublicSuites } from '../services/customerApi'
import { authState } from '../stores/authStore'
import { cachePublicTickets, getCachedPublicRoute, mapPublicRouteToTicket, publicRouteState } from '../stores/publicRouteStore'
import { resolveTicketOperator, tenantState } from '../stores/tenantStore'
import { formatDateBr, normalizeApiCollection } from '../utils/formatters'

const route = useRoute()
const currentStep = ref(authState.access ? 2 : 1)
const loadingOptions = ref(false)
const submitting = ref(false)
const error = ref('')
const stepError = ref('')
const result = ref(null)
const simulatedPrice = ref(null)
const simulationLoading = ref(false)
const simulationError = ref('')
const termsAccepted = ref(false)
const routeLoading = ref(true)
const selectedTicket = ref(null)
let simulationTimer = null
const suites = ref([])
const adicionaisOptions = ref([])

const ticket = computed(() => selectedTicket.value || getCachedPublicRoute(route.params.id, route.query.data))
const ticketOperator = computed(() => (ticket.value ? resolveTicketOperator(ticket.value) : null))
const isLoggedIn = computed(() => Boolean(authState.access))
const stepItems = computed(() => [
  {
    id: 1,
    title: 'Identificação',
    icon: isLoggedIn.value ? CheckCircle2 : LockKeyhole,
    done: isLoggedIn.value,
    locked: false,
  },
  {
    id: 2,
    title: 'Passageiros',
    icon: currentStep.value > 2 ? CheckCircle2 : Ship,
    done: currentStep.value > 2,
    locked: !isLoggedIn.value,
  },
  {
    id: 3,
    title: 'Pagamento',
    icon: currentStep.value === 3 ? CreditCard : LockKeyhole,
    done: Boolean(result.value),
    locked: !isLoggedIn.value || currentStep.value < 3,
  },
])

const passengers = reactive([createPassenger()])

const holder = reactive({
  name: authState.customer?.nome || '',
  email: authState.customer?.email || '',
  cpf_cnpj: authState.customer?.cpf_cnpj || '',
  postal_code: '',
  address_number: '',
  address_complement: '',
  phone: authState.customer?.telefone || '',
  mobile_phone: authState.customer?.telefone || '',
})

const card = reactive({
  holder_name: '',
  number: '',
  expiry_month: '',
  expiry_year: '',
  ccv: '',
})

const cardPreviewNumber = computed(() => {
  const digits = onlyDigits(card.number)
  if (!digits) {
    return '0000 0000 0000 0000'
  }

  return (digits + '0000000000000000').slice(0, 16).replace(/(\d{4})(?=\d)/g, '$1 ')
})
const cardBrandLabel = computed(() => {
  const digits = onlyDigits(card.number)
  if (digits.startsWith('4')) {
    return 'Visa'
  }
  if (/^5[1-5]/.test(digits) || /^2[2-7]/.test(digits)) {
    return 'Mastercard'
  }
  if (/^3[47]/.test(digits)) {
    return 'Amex'
  }
  if (/^6/.test(digits)) {
    return 'Elo'
  }

  return 'Cartão'
})
const cardExpiryPreview = computed(() => {
  const month = card.expiry_month || 'MM'
  const year = card.expiry_year ? card.expiry_year.slice(-2) : 'AA'
  return `${month}/${year}`
})

const paymentMethodOptions = {
  PIX: { value: 'PIX', label: 'PIX', icon: QrCode },
  CREDIT_CARD: { value: 'CREDIT_CARD', label: 'Cartão de crédito', icon: CreditCard },
}

const allowedPaymentMethods = computed(() => {
  const configured = Array.isArray(tenantState.client.formas_pagamento) ? tenantState.client.formas_pagamento : []
  const valid = configured.filter((method) => paymentMethodOptions[method])
  return (valid.length ? valid : ['PIX', 'CREDIT_CARD']).map((method) => paymentMethodOptions[method])
})

const reservation = reactive({
  suiteId: '',
  paymentMethod: allowedPaymentMethods.value[0].value,
  adicionais: {},
})

watch(allowedPaymentMethods, (methods) => {
  if (!methods.some((method) => method.value === reservation.paymentMethod)) {
    reservation.paymentMethod = methods[0].value
  }
})

const selectedAdicionais = computed(() =>
  Object.entries(reservation.adicionais)
    .filter(([, quantity]) => Number(quantity) > 0)
    .map(([adicionalId, quantity]) => ({
      adicional_id: Number(adicionalId),
      quantidade: Number(quantity),
    })),
)
const simulatedTotal = computed(() => getSimulatedValue('valor_total'))
const simulatedTotalLabel = computed(() => formatCurrencyValue(simulatedTotal.value))
// Configuração do site: "Vender suíte no site"
const vendeSuite = computed(() => tenantState.client.site_vende_suite !== false)
const selectedSuite = computed(() => suites.value.find((suite) => String(suite.id) === String(reservation.suiteId)) || null)
const suiteIncludedLimit = computed(() => Number(selectedSuite.value?.passageiros_inclusos || 0))
const suiteMarkedPassengers = computed(() => passengers.filter((item) => item.suite).length)
const defaultCheckoutNoticeText = `Documentação obrigatória: Todos os passageiros devem apresentar documento oficial com foto durante o embarque.
Menores de 16 anos: Crianças ou adolescentes não podem viajar sozinhos ou acompanhados sem autorização autenticada em cartório.
Transporte de pets: A passagem não inclui automaticamente o transporte de pets. O embarque está sujeito a disponibilidade e limite por viagem.`
const checkoutNoticeText = computed(() => tenantState.client.site_avisos_previos?.trim() || defaultCheckoutNoticeText)
const noticeItems = computed(() => splitTextBlocks(checkoutNoticeText.value).map(parseNoticeItem))

onMounted(async () => {
  await loadSelectedRoute()

  if (!ticket.value) {
    return
  }

  fillPaymentHolderFields()
  await loadReservationOptions()
})

watch(
  () => authState.access,
  async () => {
    fillPaymentHolderFields()
    if (authState.access && currentStep.value === 1) {
      currentStep.value = 2
    }
    await loadReservationOptions()
  },
)

watch(currentStep, () => {
  stepError.value = ''
  error.value = ''
})

watch(
  [passengers, selectedAdicionais, () => reservation.suiteId, ticket],
  () => {
    scheduleSimulation()
  },
  { deep: true },
)

watch(
  () => reservation.suiteId,
  () => {
    normalizeSuitePassengers()
  },
)

function fillPaymentHolderFields() {
  holder.name = authState.customer?.nome || holder.name
  holder.email = authState.customer?.email || holder.email
  holder.cpf_cnpj = formatCpfCnpj(authState.customer?.cpf_cnpj || holder.cpf_cnpj)
  holder.postal_code = formatCep(authState.customer?.postal_code || holder.postal_code)
  holder.address_number = formatAddressNumber(authState.customer?.address_number || holder.address_number)
  holder.address_complement = authState.customer?.address_complement || holder.address_complement
  holder.phone = formatPhone(authState.customer?.telefone || holder.phone)
  holder.mobile_phone = formatPhone(authState.customer?.telefone || holder.mobile_phone)
}

async function loadReservationOptions() {
  if (!ticket.value || !tenantState.clientUid) {
    return
  }

  loadingOptions.value = true

  try {
    const [suitesResponse, adicionaisResponse] = await Promise.all([
      vendeSuite.value
        ? listPublicSuites({
          client_uid: tenantState.clientUid,
          data: ticket.value.departure,
          rota_id: ticket.value.id,
        })
        : Promise.resolve({ suites_disponiveis: [] }),
      listPublicAdicionais({
        client_uid: tenantState.clientUid,
        rota_id: ticket.value.id,
      }),
    ])

    suites.value = normalizeApiCollection(suitesResponse, ['suites_disponiveis', 'suites', 'data'])
    adicionaisOptions.value = normalizeApiCollection(adicionaisResponse, ['adicionais', 'data'])
  } catch (err) {
    error.value = err.message
  } finally {
    loadingOptions.value = false
  }
}

async function loadSelectedRoute() {
  const cachedRoute = getCachedPublicRoute(route.params.id, route.query.data)

  if (cachedRoute) {
    selectedTicket.value = cachedRoute
  }

  if (!tenantState.clientUid) {
    routeLoading.value = false
    return
  }

  routeLoading.value = !cachedRoute

  try {
    const response = await listPublicRoutes({
      client_uid: tenantState.clientUid,
      rota_id: route.params.id,
      ...(route.query.data ? { data: route.query.data } : {}),
    })
    const routes = normalizeApiCollection(response, 'rotas')
    const apiRoute = routes.find((item) => String(item.id) === String(route.params.id))

    if (apiRoute) {
      const mappedRoute = mapPublicRouteToTicket(apiRoute, route.query.data)
      selectedTicket.value = mappedRoute
      cachePublicTickets([...publicRouteState.routes, mappedRoute])
    }
  } catch (err) {
    error.value = err.message
  } finally {
    routeLoading.value = false
  }
}

function clearCardFields() {
  card.holder_name = ''
  card.number = ''
  card.expiry_month = ''
  card.expiry_year = ''
  card.ccv = ''
}

function getSimulationPayload() {
  if (!tenantState.clientUid || !ticket.value || !passengers.length) {
    return null
  }

  const hasRequiredPassengerData = passengers.every((item) => item.nome.trim() && item.documento.trim() && item.data_nascimento)

  if (!hasRequiredPassengerData) {
    return null
  }

  return {
    client_uid: tenantState.clientUid,
    rota_id: ticket.value.id,
    suite_id: reservation.suiteId || null,
    data_reserva: ticket.value.departure,
    passageiros: passengers.map((item) => ({
      nome: item.nome,
      documento: onlyDigits(item.documento),
      data_nascimento: item.data_nascimento,
      pcd: Boolean(item.pcd),
      suite: Boolean(reservation.suiteId && item.suite),
    })),
    adicionais: selectedAdicionais.value,
  }
}

function scheduleSimulation() {
  window.clearTimeout(simulationTimer)
  simulationError.value = ''

  const payload = getSimulationPayload()
  if (!payload) {
    simulatedPrice.value = null
    simulationLoading.value = false
    return
  }

  simulationLoading.value = true
  simulationTimer = window.setTimeout(() => {
    simulateReservationValue(payload)
  }, 450)
}

async function simulateReservationValue(payload) {
  try {
    const response = await calculatePublicReservationValue(payload)
    simulatedPrice.value = response?.data || response
  } catch (err) {
    simulatedPrice.value = null
    simulationError.value = err.message
  } finally {
    simulationLoading.value = false
  }
}

function getSimulatedValue(key) {
  return simulatedPrice.value?.[key] ?? simulatedPrice.value?.data?.[key] ?? null
}

function formatCurrencyValue(value) {
  if (value === null || value === undefined || value === '') {
    return ''
  }

  const numberValue = Number(String(value).replace(',', '.'))
  if (Number.isNaN(numberValue)) {
    return String(value)
  }

  return numberValue.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' })
}

function splitTextBlocks(value) {
  return String(value || '')
    .split(/\n+/)
    .map((item) => item.trim())
    .filter(Boolean)
}

function parseNoticeItem(value) {
  const index = value.indexOf(':')

  if (index <= 0) {
    return { title: '', body: value }
  }

  return {
    title: value.slice(0, index + 1),
    body: value.slice(index + 1).trim(),
  }
}

function onlyDigits(value) {
  return String(value || '').replace(/\D/g, '')
}

function formatCpfCnpj(value) {
  const digits = onlyDigits(value).slice(0, 14)

  if (digits.length <= 11) {
    return digits
      .replace(/^(\d{3})(\d)/, '$1.$2')
      .replace(/^(\d{3})\.(\d{3})(\d)/, '$1.$2.$3')
      .replace(/\.(\d{3})(\d)/, '.$1-$2')
      .slice(0, 14)
  }

  return digits
    .replace(/^(\d{2})(\d)/, '$1.$2')
    .replace(/^(\d{2})\.(\d{3})(\d)/, '$1.$2.$3')
    .replace(/\.(\d{3})(\d)/, '.$1/$2')
    .replace(/(\d{4})(\d)/, '$1-$2')
    .slice(0, 18)
}

function formatPhone(value) {
  const digits = onlyDigits(value).slice(0, 11)

  if (digits.length <= 10) {
    return digits
      .replace(/^(\d{2})(\d)/, '($1) $2')
      .replace(/(\d{4})(\d)/, '$1-$2')
      .slice(0, 14)
  }

  return digits
    .replace(/^(\d{2})(\d)/, '($1) $2')
    .replace(/(\d{5})(\d)/, '$1-$2')
    .slice(0, 15)
}

function formatCep(value) {
  return onlyDigits(value).slice(0, 8).replace(/^(\d{5})(\d)/, '$1-$2')
}

function formatCardNumber(value) {
  return onlyDigits(value).slice(0, 19).replace(/(\d{4})(?=\d)/g, '$1 ')
}

function formatExpiryMonth(value) {
  const digits = onlyDigits(value).slice(0, 2)
  if (!digits) {
    return ''
  }

  const month = Math.min(Number(digits), 12)
  return month ? String(month).padStart(digits.length === 1 ? 1 : 2, '0') : digits
}

function formatExpiryYear(value) {
  return onlyDigits(value).slice(0, 4)
}

function formatCvv(value) {
  return onlyDigits(value).slice(0, 4)
}

function formatAddressNumber(value) {
  return onlyDigits(value).slice(0, 8)
}

function formatPassengerDocument(index) {
  passengers[index].documento = formatCpfCnpj(passengers[index].documento)
}

function formatPassengerPhone(index) {
  passengers[index].telefone = formatPhone(passengers[index].telefone)
}

function createPassenger(defaults = {}) {
  return {
    nome: defaults.nome || '',
    documento: defaults.documento || '',
    data_nascimento: defaults.data_nascimento || '',
    telefone: defaults.telefone || '',
    email: defaults.email || '',
    pcd: Boolean(defaults.pcd),
    suite: Boolean(defaults.suite),
  }
}

function applyLoggedCustomerToPassenger(index) {
  if (!authState.customer || !passengers[index]) {
    return
  }

  passengers[index].nome = authState.customer.nome || passengers[index].nome
  passengers[index].documento = formatCpfCnpj(authState.customer.cpf_cnpj || passengers[index].documento)
  passengers[index].telefone = formatPhone(authState.customer.telefone || passengers[index].telefone)
  passengers[index].email = authState.customer.email || passengers[index].email
}

function addPassenger() {
  passengers.push(createPassenger())
}

function setPassengerCount(value) {
  const count = Math.min(Math.max(Number(value) || 1, 1), 10)

  while (passengers.length < count) {
    addPassenger()
  }

  while (passengers.length > count) {
    passengers.pop()
  }

  normalizeSuitePassengers()
}

function removePassenger(index) {
  if (passengers.length === 1) {
    return
  }

  passengers.splice(index, 1)
  normalizeSuitePassengers()
}

function normalizeSuitePassengers() {
  if (!reservation.suiteId) {
    passengers.forEach((item) => {
      item.suite = false
    })
    return
  }

  let marked = 0
  passengers.forEach((item) => {
    if (!item.suite) {
      return
    }

    marked += 1
    if (suiteIncludedLimit.value && marked > suiteIncludedLimit.value) {
      item.suite = false
    }
  })
}

function canMarkPassengerAsSuite(item) {
  return Boolean(reservation.suiteId) && (item.suite || suiteMarkedPassengers.value < suiteIncludedLimit.value)
}

function isAdicionalSelected(itemId) {
  return Number(reservation.adicionais[itemId] || 0) > 0
}

function toggleAdicional(item) {
  if (isAdicionalSelected(item.id)) {
    reservation.adicionais[item.id] = 0
    return
  }

  reservation.adicionais[item.id] = 1
}

function incrementAdicional(item) {
  const current = Number(reservation.adicionais[item.id] || 0)
  const limit = Number(item.limite_por_reserva || 9)
  reservation.adicionais[item.id] = Math.min(current + 1, limit)
}

function decrementAdicional(item) {
  const current = Number(reservation.adicionais[item.id] || 0)
  reservation.adicionais[item.id] = Math.max(current - 1, 0)
}

function canContinuePassengerStep() {
  const invalidIndex = passengers.findIndex((item) => !item.nome.trim() || !item.documento.trim() || !item.data_nascimento)

  if (invalidIndex >= 0) {
    stepError.value = `Preencha nome, CPF/CNPJ e data de nascimento do passageiro ${invalidIndex + 1}.`
    return false
  }

  if (reservation.suiteId && suiteMarkedPassengers.value > suiteIncludedLimit.value) {
    stepError.value = `A suite selecionada permite ${suiteIncludedLimit.value} passageiro(s) incluso(s).`
    return false
  }

  stepError.value = ''
  return true
}

function canContinueToPayment() {
  if (!canContinuePassengerStep()) {
    return false
  }

  if (!termsAccepted.value) {
    stepError.value = 'E necessario aceitar os termos de uso e a politica de privacidade para continuar.'
    return false
  }

  stepError.value = ''
  return true
}

function goToStep(step) {
  if (step === 1) {
    currentStep.value = 1
    return
  }

  if (!isLoggedIn.value) {
    currentStep.value = 1
    stepError.value = 'Entre ou cadastre-se para continuar.'
    return
  }

  if (step === 3 && !canContinueToPayment()) {
    currentStep.value = 2
    return
  }

  currentStep.value = step
}

async function submitReservation() {
  if (!authState.access) {
    error.value = 'Entre ou cadastre-se para finalizar a reserva.'
    currentStep.value = 1
    return
  }

  if (!canContinuePassengerStep()) {
    currentStep.value = 2
    return
  }

  if (!termsAccepted.value) {
    error.value = 'E necessario aceitar os termos e a politica de privacidade para continuar.'
    return
  }

  submitting.value = true
  error.value = ''
  result.value = null

  try {
    const payload = buildReservationPayload({
      ticket: ticket.value,
      passengers: passengers.map((item) => ({
        ...item,
        documento: onlyDigits(item.documento),
        telefone: onlyDigits(item.telefone),
      })),
      suiteId: reservation.suiteId || null,
      adicionais: selectedAdicionais.value,
      paymentMethod: reservation.paymentMethod,
      card: {
        ...card,
        number: onlyDigits(card.number),
        expiry_month: onlyDigits(card.expiry_month),
        expiry_year: onlyDigits(card.expiry_year),
        ccv: onlyDigits(card.ccv),
      },
      holder: {
        ...holder,
        cpf_cnpj: onlyDigits(holder.cpf_cnpj),
        postal_code: onlyDigits(holder.postal_code),
        address_number: onlyDigits(holder.address_number),
        phone: onlyDigits(holder.phone),
        mobile_phone: onlyDigits(holder.mobile_phone),
      },
    })

    const response = await createCustomerReservation(payload, authState.access)
    result.value = response.data || response
    clearCardFields()
  } catch (err) {
    error.value = err.message
  } finally {
    submitting.value = false
  }
}
</script>

<template>
  <main class="min-h-screen bg-slate-50 pb-16">
    <!-- Faixa superior com a viagem e as etapas -->
    <section class="relative overflow-hidden bg-[var(--brand-secondary)] pb-24 pt-8 text-white">
      <div class="pointer-events-none absolute -right-24 -top-24 size-96 rounded-full bg-[var(--brand-primary)] opacity-20 blur-3xl"></div>
      <div class="relative mx-auto max-w-6xl px-4 sm:px-6">
        <RouterLink class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-white/70 transition hover:text-white" :to="{ name: 'filter' }">
          <ArrowLeft class="size-4" />
          Trocar passagem
        </RouterLink>

        <div class="mt-4 flex flex-wrap items-end justify-between gap-6">
          <div class="min-w-0">
            <p class="text-xs font-extrabold uppercase tracking-[.2em] text-white/60">Finalizar reserva</p>
            <h1 v-if="ticket" class="mt-2 flex flex-wrap items-center gap-x-3 gap-y-1 text-3xl font-extrabold tracking-tight sm:text-4xl">
              <span>{{ ticket.origin }}</span>
              <ArrowRight class="size-6 shrink-0 text-[var(--brand-primary)]" />
              <span>{{ ticket.destination }}</span>
            </h1>
            <div v-else class="mt-3 h-9 w-72 animate-pulse rounded-lg bg-white/10"></div>
            <p v-if="ticket" class="mt-2 text-sm font-semibold text-white/70">
              {{ formatDateBr(ticket.departure) }}<template v-if="ticket.departureTime"> · saída às {{ String(ticket.departureTime).slice(0, 5) }}</template>
            </p>
          </div>

          <ol v-if="ticket" class="flex w-full flex-wrap gap-2 sm:w-auto">
            <li v-for="step in stepItems" :key="`top-${step.id}`">
              <button
                type="button"
                class="flex items-center gap-2 rounded-full py-1.5 pl-1.5 pr-4 text-xs font-bold transition"
                :class="[
                  currentStep === step.id ? 'bg-white text-slate-900 shadow-lg' : step.done ? 'bg-white/15 text-white' : 'bg-white/5 text-white/60',
                  step.locked ? 'cursor-not-allowed' : 'hover:bg-white/20',
                ]"
                :disabled="step.locked"
                @click="goToStep(step.id)"
              >
                <span
                  class="grid size-7 place-items-center rounded-full text-[11px] font-extrabold"
                  :class="currentStep === step.id ? 'bg-[var(--brand-primary)] text-white' : step.done ? 'bg-emerald-500 text-white' : 'bg-white/10'"
                >
                  <Check v-if="step.done && currentStep !== step.id" class="size-4" />
                  <template v-else>{{ step.id }}</template>
                </span>
                {{ step.title }}
              </button>
            </li>
          </ol>
        </div>
      </div>
    </section>

    <!-- Carregando -->
    <section v-if="routeLoading" class="relative z-10 mx-auto -mt-16 grid max-w-6xl gap-6 px-4 sm:px-6 lg:grid-cols-[minmax(0,1fr)_360px]">
      <div class="rounded-2xl bg-white p-6 shadow-sm ring-1 ring-slate-200">
        <div class="h-7 w-48 animate-pulse rounded bg-slate-200"></div>
        <div class="mt-6 grid gap-3">
          <div v-for="item in 4" :key="item" class="h-12 animate-pulse rounded-xl bg-slate-100"></div>
        </div>
      </div>
      <div class="h-96 animate-pulse rounded-2xl bg-white shadow-sm ring-1 ring-slate-200"></div>
    </section>

    <!-- Rota não encontrada -->
    <section v-else-if="!ticket" class="relative z-10 mx-auto -mt-16 max-w-xl px-4 sm:px-6">
      <div class="rounded-2xl bg-white p-10 text-center shadow-sm ring-1 ring-slate-200">
        <Ship class="mx-auto size-10 text-slate-300" />
        <h2 class="mt-3 text-2xl font-extrabold text-slate-900">Viagem não encontrada</h2>
        <p v-if="error" class="mt-3 rounded-xl bg-amber-50 p-3 text-sm font-bold text-amber-800">{{ error }}</p>
        <RouterLink class="mt-6 inline-flex h-11 items-center rounded-xl bg-[var(--brand-primary)] px-6 text-sm font-extrabold text-white" :to="{ name: 'filter' }">
          Ver viagens disponíveis
        </RouterLink>
      </div>
    </section>

    <section v-else class="relative z-10 mx-auto -mt-16 grid max-w-6xl items-start gap-6 px-4 sm:px-6 lg:grid-cols-[minmax(0,1fr)_360px]">
      <!-- ===== Coluna das etapas ===== -->
      <div class="min-w-0 space-y-5">
        <!-- Etapa 1: identificação -->
        <CheckoutAuthPanel v-if="currentStep === 1 && !isLoggedIn" @authenticated="goToStep(2)" />

        <section v-else-if="currentStep === 1" class="rounded-2xl bg-white p-6 shadow-sm ring-1 ring-slate-200">
          <div class="flex items-start gap-4">
            <span class="grid size-12 shrink-0 place-items-center rounded-2xl bg-emerald-50 text-emerald-600">
              <CheckCircle2 class="size-6" />
            </span>
            <div>
              <h2 class="text-xl font-extrabold text-slate-900">Você já está identificado</h2>
              <p class="mt-1 text-sm font-semibold text-slate-500">Continue para informar os dados dos passageiros.</p>
            </div>
          </div>
          <button class="mt-6 h-12 rounded-xl bg-[var(--brand-primary)] px-7 text-sm font-extrabold text-white shadow-lg shadow-black/10 transition hover:brightness-95" type="button" @click="goToStep(2)">
            Continuar
          </button>
        </section>

        <!-- Etapa 2: passageiros e adicionais -->
        <form v-if="currentStep === 2" class="space-y-5" @submit.prevent="goToStep(3)">
          <fieldset class="rounded-2xl bg-white p-5 shadow-sm ring-1 ring-slate-200 sm:p-6">
            <div class="flex flex-wrap items-center justify-between gap-3">
              <legend class="contents">
                <span>
                  <span class="block text-xs font-extrabold uppercase tracking-[.2em] text-[var(--brand-primary)]">Etapa 2</span>
                  <span class="mt-1 block text-xl font-extrabold text-slate-900">Quem vai viajar</span>
                </span>
              </legend>
              <div class="flex items-center gap-2">
                <label class="flex h-10 items-center gap-2 rounded-xl bg-slate-50 px-3 text-xs font-bold text-slate-500 ring-1 ring-slate-200">
                  Quantidade
                  <select class="bg-transparent text-sm font-extrabold text-slate-900 outline-none" :value="passengers.length" @change="setPassengerCount($event.target.value)">
                    <option v-for="quantity in 10" :key="quantity" :value="quantity">{{ quantity }}</option>
                  </select>
                </label>
                <button class="inline-flex h-10 items-center gap-1.5 rounded-xl bg-slate-900 px-4 text-xs font-extrabold text-white transition hover:bg-slate-700" type="button" @click="addPassenger">
                  <Plus class="size-4" />
                  Adicionar
                </button>
              </div>
            </div>

            <div class="mt-5 grid gap-4">
              <div v-for="(item, index) in passengers" :key="index" class="rounded-2xl bg-slate-50/70 p-4 ring-1 ring-slate-200 sm:p-5">
                <div class="mb-4 flex flex-wrap items-center justify-between gap-3">
                  <p class="flex items-center gap-2.5 text-sm font-extrabold text-slate-900">
                    <span class="grid size-8 place-items-center rounded-full bg-[var(--brand-primary)] text-xs text-white">{{ index + 1 }}</span>
                    {{ item.nome || `Passageiro ${index + 1}` }}
                  </p>
                  <div class="flex items-center gap-2">
                    <button
                      v-if="authState.customer"
                      class="inline-flex h-9 items-center gap-1.5 rounded-xl bg-white px-3 text-xs font-bold text-slate-700 ring-1 ring-slate-200 transition hover:ring-slate-300"
                      type="button"
                      @click="applyLoggedCustomerToPassenger(index)"
                    >
                      <UserRound class="size-4" />
                      Usar meus dados
                    </button>
                    <button
                      v-if="passengers.length > 1"
                      class="grid size-9 place-items-center rounded-xl bg-white text-rose-600 ring-1 ring-rose-100 transition hover:bg-rose-50"
                      type="button"
                      title="Remover passageiro"
                      @click="removePassenger(index)"
                    >
                      <Trash2 class="size-4" />
                    </button>
                  </div>
                </div>

                <div class="grid gap-3 sm:grid-cols-2">
                  <label class="grid gap-1.5 sm:col-span-2">
                    <span class="text-xs font-bold text-slate-500">Nome completo</span>
                    <input v-model="item.nome" required class="h-12 w-full rounded-xl bg-white px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" placeholder="Como está no documento" />
                  </label>
                  <label class="grid gap-1.5">
                    <span class="text-xs font-bold text-slate-500">CPF/CNPJ</span>
                    <input v-model="item.documento" required class="h-12 rounded-xl bg-white px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" inputmode="numeric" placeholder="000.000.000-00" @input="formatPassengerDocument(index)" />
                  </label>
                  <label class="grid gap-1.5">
                    <span class="text-xs font-bold text-slate-500">Data de nascimento</span>
                    <input v-model="item.data_nascimento" required type="date" class="h-12 rounded-xl bg-white px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" />
                  </label>
                  <label class="grid gap-1.5">
                    <span class="text-xs font-bold text-slate-500">E-mail <span class="font-medium text-slate-400">(opcional)</span></span>
                    <input v-model="item.email" type="email" class="h-12 rounded-xl bg-white px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" placeholder="email@exemplo.com" />
                  </label>
                  <label class="grid gap-1.5">
                    <span class="text-xs font-bold text-slate-500">Telefone <span class="font-medium text-slate-400">(opcional)</span></span>
                    <input v-model="item.telefone" class="h-12 rounded-xl bg-white px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" inputmode="tel" placeholder="(92) 99999-9999" @input="formatPassengerPhone(index)" />
                  </label>
                </div>

                <div class="mt-4 flex flex-wrap gap-2">
                  <label class="inline-flex cursor-pointer items-center gap-2 rounded-full bg-white px-3.5 py-2 text-xs font-bold text-slate-700 ring-1 transition" :class="item.pcd ? 'ring-2 ring-[var(--brand-primary)]' : 'ring-slate-200'">
                    <input v-model="item.pcd" type="checkbox" class="size-4 accent-[var(--brand-primary)]" />
                    Passageiro PCD
                  </label>
                  <label
                    v-if="reservation.suiteId"
                    class="inline-flex cursor-pointer items-center gap-2 rounded-full bg-white px-3.5 py-2 text-xs font-bold text-slate-700 ring-1 transition"
                    :class="[item.suite ? 'ring-2 ring-[var(--brand-primary)]' : 'ring-slate-200', !canMarkPassengerAsSuite(item) ? 'cursor-not-allowed opacity-50' : '']"
                  >
                    <input v-model="item.suite" type="checkbox" class="size-4 accent-[var(--brand-primary)]" :disabled="!canMarkPassengerAsSuite(item)" />
                    Incluso na suíte
                    <span class="font-semibold text-slate-400">({{ suiteMarkedPassengers }}/{{ suiteIncludedLimit }})</span>
                  </label>
                </div>
              </div>
            </div>
          </fieldset>

          <!-- Acomodação -->
          <fieldset v-if="vendeSuite && (loadingOptions || suites.length)" class="rounded-2xl bg-white p-5 shadow-sm ring-1 ring-slate-200 sm:p-6">
            <div class="flex items-center justify-between gap-3">
              <legend class="text-xl font-extrabold text-slate-900">Acomodação</legend>
              <span v-if="loadingOptions" class="rounded-full bg-slate-100 px-3 py-1 text-xs font-bold text-slate-500">Carregando...</span>
            </div>

            <div class="mt-4 grid gap-3 sm:grid-cols-2">
              <label
                class="relative cursor-pointer rounded-2xl p-4 ring-1 transition"
                :class="!reservation.suiteId ? 'bg-white ring-2 ring-[var(--brand-primary)]' : 'bg-slate-50 ring-slate-200 hover:ring-slate-300'"
              >
                <input v-model="reservation.suiteId" class="sr-only" type="radio" value="" />
                <span class="flex items-start justify-between gap-3">
                  <span>
                    <span class="block text-base font-extrabold text-slate-900">Passagem - Rede</span>
                    <span class="mt-1 block text-xs font-semibold text-slate-500">Somente a passagem, sem suíte.</span>
                  </span>
                  <span class="grid size-5 shrink-0 place-items-center rounded-full border-2" :class="!reservation.suiteId ? 'border-[var(--brand-primary)] bg-[var(--brand-primary)]' : 'border-slate-300'">
                    <span v-if="!reservation.suiteId" class="size-1.5 rounded-full bg-white"></span>
                  </span>
                </span>
              </label>

              <label
                v-for="suite in suites"
                :key="suite.id"
                class="relative cursor-pointer rounded-2xl p-4 ring-1 transition"
                :class="String(reservation.suiteId) === String(suite.id) ? 'bg-white ring-2 ring-[var(--brand-primary)]' : 'bg-slate-50 ring-slate-200 hover:ring-slate-300'"
              >
                <input v-model="reservation.suiteId" class="sr-only" type="radio" :value="suite.id" />
                <span class="flex items-start justify-between gap-3">
                  <span>
                    <span class="flex items-center gap-2 text-base font-extrabold text-slate-900">
                      <Bed class="size-4 text-[var(--brand-primary)]" />
                      {{ suite.nome }}
                    </span>
                    <span class="mt-1 block text-xs font-semibold text-slate-500">
                      Até {{ suite.capacidade_maxima || '-' }} pessoa{{ Number(suite.capacidade_maxima) === 1 ? '' : 's' }}
                      <template v-if="suite.passageiros_inclusos"> · {{ suite.passageiros_inclusos }} incluso{{ suite.passageiros_inclusos === 1 ? '' : 's' }}</template>
                    </span>
                    <span v-if="suite.valor" class="mt-3 block text-lg font-extrabold text-slate-900">{{ formatCurrencyValue(suite.valor) }}</span>
                  </span>
                  <span class="grid size-5 shrink-0 place-items-center rounded-full border-2" :class="String(reservation.suiteId) === String(suite.id) ? 'border-[var(--brand-primary)] bg-[var(--brand-primary)]' : 'border-slate-300'">
                    <span v-if="String(reservation.suiteId) === String(suite.id)" class="size-1.5 rounded-full bg-white"></span>
                  </span>
                </span>
              </label>
            </div>

            <p v-if="selectedSuite" class="mt-3 rounded-xl bg-sky-50 p-3 text-sm font-semibold text-sky-900">
              Esta suíte inclui <strong>{{ suiteIncludedLimit }}</strong> passageiro{{ suiteIncludedLimit === 1 ? '' : 's' }}.
              Marque "Incluso na suíte" em quem vai ficar nela.
            </p>
          </fieldset>

          <!-- Adicionais -->
          <fieldset class="rounded-2xl bg-white p-5 shadow-sm ring-1 ring-slate-200 sm:p-6">
            <div class="flex items-center justify-between gap-3">
              <legend class="text-xl font-extrabold text-slate-900">Adicionais</legend>
              <span v-if="loadingOptions" class="rounded-full bg-slate-100 px-3 py-1 text-xs font-bold text-slate-500">Carregando...</span>
              <span v-else-if="adicionaisOptions.length" class="text-xs font-semibold text-slate-400">Opcional</span>
            </div>

            <p v-if="!adicionaisOptions.length && !loadingOptions" class="mt-4 rounded-xl bg-slate-50 p-4 text-sm font-semibold text-slate-500">
              Nenhum adicional disponível para esta viagem.
            </p>

            <div v-else class="mt-4 grid gap-3 sm:grid-cols-2">
              <div
                v-for="item in adicionaisOptions"
                :key="item.id"
                class="rounded-2xl p-4 ring-1 transition"
                :class="isAdicionalSelected(item.id) ? 'bg-white ring-2 ring-[var(--brand-primary)]' : 'bg-slate-50 ring-slate-200'"
              >
                <button class="flex w-full items-start justify-between gap-3 text-left" type="button" @click="toggleAdicional(item)">
                  <span class="min-w-0">
                    <span class="block text-base font-extrabold text-slate-900">{{ item.nome }}</span>
                    <span v-if="item.descricao" class="mt-1 block text-xs font-semibold text-slate-500">{{ item.descricao }}</span>
                    <span v-if="item.valor" class="mt-2 block text-sm font-extrabold text-slate-900">{{ formatCurrencyValue(item.valor) }}</span>
                  </span>
                  <span class="grid size-6 shrink-0 place-items-center rounded-lg border-2 text-white" :class="isAdicionalSelected(item.id) ? 'border-[var(--brand-primary)] bg-[var(--brand-primary)]' : 'border-slate-300 bg-white'">
                    <Check v-if="isAdicionalSelected(item.id)" class="size-4" />
                  </span>
                </button>

                <div v-if="isAdicionalSelected(item.id)" class="mt-4 flex items-center justify-between rounded-xl bg-slate-50 p-2 pl-3">
                  <span class="text-xs font-bold text-slate-500">Quantidade <span class="text-slate-400">(máx. {{ item.limite_por_reserva || 9 }})</span></span>
                  <div class="flex items-center gap-1.5">
                    <button class="grid size-9 place-items-center rounded-lg bg-white text-lg font-extrabold text-slate-900 ring-1 ring-slate-200" type="button" aria-label="Diminuir" @click="decrementAdicional(item)">−</button>
                    <span class="grid h-9 min-w-9 place-items-center text-sm font-extrabold text-slate-900">{{ reservation.adicionais[item.id] || 0 }}</span>
                    <button
                      class="grid size-9 place-items-center rounded-lg bg-white text-lg font-extrabold text-slate-900 ring-1 ring-slate-200 disabled:opacity-40"
                      type="button"
                      aria-label="Aumentar"
                      :disabled="Number(reservation.adicionais[item.id] || 0) >= Number(item.limite_por_reserva || 9)"
                      @click="incrementAdicional(item)"
                    >
                      +
                    </button>
                  </div>
                </div>
              </div>
            </div>
          </fieldset>

          <!-- Avisos e termos -->
          <section class="rounded-2xl bg-white p-5 shadow-sm ring-1 ring-slate-200 sm:p-6">
            <h3 class="flex items-center gap-2 text-sm font-extrabold text-slate-900">
              <ShieldCheck class="size-4 text-amber-500" />
              Avisos importantes
            </h3>
            <div class="mt-3 space-y-3 rounded-xl bg-amber-50/70 p-4 text-xs font-semibold leading-relaxed text-amber-900">
              <p v-for="(item, index) in noticeItems" :key="index">
                <strong v-if="item.title">{{ item.title }}</strong>
                {{ item.body }}
              </p>
            </div>

            <label class="mt-4 flex cursor-pointer items-start gap-3 rounded-xl p-1">
              <input v-model="termsAccepted" class="sr-only" type="checkbox" />
              <span class="relative mt-0.5 inline-flex h-6 w-11 shrink-0 rounded-full transition" :class="termsAccepted ? 'bg-[var(--brand-primary)]' : 'bg-slate-300'">
                <span class="absolute top-0.5 size-5 rounded-full bg-white shadow transition-all" :class="termsAccepted ? 'left-[22px]' : 'left-0.5'"></span>
              </span>
              <span class="text-sm font-semibold text-slate-600">
                Li e aceito os
                <RouterLink class="font-bold text-slate-900 underline" :to="{ name: 'terms' }" target="_blank" rel="noreferrer">termos de uso</RouterLink>
                e a
                <RouterLink class="font-bold text-slate-900 underline" :to="{ name: 'privacy' }" target="_blank" rel="noreferrer">política de privacidade</RouterLink>.
              </span>
            </label>
          </section>

          <p v-if="simulationError" class="rounded-xl bg-amber-50 p-3 text-sm font-bold text-amber-800 ring-1 ring-amber-200">{{ simulationError }}</p>
          <p v-if="stepError" class="rounded-xl bg-amber-50 p-3 text-sm font-bold text-amber-800 ring-1 ring-amber-200">{{ stepError }}</p>

          <div class="flex flex-wrap items-center justify-between gap-3">
            <button class="h-12 rounded-xl px-5 text-sm font-bold text-slate-600 ring-1 ring-slate-300 transition hover:bg-white" type="button" @click="goToStep(1)">
              Voltar
            </button>
            <button class="inline-flex h-12 items-center gap-2 rounded-xl bg-[var(--brand-primary)] px-7 text-sm font-extrabold text-white shadow-lg shadow-black/10 transition hover:brightness-95 disabled:cursor-not-allowed disabled:opacity-50" type="submit" :disabled="!termsAccepted">
              Continuar para pagamento
              <ArrowRight class="size-4" />
            </button>
          </div>
        </form>

        <!-- Etapa 3: pagamento -->
        <form v-if="currentStep === 3" class="space-y-5" @submit.prevent="submitReservation">
          <fieldset class="rounded-2xl bg-white p-5 shadow-sm ring-1 ring-slate-200 sm:p-6">
            <legend class="contents">
              <span class="block text-xs font-extrabold uppercase tracking-[.2em] text-[var(--brand-primary)]">Etapa 3</span>
              <span class="mt-1 block text-xl font-extrabold text-slate-900">Como você quer pagar?</span>
            </legend>
            <div class="mt-4 grid gap-3" :class="allowedPaymentMethods.length > 1 ? 'sm:grid-cols-2' : ''">
              <label
                v-for="method in allowedPaymentMethods"
                :key="method.value"
                class="flex cursor-pointer items-center gap-3 rounded-2xl p-4 ring-1 transition"
                :class="reservation.paymentMethod === method.value ? 'bg-white ring-2 ring-[var(--brand-primary)]' : 'bg-slate-50 ring-slate-200 hover:ring-slate-300'"
              >
                <input v-model="reservation.paymentMethod" class="sr-only" type="radio" :value="method.value" />
                <span class="grid size-10 place-items-center rounded-xl" :class="reservation.paymentMethod === method.value ? 'bg-[var(--brand-primary)] text-white' : 'bg-white text-slate-500 ring-1 ring-slate-200'">
                  <component :is="method.icon" class="size-5" />
                </span>
                <span class="flex-1 text-sm font-extrabold text-slate-900">{{ method.label }}</span>
                <span class="grid size-5 place-items-center rounded-full border-2" :class="reservation.paymentMethod === method.value ? 'border-[var(--brand-primary)] bg-[var(--brand-primary)]' : 'border-slate-300'">
                  <span v-if="reservation.paymentMethod === method.value" class="size-1.5 rounded-full bg-white"></span>
                </span>
              </label>
            </div>
            <p v-if="allowedPaymentMethods.length === 1" class="mt-3 text-xs font-semibold text-slate-500">
              Este site aceita somente pagamento via {{ allowedPaymentMethods[0].label }}.
            </p>
          </fieldset>

          <section v-if="reservation.paymentMethod === 'CREDIT_CARD'" class="rounded-2xl bg-white p-5 shadow-sm ring-1 ring-slate-200 sm:p-6">
            <div class="grid gap-6 md:grid-cols-[minmax(0,1fr)_260px]">
              <div class="grid gap-3 sm:grid-cols-2">
                <p class="text-sm font-extrabold text-slate-900 sm:col-span-2">Dados do cartão</p>
                <label class="grid gap-1.5 sm:col-span-2">
                  <span class="text-xs font-bold text-slate-500">Número do cartão</span>
                  <span class="flex h-12 items-center gap-3 rounded-xl bg-slate-50 px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
                    <CreditCard class="size-4 text-slate-400" />
                    <input v-model="card.number" required class="h-full min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none" autocomplete="cc-number" inputmode="numeric" placeholder="0000 0000 0000 0000" @input="card.number = formatCardNumber(card.number)" />
                  </span>
                </label>
                <label class="grid gap-1.5 sm:col-span-2">
                  <span class="text-xs font-bold text-slate-500">Nome impresso no cartão</span>
                  <span class="flex h-12 items-center gap-3 rounded-xl bg-slate-50 px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
                    <UserRound class="size-4 text-slate-400" />
                    <input v-model="card.holder_name" required class="h-full min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none" autocomplete="cc-name" placeholder="JOÃO SILVA" />
                  </span>
                </label>
                <div class="grid grid-cols-3 gap-3 sm:col-span-2">
                  <label class="grid gap-1.5">
                    <span class="text-xs font-bold text-slate-500">Mês</span>
                    <input v-model="card.expiry_month" required class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" autocomplete="cc-exp-month" inputmode="numeric" placeholder="MM" @input="card.expiry_month = formatExpiryMonth(card.expiry_month)" />
                  </label>
                  <label class="grid gap-1.5">
                    <span class="text-xs font-bold text-slate-500">Ano</span>
                    <input v-model="card.expiry_year" required class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" autocomplete="cc-exp-year" inputmode="numeric" placeholder="AAAA" @input="card.expiry_year = formatExpiryYear(card.expiry_year)" />
                  </label>
                  <label class="grid gap-1.5">
                    <span class="text-xs font-bold text-slate-500">CVV</span>
                    <input v-model="card.ccv" required class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" autocomplete="cc-csc" inputmode="numeric" placeholder="123" @input="card.ccv = formatCvv(card.ccv)" />
                  </label>
                </div>
              </div>

              <div class="order-first md:order-none">
                <div class="relative aspect-[1.6/1] overflow-hidden rounded-2xl bg-gradient-to-br from-slate-800 to-slate-950 p-5 text-white shadow-xl">
                  <div class="absolute -right-10 -top-10 size-40 rounded-full bg-[var(--brand-primary)] opacity-40 blur-2xl"></div>
                  <div class="relative flex h-full flex-col justify-between">
                    <div class="flex items-center justify-between">
                      <span class="text-xs font-extrabold uppercase tracking-wider">{{ cardBrandLabel }}</span>
                      <ShieldCheck class="size-5 text-white/70" />
                    </div>
                    <p class="text-base font-bold tracking-[0.14em]">{{ cardPreviewNumber }}</p>
                    <div class="flex items-end justify-between gap-3 text-[10px] font-bold uppercase text-white/60">
                      <span class="min-w-0">Titular<strong class="block truncate text-xs text-white">{{ card.holder_name || 'NOME DO TITULAR' }}</strong></span>
                      <span class="text-right">Validade<strong class="block text-xs text-white">{{ cardExpiryPreview }}</strong></span>
                    </div>
                  </div>
                </div>
                <p class="mt-3 flex items-center justify-center gap-1.5 text-xs font-semibold text-slate-500">
                  <LockKeyhole class="size-3.5 text-emerald-500" />
                  Dados enviados direto para a cobrança
                </p>
              </div>
            </div>

            <div class="mt-6 border-t border-slate-100 pt-6">
              <p class="text-sm font-extrabold text-slate-900">Titular da cobrança</p>
              <div class="mt-3 grid gap-3 md:grid-cols-2">
                <label class="grid gap-1.5 md:col-span-2">
                  <span class="text-xs font-bold text-slate-500">Nome completo</span>
                  <input v-model="holder.name" required class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" placeholder="Nome do titular" />
                </label>
                <label class="grid gap-1.5">
                  <span class="text-xs font-bold text-slate-500">E-mail</span>
                  <span class="flex h-12 items-center gap-3 rounded-xl bg-slate-50 px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
                    <Mail class="size-4 text-slate-400" />
                    <input v-model="holder.email" required type="email" class="h-full min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none" placeholder="email@exemplo.com" />
                  </span>
                </label>
                <label class="grid gap-1.5">
                  <span class="text-xs font-bold text-slate-500">CPF/CNPJ</span>
                  <span class="flex h-12 items-center gap-3 rounded-xl bg-slate-50 px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
                    <BadgeCheck class="size-4 text-slate-400" />
                    <input v-model="holder.cpf_cnpj" required class="h-full min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none" inputmode="numeric" placeholder="000.000.000-00" @input="holder.cpf_cnpj = formatCpfCnpj(holder.cpf_cnpj)" />
                  </span>
                </label>
                <label class="grid gap-1.5">
                  <span class="text-xs font-bold text-slate-500">CEP</span>
                  <span class="flex h-12 items-center gap-3 rounded-xl bg-slate-50 px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
                    <MapPin class="size-4 text-slate-400" />
                    <input v-model="holder.postal_code" required class="h-full min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none" inputmode="numeric" placeholder="00000-000" @input="holder.postal_code = formatCep(holder.postal_code)" />
                  </span>
                </label>
                <div class="grid grid-cols-2 gap-3">
                  <label class="grid gap-1.5">
                    <span class="text-xs font-bold text-slate-500">Número</span>
                    <input v-model="holder.address_number" required class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" inputmode="numeric" placeholder="100" @input="holder.address_number = formatAddressNumber(holder.address_number)" />
                  </label>
                  <label class="grid gap-1.5">
                    <span class="text-xs font-bold text-slate-500">Complemento</span>
                    <input v-model="holder.address_complement" class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" placeholder="Apto, bloco" />
                  </label>
                </div>
                <label class="grid gap-1.5">
                  <span class="text-xs font-bold text-slate-500">Telefone</span>
                  <span class="flex h-12 items-center gap-3 rounded-xl bg-slate-50 px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
                    <Phone class="size-4 text-slate-400" />
                    <input v-model="holder.phone" required class="h-full min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none" inputmode="tel" placeholder="(92) 99999-9999" @input="holder.phone = formatPhone(holder.phone)" />
                  </span>
                </label>
                <label class="grid gap-1.5">
                  <span class="text-xs font-bold text-slate-500">Celular</span>
                  <span class="flex h-12 items-center gap-3 rounded-xl bg-slate-50 px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
                    <Phone class="size-4 text-slate-400" />
                    <input v-model="holder.mobile_phone" required class="h-full min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none" inputmode="tel" placeholder="(92) 99999-9999" @input="holder.mobile_phone = formatPhone(holder.mobile_phone)" />
                  </span>
                </label>
              </div>
            </div>
          </section>

          <section class="rounded-2xl bg-white p-5 shadow-sm ring-1 ring-slate-200 sm:p-6">
            <p class="text-sm font-extrabold text-slate-900">Passageiros desta reserva</p>
            <ul class="mt-3 divide-y divide-slate-100">
              <li v-for="(item, index) in passengers" :key="`summary-${index}`" class="flex items-center gap-3 py-2.5 text-sm">
                <span class="grid size-7 shrink-0 place-items-center rounded-full bg-slate-100 text-xs font-extrabold text-slate-600">{{ index + 1 }}</span>
                <span class="min-w-0 flex-1 truncate font-bold text-slate-900">{{ item.nome }}</span>
                <span class="shrink-0 text-xs font-semibold text-slate-400">{{ item.documento }}</span>
              </li>
            </ul>
          </section>

          <section v-if="result" class="rounded-2xl bg-emerald-50 p-5 ring-1 ring-emerald-200 sm:p-6">
            <p class="flex items-center gap-2 text-lg font-extrabold text-emerald-900">
              <CheckCircle2 class="size-6 text-emerald-600" />
              Reserva criada com sucesso!
            </p>
            <p v-if="result.valor_total" class="mt-1 text-sm font-bold text-emerald-800">Valor total: R$ {{ result.valor_total }}</p>
            <div v-if="result.qr_code_pix || result.code_pix" class="mt-4 grid items-center gap-4 rounded-2xl bg-white p-4 sm:grid-cols-[auto_minmax(0,1fr)]">
              <img v-if="result.qr_code_pix" class="size-44 rounded-xl object-contain" :src="`data:image/png;base64,${result.qr_code_pix}`" alt="QR Code PIX" />
              <div class="min-w-0">
                <p class="text-sm font-extrabold text-slate-900">Pague com PIX</p>
                <p class="mt-1 text-xs font-semibold text-slate-500">Escaneie o QR Code ou copie o código abaixo no app do seu banco.</p>
                <p v-if="result.code_pix" class="mt-3 break-all rounded-xl bg-slate-50 p-3 text-xs font-medium text-slate-700 ring-1 ring-slate-200">{{ result.code_pix }}</p>
              </div>
            </div>
            <div class="mt-4 flex flex-wrap gap-2 text-sm font-bold">
              <a v-if="result.link_cobranca" class="rounded-xl bg-white px-4 py-2.5 text-slate-900 ring-1 ring-emerald-200 transition hover:ring-emerald-300" :href="result.link_cobranca" target="_blank" rel="noreferrer">Abrir cobrança</a>
              <a v-if="result.link_reserva" class="rounded-xl bg-white px-4 py-2.5 text-slate-900 ring-1 ring-emerald-200 transition hover:ring-emerald-300" :href="result.link_reserva" target="_blank" rel="noreferrer">Abrir reserva</a>
              <RouterLink class="rounded-xl bg-emerald-600 px-4 py-2.5 text-white transition hover:bg-emerald-700" :to="{ name: 'customer-reservations' }">Ver minhas reservas</RouterLink>
            </div>
          </section>

          <p v-if="error" class="rounded-xl bg-rose-50 p-3 text-sm font-bold text-rose-700 ring-1 ring-rose-200">{{ error }}</p>

          <div class="flex flex-wrap items-center justify-between gap-3">
            <button class="h-12 rounded-xl px-5 text-sm font-bold text-slate-600 ring-1 ring-slate-300 transition hover:bg-white" type="button" @click="goToStep(2)">
              Voltar
            </button>
            <button class="inline-flex h-12 items-center justify-center gap-2 rounded-xl bg-[var(--brand-primary)] px-7 text-sm font-extrabold text-white shadow-lg shadow-black/10 transition hover:brightness-95 disabled:cursor-not-allowed disabled:opacity-50" :disabled="submitting || !termsAccepted">
              <LockKeyhole class="size-4" />
              {{ submitting ? 'Criando reserva...' : 'Confirmar reserva' }}
            </button>
          </div>
        </form>
      </div>

      <!-- ===== Resumo fixo ===== -->
      <aside class="overflow-hidden rounded-2xl bg-white shadow-sm ring-1 ring-slate-200 lg:sticky lg:top-24">
        <div class="relative h-40">
          <img class="size-full object-cover" :src="ticket.image" :alt="ticket.boat" />
          <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
          <p class="absolute bottom-3 left-4 right-4 truncate text-xs font-bold text-white/90">{{ ticket.boat }}</p>
        </div>

        <div class="p-5">
          <p class="text-[10px] font-extrabold uppercase tracking-[.2em] text-slate-400">Sua viagem</p>
          <div class="mt-2 flex items-center gap-2 text-lg font-extrabold text-slate-900">
            <span class="truncate">{{ ticket.origin }}</span>
            <span class="h-px min-w-6 flex-1 border-t border-dashed border-slate-300"></span>
            <span class="truncate">{{ ticket.destination }}</span>
          </div>

          <dl class="mt-4 grid grid-cols-2 gap-3 rounded-xl bg-slate-50 p-3 text-xs">
            <div>
              <dt class="font-bold text-slate-400">Partida</dt>
              <dd class="mt-0.5 font-extrabold text-slate-900">{{ formatDateBr(ticket.departure) }}</dd>
              <dd v-if="ticket.departureTime" class="font-semibold text-slate-500">{{ String(ticket.departureTime).slice(0, 5) }}</dd>
            </div>
            <div v-if="ticket.arrival || ticket.arrivalTime">
              <dt class="font-bold text-slate-400">Chegada</dt>
              <dd class="mt-0.5 font-extrabold text-slate-900">{{ formatDateBr(ticket.arrival) }}</dd>
              <dd v-if="ticket.arrivalTime" class="font-semibold text-slate-500">{{ String(ticket.arrivalTime).slice(0, 5) }}</dd>
            </div>
          </dl>

          <OperatorCard compact :ticket="ticket" />

          <div class="mt-4 space-y-2 border-t border-slate-100 pt-4 text-sm">
            <div class="flex items-center justify-between font-semibold text-slate-500">
              <span class="flex items-center gap-1.5"><UsersRound class="size-4" /> Passageiros</span>
              <span class="font-bold text-slate-900">{{ passengers.length }}</span>
            </div>
            <div v-if="selectedSuite" class="flex items-center justify-between font-semibold text-slate-500">
              <span class="flex items-center gap-1.5"><Bed class="size-4" /> Suíte</span>
              <span class="truncate pl-3 font-bold text-slate-900">{{ selectedSuite.nome }}</span>
            </div>
            <div v-if="currentStep === 3" class="flex items-center justify-between font-semibold text-slate-500">
              <span>Pagamento</span>
              <span class="font-bold text-slate-900">{{ reservation.paymentMethod === 'PIX' ? 'PIX' : 'Cartão' }}</span>
            </div>
          </div>

          <div class="mt-4 rounded-xl bg-slate-900 p-4 text-white">
            <p class="text-[10px] font-extrabold uppercase tracking-[.2em] text-white/50">Total</p>
            <p v-if="simulationLoading" class="mt-1 text-lg font-extrabold text-white/70">Calculando...</p>
            <p v-else-if="simulatedTotalLabel" class="mt-1 text-3xl font-extrabold tracking-tight">{{ simulatedTotalLabel }}</p>
            <p v-else class="mt-1 text-xs font-semibold text-white/70">Preencha nome, CPF e nascimento dos passageiros para ver o valor.</p>
          </div>

          <p class="mt-3 flex items-center justify-center gap-1.5 text-xs font-semibold text-slate-400">
            <LockKeyhole class="size-3.5 text-emerald-500" />
            Compra 100% segura
          </p>
        </div>
      </aside>
    </section>
  </main>
</template>
