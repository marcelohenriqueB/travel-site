<script setup>
import { computed, reactive, ref } from 'vue'
import { RouterLink } from 'vue-router'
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
  { value: 'email', label: 'Email', placeholder: 'seu@email.com', inputmode: 'email', type: 'email' },
]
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
    description: 'Informe seu cadastro e escolha como quer receber o codigo de recuperacao.',
    button: 'Enviar codigo',
  },
  code: {
    title: 'Confirmar codigo',
    description: 'Digite o codigo de 6 digitos enviado por email e/ou WhatsApp.',
    button: 'Confirmar codigo',
  },
  password: {
    title: 'Criar nova senha',
    description: 'Agora crie uma nova senha para acessar sua conta.',
    button: 'Salvar nova senha',
  },
  done: {
    title: 'Senha alterada',
    description: 'Sua senha foi redefinida com sucesso.',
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
        message.value = 'Enviamos um codigo de 6 digitos para o seu email e WhatsApp cadastrados.'
      } else if (response.whatsapp_enviado) {
        message.value = 'Enviamos um codigo de 6 digitos para o seu WhatsApp cadastrado.'
      } else {
        message.value = 'Enviamos um codigo de 6 digitos para o email cadastrado.'
      }
    } else {
      error.value = form.canal === 'whatsapp'
        ? 'Nao foi possivel enviar o codigo por WhatsApp. Verifique se o cadastro possui telefone ou escolha receber por email.'
        : 'Nao foi possivel enviar o codigo por email. Verifique se o cadastro possui email ou escolha receber por WhatsApp.'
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
    message.value = 'Codigo confirmado. Crie sua nova senha.'
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

async function submitResetPassword() {
  if (form.nova_senha !== form.confirmar_senha) {
    error.value = 'As senhas informadas nao conferem.'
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
  <main class="min-h-[calc(100svh-4rem)] bg-slate-50 px-4 py-16">
    <form
      class="mx-auto max-w-xl rounded-lg bg-white p-6 shadow-xl sm:p-8"
      @submit.prevent="handleSubmit"
    >
      <h1 class="text-2xl font-black text-sky-950">{{ stepCopy[step].title }}</h1>
      <p class="mt-2 text-sm font-semibold text-slate-500">{{ stepCopy[step].description }}</p>

      <div v-if="step === 'request'" class="mt-6 grid gap-3">
        <div class="grid grid-cols-3 gap-2">
          <button
            v-for="item in identifierTypes"
            :key="item.value"
            type="button"
            class="h-10 rounded border text-xs font-black"
            :class="form.tipo === item.value ? 'border-[var(--brand-primary)] bg-sky-50 text-sky-950' : 'border-slate-300 text-slate-500'"
            @click="changeIdentifierType(item.value)"
          >
            {{ item.label }}
          </button>
        </div>
        <label class="grid gap-1 text-sm font-bold text-slate-600">
          {{ currentIdentifierType.label }} cadastrado
          <input
            v-model="form.identificador"
            required
            :type="currentIdentifierType.type"
            :inputmode="currentIdentifierType.inputmode"
            class="h-12 rounded border border-slate-300 px-3 outline-sky-500"
            :placeholder="currentIdentifierType.placeholder"
            @input="applyIdentifierMask"
          />
        </label>
      </div>

      <fieldset v-if="step === 'request'" class="mt-4 grid gap-2">
        <legend class="text-sm font-bold text-slate-600">Receber codigo por</legend>
        <div class="grid grid-cols-2 gap-3">
          <label
            v-for="option in [{ value: 'whatsapp', label: 'WhatsApp' }, { value: 'email', label: 'Email' }]"
            :key="option.value"
            class="flex h-12 cursor-pointer items-center justify-center rounded border text-sm font-black"
            :class="form.canal === option.value ? 'border-[var(--brand-primary)] bg-sky-50 text-sky-950' : 'border-slate-300 text-slate-500'"
          >
            <input v-model="form.canal" class="sr-only" type="radio" name="canal" :value="option.value" />
            {{ option.label }}
          </label>
        </div>
      </fieldset>

      <div v-if="step === 'code'" class="mt-6 grid gap-4">
        <label class="grid gap-1 text-sm font-bold text-slate-600">
          Codigo recebido
          <input
            v-model="form.codigo"
            required
            class="h-12 rounded border border-slate-300 px-3 text-center text-lg font-black tracking-[0.35em] outline-sky-500"
            inputmode="numeric"
            maxlength="6"
            placeholder="000000"
          />
        </label>
      </div>

      <div v-if="step === 'password'" class="mt-6 grid gap-4">
        <label class="grid gap-1 text-sm font-bold text-slate-600">
          Nova senha
          <input v-model="form.nova_senha" required type="password" minlength="6" class="h-12 rounded border border-slate-300 px-3 outline-sky-500" />
        </label>

        <label class="grid gap-1 text-sm font-bold text-slate-600">
          Confirmar nova senha
          <input v-model="form.confirmar_senha" required type="password" minlength="6" class="h-12 rounded border border-slate-300 px-3 outline-sky-500" />
        </label>
      </div>

      <p v-if="message" class="mt-4 rounded bg-emerald-50 p-3 text-sm font-bold text-emerald-700">{{ message }}</p>
      <p v-if="error" class="mt-4 rounded bg-red-50 p-3 text-sm font-bold text-red-700">{{ error }}</p>

      <button v-if="step !== 'done'" class="mt-6 h-12 w-full rounded bg-[var(--brand-primary)] text-sm font-black uppercase text-white disabled:bg-slate-300" :disabled="loading">
        {{ loading ? 'Aguarde...' : stepCopy[step].button }}
      </button>

      <button v-if="step !== 'request' && step !== 'done'" class="mt-4 mr-4 inline-flex text-sm font-bold text-sky-600" type="button" @click="requestAnotherCode">
        Enviar outro codigo
      </button>
      <RouterLink class="mt-4 inline-flex text-sm font-bold text-sky-600" to="/login">Voltar para o login</RouterLink>
    </form>
  </main>
</template>
