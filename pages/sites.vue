<template>
  <div class="eem min-h-screen">
    <EemPageHead
      kicker="Locality Image Database"
      title="Collecting sites"
      lede="Numbered field localities from the museum's expeditions, mostly the aquatic-insect sites (L-numbers) of Robert W. Sites, former director of the museum, with photographs of each site, its habitat and the specimens collected there."
    />

    <section class="container mx-auto box-border px-4 py-12">
      <p class="eem-st-lid">
        <b>Looking for the Locality Image Database?</b> The site photographs cited in Robert W. Sites' papers as the
        Locality Image Database of the Enns Entomology Museum are now on this page. Sites keep their L-numbers, so a
        number from a paper (for example L-2067) leads straight to its photos: type it in the search box below.
      </p>

      <!-- Filters -->
      <div class="flex flex-wrap items-center gap-2">
        <input
          v-model="q"
          type="search"
          class="eem-st-input"
          placeholder="Search an L-number, locality, river, habitat…"
          aria-label="Search collecting sites"
        />
        <select
          v-model="country"
          class="eem-st-input"
          aria-label="Country"
        >
          <option value="">All countries</option>
          <option
            v-for="c in countries"
            :key="c.name"
            :value="c.name"
          >
            {{ c.name }} ({{ c.n }})
          </option>
        </select>
        <select
          v-model="order"
          class="eem-st-input"
          aria-label="Insect order"
        >
          <option value="">All taxa</option>
          <option
            v-for="o in orders"
            :key="o.name"
            :value="o.name"
          >
            {{ o.name }} ({{ o.n }})
          </option>
        </select>
        <select
          v-model="decade"
          class="eem-st-input"
          aria-label="Decade"
        >
          <option value="">All years</option>
          <option
            v-for="d in decades"
            :key="d"
            :value="d"
          >
            {{ d }}s
          </option>
        </select>
        <select
          v-model="elev"
          class="eem-st-input"
          aria-label="Elevation"
        >
          <option value="">Any elevation</option>
          <option
            v-for="b in BANDS"
            :key="b.key"
            :value="b.key"
          >
            {{ b.label }}
          </option>
        </select>
        <label class="eem-st-toggle">
          <input
            v-model="photosOnly"
            type="checkbox"
          />
          <span class="eem-st-switch" />
          Only sites with photos
        </label>
      </div>

      <!-- Map -->
      <div class="mt-6 eem-card p-2">
        <EemMap
          :points="points"
          height="440px"
          :zoom="2"
          wheel
          layers
          label="Map of collecting sites"
          @pick="openSite"
        />
        <p class="eem-st-legend">
          <span class="eem-st-dot gold" /> site with photos
          <span class="eem-st-dot dark" /> site without photos
          <span class="ml-2">· click a site to open it (every site is also in the list below)</span>
          <span
            v-if="noCoords"
            class="ml-2"
          >· {{ noCoords }} not mapped (no coordinates yet)</span>
        </p>
      </div>

      <!-- Count + CSV -->
      <div class="mt-8 flex flex-wrap items-baseline gap-3">
        <h2
          class="eem-st-count"
          aria-live="polite"
        >
          <template v-if="loaded">
            {{ filtered.length }} site{{ filtered.length === 1 ? '' : 's' }}
            <span>· {{ filtered.filter((s) => s.photos.length).length }} with photos</span>
          </template>
          <template v-else>Loading sites…</template>
        </h2>
        <span
          v-if="filtered.length"
          class="ml-auto flex flex-wrap gap-2"
        >
          <button
            type="button"
            class="eem-st-csv"
            @click="downloadCsv"
          >
            Download sites (CSV)
          </button>
          <button
            type="button"
            class="eem-st-csv"
            @click="downloadSpecies(filtered, 'enns-collecting-sites-species.csv')"
          >
            Download species (CSV)
          </button>
        </span>
      </div>

      <p
        v-if="loaded && error"
        class="mt-4 eem-muted"
      >
        The site list could not be loaded right now. Please try again later.
      </p>

      <!-- Cards -->
      <ul class="mt-4 grid sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
        <li
          v-for="s in filtered"
          :key="s.id"
        >
          <button
            type="button"
            class="eem-card eem-st-card"
            @click="openSite(s.id)"
          >
            <span
              v-if="s.photos.length"
              class="eem-st-ph"
            >
              <img
                :src="s.photos[0].medium"
                :alt="`Collecting site ${s.code}`"
                loading="lazy"
              />
              <span class="eem-st-pc">{{ s.photos.length }} photo{{ s.photos.length === 1 ? '' : 's' }}</span>
            </span>
            <span
              v-else
              class="eem-st-ph none"
              >No photos yet</span
            >
            <span class="block p-4">
              <span class="flex items-center justify-between gap-2">
                <span class="font-extrabold">{{ s.code }}</span>
                <span
                  v-if="s.country"
                  class="eem-st-badge"
                  >{{ s.country }}</span
                >
              </span>
              <span class="block mt-2 text-sm leading-snug">{{ s.place }}</span>
              <span class="block mt-1 text-xs eem-muted">
                {{ [s.date, s.elevation].filter(Boolean).join(' · ') }}
              </span>
              <span
                v-if="s.habitat"
                class="block mt-1 text-xs italic eem-muted"
                >{{ s.habitat }}</span
              >
              <span
                v-if="s.specimens.length"
                class="block mt-2 text-xs font-semibold"
                >{{ s.specimens.length }} specimen{{ s.specimens.length === 1 ? '' : 's' }} in the database</span
              >
            </span>
          </button>
        </li>
      </ul>
      <p
        v-if="loaded && !error && !filtered.length"
        class="mt-6 eem-muted"
      >
        No site matches these filters.
      </p>
    </section>

    <!-- Site detail -->
    <div
      v-if="site"
      class="eem-st-overlay"
      role="dialog"
      aria-modal="true"
      :aria-label="`Collecting site ${site.code}`"
      @click.self="closeSite"
      @keydown.tab="trapFocus"
    >
      <article
        ref="panel"
        class="eem-st-panel"
      >
        <button
          ref="closeBtn"
          type="button"
          class="eem-st-close"
          aria-label="Close"
          @click="closeSite"
        >
          ×
        </button>
        <p class="eem-kicker">Collecting site</p>
        <h2 class="eem-display text-3xl mt-2">
          {{ site.code }}
          <span
            v-if="site.country"
            class="eem-st-badge align-middle"
            >{{ site.country }}</span
          >
        </h2>
        <p class="mt-2">{{ site.place }}</p>

        <div class="eem-st-tools mt-4">
          <button
            type="button"
            class="eem-st-tool"
            @click="copy(siteText(site), 'All site details')"
          >
            Copy all details
          </button>
          <button
            type="button"
            class="eem-st-tool"
            @click="copy(siteLink(site), 'Link to this site')"
          >
            Copy link
          </button>
          <button
            type="button"
            class="eem-st-tool"
            @click="downloadSite(site, 'csv')"
          >
            Download CSV
          </button>
          <button
            type="button"
            class="eem-st-tool"
            @click="downloadSite(site, 'txt')"
          >
            Download text
          </button>
        </div>
        <p class="mt-2 text-xs eem-muted">Click any value below to copy it.</p>

        <div
          v-if="site.photos.length"
          class="mt-5"
        >
          <a
            :href="current.original || current.medium"
            target="_blank"
            rel="noopener"
            aria-label="Open the full-size photo (new tab)"
          >
            <img
              :src="current.medium"
              :alt="current.caption || `Collecting site ${site.code}`"
              class="eem-st-main"
            />
          </a>
          <div
            v-if="site.photos.length > 1"
            class="eem-st-thumbs"
          >
            <button
              v-for="(p, i) in site.photos"
              :key="p.id"
              type="button"
              :class="{ on: i === shot }"
              :aria-pressed="i === shot"
              :aria-label="`Show photo ${i + 1} of ${site.photos.length}`"
              @click="shot = i"
            >
              <img
                :src="p.thumb"
                alt=""
              />
            </button>
          </div>
        </div>

        <dl class="eem-st-facts mt-6">
          <template
            v-for="f in facts"
            :key="f[0]"
          >
            <dt>{{ f[0] }}</dt>
            <dd>
              <button
                type="button"
                class="eem-st-copy"
                :title="`Copy ${f[0].toLowerCase()}`"
                :aria-label="`${f[0]}: ${f[1]}. Copy`"
                @click="copy(f[1], f[0])"
              >
                {{ f[1] }}
              </button>
            </dd>
          </template>
        </dl>

        <div
          v-if="site.label"
          class="mt-5"
        >
          <div class="eem-st-h3row">
            <h3 class="eem-st-h3">Label, as written</h3>
            <button
              type="button"
              class="eem-st-mini"
              @click="copy(site.label, 'Label')"
            >
              Copy label
            </button>
          </div>
          <pre class="eem-st-label">{{ site.label }}</pre>
        </div>

        <div class="mt-5">
          <template v-if="speciesOf(site).length">
            <div class="eem-st-h3row">
              <h3 class="eem-st-h3">Species from this site</h3>
              <span class="flex gap-1">
                <button
                  type="button"
                  class="eem-st-mini"
                  @click="copy(speciesOf(site).map((x) => x.name).join('\n'), 'Species list')"
                >
                  Copy list
                </button>
                <button
                  type="button"
                  class="eem-st-mini"
                  @click="downloadSpecies([site], `enns-site-${site.code.replace(/[^\w-]+/g, '_')}-species.csv`)"
                >
                  Download CSV
                </button>
              </span>
            </div>
            <ul class="eem-st-species mb-5">
              <li
                v-for="sp in speciesOf(site)"
                :key="sp.name"
              >
                <RouterLink
                  v-if="sp.otu"
                  :to="{ name: 'otus-id-overview', params: { id: sp.otu } }"
                  class="eem-st-sp"
                  @click="leaveSite"
                >
                  <i>{{ sp.name }}</i>
                  <span>{{ sp.n }}</span>
                </RouterLink>
                <span
                  v-else
                  class="eem-st-sp"
                  ><i>{{ sp.name }}</i> <span>{{ sp.n }}</span></span
                >
              </li>
            </ul>
          </template>
          <div class="eem-st-h3row">
            <h3 class="eem-st-h3">Specimens from this site</h3>
            <button
              v-if="site.specimens.length"
              type="button"
              class="eem-st-mini"
              @click="copy(specText(site), 'Specimen list')"
            >
              Copy list
            </button>
          </div>
          <ul
            v-if="site.specimens.length"
            class="eem-st-specs"
          >
            <li
              v-for="sp in site.specimens"
              :key="sp.cat || sp.name"
            >
              <RouterLink
                v-if="sp.cat"
                :to="{ path: '/specimen', query: { cat: sp.cat } }"
                class="eem-link"
                @click="leaveSite"
                >{{ sp.cat }}</RouterLink
              >
              <i>{{ sp.name }}</i>
              <span
                v-if="sp.type"
                class="eem-st-type"
                >{{ sp.type }}</span
              >
            </li>
          </ul>
          <p
            v-else
            class="text-sm eem-muted"
          >
            None digitized yet.
          </p>
        </div>

        <div class="mt-5">
          <div class="eem-st-h3row">
            <h3 class="eem-st-h3">Cite this site</h3>
            <button
              type="button"
              class="eem-st-mini"
              @click="copy(citation, 'Citation')"
            >
              Copy citation
            </button>
          </div>
          <p class="text-sm">{{ citation }}</p>
        </div>
      </article>
    </div>

    <p
      class="eem-st-toast"
      :class="{ on: copied }"
      role="status"
      aria-live="polite"
    >
      {{ copied }}
    </p>
  </div>
