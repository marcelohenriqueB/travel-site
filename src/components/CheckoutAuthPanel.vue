<script setup>
import { reactive, ref } from 'vue'
import { RouterLink } from 'vue-router'
import { LogIn, UserPlus } from '@lucide/vue'
import { loginCustomer, registerCustomer } from '../stores/authStore'
import { tenantState } from '../stores/tenantStore'
import { formatCpfCnpj, formatPhone, onlyDigits } from '../utils/documentFormatters'

const emit = defineEmits(['authenticated'])

const mode = ref('login')
const loading = ref(false)
const error = ref('')
const message = ref('')

const loginForm = reactive({
  identificador: '',
  senha: '',
})

const registerForm = reactive({
  nome: '',
  email: '',
  telefone: '',
  cpf_cnpj: '',
  senha: '',
})

async function submitLogin() {
  loading.value = true
  error.value = ''
  message.value = ''

  try {
    await loginCustomer({
      clientUid: tenantState.clientUid,
      identificador: loginForm.identificador,
      senha: loginForm.senha,
    })
    emit('authenticated')
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

async function submitRegister() {
  const telefone = onlyDigits(registerForm.telefone)
  const cpfCnpj = onlyDigits(registerForm.cpf_cnpj)

  if (!telefone && !cpfCnpj) {
    error.value = 'Informe CPF/CNPJ ou telefone para cadastrar.'
    return
  }

  if (registerForm.senha.length < 6) {
    error.value = 'A senha deve ter no minimo 6 caracteres.'
    return
  }

  loading.value = true
  error.value = ''
  message.value = ''

  try {
    const response = await registerCustomer({
      clientUid: tenantState.clientUid,
      nome: registerForm.nome.trim(),
      email: registerForm.email.trim(),
      telefone,
      cpf_cnpj: cpfCnpj,
      senha: registerForm.senha,
    })

    if (response.access) {
      emit('authenticated')
      return
    }

    message.value = response.mensagem || 'Cadastro enviado. Agora entre com seus dados para continuar.'
    mode.value = 'login'
    loginForm.identificador = telefone || cpfCnpj
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <section class="rounded-2xl bg-white p-5 shadow-sm ring-1 ring-slate-200 sm:p-6">
    <div>
      <p class="text-xs font-extrabold uppercase tracking-[.2em] text-[var(--brand-primary)]">Etapa 1</p>
      <h2 class="mt-1 text-xl font-extrabold text-slate-900">Entre ou crie sua conta</h2>
      <p class="mt-1 text-sm font-semibold text-slate-500">Assim você acompanha a reserva e recebe as passagens.</p>
    </div>

    <div class="mt-5 grid grid-cols-2 rounded-xl bg-slate-100 p-1">
      <button
        type="button"
        class="flex h-10 items-center justify-center gap-2 rounded-lg text-sm font-bold transition"
        :class="mode === 'login' ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
        @click="mode = 'login'"
      >
        <LogIn class="size-4" />
        Já tenho conta
      </button>
      <button
        type="button"
        class="flex h-10 items-center justify-center gap-2 rounded-lg text-sm font-bold transition"
        :class="mode === 'register' ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
        @click="mode = 'register'"
      >
        <UserPlus class="size-4" />
        Criar conta
      </button>
    </div>

    <form v-if="mode === 'login'" class="mt-5 grid gap-3" @submit.prevent="submitLogin">
      <label class="grid gap-1.5">
        <span class="text-xs font-bold text-slate-500">Telefone ou CPF/CNPJ</span>
        <input v-model="loginForm.identificador" required class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" placeholder="92999999999" autocomplete="username" />
      </label>
      <label class="grid gap-1.5">
        <span class="flex items-center justify-between text-xs font-bold text-slate-500">
          Senha
          <RouterLink class="font-bold text-slate-400 transition hover:text-slate-700" to="/esqueci-senha">Esqueci minha senha</RouterLink>
        </span>
        <input v-model="loginForm.senha" required type="password" class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" placeholder="Sua senha" autocomplete="current-password" />
      </label>

      <button class="mt-1 h-12 rounded-xl bg-[var(--brand-primary)] text-sm font-extrabold text-white shadow-lg shadow-black/10 transition hover:brightness-95 disabled:opacity-50" :disabled="loading">
        {{ loading ? 'Entrando...' : 'Entrar e continuar' }}
      </button>
    </form>

    <form v-else class="mt-5 grid gap-3 sm:grid-cols-2" @submit.prevent="submitRegister">
      <label class="grid gap-1.5 sm:col-span-2">
        <span class="text-xs font-bold text-slate-500">Nome completo</span>
        <input v-model="registerForm.nome" required class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" placeholder="Seu nome" autocomplete="name" />
      </label>
      <label class="grid gap-1.5 sm:col-span-2">
        <span class="text-xs font-bold text-slate-500">E-mail <span class="font-medium text-slate-400">(opcional)</span></span>
        <input v-model="registerForm.email" type="email" class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" placeholder="email@exemplo.com" autocomplete="email" />
      </label>
      <label class="grid gap-1.5">
        <span class="text-xs font-bold text-slate-500">Telefone</span>
        <input
          v-model="registerForm.telefone"
          class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]"
          inputmode="tel"
          placeholder="(92) 99999-9999"
          autocomplete="tel"
          @input="registerForm.telefone = formatPhone(registerForm.telefone)"
        />
      </label>
      <label class="grid gap-1.5">
        <span class="text-xs font-bold text-slate-500">CPF/CNPJ</span>
        <input
          v-model="registerForm.cpf_cnpj"
          class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]"
          inputmode="numeric"
          placeholder="000.000.000-00"
          @input="registerForm.cpf_cnpj = formatCpfCnpj(registerForm.cpf_cnpj)"
        />
      </label>
      <label class="grid gap-1.5 sm:col-span-2">
        <span class="text-xs font-bold text-slate-500">Crie uma senha</span>
        <input v-model="registerForm.senha" required minlength="6" type="password" class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" placeholder="Mínimo de 6 caracteres" autocomplete="new-password" />
      </label>
      <p class="text-xs font-semibold text-slate-400 sm:col-span-2">Informe o telefone ou o CPF/CNPJ para entrar depois.</p>

      <button class="h-12 rounded-xl bg-[var(--brand-primary)] text-sm font-extrabold text-white shadow-lg shadow-black/10 transition hover:brightness-95 disabled:opacity-50 sm:col-span-2" :disabled="loading">
        {{ loading ? 'Criando conta...' : 'Criar conta e continuar' }}
      </button>
    </form>

    <p v-if="message" class="mt-4 rounded-xl bg-emerald-50 p-3 text-sm font-bold text-emerald-700 ring-1 ring-emerald-200">{{ message }}</p>
    <p v-if="error" class="mt-4 rounded-xl bg-rose-50 p-3 text-sm font-bold text-rose-700 ring-1 ring-rose-200">{{ error }}</p>
  </section>
</template>
