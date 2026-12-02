<script setup>
import { computed } from 'vue'
import { RouterLink } from 'vue-router'
import { LogOut, MessageCircle, UserCircle } from '@lucide/vue'
import { authState, logoutCustomer } from '../stores/authStore'
import { tenantState } from '../stores/tenantStore'

const tenantName = computed(() => tenantState.client.site_titulo || tenantState.client.name || '')
const logoInitial = computed(() => tenantName.value.charAt(0).toUpperCase())
const helpLink = computed(() => tenantState.client.site_link_ajuda || '')
const whatsappLink = computed(() => tenantState.client.site_link_whatsapp || '')
const temVariasEmpresas = computed(() => (tenantState.client.operadores || []).length > 0 && tenantState.client.vende_proprios_dados)
</script>

<template>
  <header class="sticky top-0 z-50 bg-white/95 shadow-sm backdrop-blur">
    <div class="mx-auto flex h-16 max-w-6xl items-center justify-between gap-4 px-4 sm:px-6">
      <RouterLink to="/" class="flex min-w-0 items-center gap-2.5" :aria-label="tenantName || 'Pagina inicial'">
        <img v-if="tenantState.client.logo" class="max-h-10 max-w-36 object-contain" :src="tenantState.client.logo" :alt="tenantName" />
        <span v-else-if="tenantName" class="grid size-9 shrink-0 place-items-center rounded-xl bg-[var(--brand-primary)] text-sm font-extrabold text-white shadow">{{ logoInitial }}</span>
        <span v-if="tenantName" class="hidden truncate text-lg font-extrabold tracking-tight text-slate-900 sm:inline">{{ tenantName }}</span>
      </RouterLink>

      <nav class="hidden items-center gap-7 text-xs font-bold uppercase tracking-wider text-slate-600 md:flex" aria-label="Principal">
        <RouterLink class="transition hover:text-slate-900" :to="{ name: 'filter' }">Passagens</RouterLink>
        <RouterLink v-if="temVariasEmpresas" class="transition hover:text-slate-900" :to="{ path: '/', hash: '#empresas' }">Empresas</RouterLink>
        <RouterLink class="transition hover:text-slate-900" :to="{ path: '/', hash: '#embarcacoes' }">Embarcações</RouterLink>
        <a v-if="helpLink" class="transition hover:text-slate-900" :href="helpLink" target="_blank" rel="noreferrer">Ajuda</a>
        <RouterLink v-if="authState.access" class="transition hover:text-slate-900" :to="{ name: 'customer-reservations' }">Minhas reservas</RouterLink>
      </nav>

      <div class="flex shrink-0 items-center gap-2">
        <RouterLink
          v-if="!authState.access"
          to="/login"
          class="inline-flex h-9 items-center gap-2 rounded-full px-4 text-xs font-bold text-slate-700 ring-1 ring-slate-300 transition hover:ring-slate-400"
        >
          <UserCircle class="size-4" />
          <span class="hidden sm:inline">Fazer login</span>
        </RouterLink>
        <div v-else class="inline-flex h-9 items-center gap-3 rounded-full px-4 text-xs font-bold text-slate-700 ring-1 ring-slate-300">
          <RouterLink class="inline-flex items-center gap-1.5 transition hover:text-slate-900" :to="{ name: 'customer-profile' }">
            <UserCircle class="size-4" />
            <span class="hidden sm:inline">Meu perfil</span>
          </RouterLink>
          <span class="h-4 w-px bg-slate-300"></span>
          <button class="inline-flex items-center gap-1.5 transition hover:text-slate-900" type="button" @click="logoutCustomer">
            <LogOut class="size-4" />
            <span class="hidden sm:inline">Sair</span>
          </button>
        </div>
        <a
          v-if="whatsappLink"
          :href="whatsappLink"
          target="_blank"
          rel="noreferrer"
          class="inline-flex h-9 items-center gap-2 rounded-full bg-emerald-500 px-4 text-xs font-bold text-white transition hover:bg-emerald-600"
        >
          <MessageCircle class="size-4" />
          <span class="hidden sm:inline">Atendimento</span>
        </a>
      </div>
    </div>
  </header>
</template>