</template>

<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useHead } from '@unhead/vue'
import { useRoute, useRouter } from 'vue-router'
import { makeAPIRequest } from '@/utils/request'
import EemPageHead from './components/EemPageHead.vue'
import EemMap from './components/EemMap.vue'

useHead({ title: 'Collecting sites — Enns Entomology Museum' })

const route = useRoute()
const router = useRouter()

const sites = ref([])
const loaded = ref(false)
const error = ref(false)

const q = ref('')
const country = ref('')
const order = ref('')
const decade = ref('')
const elev = ref('')
const photosOnly = ref(false)
const openId = ref(null)
const shot = ref(0)

const BANDS = [
  { key: 'lo', label: 'Below 500 m', test: (m) => m < 500 },
  { key: 'mid', label: '500–1,000 m', test: (m) => m >= 500 && m < 1000 },
  { key: 'hi', label: '1,000–2,000 m', test: (m) => m >= 1000 && m < 2000 },
  { key: 'top', label: 'Above 2,000 m', test: (m) => m >= 2000 }
]
const MONTHS = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']

// "8°44'N", "17°02.899'N", "5.3540°N", "-59.806019" → decimal degrees
function coord(v) {
  if (v == null || v === '') return NaN
  const s = String(v)
  const nums = (s.match(/-?\d+(?:\.\d+)?/g) || []).map(Number)
  if (!nums.length) return NaN
  const [d, m = 0, sec = 0] = nums
  let x = Math.abs(d) + m / 60 + sec / 3600
  if (d < 0 || /[SW]/i.test(s)) x = -x
  return x
}

