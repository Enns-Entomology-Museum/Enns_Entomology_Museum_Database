<template>
  <div class="eem min-h-screen">
    <EemPageHead
      kicker="About the museum"
      title="People & community"
      lede="The staff, students and collaborators who work with the collection — and how you can join them."
    />

    <!-- The network: numbers + map -->
    <section class="container mx-auto box-border px-4 py-14">
      <dl class="eem-ppl-stats">
        <div
          v-for="s in stats"
          :key="s.label"
        >
          <dt>{{ s.label }}</dt>
          <dd>{{ loading ? '—' : s.value }}</dd>
        </div>
      </dl>

      <div
        v-if="!loading && muDepts.length"
        class="mt-6"
      >
        <p class="eem-kicker">Across the University of Missouri</p>
        <p class="mt-2 text-sm eem-muted">People from {{ muDepts.length }} MU {{ muDepts.length === 1 ? 'department work' : 'departments work' }} with the collection.</p>
        <ul class="mt-3 flex flex-wrap gap-2">
          <li
            v-for="d in muDepts"
            :key="d.name"
            class="eem-dept"
          >
            {{ d.name }} <span>{{ d.n }}</span>
          </li>
        </ul>
      </div>

      <div class="mt-10 grid lg:grid-cols-12 gap-8 items-start">
        <div class="lg:col-span-4">
          <p class="eem-kicker">Our network</p>
          <h2 class="eem-display mt-3 text-3xl sm:text-4xl">Where our people are</h2>
          <p class="mt-3 eem-muted leading-relaxed">
            Everyone who has joined the museum network, by where they are based. Click a dot to see who is there.
          </p>
          <div class="mt-6 flex flex-wrap gap-3">
            <a
              :href="`${NETWORK}/join`"
              target="_blank"
              rel="noopener"
              class="eem-btn eem-btn-gold"
              >Add yourself</a
            >
            <a
              :href="NETWORK"
              target="_blank"
              rel="noopener"
              class="eem-btn eem-btn-line"
              >Table, timeline &amp; visitors ↗</a
            >
          </div>
        </div>
        <div class="lg:col-span-8 eem-card p-2">
          <ClientOnly>
            <EemPeopleMap
              :people="mapPeople"
              :groups="GROUPS"
            />
          </ClientOnly>
        </div>
      </div>
    </section>

    <!-- Community -->
    <section class="border-t eem-rule bg-[color:var(--eem-paper-2)]">
      <div class="container mx-auto box-border px-4 py-16">
        <div class="flex flex-wrap items-end justify-between gap-4">
          <div>
            <p class="eem-kicker">Who we are</p>
            <h2 class="eem-display mt-3 text-3xl sm:text-4xl">Who works with the collection</h2>
            <p class="mt-2 eem-muted max-w-2xl">
              Staff, students and collaborators who have joined the museum network.
            </p>
          </div>
          <div class="flex flex-wrap gap-3">
            <a
              :href="`${NETWORK}/join`"
              target="_blank"
              rel="noopener"
              class="eem-btn eem-btn-gold"
              >Add yourself</a
            >
            <a
              :href="NETWORK"
              target="_blank"
              rel="noopener"
              class="eem-btn eem-btn-line"
              >Community app ↗</a
            >
          </div>
        </div>

        <p
          v-if="loading"
          class="mt-8 eem-muted"
        >
          Loading…
        </p>

        <template v-else>
          <div class="mt-8 eem-ppl-search">
            <label class="eem-ppl-search-box">
              <svg
                viewBox="0 0 24 24"
                width="18"
                height="18"
                aria-hidden="true"
              >
                <circle
                  cx="10.5"
                  cy="10.5"
                  r="6.5"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                />
                <path
                  d="M15.5 15.5 21 21"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                />
              </svg>
              <input
                v-model="q"
                type="search"
                placeholder="Search people by name, institution, insect group or place"
                aria-label="Search people"
              />
            </label>
            <span class="eem-ppl-search-count">{{
              q.trim() ? `${shown} of ${data.people.length} people` : `${data.people.length} people`
            }}</span>
          </div>
          <p
            v-if="q.trim() && !shown"
            class="mt-8 eem-muted"
          >
            No one matches “{{ q.trim() }}”.
          </p>
          <div
            v-for="g in groups"
            :key="g.key"
            class="mt-10"
          >
            <h3 class="eem-group">
              {{ g.label }} <span>{{ g.people.length }}</span>
            </h3>
            <ul class="mt-4 grid sm:grid-cols-2 xl:grid-cols-3 gap-4">
              <li
                v-for="p in g.people"
                :key="p.name"
                class="eem-card eem-person"
              >
                <img
                  v-if="p.photo && !brokenPhotos.has(p.photo)"
                  :src="photoUrl(p.photo)"
                  :alt="p.name"
                  class="eem-photo"
                  loading="lazy"
                  @error="brokenPhotos.add(p.photo)"
                />
                <span
                  v-else
                  class="eem-initials"
                  aria-hidden="true"
                  >{{ initials(p.name) }}</span
                >
                <div class="min-w-0 flex-1">
                  <p class="font-bold leading-tight">
                    {{ p.name }}<span
                      v-if="p.deceased"
                      class="eem-muted font-normal"
                      title="In memoriam"
                    >
                      †</span
                    >
                  </p>
                  <p class="text-sm eem-muted mt-0.5">
                    {{ p.historical ? [p.formerRole, [p.startYear, p.endYear].filter(Boolean).join('–')].filter(Boolean).join(', ') : p.title || p.careerStage }}
                  </p>
                  <p
                    v-if="p.deceased && (p.born || p.died)"
                    class="text-xs eem-muted"
                  >
                    In memoriam · {{ p.born || '?' }}–{{ p.died || '?' }}
                  </p>
                  <p class="text-sm mt-0.5">
                    {{ cleanAff(p.affiliation) }}<span
                      v-if="deptOf(p)"
                      class="eem-muted"
                    >
                      · {{ deptOf(p) }}</span
                    >
                  </p>
                  <p
                    v-if="p.note"
                    class="text-sm mt-2 italic leading-snug"
                  >
                    {{ p.note }}
                  </p>
                  <p
                    v-if="p.taxa?.length"
                    class="mt-2 flex flex-wrap gap-1"
                  >
                    <span
                      v-for="t in p.taxa"
                      :key="t"
                      class="eem-taxon"
                      >{{ t }}</span
                    >
                  </p>
                  <p class="mt-3 flex flex-wrap gap-x-4 gap-y-1 text-xs font-semibold">
                    <a
                      v-if="p.orcid"
                      :href="`https://orcid.org/${p.orcid}`"
                      target="_blank"
                      rel="noopener"
                      class="eem-link"
                      >ORCID</a
                    >
                    <a
                      v-if="p.website"
                      :href="p.website"
                      target="_blank"
                      rel="noopener"
                      class="eem-link"
                      >Website</a
                    >
                    <span
                      v-if="p.startYear && !p.historical"
                      class="eem-muted font-normal"
                      >with the museum since {{ p.startYear }}</span
                    >
                  </p>
                </div>
              </li>
            </ul>
          </div>

          <p class="mt-6 text-xs eem-muted">
            Only people who chose to appear publicly are listed. Updated {{ updated }}.
          </p>
        </template>
      </div>
    </section>

    <!-- Ways in -->
    <section
      id="join"
      class="container mx-auto box-border px-4 py-16 scroll-mt-24"
    >
      <p class="eem-kicker">Get involved</p>
      <h2 class="eem-display mt-3 mb-8 text-3xl sm:text-4xl">Join the community</h2>
      <ul class="grid lg:grid-cols-3 gap-6">
        <li
          v-for="(p, i) in paths"
          :id="p.id"
          :key="p.id"
          class="eem-card eem-path"
        >
          <span class="eem-display text-5xl text-[color:var(--eem-gold-deep)]">{{ String(i + 1).padStart(2, '0') }}</span>
          <h2 class="eem-display mt-3 text-2xl">{{ p.title }}</h2>
          <p class="mt-2 eem-muted leading-relaxed">{{ p.lede }}</p>
          <ul class="mt-5 space-y-3">
            <li
              v-for="b in p.items"
              :key="b.title"
              class="border-l-4 border-[color:var(--eem-gold)] pl-4"
            >
              <h3 class="font-bold">{{ b.title }}</h3>
              <p class="text-sm eem-muted leading-relaxed mt-0.5">{{ b.text }}</p>
            </li>
          </ul>
          <p
            v-if="p.note"
            class="mt-5 text-sm leading-relaxed"
          >
            {{ p.note }}
          </p>
          <div class="mt-auto pt-6 flex flex-wrap gap-3">
            <a
              :href="mailto(p.subject)"
              class="eem-btn eem-btn-gold"
              >{{ p.cta }}</a
            >
            <RouterLink
              v-if="p.id === 'collaborators'"
              to="/visit"
              class="eem-btn eem-btn-line"
              >Visits &amp; loans</RouterLink
            >
          </div>
        </li>
      </ul>
      <p class="mt-6 text-sm eem-muted">
        Write to
        <a
          :href="mailto('')"
          class="eem-link"
          >{{ email }}</a
        >
        — a few lines about who you are and what interests you is all it takes to start.
      </p>
    </section>

  </div>
