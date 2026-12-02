<script setup>
import { onMounted, ref } from 'vue'
import { RouterLink, useRoute, useRouter } from 'vue-router'
import { CalendarDays, Copy, ExternalLink, QrCode, ReceiptText, Ship, UsersRound } from '@lucide/vue'
import PageHero from '../components/PageHero.vue'
import { getCustomerReservation } from '../services/customerApi'
import { authState } from '../stores/authStore'
import { formatDateBr } from '../utils/formatters'

const route = useRoute()
const router = useRouter()
const reservation = ref(null)
const loading = ref(false)
const error = ref('')
const copied = ref(false)

onMounted(async () => {
  if (!authState.access) {
    await router.replace({ name: 'login', query: { redirect: route.fullPath } })
    return
  }

  await fetchReservation()
})

async function fetchReservation() {
  loading.value = true
  error.value = ''

  try {
    const response = await getCustomerReservation(route.params.id, authState.access)
    reservation.value = response?.data || response?.reserva || response
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

async function copyPixCode() {
  if (!reservation.value?.code_pix) {
    return
  }

  await navigator.clipboard.writeText(reservation.value.code_pix)
  copied.value = true
  window.setTimeout(() => {
    copied.value = false
  }, 1800)
}

function formatMoney(value) {
  const numberValue = Number(String(value || '0').replace(',', '.'))
  return numberValue.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' })
}
</script>

<template>
  <main class="min-h-screen bg-slate-50 pb-16">
    <PageHero
      :eyebrow="reservation ? `Reserva #${reservation.id}` : 'Reserva'"
      :title="reservation ? `${reservation.rota?.saindo_de || 'Origem'} → ${reservation.rota?.indo_para || 'Destino'}` : 'Detalhes da reserva'"
      :subtitle="reservation ? (reservation.embarcacao?.nome || reservation.rota?.nome || '') : ''"
      :back-to="{ name: 'customer-reservations' }"
      back-label="Minhas reservas"
    >
      <template v-if="reservation" #actions>
        <span class="rounded-full px-4 py-2 text-xs font-extrabold" :class="reservation.pago ? 'bg-emerald-500 text-white' : 'bg-amber-400 text-amber-950'">
          {{ reservation.pago ? 'Pagamento confirmado' : 'Aguardando pagamento' }}
        </span>
      </template>
    </PageHero>

    <section class="relative z-10 mx-auto -mt-16 max-w-6xl px-4 sm:px-6">
      <div v-if="loading" class="grid gap-6 lg:grid-cols-[minmax(0,1fr)_360px]">
        <div class="h-80 animate-pulse rounded-2xl bg-white shadow-sm ring-1 ring-slate-200"></div>
        <div class="h-80 animate-pulse rounded-2xl bg-white shadow-sm ring-1 ring-slate-200"></div>
      </div>

      <p v-else-if="error" class="rounded-2xl bg-white p-5 text-sm font-bold text-rose-700 shadow-sm ring-1 ring-rose-200">{{ error }}</p>

      <div v-else-if="reservation" class="grid items-start gap-6 lg:grid-cols-[minmax(0,1fr)_360px]">
        <div class="min-w-0 space-y-5">
          <section class="rounded-2xl bg-white p-5 shadow-sm ring-1 ring-slate-200 sm:p-6">
            <div class="grid gap-3 sm:grid-cols-4">
              <div class="rounded-xl bg-slate-50 p-4">
                <CalendarDays class="size-5 text-[var(--brand-primary)]" />
                <p class="mt-2 text-[10px] font-extrabold uppercase tracking-wider text-slate-400">Data</p>
                <p class="text-sm font-extrabold text-slate-900">{{ formatDateBr(reservation.data_reserva) }}</p>
              </div>
              <div class="rounded-xl bg-slate-50 p-4">
                <UsersRound class="size-5 text-[var(--brand-primary)]" />
                <p class="mt-2 text-[10px] font-extrabold uppercase tracking-wider text-slate-400">Passageiros</p>
                <p class="text-sm font-extrabold text-slate-900">{{ reservation.passageiros?.length || 0 }}</p>
              </div>
              <div class="rounded-xl bg-slate-50 p-4">
                <Ship class="size-5 text-[var(--brand-primary)]" />
                <p class="mt-2 text-[10px] font-extrabold uppercase tracking-wider text-slate-400">Pagamento</p>
                <p class="text-sm font-extrabold text-slate-900">{{ reservation.forma_pagamento || '-' }}</p>
              </div>
              <div class="rounded-xl bg-slate-900 p-4 text-white">
                <ReceiptText class="size-5 text-white/70" />
                <p class="mt-2 text-[10px] font-extrabold uppercase tracking-wider text-white/50">Total</p>
                <p class="text-sm font-extrabold">{{ formatMoney(reservation.valor_total) }}</p>
              </div>
            </div>
          </section>

          <section class="rounded-2xl bg-white p-5 shadow-sm ring-1 ring-slate-200 sm:p-6">
            <h2 class="text-lg font-extrabold text-slate-900">Passageiros</h2>
            <ul class="mt-3 divide-y divide-slate-100">
              <li v-for="(passenger, index) in reservation.passageiros" :key="passenger.id" class="flex items-center gap-3 py-3">
                <span class="grid size-9 shrink-0 place-items-center rounded-full bg-[var(--brand-primary)] text-xs font-extrabold text-white">{{ index + 1 }}</span>
                <div class="min-w-0 flex-1">
                  <p class="truncate text-sm font-extrabold text-slate-900">{{ passenger.nome }}</p>
                  <p class="text-xs font-semibold text-slate-500">{{ passenger.documento }} · nasc. {{ formatDateBr(passenger.data_nascimento) }}</p>
                </div>
                <span v-if="passenger.pcd" class="rounded-full bg-sky-50 px-2.5 py-0.5 text-[11px] font-extrabold text-sky-700">PCD</span>
                <span v-if="passenger.suite" class="rounded-full bg-violet-50 px-2.5 py-0.5 text-[11px] font-extrabold text-violet-700">Suíte</span>
              </li>
            </ul>
          </section>

          <section v-if="reservation.adicionais?.length" class="rounded-2xl bg-white p-5 shadow-sm ring-1 ring-slate-200 sm:p-6">
            <h2 class="text-lg font-extrabold text-slate-900">Adicionais</h2>
            <ul class="mt-3 divide-y divide-slate-100">
              <li v-for="item in reservation.adicionais" :key="item.id" class="flex items-center justify-between gap-4 py-3">
                <div class="min-w-0">
                  <p class="text-sm font-extrabold text-slate-900">{{ item.nome }}</p>
                  <p class="text-xs font-semibold text-slate-500">Quantidade {{ item.quantidade }} · usado {{ item.quantidade_usada }}</p>
                </div>
                <p class="shrink-0 text-sm font-extrabold text-slate-900">{{ formatMoney(item.valor_total) }}</p>
              </li>
            </ul>
          </section>
        </div>

        <aside class="overflow-hidden rounded-2xl bg-white shadow-sm ring-1 ring-slate-200 lg:sticky lg:top-24">
          <img v-if="reservation.embarcacao?.foto_url" class="h-40 w-full object-cover" :src="reservation.embarcacao.foto_url" :alt="reservation.embarcacao.nome" />

          <div class="p-5">
            <div class="flex items-center justify-between rounded-xl p-4" :class="reservation.pago ? 'bg-emerald-50' : 'bg-amber-50'">
              <div>
                <p class="text-[10px] font-extrabold uppercase tracking-wider" :class="reservation.pago ? 'text-emerald-600' : 'text-amber-600'">Pagamento</p>
                <p class="text-lg font-extrabold" :class="reservation.pago ? 'text-emerald-800' : 'text-amber-800'">{{ reservation.pago ? 'Pago' : 'Pendente' }}</p>
              </div>
              <p class="text-xl font-extrabold text-slate-900">{{ formatMoney(reservation.valor_total) }}</p>
            </div>

            <div v-if="!reservation.pago && (reservation.code_pix || reservation.qr_code_pix)" class="mt-4 rounded-xl p-4 ring-1 ring-slate-200">
              <p class="flex items-center gap-2 text-sm font-extrabold text-slate-900">
                <QrCode class="size-4 text-[var(--brand-primary)]" />
                Pague com PIX
              </p>
              <p class="mt-1 text-xs font-semibold text-slate-500">Escaneie o QR Code ou copie o código no app do banco.</p>
              <img v-if="reservation.qr_code_pix" class="mx-auto mt-4 size-48 rounded-xl object-contain" :src="`data:image/png;base64,${reservation.qr_code_pix}`" alt="QR Code PIX" />
              <button
                v-if="reservation.code_pix"
                class="mt-4 flex h-11 w-full items-center justify-center gap-2 rounded-xl text-sm font-extrabold transition"
                :class="copied ? 'bg-emerald-500 text-white' : 'bg-[var(--brand-primary)] text-white hover:brightness-95'"
                type="button"
                @click="copyPixCode"
              >
                <Copy class="size-4" />
                {{ copied ? 'Código copiado!' : 'Copiar código PIX' }}
              </button>
            </div>

            <div class="mt-4 grid gap-2">
              <a
                v-if="reservation.link_reserva"
                class="inline-flex h-11 items-center justify-center gap-2 rounded-xl bg-slate-900 px-4 text-sm font-extrabold text-white transition hover:bg-slate-700"
                :href="reservation.link_reserva"
                target="_blank"
                rel="noreferrer"
              >
                <ExternalLink class="size-4" />
                Ver passagem
              </a>
              <a
                v-if="reservation.link_cobranca"
                class="inline-flex h-11 items-center justify-center gap-2 rounded-xl px-4 text-sm font-bold text-slate-700 ring-1 ring-slate-200 transition hover:bg-slate-50"
                :href="reservation.link_cobranca"
                target="_blank"
                rel="noreferrer"
              >
                <ExternalLink class="size-4" />
                Abrir cobrança
              </a>
            </div>
          </div>
        </aside>
      </div>
    </section>
  </main>
</template>