const num = (v) => (v == null || v === '' ? NaN : Number(v))
const fold = (s) =>
  String(s || '')
    .normalize('NFD')
    .replace(/[̀-ͯ]/g, '')
    .toLowerCase()

function dateOf(ce) {
  const y = ce.start_date_year
  if (!y) return ce.verbatim_date || ''
  const m = ce.start_date_month ? MONTHS[ce.start_date_month - 1] : ''
  return [ce.start_date_day, m, y].filter(Boolean).join(' ')
}

// "Colombia, Departamento de Risaralda, Minas Calamar" → "Risaralda · Minas Calamar"
function placeOf(ce) {
  const c = ce.cached_level0_geographic_name || ''
  const st = ce.cached_level1_geographic_name || ''
  // drop the parts that only repeat the country or the state ("Departamento de Risaralda")
  const loc = String(ce.verbatim_locality || '')
    .split(/\s*[,;:]\s*/)
    .filter((part) => {
      const f = fold(part)
      if (!f || f === fold(c)) return false
      if (!st) return true
      const rest = f
        .replace(fold(st), '')
        .replace(/\b(departamento|depto|dpt|dept|department|province|provincia|prov|state|estado|district|dist|region|of|de|del)\b\.?/g, '')
        .replace(/[\s.]+/g, '')
      return rest.length > 0
    })
    .join(', ')
  return [st, loc].filter(Boolean).join(' · ')
}

const codeNum = (c) => Number((String(c).match(/\d+/) || [Infinity])[0])

