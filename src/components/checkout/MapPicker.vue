<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import type { Map as LeafletMap, Marker } from 'leaflet'
import { checkoutCopy } from '@/config/checkout'

// Sin coordenadas se abre en el norte de Guayaquil, que es la zona de reparto.
const CITY: [number, number] = [-2.145, -79.895]

const props = defineProps<{ lat?: number; lng?: number }>()
const emit = defineEmits<{ move: [lat: number, lng: number] }>()
const copy = checkoutCopy.checkout.map
const el = ref<HTMLDivElement>()
let map: LeafletMap | undefined
let pin: Marker | undefined
let resize: ResizeObserver | undefined

const round = (n: number) => Number(n.toFixed(6))

onMounted(async () => {
  // Leaflet se baja solo cuando alguien abre el mapa.
  const [L] = await Promise.all([import('leaflet'), import('leaflet/dist/leaflet.css')])
  if (!el.value) return
  const has = props.lat != null && props.lng != null
  map = L.map(el.value, { scrollWheelZoom: false }).setView(has ? [props.lat!, props.lng!] : CITY, has ? 17 : 13)
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    maxZoom: 19,
    attribution: '&copy; OpenStreetMap',
  }).addTo(map)

  // Pin con el icono de Font Awesome: el de Leaflet necesita imágenes que Vite no copia.
  const icon = L.divIcon({
    className: 'map-pin',
    html: '<i class="fa-solid fa-location-dot"></i>',
    iconSize: [36, 44],
    iconAnchor: [18, 42],
  })
  const place = (lat: number, lng: number) => {
    if (pin) pin.setLatLng([lat, lng])
    else {
      pin = L.marker([lat, lng], { icon, draggable: true, autoPan: true }).addTo(map!)
      pin.on('dragend', () => {
        const p = pin!.getLatLng()
        emit('move', round(p.lat), round(p.lng))
      })
    }
  }
  if (has) place(props.lat!, props.lng!)

  // Tocar el mapa pone (o mueve) el pin ahí.
  map.on('click', (e) => {
    place(e.latlng.lat, e.latlng.lng)
    emit('move', round(e.latlng.lat), round(e.latlng.lng))
  })

  // Si el contenedor cambia de tamaño (animaciones, rotar el celular) Leaflet deja huecos grises.
  resize = new ResizeObserver(() => map?.invalidateSize())
  resize.observe(el.value)

  // "Usar mi ubicación" con el mapa abierto: pin y vista van al nuevo punto.
  watch(
    () => [props.lat, props.lng],
    ([lat, lng]) => {
      if (!map || lat == null || lng == null) return
      const p = pin?.getLatLng()
      if (p && Math.abs(p.lat - lat) < 1e-5 && Math.abs(p.lng - lng) < 1e-5) return
      place(lat, lng)
      map.setView([lat, lng], Math.max(map.getZoom(), 17))
    },
  )
})

onBeforeUnmount(() => {
  resize?.disconnect()
  map?.remove()
})
</script>

<template>
  <div class="map">
    <div ref="el" class="map__canvas" role="application" :aria-label="copy.label"></div>
    <p class="map__hint">
      <i class="fa-solid fa-hand-pointer" aria-hidden="true"></i> {{ copy.hint }}
    </p>
  </div>
</template>

<style scoped lang="scss">
.map {
  border-radius: $radius-sm;
  overflow: hidden;
  border: 2px solid $sand;

  &__canvas {
    height: 300px;
    z-index: 0;
    cursor: crosshair;
  }

  &__hint {
    @include flex(row, center, flex-start, 0.5rem);
    padding: 0.6rem 0.8rem;
    background: $sand;
    font-size: $text-xs;
    color: $ink-soft;
  }

  // El pin lo crea Leaflet fuera del alcance de scoped.
  :deep(.map-pin) {
    font-size: 2.6rem;
    line-height: 1;
    color: $coral-deep;
    text-align: center;
    cursor: grab;
    filter: drop-shadow(0 2px 2px rgba(0, 0, 0, 0.35));
  }
}
</style>
