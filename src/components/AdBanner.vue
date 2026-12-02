<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { ChevronLeft, ChevronRight } from '@lucide/vue'
import { listPublicidades, registerPublicidadeClick } from '../services/customerApi'
import { tenantState } from '../stores/tenantStore'

const props = defineProps({
  // TOPO ou MEIO
  posicao: {
    type: String,
    required: true,
  },
  // full: ponta a ponta da tela | contained: dentro da largura do conteúdo
  variant: {
    type: String,
    default: 'full',
  },
  intervalo: {
    type: Number,
    default: 6000,
  },
})

const emit = defineEmits(['loaded'])

const anuncios = ref([])
const atual = ref(0)
let timer = null
let toqueInicioX = null

const temVarios = computed(() => anuncios.value.length > 1)

async function carregar() {
  if (!tenantState.clientUid) {
    anuncios.value = []
    emit('loaded', 0)
    return
  }

  try {
    const response = await listPublicidades({ client_uid: tenantState.clientUid, posicao: props.posicao })
    anuncios.value = Array.isArray(response?.publicidades) ? response.publicidades : []
  } catch {
    anuncios.value = []
  }

  atual.value = 0
  emit('loaded', anuncios.value.length)
  iniciarAutoplay()
}

function ir(indice) {
  const total = anuncios.value.length
  if (!total) return
  atual.value = (indice + total) % total
}

function proximo() {
  ir(atual.value + 1)
}

function anterior() {
  ir(atual.value - 1)
}

function iniciarAutoplay() {
  pararAutoplay()
  if (temVarios.value && !window.matchMedia?.('(prefers-reduced-motion: reduce)').matches) {
    timer = window.setInterval(proximo, props.intervalo)
  }
}

function pararAutoplay() {
  if (timer) {
    window.clearInterval(timer)
    timer = null
  }
}

function clicar(anuncio) {
  registerPublicidadeClick(anuncio.id)
}

function onTouchStart(event) {
  toqueInicioX = event.touches[0]?.clientX ?? null
  pararAutoplay()
}

function onTouchEnd(event) {
  if (toqueInicioX !== null) {
    const delta = (event.changedTouches[0]?.clientX ?? toqueInicioX) - toqueInicioX
    if (Math.abs(delta) > 40) {
      delta < 0 ? proximo() : anterior()
    }
  }
  toqueInicioX = null
  iniciarAutoplay()
}

watch(() => tenantState.clientUid, carregar)
onMounted(carregar)
onBeforeUnmount(pararAutoplay)
</script>

<template>
  <section
    v-if="anuncios.length"
    class="relative"
    :class="variant === 'contained' ? 'mx-auto max-w-6xl px-4 sm:px-6' : ''"
    aria-roledescription="carrossel"
    aria-label="Publicidade"
    @mouseenter="pararAutoplay"
    @mouseleave="iniciarAutoplay"
  >
    <div
      class="relative overflow-hidden bg-slate-200"
      :class="variant === 'contained' ? 'rounded-2xl shadow-lg' : ''"
      @touchstart.passive="onTouchStart"
      @touchend="onTouchEnd"
    >
      <div class="flex transition-transform duration-700 ease-out" :style="{ transform: `translateX(-${atual * 100}%)` }">
        <div
          v-for="(anuncio, indice) in anuncios"
          :key="anuncio.id"
          class="w-full shrink-0"
          role="group"
          aria-roledescription="slide"
          :aria-label="`${indice + 1} de ${anuncios.length}`"
          :aria-hidden="indice !== atual"
        >
          <component
            :is="anuncio.link ? 'a' : 'div'"
            :href="anuncio.link || undefined"
            :target="anuncio.link && anuncio.abrir_em_nova_aba ? '_blank' : undefined"
            :rel="anuncio.link ? 'noopener sponsored' : undefined"
            :tabindex="indice === atual ? 0 : -1"
            class="block"
            @click="anuncio.link && clicar(anuncio)"
          >
            <picture>
              <source v-if="anuncio.imagem_mobile" media="(max-width: 767px)" :srcset="anuncio.imagem_mobile" />
              <img
                class="block h-auto w-full"
                :src="anuncio.imagem_desktop"
                :alt="anuncio.titulo"
                :loading="indice === 0 ? 'eager' : 'lazy'"
              />
            </picture>
          </component>
        </div>
      </div>

      <span class="pointer-events-none absolute right-3 top-3 rounded-full bg-black/40 px-2.5 py-1 text-[10px] font-bold uppercase tracking-wider text-white">
        Publicidade
      </span>

      <template v-if="temVarios">
        <button
          type="button"
          class="absolute left-3 top-1/2 grid size-10 -translate-y-1/2 place-items-center rounded-full bg-black/30 text-white backdrop-blur transition hover:bg-black/50"
          aria-label="Anúncio anterior"
          @click="anterior"
        >
          <ChevronLeft class="size-5" />
        </button>
        <button
          type="button"
          class="absolute right-3 top-1/2 grid size-10 -translate-y-1/2 place-items-center rounded-full bg-black/30 text-white backdrop-blur transition hover:bg-black/50"
          aria-label="Próximo anúncio"
          @click="proximo"
        >
          <ChevronRight class="size-5" />
        </button>
        <div class="absolute left-1/2 flex -translate-x-1/2 gap-1.5" :class="variant === 'full' ? 'bottom-20 sm:bottom-24' : 'bottom-3'">
          <button
            v-for="(anuncio, indice) in anuncios"
            :key="`dot-${anuncio.id}`"
            type="button"
            class="h-1.5 rounded-full transition-all"
            :class="indice === atual ? 'w-8 bg-white' : 'w-1.5 bg-white/60'"
            :aria-label="`Ir para o anúncio ${indice + 1}`"
            :aria-current="indice === atual"
            @click="ir(indice)"
          ></button>
        </div>
      </template>
    </div>
  </section>
</template>