async function getAll(url, params) {
  const { data } = await makeAPIRequest.get(url, { params })
  return Array.isArray(data) ? data : []
}

async function load() {
  try {
    // Sites = collecting events with a site number (identifier), plus any with photos
    const [numbered, photographed, images] = await Promise.all([
      getAll('/collecting_events', { identifiers: true, per: 2000 }),
      getAll('/collecting_events', { depictions: true, per: 2000 }),
      getAll('/images', { depiction_object_type: 'CollectingEvent', per: 2000, 'extend[]': ['depictions'] })
    ])
    const ces = new Map()
    ;[...numbered, ...photographed].forEach((c) => ces.set(c.id, c))

    const photosOf = new Map()
    images.forEach((im) => {
      ;(im.depictions || [])
        .filter((d) => d.depiction_object_type === 'CollectingEvent')
        .forEach((d) => {
          const arr = photosOf.get(d.depiction_object_id) || []
          arr.push({ id: im.id, thumb: im.thumb, medium: im.medium, original: im.original, caption: d.caption || '', pos: d.position || 0 })
          photosOf.set(d.depiction_object_id, arr)
        })
    })

    // Specimens from these sites, in chunks to keep URLs short
    const ids = [...ces.keys()]
    const specsOf = new Map()
    for (let i = 0; i < ids.length; i += 60) {
      const cos = await getAll('/collection_objects', {
        'collecting_event_id[]': ids.slice(i, i + 60),
        per: 5000,
        'extend[]': ['dwc_fields', 'taxon_determinations']
      }).catch(() => [])
      cos.forEach((co) => {
        const d = co.dwc || {}
        const arr = specsOf.get(co.collecting_event_id) || []
        arr.push({
          cat: d.catalogNumber || '',
          name: d.scientificName || [d.genus, d.specificEpithet].filter(Boolean).join(' ') || d.family || d.order || 'Unidentified',
          otu: d.otu_id || co.taxon_determinations?.[0]?.otu_id || null,
          order: d.order || '',
          family: d.family || '',
          type: String(d.typeStatus || '').split(/\s+of\s+/)[0],
          lat: num(d.decimalLatitude),
          lng: num(d.decimalLongitude)
        })
        specsOf.set(co.collecting_event_id, arr)
      })
    }

    sites.value = [...ces.values()]
      .map((ce) => {
        const specimens = (specsOf.get(ce.id) || []).sort((a, b) => a.cat.localeCompare(b.cat))
        const geo = specimens.find((s) => Number.isFinite(s.lat) && Number.isFinite(s.lng))
        const lat = geo ? geo.lat : coord(ce.verbatim_latitude)
        const lng = geo ? geo.lng : coord(ce.verbatim_longitude)
        const minEl = num(ce.minimum_elevation)
        const code = ce.identifiers?.[0]?.cached || ce.verbatim_field_number || `Site ${ce.id}`
        return {
          id: ce.id,
          code,
          country: ce.cached_level0_geographic_name || '',
          state: ce.cached_level1_geographic_name || '',
          place: placeOf(ce),
          locality: ce.verbatim_locality || '',
          date: dateOf(ce),
          year: ce.start_date_year || null,
          minEl,
          elevation: Number.isFinite(minEl) ? `${Math.round(minEl).toLocaleString('en-US')} m` : ce.verbatim_elevation || '',
          habitat: ce.verbatim_habitat || '',
          collectors: ce.verbatim_collectors || '',
          method: ce.verbatim_method || '',
          label: ce.verbatim_label || '',
          lat,
          lng,
          photos: (photosOf.get(ce.id) || []).sort((a, b) => a.pos - b.pos || a.id - b.id),
          specimens,
          orders: [...new Set(specimens.map((s) => s.order).filter(Boolean))]
        }
      })
      .sort((a, b) => codeNum(a.code) - codeNum(b.code) || a.code.localeCompare(b.code))
  } catch (e) {
    error.value = true
  } finally {
    loaded.value = true
  }
}

function tally(list) {
  const m = new Map()
  list.forEach((k) => k && m.set(k, (m.get(k) || 0) + 1))
  return [...m.entries()].map(([name, n]) => ({ name, n })).sort((a, b) => a.name.localeCompare(b.name))
}
const countries = computed(() => tally(sites.value.map((s) => s.country)))
const orders = computed(() => tally(sites.value.flatMap((s) => s.orders)))
const decades = computed(() =>
  [...new Set(sites.value.map((s) => s.year && Math.floor(s.year / 10) * 10).filter(Boolean))].sort((a, b) => a - b)
)

const filtered = computed(() => {
  const words = fold(q.value).split(/\s+/).filter(Boolean)
  const band = BANDS.find((b) => b.key === elev.value)
  return sites.value.filter((s) => {
    if (country.value && s.country !== country.value) return false
    if (order.value && !s.orders.includes(order.value)) return false
    if (decade.value && !(s.year >= decade.value && s.year < Number(decade.value) + 10)) return false
    if (band && !(Number.isFinite(s.minEl) && band.test(s.minEl))) return false
    if (photosOnly.value && !s.photos.length) return false
    if (words.length) {
      const hay = fold([s.code, s.country, s.state, s.locality, s.habitat, s.collectors, s.label, ...s.specimens.map((x) => `${x.name} ${x.family} ${x.order}`)].join(' '))
      if (!words.every((w) => hay.includes(w))) return false
    }
    return true
  })
})

