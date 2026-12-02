<script setup>
import { computed, reactive, ref } from 'vue'
import { RouterLink } from 'vue-router'
import { ArrowLeft, Check, CheckCircle2, KeyRound, Mail, MessageCircle, ShieldCheck } from '@lucide/vue'
import { buildCustomerIdentifierPayload, forgotCustomerPassword, resetCustomerPassword, verifyCustomerPasswordCode } from '../services/customerApi'
import { tenantState } from '../stores/tenantStore'
import { formatCpfCnpj, formatPhone, onlyDigits } from '../utils/documentFormatters'

const form = reactive({
  identificador: '',
  tipo: 'telefone',
  canal: 'whatsapp',
  codigo: '',
  nova_senha: '',
  confirmar_senha: '',
})
const loading = ref(false)
const step = ref('request')
const message = ref('')
const error = ref('')

const identifierTypes = [
  { value: 'telefone', label: 'Telefone', placeholder: '(92) 99999-9999', inputmode: 'tel', type: 'text' },
  { value: 'cpf', label: 'CPF/CNPJ', placeholder: '000.000.000-00', inputmode: 'numeric', type: 'text' },
  { value: 'email', label: 'E-mail', placeholder: 'seu@email.com', inputmode: 'email', type: 'email' },
]
const channelOptions = [
  { value: 'whatsapp', label: 'WhatsApp', icon: MessageCircle, activeClass: 'bg-emerald-500 text-white' },
  { value: 'email', label: 'E-mail', icon: Mail, activeClass: 'bg-[var(--brand-primary)] text-white' },
]
const progressSteps = [
  { id: 'request', label: 'Seu cadastro' },
  { id: 'code', label: 'Código' },
  { id: 'password', label: 'Nova senha' },
]
const currentStepIndex = computed(() => progressSteps.findIndex((item) => item.id === step.value))
const stepIcon = computed(() => ({ request: KeyRound, code: ShieldCheck, password: KeyRound, done: CheckCircle2 })[step.value])
const currentIdentifierType = computed(() => identifierTypes.find((item) => item.value === form.tipo))
// Telefone e CPF/CNPJ sao enviados so com digitos (como no cadastro); email vai como digitado.
const identificadorEnvio = computed(() => (form.tipo === 'email' ? form.identificador.trim() : onlyDigits(form.identificador)))

function applyIdentifierMask() {
  if (form.tipo === 'telefone') {
    form.identificador = formatPhone(form.identificador)
  } else if (form.tipo === 'cpf') {
    form.identificador = formatCpfCnpj(form.identificador)
  }
}

function changeIdentifierType(tipo) {
  form.tipo = tipo
  form.identificador = ''
}

const stepCopy = {
  request: {
    title: 'Recuperar senha',
    description: 'Informe seu cadastro e escolha como quer receber o código.',
    button: 'Enviar código',
  },
  code: {
    title: 'Digite o código',
    description: 'Enviamos um código de 6 dígitos para você.',
    button: 'Confirmar código',
  },
  password: {
    title: 'Criar nova senha',
    description: 'Agora crie uma nova senha para acessar sua conta.',
    button: 'Salvar nova senha',
  },
  done: {
    title: 'Senha alterada',
    description: 'Pronto! Agora é só entrar com a nova senha.',
    button: '',
  },
}