</template>

<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import { useHead } from '@unhead/vue'
import EemPageHead from './components/EemPageHead.vue'
import EemPeopleMap from './components/EemPeopleMap.vue'
import info from './components/museumInfo.js'

useHead({ title: 'People & community — Enns Entomology Museum' })

const NETWORK = 'https://enns-museum-community.netlify.app'
const base = import.meta.env.BASE_URL || '/'
const email = info.director.email || info.email
const mailto = (subject) => `mailto:${email}${subject ? `?subject=${encodeURIComponent(subject)}` : ''}`

// Edit the text of the three paths here
const paths = [
  {
    id: 'undergraduates',
    title: 'Undergraduates',
    lede: 'No experience needed — curiosity and care with fragile things are enough.',
    items: [
      { title: 'Work in the collection', text: 'Paid student positions digitizing, labelling and imaging specimens, when funding is available.' },
      { title: 'Research experience', text: 'Independent projects for credit or an honors thesis, built on specimens and their data.' },
      { title: 'Courses and outreach', text: 'Classes that use the collection, and museum events, school visits and the Showcase.' }
    ],
    cta: 'Ask about openings',
    subject: 'Undergraduate opportunities at the Enns Museum'
  },
  {
    id: 'graduate',
    title: 'Graduate students',
    lede: 'M.S. and Ph.D. projects advised by the museum director, through graduate programs at the University of Missouri.',
    items: [
      { title: 'Systematics & morphology', text: 'Taxonomy, phylogeny and comparative anatomy — especially parasitoid wasps and hoverflies.' },
      { title: 'Biodiversity informatics', text: 'Digitization, specimen data, georeferencing and open biodiversity databases.' },
      { title: 'Collections & change', text: 'Using historical specimens to study how Missouri’s insects have changed.' }
    ],
    note: 'Get in touch early, ideally a year before you apply: assistantships are limited, and we are happy to help with fellowship applications such as the NSF GRFP.',
    cta: 'Email about a project',
    subject: 'Graduate study at the Enns Museum'
  },
  {
    id: 'collaborators',
    title: 'Collaborators',
    lede: 'Researchers, agencies, educators and naturalists — the collection is open to everyone working on insects.',
    items: [
      { title: 'Specimens and data', text: 'Loans, visits to work with the drawers, and data shared through TaxonWorks and GBIF.' },
      { title: 'Expertise', text: 'Help identify and curate groups you know — and become a research associate.' },
      { title: 'Joint projects', text: 'Grants, co-advised students, publications and outreach.' }
    ],
    cta: 'Start a conversation',
    subject: 'Collaboration with the Enns Museum'
  }
]

