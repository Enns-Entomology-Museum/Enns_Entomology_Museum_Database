<template>
  <div
    ref="el"
    class="eem-map"
    :style="{ height }"
    role="region"
    :aria-label="label"
  />
</template>

<script setup>
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'

const emit = defineEmits(['pick'])

const props = defineProps({
  // [{ lat, lng, title, html, id?, color?, radius? }] — points with an id emit "pick" when clicked
  points: { type: Array, default: () => [] },
  height: { type: String, default: '420px' },
  label: { type: String, default: 'Map of collecting localities' },
  zoom: { type: Number, default: 4 },
  // zoom used when there is a single point
  pointZoom: { type: Number, default: 8 },
  // a fixed, non-interactive map (e.g. a small locator inset)
  still: { type: Boolean, default: false },
  // zoom with the mouse wheel
  wheel: { type: Boolean, default: false },
  // show the Map / Terrain / Satellite switch
  layers: { type: Boolean, default: false }
})

const el = ref(null)
let L = null
let map = null
let layer = null

function draw() {
  if (!map || !L) return
  if (layer) layer.remove()
  layer = L.layerGroup()
  const bounds = []
  props.points.forEach((p) => {
    if (!Number.isFinite(p.lat) || !Number.isFinite(p.lng)) return
    const m = L.circleMarker([p.lat, p.lng], {
      radius: p.radius || 6,
      color: p.color ? '#fff' : '#000',
      weight: p.color ? 2 : 1.5,
      fillColor: p.color || '#FDB719',
      fillOpacity: 0.95
    })
    if (p.html) m.bindPopup(p.html)
    if (p.title) m.bindTooltip(p.title, { direction: 'top', offset: [0, -6] })
    if (p.id != null) m.on('click', () => emit('pick', p.id))
    m.addTo(layer)
    bounds.push([p.lat, p.lng])
  })
  layer.addTo(map)
  if (bounds.length > 1) map.fitBounds(bounds, { padding: [30, 30], maxZoom: 8 })
  else if (bounds.length === 1) map.setView(bounds[0], props.pointZoom)
}

onMounted(async () => {
  const mod = await import('leaflet')
  await import('leaflet/dist/leaflet.css')
  L = mod.default || mod
  const still = props.still
    ? { dragging: false, zoomControl: false, attributionControl: false, doubleClickZoom: false, boxZoom: false, keyboard: false, touchZoom: false }
    : { zoomControl: true }
  map = L.map(el.value, { scrollWheelZoom: props.wheel && !props.still, ...still }).setView([38.6, -92.4], props.zoom)
  const esri = (svc) => `https://server.arcgisonline.com/ArcGIS/rest/services/${svc}/MapServer/tile/{z}/{y}/{x}`
  const base = L.tileLayer(esri('Canvas/World_Light_Gray_Base'), {
    attribution: 'Tiles &copy; Esri — Esri, DeLorme, NAVTEQ',
    maxZoom: 16
  }).addTo(map)
  if (props.layers && !props.still) {
    const terrain = L.tileLayer('https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png', {
      attribution: 'Map data &copy; OpenStreetMap contributors, SRTM | Style &copy; OpenTopoMap (CC-BY-SA)',
      subdomains: 'abc',
      maxZoom: 17
    })
    const satellite = L.layerGroup([
      L.tileLayer(esri('World_Imagery'), {
        attribution: 'Imagery &copy; Esri, Maxar, Earthstar Geographics',
        maxZoom: 18
      }),
      L.tileLayer(esri('Reference/World_Boundaries_and_Places'), { maxZoom: 18 })
    ])
    L.control.layers({ Map: base, 'Terrain (elevation)': terrain, Satellite: satellite }, null, { position: 'topright' }).addTo(map)
  }
  draw()
})

watch(() => props.points, draw, { deep: false })

onBeforeUnmount(() => {
  if (map) map.remove()
})
</script>

<style scoped>
.eem-map {
  width: 100%;
  border-radius: 4px;
  overflow: hidden;
  z-index: 0;
  background: var(--eem-paper-2);
}
</style>
