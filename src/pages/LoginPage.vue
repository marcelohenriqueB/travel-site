<script setup>
import { computed, reactive, ref } from 'vue'
import { useRoute, useRouter, RouterLink } from 'vue-router'
import { ArrowLeft, ArrowRight, Check, Eye, EyeOff, IdCard, LockKeyhole, LogIn, Mail, Phone, ShieldCheck, Ship, Ticket, UserPlus, UserRound } from '@lucide/vue'
import { loginCustomer, registerCustomer } from '../stores/authStore'
import { tenantState } from '../stores/tenantStore'
import { formatCpfCnpj, formatPhone, onlyDigits } from '../utils/documentFormatters'

const route = useRoute()
const router = useRouter()
const loading = ref(false)
const error = ref('')
const success = ref('')
const mode = ref('login')
const showPassword = ref(false)

const form = reactive({
  identificador: '',
  senha: '',
})

const registerForm = reactive({
  nome: '',
  email: '',
  telefone: '',
  cpf_cnpj: '',
  senha: '',
  confirmar_senha: '',
})

const tenantName = computed(() => tenantState.client.site_titulo || tenantState.client.name || '')
const tenantSubtitle = computed(() => tenantState.client.site_subtitulo || 'Acesse sua conta para acompanhar reservas e comprar passagens.')
const heroImage = computed(() => tenantState.client.capa || tenantState.client.banner_site || '')
const logoInitial = computed(() => tenantName.value.charAt(0).toUpperCase())
const redirectTarget = computed(() => route.query.redirect || '/')
const isLoginMode = computed(() => mode.value === 'login')

const beneficios = [
  { icone: Ticket, texto: 'Reserve passagens em poucos passos' },
  { icone: ShieldCheck, texto: 'Pagamento e dados protegidos' },
  { icone: UserRound, texto: 'Acompanhe todas as suas reservas' },
]

const temContato = computed(() => Boolean(onlyDigits(registerForm.telefone) || onlyDigits(registerForm.cpf_cnpj)))
const senhasDiferentes = computed(() => Boolean(registerForm.confirmar_senha) && registerForm.confirmar_senha !== registerForm.senha)
const forcaSenha = computed(() => {
  const senha = registerForm.senha || ''
  let pontos = 0
  if (senha.length >= 6) pontos += 1
  if (senha.length >= 10) pontos += 1
  if (/\d/.test(senha) && /[a-zA-Z]/.test(senha)) pontos += 1
  if (/[^a-zA-Z0-9]/.test(senha)) pontos += 1
  if (senha.length < 6) return { nivel: 1, cor: 'bg-rose-500', texto: 'muito curta (mínimo 6 caracteres)' }
  if (pontos <= 1) return { nivel: 1, cor: 'bg-amber-500', texto: 'fraca' }
  if (pontos === 2) return { nivel: 2, cor: 'bg-amber-400', texto: 'razoável' }
  return { nivel: 3, cor: 'bg-emerald-500', texto: 'forte' }
})

function setMode(nextMode) {
  mode.value = nextMode
  error.value = ''
  success.value = ''
}