const loading = ref(true)
const data = ref({ people: [], updated: '' })

onMounted(async () => {
  // The live list from the community network site, so this page always matches it;
  // the copy in public/data/community.json is used if the network site can't be reached.
  const sources = [`${NETWORK}/associates-public.json`, `${base}data/community.json`]
  for (const url of sources) {
    try {
      const r = await fetch(url)
      if (!r.ok) continue
      const json = await r.json()
      if (Array.isArray(json?.people)) {
        data.value = json
        break
      }
    } catch {
      /* try the next source */
    }
  }
  loading.value = false
})

const GROUPS = [
  { key: 'team', label: 'Museum team' },
  { key: 'grads', label: 'Graduate students' },
  { key: 'undergrads', label: 'Undergraduate students' },
  { key: 'alumni', label: 'Former students' },
  { key: 'collab', label: 'Research associates & collaborators' },
  { key: 'former', label: 'Former staff' },
  { key: 'memoriam', label: 'In memoriam' }
]

function groupOf(p) {
  if (p.deceased) return 'memoriam'
  if (p.historical) return 'former'
  // Museum team = people who chose "Museum staff" as their relationship with the Enns Museum
  // (the same rule as the network site). A title alone (e.g. a curator at another museum)
  // does not make someone part of the team.
  if (p.staff || p.role === 'Museum staff') return 'team'
  if (/research associate|collaborator/i.test(p.role || '')) return 'collab'
  // Students now; trained at the museum but now postdocs, faculty, etc. are former students
  if (/former student/i.test(p.role || '')) return 'alumni'
  if (/undergraduate/i.test(p.careerStage || '')) return 'undergrads'
  if (/student/i.test(p.careerStage || '')) return 'grads' // Master's and Ph.D.
  if (/student|mentee/i.test(p.role || '')) return 'alumni'
  return 'collab'
}