const points = computed(() =>
  filtered.value
    .filter((s) => Number.isFinite(s.lat) && Number.isFinite(s.lng))
    .map((s) => ({
      id: s.id,
      lat: s.lat,
      lng: s.lng,
      title: `${s.code} · ${s.country}`,
      color: s.photos.length ? '#FDB719' : '#222',
      radius: s.photos.length ? 8 : 6
    }))
)
const noCoords = computed(() => filtered.value.length - points.value.length)

// ── Detail ──
const site = computed(() => sites.value.find((s) => s.id === openId.value) || null)
const current = computed(() => site.value?.photos[shot.value] || site.value?.photos[0] || {})
const facts = computed(() => {
  const s = site.value
  if (!s) return []
  return [
    ['Site', s.code],
    ['Country', [s.country, s.state].filter(Boolean).join(', ')],
    ['Locality', s.locality],
    ['Date', s.date],
    ['Elevation', s.elevation],
    ['Habitat', s.habitat],
    ['Collectors', s.collectors],
    ['Method', s.method],
    ['Coordinates', Number.isFinite(s.lat) ? `${s.lat.toFixed(4)}, ${s.lng.toFixed(4)}` : '']
  ].filter((f) => f[1])
})
const citation = computed(() => {
  const s = site.value
  if (!s) return ''
  const url = typeof window !== 'undefined' ? window.location.href : ''
  const today = new Date().toISOString().slice(0, 10)
  return `Enns Entomology Museum. Collecting site ${s.code}${s.country ? ` (${[s.country, s.state].filter(Boolean).join(', ')})` : ''}. University of Missouri, Columbia. ${url} (accessed ${today}).`
})

