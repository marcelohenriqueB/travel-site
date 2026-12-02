<script setup>
import { reactive, ref } from 'vue'
import { RouterLink, useRoute } from 'vue-router'
import { buildCustomerIdentifierPayload, resetCustomerPassword } from '../services/customerApi'
import { tenantState } from '../stores/tenantStore'

const route = useRoute()
const form = reactive({
  token: String(route.query.token || ''),
  identificador: '',
  codigo: '',
  nova_senha: '',
})
const loading = ref(false)
const message = ref('')
const error = ref('')

async function submitResetPassword() {
  loading.value = true
  message.value = ''
  error.value = ''

  try {
    const payload = form.token
      ? { token: form.token, nova_senha: form.nova_senha }
      : {
          client_uid: tenantState.clientUid,
          ...buildCustomerIdentifierPayload(form.identificador),
          codigo: form.codigo,
          nova_senha: form.nova_senha,
        }

    const response = await resetCustomerPassword(payload)
    message.value = response.mensagem || 'Senha redefinida com sucesso.'
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <main class="relative min-h-[calc(100svh-4rem)] overflow-hidden bg-slate-50 px-4 py-12 sm:py-16">
    <div class="pointer-events-none absolute inset-x-0 top-0 h-72 bg-[var(--brand-secondary)]"></div>
    <div class="pointer-events-none absolute -right-24 -top-24 size-96 rounded-full bg-[var(--brand-primary)] opacity-20 blur-3xl"></div>

    <div class="relative mx-auto max-w-lg">
      <RouterLink class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-white/70 transition hover:text-white" to="/login">
        ← Voltar para o login
      </RouterLink>

      <form class="mt-5 rounded-3xl bg-white p-6 shadow-[0_20px_60px_-15px_rgba(8,20,34,.35)] ring-1 ring-black/5 sm:p-8" @submit.prevent="submitResetPassword">
        <h1 class="text-2xl font-extrabold tracking-tight text-slate-900">Redefinir senha</h1>
        <p class="mt-1 text-sm font-semibold text-slate-500">Informe o código recebido e crie uma nova senha.</p>

        <div class="mt-6 grid gap-3">
          <label v-if="form.token" class="grid gap-1.5">
            <span class="text-xs font-bold text-slate-500">Token</span>
            <input v-model="form.token" required class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" placeholder="Token" />
          </label>
          <label v-else class="grid gap-1.5">
            <span class="text-xs font-bold text-slate-500">E-mail, telefone ou CPF/CNPJ</span>
            <input v-model="form.identificador" required class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" placeholder="Seu cadastro" />
          </label>
          <label v-if="!form.token" class="grid gap-1.5">
            <span class="text-xs font-bold text-slate-500">Código de 6 dígitos</span>
            <input
              v-model="form.codigo"
              required
              class="h-16 rounded-2xl bg-slate-50 px-4 text-center text-3xl font-extrabold tracking-[0.5em] text-slate-900 outline-none ring-1 ring-slate-200 transition placeholder:text-slate-300 focus:ring-2 focus:ring-[var(--brand-primary)]"
              inputmode="numeric"
              autocomplete="one-time-code"
              maxlength="6"
              placeholder="000000"
            />
          </label>
          <label class="grid gap-1.5">
            <span class="text-xs font-bold text-slate-500">Nova senha</span>
            <input v-model="form.nova_senha" required type="password" minlength="6" autocomplete="new-password" class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" placeholder="Mínimo de 6 caracteres" />
          </label>
        </div>

        <p v-if="message" class="mt-5 rounded-xl bg-emerald-50 p-3 text-sm font-bold text-emerald-700 ring-1 ring-emerald-200">{{ message }}</p>
        <p v-if="error" class="mt-5 rounded-xl bg-rose-50 p-3 text-sm font-bold text-rose-700 ring-1 ring-rose-200">{{ error }}</p>

        <button class="mt-6 h-12 w-full rounded-xl bg-[var(--brand-primary)] text-sm font-extrabold text-white shadow-lg shadow-black/10 transition hover:brightness-95 disabled:opacity-50" :disabled="loading">
          {{ loading ? 'Salvando...' : 'Redefinir senha' }}
        </button>
      </form>
    </div>
  </main>
</template>