// Alphabetical by last name inside each section. Particles stay with the
// surname ("Dal Pos" sorts under D); "Robert W. Sites" sorts under S.
const PARTICLES = new Set(['da', 'dal', 'dalla', 'de', 'del', 'della', 'der', 'di', 'do', 'dos', 'du', 'la', 'le', 'van', 'von'])
function lastName(name = '') {
  const w = String(name || '').split(/\s+/).filter((x) => x && x !== '.')
  if (w.length < 2) return w[0] || ''
  let i = w.length - 1
  while (i > 1 && PARTICLES.has(w[i - 1].toLowerCase())) i--
  return w.slice(i).join(' ')
}
const byLastName = (a, b) =>
  lastName(a.name).localeCompare(lastName(b.name), undefined, { sensitivity: 'base' }) ||
  String(a.name || '').localeCompare(String(b.name || ''), undefined, { sensitivity: 'base' })

// Search: every word must appear somewhere in the person's card (accents and case ignored)
const q = ref('')
const fold = (v) =>
  String(v ?? '')
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .toLowerCase()
const haystack = (p) =>
  fold(
    [
      p.name,
      p.title,
      p.formerRole,
      p.careerStage,
      p.role,
      p.affiliation,
      p.department,
      p.city,
      /^\d+$/.test(p.country || '') ? '' : p.country,
      p.note,
      p.families,
      ...(p.taxa || []),
      GROUPS.find((g) => g.key === groupOf(p))?.label
    ].join(' ')
  )
const matches = (p) => {
  const words = fold(q.value).split(/\s+/).filter(Boolean)
  if (!words.length) return true
  const h = haystack(p)
  return words.every((w) => h.includes(w))
}
const shown = computed(() => data.value.people.filter(matches).length)

const groups = computed(() =>
  GROUPS.map((g) => ({
    ...g,
    people: data.value.people.filter((p) => groupOf(p) === g.key && matches(p)).sort(byLastName)
  })).filter((g) => g.people.length)
)

// Numbers and map
const stats = computed(() => {
  const ppl = data.value.people
  const inst = new Set(ppl.map((p) => cleanAff(p.affiliation).trim().toLowerCase()).filter(Boolean))
  const countries = new Set(ppl.map((p) => p.country).filter((c) => c && !/^\d+$/.test(c)))
  return [
    { label: 'People', value: ppl.length },
    { label: 'Institutions', value: inst.size },
    { label: 'Countries', value: countries.size },
    { label: 'MU departments', value: muDepts.value.length },
    { label: 'Students', value: ppl.filter((p) => ['grads', 'undergrads'].includes(groupOf(p))).length }
  ]
})
const mapPeople = computed(() =>
  data.value.people
    .filter((p) => Number.isFinite(p.lat) && Number.isFinite(p.lng))
    .map((p) => ({
      name: p.name,
      lat: p.lat,
      lng: p.lng,
      city: p.city,
      country: /^\d+$/.test(p.country || '') ? '' : p.country,
      group: groupOf(p),
      role: p.historical ? p.formerRole : p.title || p.careerStage
    }))
)

const updated = computed(() => {
  const d = new Date(data.value.updated)
  return isNaN(d) ? '—' : d.toLocaleDateString('en-US', { month: 'long', day: 'numeric', year: 'numeric' })
})

const cleanAff = (a = '') => a.replace(/University of missouri/i, 'University of Missouri').replace(/ - Columbia$/, '')

// Department, written the same way for everyone ("Plant Sciences", "Plant Science" -> one department)
function deptOf(p) {
  const d = (p.department || '').trim()
  if (!d) return ''
  if (/plant/i.test(d)) return 'Plant Science and Technology'
  if (/biolog/i.test(d)) return 'Biological Sciences'
  return d
}
// MU departments reached by the network, most people first
const muDepts = computed(() => {
  const count = {}
  data.value.people
    .filter((p) => !p.historical && /university of misso/i.test(p.affiliation || ''))
    .forEach((p) => {
      const d = deptOf(p)
      if (d) count[d] = (count[d] || 0) + 1
    })
  return Object.entries(count)
    .map(([name, n]) => ({ name, n }))
    .sort((a, b) => b.n - a.n || a.name.localeCompare(b.name))
})