// ── Copy & download ──
const copied = ref('')
let copiedTimer = null
async function copy(text, what) {
  try {
    await navigator.clipboard.writeText(text)
  } catch (e) {
    const t = document.createElement('textarea')
    t.value = text
    t.setAttribute('readonly', '')
    t.style.position = 'fixed'
    t.style.opacity = '0'
    document.body.appendChild(t)
    t.select()
    document.execCommand('copy')
    t.remove()
  }
  copied.value = `${what} copied`
  clearTimeout(copiedTimer)
  copiedTimer = setTimeout(() => (copied.value = ''), 2200)
}
function siteLink(s) {
  if (typeof window === 'undefined') return ''
  return `${window.location.origin}${window.location.pathname}#/sites?site=${encodeURIComponent(s.code)}`
}
function specText(s) {
  return s.specimens.map((x) => [x.cat, x.name, x.type].filter(Boolean).join('\t')).join('\n')
}
function factsOf(s) {
  return [
    ['Site', s.code],
    ['Country', s.country],
    ['State/Province', s.state],
    ['Locality', s.locality],
    ['Latitude', Number.isFinite(s.lat) ? s.lat.toFixed(5) : ''],
    ['Longitude', Number.isFinite(s.lng) ? s.lng.toFixed(5) : ''],
    ['Elevation (m)', Number.isFinite(s.minEl) ? Math.round(s.minEl) : ''],
    ['Date', s.date],
    ['Habitat', s.habitat],
    ['Collectors', s.collectors],
    ['Method', s.method]
  ].filter((f) => f[1] !== '' && f[1] != null)
}
function siteText(s) {
  const lines = factsOf(s).map(([k, v]) => `${k}: ${v}`)
  if (s.label) lines.push('', 'Label:', s.label)
  if (s.specimens.length) lines.push('', 'Specimens:', specText(s))
  lines.push('', `Link: ${siteLink(s)}`)
  return lines.join('\n')
}
const esc = (v) => {
  const t = v == null || (typeof v === 'number' && !Number.isFinite(v)) ? '' : String(v)
  return /[",\n]/.test(t) ? `"${t.replace(/"/g, '""')}"` : t
}
function save(name, text, type) {
  const blob = new Blob([text], { type })
  const a = document.createElement('a')
  a.href = URL.createObjectURL(blob)
  a.download = name
  document.body.appendChild(a)
  a.click()
  a.remove()
  setTimeout(() => URL.revokeObjectURL(a.href), 1000)
}
function downloadSite(s, kind) {
  const base = `enns-site-${s.code.replace(/[^\w-]+/g, '_')}`
  if (kind === 'txt') return save(`${base}.txt`, siteText(s), 'text/plain')
  // one row per specimen (or one row if none), site fields repeated
  const head = [...factsOf(s).map((f) => f[0]), 'catalogNumber', 'scientificName', 'typeStatus', 'link']
  const vals = factsOf(s).map((f) => f[1])
  const specs = s.specimens.length ? s.specimens : [{ cat: '', name: '', type: '' }]
  const rows = specs.map((x) => [...vals, x.cat, x.name, x.type, siteLink(s)].map(esc).join(','))
  save(`${base}.csv`, [head.map(esc).join(','), ...rows].join('\n'), 'text/csv')
}

// ── Dialog focus ──
const panel = ref(null)
const closeBtn = ref(null)
let lastFocus = null
watch(openId, async (id, old) => {
  if (typeof document === 'undefined') return
  if (id && !old) {
    lastFocus = document.activeElement
    document.body.style.overflow = 'hidden'
    await nextTick()
    closeBtn.value?.focus()
  } else if (!id && old) {
    document.body.style.overflow = ''
    if (lastFocus && document.contains(lastFocus)) lastFocus.focus()
  }
})
function trapFocus(e) {
  const els = panel.value?.querySelectorAll('a[href], button:not([disabled]), [tabindex]:not([tabindex="-1"])')
  if (!els || !els.length) return
  const first = els[0]
  const last = els[els.length - 1]
  if (e.shiftKey && document.activeElement === first) {
    e.preventDefault()
    last.focus()
  } else if (!e.shiftKey && document.activeElement === last) {
    e.preventDefault()
    first.focus()
  }
}

function openSite(id) {
  const s = sites.value.find((x) => x.id === id)
  if (!s) return
  shot.value = 0
  openId.value = id
  if (route.query.site !== s.code) router.replace({ query: { ...route.query, site: s.code } })
}
// Species (one line per name) with the number of specimens, for the site window
function speciesOf(s) {
  const m = new Map()
  s.specimens.forEach((x) => {
    const e = m.get(x.name) || { name: x.name, otu: x.otu, n: 0 }
    e.n++
    if (!e.otu && x.otu) e.otu = x.otu
    m.set(x.name, e)
  })
  return [...m.values()].sort((a, b) => a.name.localeCompare(b.name))
}

// Following a link out of the site window: close it without touching the URL,
// so the router can go to the new page (closeSite would replace the route).
function leaveSite() {
  openId.value = null
  if (typeof document !== 'undefined') document.body.style.overflow = ''
}

function closeSite() {
  openId.value = null
  const { site: _drop, ...rest } = route.query
  router.replace({ query: rest })
}

// Deep link: #/sites?site=L-2067
watch([() => route.query.site, sites], ([code]) => {
  if (!code) return (openId.value = null)
  const s = sites.value.find((x) => x.code === code)
  if (s && openId.value !== s.id) {
    shot.value = 0
    openId.value = s.id
  }
})

function onKey(e) {
  if (e.key === 'Escape' && openId.value) closeSite()
}

onMounted(() => {
  load()
  window.addEventListener('keydown', onKey)
})
onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKey)
  document.body.style.overflow = ''
})

// Species across the given sites: one row per species, with specimen count,
// the sites (L-numbers) and countries where it was collected, and its taxon page
function downloadSpecies(list, name) {
  const m = new Map()
  list.forEach((s) =>
    s.specimens.forEach((x) => {
      const e = m.get(x.name) || { name: x.name, order: x.order, family: x.family, otu: x.otu, n: 0, sites: new Set(), countries: new Set() }
      e.n++
      e.sites.add(s.code)
      if (s.country) e.countries.add(s.country)
      if (!e.otu && x.otu) e.otu = x.otu
      m.set(x.name, e)
    })
  )
  const base = typeof window === 'undefined' ? '' : `${window.location.origin}${window.location.pathname}#/otus/`
  const cols = ['scientificName', 'order', 'family', 'specimens', 'sites', 'countries', 'taxonPage']
  const rows = [...m.values()]
    .sort((a, b) => a.name.localeCompare(b.name))
    .map((e) =>
      [e.name, e.order, e.family, e.n, [...e.sites].join('; '), [...e.countries].sort().join('; '), e.otu ? `${base}${e.otu}/overview` : '']
        .map(esc)
        .join(',')
    )
  save(name, [cols.join(','), ...rows].join('\n'), 'text/csv')
}

function downloadCsv() {
  const cols = ['site', 'country', 'stateProvince', 'locality', 'decimalLatitude', 'decimalLongitude', 'elevation_m', 'date', 'habitat', 'collectors', 'specimens', 'photos']
  const rows = filtered.value.map((s) =>
    [s.code, s.country, s.state, s.locality, s.lat, s.lng, s.minEl, s.date, s.habitat, s.collectors, s.specimens.length, s.photos.length].map(esc).join(',')
  )
  save('enns-collecting-sites.csv', [cols.join(','), ...rows].join('\n'), 'text/csv')
}
</script>

<style scoped>
.eem-st-input {
  min-width: 11rem;
  border: 1px solid var(--eem-rule);
  border-radius: 999px;
  padding: 0.55rem 1rem;
  background-color: var(--eem-card);
  color: var(--eem-ink);
  font-size: 0.9rem;
  box-shadow: 0 1px 2px rgb(0 0 0 / 0.04);
  outline: none;
  transition:
    border-color 0.15s,
    box-shadow 0.15s;
}
.eem-st-input:hover {
  border-color: var(--eem-ink-soft);
}
.eem-st-input:focus {
  border-color: var(--eem-gold);
  box-shadow: 0 0 0 3px rgb(253 183 25 / 0.25);
}
input.eem-st-input[type='search'] {
  flex: 1 1 22rem;
  min-width: min(22rem, 100%);
  padding-left: 2.4rem;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%23888' stroke-width='2' stroke-linecap='round'%3E%3Ccircle cx='11' cy='11' r='7'/%3E%3Cpath d='m20 20-3.5-3.5'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: 0.9rem center;
  background-size: 1rem;
}
select.eem-st-input {
  appearance: none;
  padding-right: 2.2rem;
  cursor: pointer;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%23888' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='m6 9 6 6 6-6'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 0.8rem center;
  background-size: 1rem;
}
.eem-st-toggle {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  cursor: pointer;
  margin-left: 0.25rem;
}
.eem-st-toggle input {
  position: absolute;
  opacity: 0;
  width: 1px;
  height: 1px;
}
.eem-st-switch {
  width: 2.1rem;
  height: 1.2rem;
  border-radius: 999px;
  background: var(--eem-rule);
  position: relative;
  transition: background 0.15s;
}
.eem-st-switch::after {
  content: '';
  position: absolute;
  top: 0.15rem;
  left: 0.15rem;
  width: 0.9rem;
  height: 0.9rem;
  border-radius: 50%;
  background: #fff;
  transition: transform 0.15s;
}
.eem-st-toggle input:checked + .eem-st-switch {
  background: var(--eem-gold);
}
.eem-st-toggle input:checked + .eem-st-switch::after {
  transform: translateX(0.9rem);
}
.eem-st-toggle input:focus-visible + .eem-st-switch {
  outline: 2px solid var(--eem-gold);
  outline-offset: 2px;
}
.eem-st-legend {
  font-size: 0.8rem;
  color: var(--eem-ink-soft);
  padding: 0.5rem 0.5rem 0.2rem;
}
.eem-st-dot {
  display: inline-block;
  width: 0.7rem;
  height: 0.7rem;
  border-radius: 50%;
  vertical-align: middle;
  margin: 0 0.25rem 0 0.6rem;
}
.eem-st-dot:first-child {
  margin-left: 0;
}
.eem-st-dot.gold {
  background: var(--eem-gold);
}
.eem-st-dot.dark {
  background: #222;
}
.eem-st-count {
  font-weight: 800;
  font-size: 1.05rem;
}
.eem-st-count span {
  font-weight: 400;
  color: var(--eem-ink-soft);
}
.eem-st-csv {
  border: 1px dashed var(--eem-rule);
  border-radius: 999px;
  padding: 0.35rem 0.9rem;
  font-size: 0.8rem;
  font-weight: 600;
  background: var(--eem-card);
}
.eem-st-csv:hover {
  border-color: var(--eem-ink);
}
.eem-st-card {
  display: block;
  width: 100%;
  height: 100%;
  text-align: left;
  overflow: hidden;
  transition:
    border-color 0.15s,
    transform 0.15s;
}
.eem-st-card:hover {
  border-color: var(--eem-gold);
  transform: translateY(-2px);
}
.eem-st-ph {
  position: relative;
  display: flex;
  height: 10rem;
  background: var(--eem-paper-2);
}
.eem-st-ph img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.eem-st-ph.none {
  align-items: center;
  justify-content: center;
  font-size: 0.85rem;
  color: var(--eem-ink-soft);
  background: repeating-linear-gradient(45deg, var(--eem-paper), var(--eem-paper) 8px, var(--eem-paper-2) 8px, var(--eem-paper-2) 16px);
}
.eem-st-pc {
  position: absolute;
  right: 0.5rem;
  bottom: 0.5rem;
  background: rgb(0 0 0 / 0.65);
  color: #fff;
  font-size: 0.75rem;
  padding: 0.15rem 0.55rem;
  border-radius: 999px;
}
.eem-st-badge {
  display: inline-block;
  font-size: 0.72rem;
  font-weight: 700;
  background: var(--eem-gold);
  color: #000;
  padding: 0.1rem 0.5rem;
  border-radius: 3px;
  white-space: nowrap;
}
.eem-st-overlay {
  position: fixed;
  inset: 0;
  z-index: 2000;
  background: rgb(0 0 0 / 0.55);
  display: flex;
  justify-content: center;
  align-items: flex-start;
  overflow-y: auto;
  padding: 3rem 1rem;
}
.eem-st-panel {
  position: relative;
  width: min(48rem, 100%);
  background: var(--eem-card);
  color: var(--eem-ink);
  border-top: 6px solid var(--eem-gold);
  border-radius: 4px;
  padding: 2rem;
}
.eem-st-close {
  position: absolute;
  top: 0.75rem;
  right: 1rem;
  font-size: 1.8rem;
  line-height: 1;
  color: var(--eem-ink-soft);
}
.eem-st-close:hover {
  color: var(--eem-ink);
}
.eem-st-main {
  width: 100%;
  max-height: 28rem;
  object-fit: contain;
  background: #000;
  border-radius: 3px;
}
.eem-st-thumbs {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  margin-top: 0.5rem;
}
.eem-st-thumbs button {
  width: 4.5rem;
  height: 3.4rem;
  border: 2px solid transparent;
  border-radius: 3px;
  overflow: hidden;
  opacity: 0.7;
}
.eem-st-thumbs button.on,
.eem-st-thumbs button:hover {
  border-color: var(--eem-gold);
  opacity: 1;
}
.eem-st-thumbs img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.eem-st-facts {
  display: grid;
  grid-template-columns: max-content 1fr;
  gap: 0.35rem 1.25rem;
  font-size: 0.9rem;
}
.eem-st-facts dt {
  font-weight: 700;
  color: var(--eem-ink-soft);
}
.eem-st-h3 {
  font-size: 0.75rem;
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--eem-ink-soft);
  margin-bottom: 0.4rem;
}
.eem-st-label {
  white-space: pre-wrap;
  font-size: 0.8rem;
  background: var(--eem-paper);
  border: 1px solid var(--eem-rule);
  padding: 0.75rem 1rem;
  border-radius: 3px;
}
.eem-st-lid {
  border-left: 4px solid var(--eem-gold);
  background: var(--eem-card);
  padding: 0.75rem 1rem;
  margin-bottom: 1.25rem;
  font-size: 0.9rem;
  line-height: 1.5;
  max-width: 60rem;
}
.eem-st-species {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}
.eem-st-sp {
  display: inline-flex;
  align-items: baseline;
  gap: 0.4rem;
  border: 1px solid var(--eem-rule);
  border-radius: 999px;
  padding: 0.25rem 0.75rem;
  font-size: 0.85rem;
  color: var(--eem-ink);
}
.eem-st-sp span {
  font-size: 0.75rem;
  color: var(--eem-ink-soft);
  font-variant-numeric: tabular-nums;
}
a.eem-st-sp:hover {
  border-color: var(--eem-gold);
  background: rgb(253 183 25 / 0.15);
}
a.eem-st-sp:focus-visible {
  outline: 3px solid var(--eem-gold);
  outline-offset: 2px;
}
.eem-st-specs li {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  align-items: baseline;
  font-size: 0.9rem;
  padding: 0.25rem 0;
  border-bottom: 1px solid var(--eem-rule);
}
.eem-st-tools {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}
.eem-st-tool,
.eem-st-mini {
  border: 1px solid var(--eem-rule);
  border-radius: 999px;
  padding: 0.35rem 0.85rem;
  font-size: 0.8rem;
  font-weight: 600;
  background: var(--eem-card);
  color: var(--eem-ink);
}
.eem-st-mini {
  min-height: 1.75rem;
  padding: 0.15rem 0.7rem;
  font-size: 0.75rem;
}
.eem-st-tool {
  min-height: 2.25rem;
}
.eem-st-tool:hover,
.eem-st-mini:hover {
  border-color: var(--eem-ink);
}
.eem-st-h3row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  margin-bottom: 0.4rem;
}
.eem-st-h3row .eem-st-h3 {
  margin-bottom: 0;
}
.eem-st-copy {
  text-align: left;
  border-radius: 3px;
  padding: 0 0.25rem;
  margin: 0 -0.25rem;
  cursor: copy;
  color: inherit;
}
.eem-st-copy:hover {
  background: rgb(253 183 25 / 0.25);
}
.eem-st-toast {
  position: fixed;
  left: 50%;
  bottom: 1.5rem;
  z-index: 2100;
  transform: translate(-50%, 1rem);
  background: #111;
  color: #fff;
  font-size: 0.85rem;
  font-weight: 600;
  padding: 0.5rem 1rem;
  border-radius: 999px;
  opacity: 0;
  pointer-events: none;
  transition:
    opacity 0.2s,
    transform 0.2s;
}
.eem-st-toast.on {
  opacity: 1;
  transform: translate(-50%, 0);
}
.eem-st-type {
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  color: var(--eem-ink);
  border: 1px solid #d0312d;
  border-left-width: 4px;
  padding: 0 0.35rem;
  border-radius: 2px;
}
.eem-st-card:focus-visible,
.eem-st-tool:focus-visible,
.eem-st-mini:focus-visible,
.eem-st-copy:focus-visible,
.eem-st-csv:focus-visible,
.eem-st-close:focus-visible,
.eem-st-thumbs button:focus-visible {
  outline: 3px solid var(--eem-gold);
  outline-offset: 2px;
}
@media (prefers-reduced-motion: reduce) {
  .eem-st-card,
  .eem-st-toast,
  .eem-st-switch,
  .eem-st-switch::after {
    transition: none;
  }
  .eem-st-card:hover {
    transform: none;
  }
}
</style>
