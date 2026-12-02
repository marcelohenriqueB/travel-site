<script setup>
import { computed } from 'vue'
import { RouterLink } from 'vue-router'
import { AtSign, Globe, Lock, MessageCircle, Music2, Send } from '@lucide/vue'
import { authState } from '../stores/authStore'
import { tenantState } from '../stores/tenantStore'

const tenantName = computed(() => tenantState.client.site_titulo || tenantState.client.name || '')
const logoInitial = computed(() => tenantName.value.charAt(0).toUpperCase())
const helpLink = computed(() => tenantState.client.site_link_ajuda || '')
const whatsappLink = computed(() => tenantState.client.site_link_whatsapp || '')
const temVariasEmpresas = computed(() => (tenantState.client.operadores || []).length > 0 && tenantState.client.vende_proprios_dados)
const anoAtual = new Date().getFullYear()

const paymentLabels = computed(() => {
  const configured = Array.isArray(tenantState.client.formas_pagamento) ? tenantState.client.formas_pagamento : []
  const methods = configured.length ? configured : ['PIX', 'CREDIT_CARD']
  const labels = []
  if (methods.includes('PIX')) labels.push('PIX')
  if (methods.includes('CREDIT_CARD')) labels.push('Visa', 'Mastercard')
  return labels
})

const socialLinks = computed(() => [
  { label: 'Instagram', url: tenantState.client.site_link_instagram, icon: AtSign },
  { label: 'Facebook', url: tenantState.client.site_link_facebook, icon: Globe },
  { label: 'WhatsApp', url: tenantState.client.site_link_whatsapp, icon: MessageCircle },
  { label: 'TikTok', url: tenantState.client.site_link_tiktok, icon: Music2 },
  { label: 'YouTube', url: tenantState.client.site_link_youtube, icon: Send },
].filter((item) => item.url))
</script>

<template>
  <footer class="relative mt-6 overflow-hidden bg-[var(--brand-secondary)] text-white">
    <div class="pointer-events-none absolute -left-32 -top-32 size-96 rounded-full bg-[var(--brand-primary)] opacity-15 blur-3xl"></div>

    <div class="relative mx-auto grid max-w-6xl gap-10 px-4 pb-10 pt-14 sm:px-6 md:grid-cols-2 lg:grid-cols-[1.4fr_1fr_1fr_1.2fr]">
      <div>
        <RouterLink to="/" class="inline-flex items-center gap-3">
          <img v-if="tenantState.client.logo" class="max-h-12 max-w-44 object-contain" :src="tenantState.client.logo" :alt="tenantName" />
          <span v-else-if="tenantName" class="grid size-11 place-items-center rounded-xl bg-[var(--brand-primary)] text-lg font-extrabold shadow-lg">
            {{ logoInitial }}
          </span>
          <span v-if="tenantName" class="text-xl font-extrabold tracking-tight">{{ tenantName }}</span>
        </RouterLink>

        <p class="mt-4 max-w-xs text-sm font-medium leading-relaxed text-white/65">
          {{ tenantState.client.informativo || 'Passagens de barco com reserva online, simples e segura.' }}
        </p>

        <div v-if="socialLinks.length" class="mt-6 flex gap-2">
          <a
            v-for="item in socialLinks"
            :key="item.label"
            :href="item.url"
            :aria-label="item.label"
            :title="item.label"
            target="_blank"
            rel="noreferrer"
            class="grid size-10 place-items-center rounded-full bg-white/10 text-white/80 ring-1 ring-white/10 transition hover:bg-[var(--brand-primary)] hover:text-white"
          >
            <component :is="item.icon" class="size-4" />
          </a>
        </div>
      </div>

      <nav aria-label="Navegação do rodapé">
        <h3 class="text-[11px] font-extrabold uppercase tracking-[.2em] text-white/45">Navegue</h3>
        <ul class="mt-4 space-y-2.5 text-sm font-semibold text-white/80">
          <li><RouterLink class="transition hover:text-white" :to="{ name: 'filter' }">Passagens</RouterLink></li>
          <li v-if="temVariasEmpresas"><RouterLink class="transition hover:text-white" :to="{ path: '/', hash: '#empresas' }">Empresas</RouterLink></li>
          <li><RouterLink class="transition hover:text-white" :to="{ path: '/', hash: '#embarcacoes' }">Embarcações</RouterLink></li>
          <li v-if="authState.access"><RouterLink class="transition hover:text-white" :to="{ name: 'customer-reservations' }">Minhas reservas</RouterLink></li>
          <li v-else><RouterLink class="transition hover:text-white" to="/login">Entrar ou cadastrar</RouterLink></li>
        </ul>
      </nav>

      <div>
        <h3 class="text-[11px] font-extrabold uppercase tracking-[.2em] text-white/45">Ajuda</h3>
        <ul class="mt-4 space-y-2.5 text-sm font-semibold text-white/80">
          <li v-if="helpLink"><a :href="helpLink" target="_blank" rel="noreferrer" class="transition hover:text-white">Dúvidas frequentes</a></li>
          <li v-if="whatsappLink">
            <a :href="whatsappLink" target="_blank" rel="noreferrer" class="inline-flex items-center gap-1.5 transition hover:text-white">
              <MessageCircle class="size-4 text-emerald-400" />
              Falar no WhatsApp
            </a>
          </li>
          <li><RouterLink class="transition hover:text-white" :to="{ name: 'terms' }">Termos de uso</RouterLink></li>
          <li><RouterLink class="transition hover:text-white" :to="{ name: 'privacy' }">Política de privacidade</RouterLink></li>
        </ul>
      </div>

      <div>
        <h3 class="text-[11px] font-extrabold uppercase tracking-[.2em] text-white/45">Pagamento</h3>
        <div class="mt-4 flex flex-wrap gap-2">
          <span
            v-for="label in paymentLabels"
            :key="label"
            class="rounded-lg bg-white px-3 py-1.5 text-xs font-extrabold text-slate-800 shadow-sm"
          >
            {{ label }}
          </span>
        </div>
        <p class="mt-4 flex items-center gap-2 text-xs font-semibold text-white/60">
          <Lock class="size-3.5 text-emerald-400" />
          Compra 100% segura
        </p>
      </div>
    </div>

    <div class="relative border-t border-white/10">
      <div class="mx-auto flex max-w-6xl flex-wrap items-center justify-between gap-3 px-4 py-5 text-xs font-medium text-white/50 sm:px-6">
        <p>{{ `© ${anoAtual}${tenantName ? ` ${tenantName}` : ""}. Todos os direitos reservados.` }}</p>
        <p>Soluções em mobilidade</p>
      </div>
    </div>
  </footer>
</template>