// Photos live on the network site (public/people/ in the museum-network repo);
// the public list gives their path, e.g. /people/luc-leblanc.jpg
const brokenPhotos = reactive(new Set())
const photoUrl = (path) => (/^https?:\/\//.test(path) ? path : `${NETWORK}${path}`)

function initials(n = '') {
  return n
    .split(/\s+/)
    .filter((w) => /^[A-Z]/.test(w))
    .map((w) => w[0])
    .slice(0, 2)
    .join('')
}
</script>

<style scoped>
.eem-path {
  display: flex;
  flex-direction: column;
  padding: 1.75rem;
  border-top: 4px solid #000;
  scroll-margin-top: 6rem;
}
.eem-group {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  font-size: 0.8rem;
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  padding-bottom: 0.5rem;
  border-bottom: 2px solid var(--eem-ink);
}
.eem-group span {
  font-size: 0.7rem;
  padding: 0.05rem 0.45rem;
  background: var(--eem-gold);
  color: #000;
  border-radius: 2px;
}
.eem-person {
  display: flex;
  gap: 1rem;
  padding: 1.1rem;
  height: 100%;
  box-sizing: border-box;
}
.eem-initials {
  display: grid;
  place-items: center;
  flex-shrink: 0;
  width: 3rem;
  height: 3rem;
  border-radius: 999px;
  background: #000;
  color: var(--eem-gold);
  font-family: 'Open Sans', system-ui, sans-serif;
  font-weight: 800;
}
.eem-ppl-search {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.75rem 1.25rem;
}
.eem-ppl-search-box {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  flex: 1 1 22rem;
  max-width: 40rem;
  padding: 0 1.1rem;
  background: var(--eem-card, #fff);
  border: 1px solid var(--eem-rule, #d6d0c4);
  border-radius: 999px;
  box-shadow: 0 1px 2px rgb(0 0 0 / 0.05);
  cursor: text;
  transition:
    border-color 0.15s,
    box-shadow 0.15s;
}
.eem-ppl-search-box:hover {
  border-color: var(--eem-muted, #999);
}
.eem-ppl-search-box:focus-within {
  border-color: var(--eem-gold-deep, var(--eem-gold));
  box-shadow: 0 0 0 3px rgb(212 167 44 / 0.22);
}
.eem-ppl-search-box svg {
  flex-shrink: 0;
  color: var(--eem-muted, #777);
}
.eem-ppl-search-box input {
  flex: 1;
  min-width: 0;
  padding: 0.75rem 0;
  border: 0;
  outline: 0;
  background: transparent;
  color: var(--eem-ink, #000);
  font-size: 1rem;
}
.eem-ppl-search-box input::placeholder {
  color: var(--eem-muted, #777);
}
.eem-ppl-search-count {
  font-size: 0.85rem;
  color: var(--eem-muted, #777);
}
.eem-photo {
  flex-shrink: 0;
  width: 4rem;
  height: 4rem;
  border-radius: 999px;
  object-fit: cover;
  background: var(--eem-paper);
  border: 2px solid var(--eem-gold);
}
.eem-taxon {
  font-size: 0.7rem;
  font-weight: 600;
  padding: 0.05rem 0.45rem;
  border: 1px solid var(--eem-rule);
  border-radius: 2px;
  background: var(--eem-paper);
}
.eem-ppl-stats {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  border-top: 4px solid #000;
  border-left: 1px solid var(--eem-rule);
}
@media (min-width: 768px) {
  .eem-ppl-stats {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
@media (min-width: 1024px) {
  .eem-ppl-stats {
    grid-template-columns: repeat(5, minmax(0, 1fr));
  }
}
.eem-dept {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.3rem 0.65rem;
  border: 1.5px solid var(--eem-ink);
  border-radius: 2px;
  font-size: 0.85rem;
  font-weight: 600;
  background: var(--eem-card);
}
.eem-dept span {
  font-size: 0.75rem;
  font-weight: 800;
  padding: 0 0.4rem;
  background: var(--eem-gold);
  color: #000;
  border-radius: 2px;
}
.eem-ppl-stats > div {
  padding: 1rem 1.25rem;
  border-right: 1px solid var(--eem-rule);
  border-bottom: 1px solid var(--eem-rule);
  background: var(--eem-card);
}
.eem-ppl-stats dt {
  font-size: 0.7rem;
  font-weight: 800;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--eem-ink-soft);
}
.eem-ppl-stats dd {
  margin: 0.3rem 0 0;
  font-family: 'Open Sans', system-ui, sans-serif;
  font-size: 2.2rem;
  font-weight: 900;
  line-height: 1.1;
}
</style>
