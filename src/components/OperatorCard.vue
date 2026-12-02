<script setup>
import { computed } from 'vue'
import { Building2 } from '@lucide/vue'
import { resolveTicketOperator } from '../stores/tenantStore'

const props = defineProps({
  compact: {
    type: Boolean,
    default: false,
  },
  ticket: {
    type: Object,
    default: null,
  },
})

// Operador da passagem; vazio quando a passagem e do proprio dono do site
const operador = computed(() => resolveTicketOperator(props.ticket))
const initial = computed(() => (operador.value?.name || '?').charAt(0).toUpperCase())

function formatCnpj(value) {
  const digits = String(value || '').replace(/\D/g, '')
  if (digits.length !== 14) return value || ''
  return digits.replace(/^(\d{2})(\d{3})(\d{3})(\d{4})(\d{2})$/, '$1.$2.$3/$4-$5')
}
</script>

<template>
  <div
    v-if="operador && props.compact"
    class="mt-3 flex items-center gap-2 rounded-lg border border-slate-200 bg-white px-3 py-2"
    :title="`Viagem operada por ${operador.name}`"
  >
    <img v-if="operador.logo" :src="operador.logo" :alt="operador.name" class="size-7 shrink-0 rounded-full object-contain" />
    <span v-else class="grid size-7 shrink-0 place-items-center rounded-full bg-sky-50 text-xs font-black text-sky-950">{{ initial }}</span>
    <span class="min-w-0 text-xs font-bold leading-tight text-slate-500">
      Operado por<br />
      <strong class="block truncate text-sky-950">{{ operador.name }}</strong>
    </span>
  </div>

  <div v-else-if="operador" class="mt-5 rounded-lg border border-slate-200 bg-slate-50 p-4">
    <p class="flex items-center gap-2 text-xs font-bold uppercase text-slate-400">
      <Building2 class="size-4 text-[var(--brand-primary)]" />
      Passagem vendida por
    </p>
    <div class="mt-3 flex items-center gap-3">
      <img v-if="operador.logo" :src="operador.logo" :alt="operador.name" class="size-12 shrink-0 rounded-full bg-white object-contain p-1" />
      <span v-else class="grid size-12 shrink-0 place-items-center rounded-full bg-white text-lg font-black text-sky-950">{{ initial }}</span>
      <div class="min-w-0">
        <p class="truncate text-base font-black text-sky-950">{{ operador.name }}</p>
        <p v-if="operador.cnpj" class="text-xs font-semibold text-slate-500">CNPJ {{ formatCnpj(operador.cnpj) }}</p>
      </div>
    </div>
    <p class="mt-3 text-xs font-semibold text-slate-500">
      Esta viagem e realizada por {{ operador.name }}. A reserva e o embarque seguem as regras dessa empresa.
    </p>
  </div>
</template>