async function submitLogin() {
  loading.value = true
  error.value = ''
  success.value = ''

  try {
    await loginCustomer({
      clientUid: tenantState.clientUid,
      identificador: form.identificador,
      senha: form.senha,
    })
    await router.push(redirectTarget.value)
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

async function submitRegister() {
  loading.value = true
  error.value = ''
  success.value = ''
  const telefone = onlyDigits(registerForm.telefone)
  const cpfCnpj = onlyDigits(registerForm.cpf_cnpj)

  if (registerForm.senha !== registerForm.confirmar_senha) {
    error.value = 'As senhas informadas não são iguais.'
    loading.value = false
    return
  }

  if (!cpfCnpj && !telefone) {
    error.value = 'Informe CPF/CNPJ ou telefone para criar o cadastro.'
    loading.value = false
    return
  }

  try {
    const response = await registerCustomer({
      clientUid: tenantState.clientUid,
      nome: registerForm.nome,
      email: registerForm.email,
      telefone,
      cpfCnpj,
      senha: registerForm.senha,
    })

    if (!response.access) {
      await loginCustomer({
        clientUid: tenantState.clientUid,
        identificador: cpfCnpj || telefone || registerForm.email,
        senha: registerForm.senha,
      })
    }

    await router.push(redirectTarget.value)
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <main class="relative min-h-[calc(100svh-4rem)] overflow-hidden bg-slate-50 px-4 py-10 sm:py-14">
    <div class="pointer-events-none absolute inset-x-0 top-0 h-80 bg-[var(--brand-secondary)]"></div>
    <div class="pointer-events-none absolute -right-24 -top-24 size-96 rounded-full bg-[var(--brand-primary)] opacity-20 blur-3xl"></div>

    <section class="relative mx-auto grid max-w-5xl overflow-hidden rounded-3xl bg-white shadow-[0_30px_80px_-20px_rgba(8,20,34,.45)] ring-1 ring-black/5 lg:grid-cols-[0.85fr_1fr]">
      <!-- Lado da marca -->
      <aside class="relative hidden overflow-hidden bg-[var(--brand-primary)] p-10 text-white lg:flex lg:flex-col lg:justify-between">
        <img v-if="heroImage" class="absolute inset-0 size-full object-cover opacity-25 mix-blend-luminosity" :src="heroImage" alt="" />
        <div class="pointer-events-none absolute -bottom-24 -right-24 size-80 rounded-full bg-white/10"></div>
        <div class="pointer-events-none absolute -bottom-10 -right-10 size-48 rounded-full bg-white/10"></div>
        <Ship class="pointer-events-none absolute bottom-10 right-10 size-24 text-white/20" />

        <div class="relative">
          <span class="inline-flex items-center gap-2 rounded-full bg-white/15 px-3 py-1.5 text-xs font-bold ring-1 ring-white/20">
            <ShieldCheck class="size-3.5" />
            Área do cliente
          </span>
          <h1 class="mt-6 text-4xl font-extrabold leading-[1.1] tracking-tight">Sua próxima viagem começa aqui.</h1>
          <p class="mt-3 text-sm font-medium leading-6 text-white/85">{{ tenantSubtitle }}</p>
        </div>

        <ul class="relative mt-10 grid gap-3">
          <li v-for="item in beneficios" :key="item.texto" class="flex items-center gap-3 text-sm font-bold">
            <span class="grid size-9 shrink-0 place-items-center rounded-xl bg-white/15 ring-1 ring-white/20">
              <component :is="item.icone" class="size-4" />
            </span>
            {{ item.texto }}
          </li>
        </ul>
      </aside>

      <!-- Formulário -->
      <div class="p-6 sm:p-10 lg:p-12">
      <form class="mx-auto w-full max-w-md" @submit.prevent="isLoginMode ? submitLogin() : submitRegister()">
        <h2 class="text-3xl font-extrabold tracking-tight text-slate-900">{{ isLoginMode ? 'Bem-vindo de volta' : 'Crie sua conta' }}</h2>
        <p class="mt-2 text-sm font-semibold text-slate-500">
          {{ isLoginMode ? 'Entre para ver suas reservas e comprar passagens mais rápido.' : 'Leva menos de um minuto. Depois é só reservar.' }}
        </p>

        <div class="mt-7 grid grid-cols-2 rounded-xl bg-slate-200/60 p-1">
          <button
            class="flex h-10 items-center justify-center gap-2 rounded-lg text-sm font-bold transition"
            :class="isLoginMode ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
            type="button"
            @click="setMode('login')"
          >
            <LogIn class="size-4" />
            Entrar
          </button>
          <button
            class="flex h-10 items-center justify-center gap-2 rounded-lg text-sm font-bold transition"
            :class="!isLoginMode ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
            type="button"
            @click="setMode('register')"
          >
            <UserPlus class="size-4" />
            Criar conta
          </button>
        </div>

        <!-- Entrar -->
        <div v-if="isLoginMode" class="mt-6 grid gap-4">
          <label class="grid gap-1.5">
            <span class="text-xs font-bold text-slate-500">E-mail, telefone ou CPF/CNPJ</span>
            <span class="flex h-12 items-center gap-3 rounded-xl bg-white px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
              <UserRound class="size-4 shrink-0 text-slate-400" />
              <input v-model.trim="form.identificador" required autocomplete="username" class="h-full w-0 min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none placeholder:text-slate-400" placeholder="Como você se cadastrou" />
            </span>
          </label>

          <label class="grid gap-1.5">
            <span class="flex items-center justify-between text-xs font-bold text-slate-500">
              Senha
              <RouterLink class="font-bold text-[var(--brand-primary)] transition hover:opacity-75" to="/esqueci-senha">Esqueci minha senha</RouterLink>
            </span>
            <span class="flex h-12 items-center gap-3 rounded-xl bg-white pl-4 pr-1.5 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
              <LockKeyhole class="size-4 shrink-0 text-slate-400" />
              <input v-model="form.senha" required :type="showPassword ? 'text' : 'password'" autocomplete="current-password" class="h-full w-0 min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none placeholder:text-slate-400" placeholder="Sua senha" />
              <button class="grid size-9 shrink-0 place-items-center rounded-lg text-slate-400 transition hover:bg-slate-100 hover:text-slate-700" type="button" :aria-label="showPassword ? 'Ocultar senha' : 'Mostrar senha'" @click="showPassword = !showPassword">
                <EyeOff v-if="showPassword" class="size-4" />
                <Eye v-else class="size-4" />
              </button>
            </span>
          </label>
        </div>

        <!-- Cadastrar -->
        <div v-else class="mt-6 grid gap-4 sm:grid-cols-2 [&>label]:min-w-0">
          <label class="grid gap-1.5 sm:col-span-2">
            <span class="text-xs font-bold text-slate-500">Nome completo</span>
            <span class="flex h-12 items-center gap-3 rounded-xl bg-white px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
              <UserRound class="size-4 shrink-0 text-slate-400" />
              <input v-model.trim="registerForm.nome" required autocomplete="name" class="h-full w-0 min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none placeholder:text-slate-400" placeholder="Como está no documento" />
            </span>
          </label>

          <label class="grid gap-1.5">
            <span class="text-xs font-bold text-slate-500">Telefone (WhatsApp)</span>
            <span class="flex h-12 items-center gap-3 rounded-xl bg-white px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
              <Phone class="size-4 shrink-0 text-slate-400" />
              <input v-model.trim="registerForm.telefone" autocomplete="tel" inputmode="tel" class="h-full w-0 min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none placeholder:text-slate-400" placeholder="(92) 99999-9999" @input="registerForm.telefone = formatPhone(registerForm.telefone)" />
            </span>
          </label>

          <label class="grid gap-1.5">
            <span class="text-xs font-bold text-slate-500">CPF/CNPJ</span>
            <span class="flex h-12 items-center gap-3 rounded-xl bg-white px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
              <IdCard class="size-4 shrink-0 text-slate-400" />
              <input v-model.trim="registerForm.cpf_cnpj" autocomplete="off" inputmode="numeric" class="h-full w-0 min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none placeholder:text-slate-400" placeholder="000.000.000-00" @input="registerForm.cpf_cnpj = formatCpfCnpj(registerForm.cpf_cnpj)" />
            </span>
          </label>

          <p class="-mt-2 text-xs font-semibold sm:col-span-2" :class="temContato ? 'text-emerald-600' : 'text-slate-400'">
            <Check v-if="temContato" class="mr-1 inline size-3.5" />
            Informe o telefone ou o CPF/CNPJ. Você vai usar um deles para entrar.
          </p>

          <label class="grid gap-1.5 sm:col-span-2">
            <span class="text-xs font-bold text-slate-500">E-mail <span class="font-medium text-slate-400">(opcional)</span></span>
            <span class="flex h-12 items-center gap-3 rounded-xl bg-white px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
              <Mail class="size-4 shrink-0 text-slate-400" />
              <input v-model.trim="registerForm.email" type="email" autocomplete="email" class="h-full w-0 min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none placeholder:text-slate-400" placeholder="email@exemplo.com" />
            </span>
          </label>

          <label class="grid gap-1.5">
            <span class="text-xs font-bold text-slate-500">Senha</span>
            <span class="flex h-12 items-center gap-3 rounded-xl bg-white pl-4 pr-1.5 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
              <LockKeyhole class="size-4 shrink-0 text-slate-400" />
              <input v-model="registerForm.senha" required minlength="6" :type="showPassword ? 'text' : 'password'" autocomplete="new-password" class="h-full w-0 min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none placeholder:text-slate-400" placeholder="Mínimo 6 caracteres" />
              <button class="grid size-9 shrink-0 place-items-center rounded-lg text-slate-400 transition hover:bg-slate-100 hover:text-slate-700" type="button" :aria-label="showPassword ? 'Ocultar senha' : 'Mostrar senha'" @click="showPassword = !showPassword">
                <EyeOff v-if="showPassword" class="size-4" />
                <Eye v-else class="size-4" />
              </button>
            </span>
          </label>

          <label class="grid gap-1.5">
            <span class="text-xs font-bold text-slate-500">Confirmar senha</span>
            <span class="flex h-12 items-center gap-3 rounded-xl bg-white px-4 ring-1 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]" :class="senhasDiferentes ? 'ring-rose-300' : 'ring-slate-200'">
              <LockKeyhole class="size-4 shrink-0 text-slate-400" />
              <input v-model="registerForm.confirmar_senha" required minlength="6" :type="showPassword ? 'text' : 'password'" autocomplete="new-password" class="h-full w-0 min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none placeholder:text-slate-400" placeholder="Repita a senha" />
              <Check v-if="registerForm.confirmar_senha && !senhasDiferentes" class="size-4 shrink-0 text-emerald-500" />
            </span>
          </label>

          <div v-if="registerForm.senha" class="sm:col-span-2">
            <div class="flex gap-1.5">
              <span v-for="n in 3" :key="n" class="h-1.5 flex-1 rounded-full transition" :class="n <= forcaSenha.nivel ? forcaSenha.cor : 'bg-slate-200'"></span>
            </div>
            <p class="mt-1.5 text-xs font-semibold text-slate-500">
              Senha {{ forcaSenha.texto }}<template v-if="senhasDiferentes"> · <span class="text-rose-600">as senhas ainda não são iguais</span></template>
            </p>
          </div>
        </div>

        <p v-if="error" class="mt-5 rounded-xl bg-rose-50 p-3 text-sm font-bold text-rose-700 ring-1 ring-rose-200">{{ error }}</p>
        <p v-if="success" class="mt-5 rounded-xl bg-emerald-50 p-3 text-sm font-bold text-emerald-700 ring-1 ring-emerald-200">{{ success }}</p>

        <button class="mt-6 flex h-12 w-full items-center justify-center gap-2 rounded-xl bg-[var(--brand-primary)] text-sm font-extrabold text-white shadow-lg shadow-black/10 transition hover:brightness-95 disabled:opacity-50" :disabled="loading">
          {{ loading ? (isLoginMode ? 'Entrando...' : 'Criando conta...') : (isLoginMode ? 'Entrar' : 'Criar minha conta') }}
          <ArrowRight v-if="!loading" class="size-4" />
        </button>

        <p v-if="!isLoginMode" class="mt-4 text-center text-xs font-medium text-slate-400">
          Ao criar a conta você concorda com os
          <RouterLink class="font-bold text-slate-600 underline" :to="{ name: 'terms' }">termos de uso</RouterLink>
          e a
          <RouterLink class="font-bold text-slate-600 underline" :to="{ name: 'privacy' }">política de privacidade</RouterLink>.
        </p>

        <p class="mt-6 text-center text-sm font-semibold text-slate-500">
          <template v-if="isLoginMode">
            Ainda não tem conta?
            <button class="font-extrabold text-[var(--brand-primary)] hover:opacity-75" type="button" @click="setMode('register')">Criar agora</button>
          </template>
          <template v-else>
            Já tem conta?
            <button class="font-extrabold text-[var(--brand-primary)] hover:opacity-75" type="button" @click="setMode('login')">Entrar</button>
          </template>
        </p>
      </form>
      </div>
    </section>
  </main>
</template>
