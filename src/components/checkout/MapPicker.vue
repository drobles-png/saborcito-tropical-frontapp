<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import type { Map as LeafletMap } from 'leaflet'
import { checkoutCopy } from '@/config/checkout'

// Sin coordenadas se abre en el norte de Guayaquil, que es la zona de reparto.
const CITY: [number, number] = [-2.145, -79.895]

const props = defineProps<{ lat?: number; lng?: number }>()
const emit = defineEmits<{ move: [lat: number, lng: number] }>()
const copy = checkoutCopy.checkout.map
const el = ref<HTMLDivElement>()
let map: LeafletMap | undefined

onMounted(async () => {
  // Leaflet se baja solo cuando alguien abre el mapa.
  const [L] = await Promise.all([import('leaflet'), import('leaflet/dist/leaflet.css')])
  if (!el.value) return
  const has = props.lat != null && props.lng != null
  map = L.map(el.value, { zoomControl: true, attributionControl: true }).setView(
    has ? [props.lat!, props.lng!] : CITY,
    has ? 17 : 13,
  )
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    maxZoom: 19,
    attribution: '&copy; OpenStreetMap',
  }).addTo(map)
  // Se escucha después del setView inicial: abrir el mapa no cuenta como elegir un punto.
  map.on('moveend', () => {
    const c = map!.getCenter()
    emit('move', Number(c.lat.toFixed(6)), Number(c.lng.toFixed(6)))
  })
})

// "Usar mi ubicación" con el mapa abierto: se centra en el nuevo punto.
watch(
  () => [props.lat, props.lng],
  ([lat, lng]) => {
    if (!map || lat == null || lng == null) return
    const c = map.getCenter()
    if (Math.abs(c.lat - lat) > 1e-5 || Math.abs(c.lng - lng) > 1e-5) map.setView([lat, lng], Math.max(map.getZoom(), 17))
  },
)

onBeforeUnmount(() => map?.remove())
</script>

<template>
  <div class="map">
    <div ref="el" class="map__canvas" role="application" :aria-label="copy.label"></div>
    <i class="map__pin fa-solid fa-location-dot" aria-hidden="true"></i>
    <p class="map__hint">{{ copy.hint }}</p>
  </div>
</template>

<style scoped lang="scss">
.map {
  position: relative;
  border-radius: $radius-sm;
  overflow: hidden;
  border: 2px solid $sand;

  &__canvas {
    height: 260px;
    z-index: 0;
  }

  // Pin fijo en el centro: se mueve el mapa, no el pin (más fácil con el dedo).
  &__pin {
    position: absolute;
    left: 50%;
    top: 130px;
    transform: translate(-50%, -100%);
    font-size: 2.2rem;
    color: $coral-deep;
    pointer-events: none;
    z-index: 500;
    filter: drop-shadow(0 2px 2px rgba(0, 0, 0, 0.3));
  }

  &__hint {
    padding: 0.55rem 0.8rem;
    background: $sand;
    font-size: $text-xs;
    color: $ink-soft;
  }
}
</style>
