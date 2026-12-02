<script setup>
import { onMounted, reactive, ref } from 'vue'
import { useRouter } from 'vue-router'
import { Home, Mail, MapPin, Phone, Save } from '@lucide/vue'
import PageHero from '../components/PageHero.vue'
import { getCustomerProfile, updateCustomerProfile } from '../services/customerApi'
import { authState, updateStoredCustomer } from '../stores/authStore'

const router = useRouter()
const loading = ref(false)
const saving = ref(false)
const error = ref('')
const message = ref('')

const form = reactive({
  nome: '',
  email: '',
  cpf_cnpj: '',
  telefone: '',
  postal_code: '',
  address: '',
  address_number: '',
  address_complement: '',
  neighborhood: '',
  city: '',
  state: '',
})

onMounted(async () => {
  if (!authState.access) {
    await router.replace({ name: 'login', query: { redirect: '/meu-perfil' } })
    return
  }

  await loadProfile()
})

function onlyDigits(value) {
  return String(value || '').replace(/\D/g, '')
}

function formatPhone(value) {
  const digits = onlyDigits(value).slice(0, 11)
  if (digits.length <= 10) {
    return digits.replace(/(\d{2})(\d{4})(\d{0,4})/, (_, ddd, first, second) => `(${ddd}) ${first}${second ? `-${second}` : ''}`).trim()
  }
  return digits.replace(/(\d{2})(\d{5})(\d{0,4})/, (_, ddd, first, second) => `(${ddd}) ${first}${second ? `-${second}` : ''}`).trim()
}

function formatCep(value) {
  return onlyDigits(value).slice(0, 8).replace(/^(\d{5})(\d)/, '$1-$2')
}

function fillForm(customer = {}) {
  form.nome = customer.nome || ''
  form.email = customer.email || ''
  form.cpf_cnpj = customer.cpf_cnpj || ''
  form.telefone = formatPhone(customer.telefone || '')
  form.postal_code = formatCep(customer.postal_code || '')
  form.address = customer.address || ''
  form.address_number = customer.address_number || ''
  form.address_complement = customer.address_complement || ''
  form.neighborhood = customer.neighborhood || ''
  form.city = customer.city || ''
  form.state = String(customer.state || '').toUpperCase().slice(0, 2)
}