async function submitForgotPassword() {
  loading.value = true
  message.value = ''
  error.value = ''

  try {
    const response = await forgotCustomerPassword({
      clientUid: tenantState.clientUid,
      identificador: identificadorEnvio.value,
      canal: form.canal,
    })
    if (response.email_enviado || response.whatsapp_enviado) {
      step.value = 'code'
      if (response.email_enviado && response.whatsapp_enviado) {
        message.value = 'Enviamos o código para o seu e-mail e WhatsApp cadastrados.'
      } else if (response.whatsapp_enviado) {
        message.value = 'Enviamos o código para o seu WhatsApp cadastrado.'
      } else {
        message.value = 'Enviamos o código para o seu e-mail cadastrado.'
      }
    } else {
      error.value = form.canal === 'whatsapp'
        ? 'Não foi possível enviar o código por WhatsApp. Verifique se o cadastro tem telefone ou escolha receber por e-mail.'
        : 'Não foi possível enviar o código por e-mail. Verifique se o cadastro tem e-mail ou escolha receber por WhatsApp.'
    }
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

async function submitCode() {
  loading.value = true
  message.value = ''
  error.value = ''

  try {
    await verifyCustomerPasswordCode({
      clientUid: tenantState.clientUid,
      identificador: identificadorEnvio.value,
      codigo: form.codigo,
    })
    step.value = 'password'
    message.value = ''
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

async function submitResetPassword() {
  if (form.nova_senha !== form.confirmar_senha) {
    error.value = 'As senhas informadas não são iguais.'
    return
  }

  loading.value = true
  message.value = ''
  error.value = ''

  try {
    const response = await resetCustomerPassword({
      client_uid: tenantState.clientUid,
      ...buildCustomerIdentifierPayload(identificadorEnvio.value),
      codigo: form.codigo,
      nova_senha: form.nova_senha,
    })
    message.value = response.mensagem || 'Senha redefinida com sucesso.'
    form.codigo = ''
    form.nova_senha = ''
    form.confirmar_senha = ''
    step.value = 'done'
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

function requestAnotherCode() {
  step.value = 'request'
  form.codigo = ''
  form.nova_senha = ''
  form.confirmar_senha = ''
  message.value = ''
  error.value = ''
}

function handleSubmit() {
  if (step.value === 'request') {
    return submitForgotPassword()
  }
  if (step.value === 'code') {
    return submitCode()
  }
  if (step.value === 'password') {
    return submitResetPassword()
  }

  return null
}
</script>

<template>
  <main class="relative min-h-[calc(100svh-4rem)] overflow-hidden bg-slate-50 px-4 py-12 sm:py-16">
    <div class="pointer-events-none absolute inset-x-0 top-0 h-72 bg-[var(--brand-secondary)]"></div>
    <div class="pointer-events-none absolute -right-24 -top-24 size-96 rounded-full bg-[var(--brand-primary)] opacity-20 blur-3xl"></div>

    <div class="relative mx-auto max-w-lg">
      <RouterLink class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-white/70 transition hover:text-white" to="/login">
        <ArrowLeft class="size-4" />
        Voltar para o login
      </RouterLink>

      <form class="mt-5 rounded-3xl bg-white p-6 shadow-[0_20px_60px_-15px_rgba(8,20,34,.35)] ring-1 ring-black/5 sm:p-8" @submit.prevent="handleSubmit">
        <!-- Etapas -->
        <ol v-if="step !== 'done'" class="mb-7 flex items-center gap-2" aria-label="Etapas">
          <li v-for="(item, index) in progressSteps" :key="item.id" class="flex flex-1 items-center gap-2">
            <span
              class="grid size-8 shrink-0 place-items-center rounded-full text-xs font-extrabold transition"
              :class="index < currentStepIndex ? 'bg-emerald-500 text-white' : index === currentStepIndex ? 'bg-[var(--brand-primary)] text-white shadow-lg' : 'bg-slate-100 text-slate-400'"
            >
              <Check v-if="index < currentStepIndex" class="size-4" />
              <template v-else>{{ index + 1 }}</template>
            </span>
            <span class="hidden text-xs font-bold sm:inline" :class="index === currentStepIndex ? 'text-slate-900' : 'text-slate-400'">{{ item.label }}</span>
            <span v-if="index < progressSteps.length - 1" class="h-px flex-1 bg-slate-200"></span>
          </li>
        </ol>

        <div class="flex items-start gap-4">
          <span class="grid size-12 shrink-0 place-items-center rounded-2xl" :class="step === 'done' ? 'bg-emerald-50 text-emerald-600' : 'bg-slate-100 text-slate-700'">
            <component :is="stepIcon" class="size-6" />
          </span>
          <div>
            <h1 class="text-2xl font-extrabold tracking-tight text-slate-900">{{ stepCopy[step].title }}</h1>
            <p class="mt-1 text-sm font-semibold text-slate-500">{{ stepCopy[step].description }}</p>
          </div>
        </div>

        <!-- 1. Pedir código -->
        <template v-if="step === 'request'">
          <div class="mt-6">
            <p class="text-xs font-bold text-slate-500">Como você se cadastrou?</p>
            <div class="mt-2 grid grid-cols-3 rounded-xl bg-slate-100 p-1">
              <button
                v-for="item in identifierTypes"
                :key="item.value"
                type="button"
                class="h-10 rounded-lg text-xs font-bold transition"
                :class="form.tipo === item.value ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
                @click="changeIdentifierType(item.value)"
              >
                {{ item.label }}
              </button>
            </div>
          </div>

          <label class="mt-4 grid gap-1.5">
            <span class="text-xs font-bold text-slate-500">{{ currentIdentifierType.label }} cadastrado</span>
            <input
              v-model="form.identificador"
              required
              :type="currentIdentifierType.type"
              :inputmode="currentIdentifierType.inputmode"
              class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]"
              :placeholder="currentIdentifierType.placeholder"
              @input="applyIdentifierMask"
            />
          </label>

          <fieldset class="mt-5">
            <legend class="text-xs font-bold text-slate-500">Receber o código por</legend>
            <div class="mt-2 grid grid-cols-2 gap-3">
              <label
                v-for="option in channelOptions"
                :key="option.value"
                class="flex cursor-pointer items-center gap-3 rounded-2xl p-3.5 ring-1 transition"
                :class="form.canal === option.value ? 'bg-white ring-2 ring-[var(--brand-primary)]' : 'bg-slate-50 ring-slate-200 hover:ring-slate-300'"
              >
                <input v-model="form.canal" class="sr-only" type="radio" name="canal" :value="option.value" />
                <span class="grid size-9 place-items-center rounded-xl" :class="form.canal === option.value ? option.activeClass : 'bg-white text-slate-400 ring-1 ring-slate-200'">
                  <component :is="option.icon" class="size-4" />
                </span>
                <span class="text-sm font-extrabold text-slate-900">{{ option.label }}</span>
              </label>
            </div>
          </fieldset>
        </template>

        <!-- 2. Código -->
        <label v-if="step === 'code'" class="mt-6 grid gap-1.5">
          <span class="text-xs font-bold text-slate-500">Código de 6 dígitos</span>
          <input
            v-model="form.codigo"
            required
            class="h-16 rounded-2xl bg-slate-50 px-4 text-center text-3xl font-extrabold tracking-[0.5em] text-slate-900 outline-none ring-1 ring-slate-200 transition placeholder:text-slate-300 focus:ring-2 focus:ring-[var(--brand-primary)]"
            inputmode="numeric"
            autocomplete="one-time-code"
            maxlength="6"
            placeholder="000000"
            @input="form.codigo = form.codigo.replace(/\D/g, '')"
          />
        </label>

        <!-- 3. Nova senha -->
        <div v-if="step === 'password'" class="mt-6 grid gap-3">
          <label class="grid gap-1.5">
            <span class="text-xs font-bold text-slate-500">Nova senha</span>
            <input v-model="form.nova_senha" required type="password" minlength="6" autocomplete="new-password" placeholder="Mínimo de 6 caracteres" class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" />
          </label>
          <label class="grid gap-1.5">
            <span class="text-xs font-bold text-slate-500">Confirmar nova senha</span>
            <input v-model="form.confirmar_senha" required type="password" minlength="6" autocomplete="new-password" placeholder="Repita a senha" class="h-12 rounded-xl bg-slate-50 px-4 text-sm font-semibold text-slate-900 outline-none ring-1 transition focus:ring-2 focus:ring-[var(--brand-primary)]" :class="form.confirmar_senha && form.confirmar_senha !== form.nova_senha ? 'ring-rose-300' : 'ring-slate-200'" />
            <span v-if="form.confirmar_senha && form.confirmar_senha !== form.nova_senha" class="text-xs font-semibold text-rose-600">As senhas ainda não são iguais.</span>
          </label>
        </div>

        <p v-if="message" class="mt-5 rounded-xl bg-emerald-50 p-3 text-sm font-bold text-emerald-700 ring-1 ring-emerald-200">{{ message }}</p>
        <p v-if="error" class="mt-5 rounded-xl bg-rose-50 p-3 text-sm font-bold text-rose-700 ring-1 ring-rose-200">{{ error }}</p>

        <button
          v-if="step !== 'done'"
          class="mt-6 h-12 w-full rounded-xl bg-[var(--brand-primary)] text-sm font-extrabold text-white shadow-lg shadow-black/10 transition hover:brightness-95 disabled:opacity-50"
          :disabled="loading"
        >
          {{ loading ? 'Aguarde...' : stepCopy[step].button }}
        </button>

        <RouterLink
          v-else
          class="mt-6 flex h-12 w-full items-center justify-center rounded-xl bg-[var(--brand-primary)] text-sm font-extrabold text-white shadow-lg shadow-black/10 transition hover:brightness-95"
          to="/login"
        >
          Entrar com a nova senha
        </RouterLink>

        <div v-if="step === 'code' || step === 'password'" class="mt-4 text-center">
          <button class="text-sm font-bold text-slate-500 transition hover:text-slate-900" type="button" @click="requestAnotherCode">
            Não recebeu? Enviar outro código
          </button>
        </div>
      </form>

      <p class="mt-6 text-center text-xs font-semibold text-slate-400">
        Precisa de ajuda? Fale com o atendimento de {{ tenantState.client.site_titulo || tenantState.client.name || 'nossa equipe' }}.
      </p>
    </div>
  </main>
</template>