async function loadProfile() {
  loading.value = true
  error.value = ''

  try {
    const response = await getCustomerProfile(authState.access)
    const customer = response?.customer || authState.customer || {}
    fillForm(customer)
    updateStoredCustomer(customer)
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

async function submitProfile() {
  saving.value = true
  error.value = ''
  message.value = ''

  try {
    const response = await updateCustomerProfile(
      {
        telefone: onlyDigits(form.telefone),
        postal_code: onlyDigits(form.postal_code),
        address: form.address.trim(),
        address_number: onlyDigits(form.address_number),
        address_complement: form.address_complement.trim(),
        neighborhood: form.neighborhood.trim(),
        city: form.city.trim(),
        state: form.state.trim().toUpperCase().slice(0, 2),
      },
      authState.access,
    )
    updateStoredCustomer(response.customer)
    fillForm(response.customer)
    message.value = response.mensagem || 'Perfil atualizado com sucesso.'
  } catch (err) {
    error.value = err.message
  } finally {
    saving.value = false
  }
}
</script>

<template>
  <main class="min-h-screen bg-slate-50 pb-16">
    <PageHero width="max-w-4xl" eyebrow="Área do cliente" title="Meu perfil" subtitle="Mantenha telefone e endereço atualizados para reservar mais rápido." />

    <section class="relative z-10 mx-auto -mt-16 max-w-4xl px-4 sm:px-6">
      <div v-if="loading" class="grid gap-4">
        <div v-for="item in 3" :key="item" class="h-32 animate-pulse rounded-2xl bg-white shadow-sm ring-1 ring-slate-200"></div>
      </div>

      <form v-else class="space-y-5" @submit.prevent="submitProfile">
        <section class="rounded-2xl bg-white p-5 shadow-sm ring-1 ring-slate-200 sm:p-6">
          <div class="flex items-center gap-4">
            <span class="grid size-14 shrink-0 place-items-center rounded-2xl bg-[var(--brand-primary)] text-xl font-extrabold text-white shadow-lg">
              {{ (form.nome || '?').charAt(0).toUpperCase() }}
            </span>
            <div class="min-w-0">
              <p class="truncate text-lg font-extrabold text-slate-900">{{ form.nome || 'Cliente' }}</p>
              <p class="truncate text-sm font-semibold text-slate-500">{{ form.email || form.cpf_cnpj }}</p>
            </div>
          </div>

          <div class="mt-6 grid gap-3 sm:grid-cols-2 [&>label]:min-w-0 [&_input]:min-w-0">
            <label class="grid gap-1.5">
              <span class="text-xs font-bold text-slate-500">Nome</span>
              <input v-model="form.nome" readonly class="h-12 cursor-not-allowed rounded-xl bg-slate-100 px-4 text-sm font-semibold text-slate-500 outline-none" />
            </label>
            <label class="grid gap-1.5">
              <span class="text-xs font-bold text-slate-500">CPF/CNPJ</span>
              <input v-model="form.cpf_cnpj" readonly class="h-12 cursor-not-allowed rounded-xl bg-slate-100 px-4 text-sm font-semibold text-slate-500 outline-none" />
            </label>
            <label class="grid gap-1.5">
              <span class="text-xs font-bold text-slate-500">E-mail</span>
              <span class="flex h-12 cursor-not-allowed items-center gap-3 rounded-xl bg-slate-100 px-4 text-slate-500">
                <Mail class="size-4 text-slate-400" />
                <input v-model="form.email" readonly type="email" class="h-full w-0 min-w-0 flex-1 cursor-not-allowed bg-transparent text-sm font-semibold outline-none" />
              </span>
            </label>
            <label class="grid gap-1.5">
              <span class="text-xs font-bold text-slate-500">Telefone</span>
              <span class="flex h-12 items-center gap-3 rounded-xl bg-white px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
                <Phone class="size-4 text-slate-400" />
                <input v-model="form.telefone" class="h-full w-0 min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none" inputmode="tel" placeholder="(92) 99999-9999" @input="form.telefone = formatPhone(form.telefone)" />
              </span>
            </label>
          </div>
          <p class="mt-3 text-xs font-semibold text-slate-400">Para mudar nome, CPF/CNPJ ou e-mail, fale com o atendimento.</p>
        </section>

        <section class="rounded-2xl bg-white p-5 shadow-sm ring-1 ring-slate-200 sm:p-6">
          <h2 class="flex items-center gap-2 text-lg font-extrabold text-slate-900">
            <Home class="size-5 text-[var(--brand-primary)]" />
            Endereço
          </h2>
          <p class="mt-1 text-xs font-semibold text-slate-500">Usado no pagamento com cartão.</p>

          <div class="mt-5 grid gap-3 sm:grid-cols-6 [&>label]:min-w-0 [&_input]:min-w-0">
            <label class="grid gap-1.5 sm:col-span-2">
              <span class="text-xs font-bold text-slate-500">CEP</span>
              <span class="flex h-12 items-center gap-3 rounded-xl bg-white px-4 ring-1 ring-slate-200 transition focus-within:ring-2 focus-within:ring-[var(--brand-primary)]">
                <MapPin class="size-4 text-slate-400" />
                <input v-model="form.postal_code" class="h-full w-0 min-w-0 flex-1 bg-transparent text-sm font-semibold text-slate-900 outline-none" inputmode="numeric" placeholder="00000-000" @input="form.postal_code = formatCep(form.postal_code)" />
              </span>
            </label>
            <label class="grid gap-1.5 sm:col-span-4">
              <span class="text-xs font-bold text-slate-500">Rua / Avenida</span>
              <input v-model="form.address" class="h-12 rounded-xl bg-white px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" placeholder="Nome da rua" />
            </label>
            <label class="grid gap-1.5 sm:col-span-2">
              <span class="text-xs font-bold text-slate-500">Número</span>
              <input v-model="form.address_number" class="h-12 rounded-xl bg-white px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" inputmode="numeric" placeholder="100" @input="form.address_number = onlyDigits(form.address_number)" />
            </label>
            <label class="grid gap-1.5 sm:col-span-4">
              <span class="text-xs font-bold text-slate-500">Complemento</span>
              <input v-model="form.address_complement" class="h-12 rounded-xl bg-white px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" placeholder="Apto, bloco, referência" />
            </label>
            <label class="grid gap-1.5 sm:col-span-2">
              <span class="text-xs font-bold text-slate-500">Bairro</span>
              <input v-model="form.neighborhood" class="h-12 rounded-xl bg-white px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" />
            </label>
            <label class="grid gap-1.5 sm:col-span-3">
              <span class="text-xs font-bold text-slate-500">Cidade</span>
              <input v-model="form.city" class="h-12 rounded-xl bg-white px-4 text-sm font-semibold text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" />
            </label>
            <label class="grid gap-1.5 sm:col-span-1">
              <span class="text-xs font-bold text-slate-500">UF</span>
              <input v-model="form.state" class="h-12 rounded-xl bg-white px-4 text-sm font-semibold uppercase text-slate-900 outline-none ring-1 ring-slate-200 transition focus:ring-2 focus:ring-[var(--brand-primary)]" maxlength="2" placeholder="AM" @input="form.state = form.state.toUpperCase().slice(0, 2)" />
            </label>
          </div>
        </section>

        <p v-if="message" class="rounded-xl bg-emerald-50 p-3 text-sm font-bold text-emerald-700 ring-1 ring-emerald-200">{{ message }}</p>
        <p v-if="error" class="rounded-xl bg-rose-50 p-3 text-sm font-bold text-rose-700 ring-1 ring-rose-200">{{ error }}</p>

        <div class="flex justify-end">
          <button class="inline-flex h-12 items-center gap-2 rounded-xl bg-[var(--brand-primary)] px-7 text-sm font-extrabold text-white shadow-lg shadow-black/10 transition hover:brightness-95 disabled:opacity-50" :disabled="saving">
            <Save class="size-4" />
            {{ saving ? 'Salvando...' : 'Salvar alterações' }}
          </button>
        </div>
      </form>
    </section>
  </main>
</template>
