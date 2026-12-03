<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { RouterLink } from 'vue-router'
import { api, fmtDateTime, ilYa } from '@/services/api'
import { usePolling } from '@/composables/usePolling'
import { useProjectStore } from '@/stores/project'
import EmptyState from '@/components/EmptyState.vue'
import Icon from '@/components/Icon.vue'
import PageHeader from '@/components/PageHeader.vue'

/* Historique : journal de bord de CE projet uniquement (actions, évolutions constatées par l'agent, décisions sur les
   recommandations, rapports). Le journal général de toute l'application se trouve dans Administration → Journal. */
const project = useProjectStore()
const entrees = ref<any[]>([]), err = ref(''), charge = ref(false), maj = ref(false)
const jour = ref(''), sept = ref(false), q = ref('')
const type = ref<'tous' | 'action' | 'evolution' | 'recommandation' | 'rapport'>('tous')

const iso = (d: Date) => `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`
const jourMoins = (n: number) => { const d = new Date(); d.setDate(d.getDate() - n); return iso(d) }
const aujourdhui = computed(() => iso(new Date()))
const sansAccent = (s: string) => s.normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase()

async function load() {
  if (!project.activeId) return
  const qs = new URLSearchParams()
  if (sept.value) { qs.set('du', jourMoins(6)); qs.set('au', iso(new Date())) }
  else if (jour.value) { qs.set('du', jour.value); qs.set('au', jour.value) }
  try { entrees.value = (await api(`/projets/${project.activeId}/historique?${qs}`)).entrees; err.value = '' }
  catch (e: any) { err.value = e.message }
  charge.value = true
  maj.value = false
}
usePolling(load, 5000)
watch(() => project.activeId, () => { entrees.value = []; charge.value = false; load() })
// Changement de période : on garde la liste affichée (atténuée) au lieu de la vider, pour éviter le clignotement.
watch([jour, sept], () => { maj.value = true; load() })
watch(jour, (v) => { if (v) sept.value = false })

const choisirAujourdhui = () => { sept.value = false; jour.value = jour.value === aujourdhui.value ? '' : aujourdhui.value }
const choisirSept = () => { sept.value = !sept.value; if (sept.value) jour.value = '' }
const periodeActive = computed(() => !!jour.value || sept.value)
const filtresActifs = computed(() => periodeActive.value || type.value !== 'tous' || !!q.value.trim())
const reinitialiser = () => { jour.value = ''; sept.value = false; type.value = 'tous'; q.value = '' }

const TYPES = [
  { k: 'tous', l: 'Tout', i: 'list' }, { k: 'action', l: 'Actions', i: 'user' }, { k: 'evolution', l: 'Évolutions', i: 'trending' },
  { k: 'recommandation', l: 'Recommandations', i: 'sparkles' }, { k: 'rapport', l: 'Rapports', i: 'download' },
] as const
/* Une couleur ET une icône par type : la couleur aide le balayage visuel, l'icône + le libellé garantissent la lisibilité. */
const META: Record<string, { i: string; l: string; badge: string }> = {
  action: { i: 'user', l: 'Action', badge: 'bg-sky-50 text-sky-700' },
  evolution: { i: 'trending', l: 'Évolution', badge: 'bg-emerald-50 text-emerald-700' },
  recommandation: { i: 'sparkles', l: 'Recommandation', badge: 'bg-violet-50 text-violet-700' },
  rapport: { i: 'download', l: 'Rapport', badge: 'bg-amber-50 text-amber-700' },
}
const meta = (t: string) => META[t] ?? { i: 'info', l: 'Info', badge: 'bg-slate-100 text-slate-600' }

/* Les compteurs tiennent compte de la recherche, pour qu'ils restent cohérents avec ce qui s'affiche. */
const recherchees = computed(() => {
  const n = sansAccent(q.value.trim())
  return n ? entrees.value.filter((e) => sansAccent(`${e.texte} ${e.auteur ?? ''}`).includes(n)) : entrees.value
})
const nb = (k: string) => (k === 'tous' ? recherchees.value.length : recherchees.value.filter((e) => e.type === k).length)
const visibles = computed(() => recherchees.value.filter((e) => type.value === 'tous' || e.type === type.value))

/** Regroupement par jour (clé ISO, fiable), du plus récent au plus ancien, avec libellés relatifs. */
function libelleJour(cle: string, d: string) {
  if (cle === aujourdhui.value) return "Aujourd'hui"
  if (cle === jourMoins(1)) return 'Hier'
  return new Date(d).toLocaleDateString('fr-FR', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' })
}
const groupes = computed(() => {
  const m = new Map<string, { cle: string; jourLib: string; items: any[] }>()
  for (const e of visibles.value) {
    const cle = iso(new Date(e.date))
    if (!m.has(cle)) m.set(cle, { cle, jourLib: libelleJour(cle, e.date), items: [] })
    m.get(cle)!.items.push(e)
  }
  return [...m.values()]
})
const heure = (d: string) => new Date(d).toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' })

/** Les numéros de tâche (T-014) deviennent des liens vers l'analyse de la tâche. */
function morceaux(txt: string): { t: string; id?: number }[] {
  return txt.split(/(T-0*\d+)/g).filter(Boolean).map((t) => { const m = t.match(/^T-0*(\d+)$/); return m ? { t, id: Number(m[1]) } : { t } })
}
</script>

<template>
  <PageHeader title="Historique du projet" :subtitle="project.active ? `Journal de bord de « ${project.active.nom} » uniquement` : ''">
    <RouterLink to="/admin" class="btn-ghost btn-sm" title="Journal général de toute l'application"><Icon name="layers" :size="14" /> Journal général</RouterLink>
  </PageHeader>

  <!-- Filtres : ligne 1 = type, ligne 2 = recherche + période -->
  <section class="card mb-5 space-y-3 px-4 py-3" aria-label="Filtres">
    <div class="-mx-1 overflow-x-auto px-1 pb-0.5">
      <div class="inline-flex min-w-max rounded-xl bg-slate-100 p-1" role="group" aria-label="Type d'entrée">
        <button v-for="t in TYPES" :key="t.k" type="button" :aria-pressed="type === t.k"
          class="inline-flex items-center gap-1.5 whitespace-nowrap rounded-lg px-3 py-1.5 text-sm font-medium transition focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-brand-600"
          :class="type === t.k ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-700 hover:text-slate-900'" @click="type = t.k">
          <Icon :name="t.i" :size="13" />{{ t.l }}
          <span class="rounded-full px-1.5 text-xs tabular-nums" :class="nb(t.k) ? 'bg-slate-200/70 text-slate-700' : 'text-slate-400'">{{ nb(t.k) }}</span>
        </button>
      </div>
    </div>

    <div class="flex flex-wrap items-center gap-2">
      <div class="relative min-w-52 flex-1 sm:max-w-sm">
        <label class="sr-only" for="h-q">Rechercher dans l'historique</label>
        <Icon name="search" :size="14" class="pointer-events-none absolute left-3 top-1/2 -translate-y-1/2 text-slate-400" />
        <input id="h-q" v-model="q" type="search" placeholder="Rechercher (tâche, auteur, mot-clé…)" class="input w-full! pl-9!" autocomplete="off" />
      </div>

      <div class="ml-auto flex flex-wrap items-center gap-2" role="group" aria-label="Période">
        <button type="button" :aria-pressed="jour === aujourdhui"
          class="btn-sm rounded-xl border px-3 py-1.5 text-sm font-medium transition"
          :class="jour === aujourdhui ? 'border-slate-900 bg-slate-900 text-white' : 'border-slate-300 bg-white text-slate-700 hover:border-brand-300'" @click="choisirAujourdhui">Aujourd'hui</button>
        <button type="button" :aria-pressed="sept"
          class="btn-sm rounded-xl border px-3 py-1.5 text-sm font-medium transition"
          :class="sept ? 'border-slate-900 bg-slate-900 text-white' : 'border-slate-300 bg-white text-slate-700 hover:border-brand-300'" @click="choisirSept">7 derniers jours</button>
        <label class="sr-only" for="h-jour">Date précise</label>
        <input id="h-jour" v-model="jour" type="date" class="input w-auto!" :max="aujourdhui" />
        <button v-if="filtresActifs" type="button" class="btn-ghost btn-sm" @click="reinitialiser"><Icon name="x" :size="13" /> Réinitialiser</button>
      </div>
    </div>
  </section>

  <!-- Erreur avec action de reprise -->
  <div v-if="err" class="mb-4 flex flex-wrap items-center gap-3 rounded-xl border border-red-200 bg-red-50 p-3 text-sm text-red-800" role="alert">
    <span class="min-w-0 flex-1">Impossible de charger l'historique : {{ err }}</span>
    <button type="button" class="btn-ghost btn-sm" @click="load"><Icon name="refresh" :size="13" /> Réessayer</button>
  </div>

  <!-- Chargement initial : squelette plutôt qu'un simple spinner -->
  <div v-if="!charge" class="space-y-3" role="status" aria-live="polite">
    <span class="sr-only">Chargement de l'historique…</span>
    <div class="card divide-y divide-line" aria-hidden="true">
      <div v-for="n in 5" :key="n" class="flex animate-pulse items-start gap-4 px-5 py-3.5">
        <span class="size-8 shrink-0 rounded-xl bg-slate-100" />
        <div class="flex-1 space-y-2 py-1"><div class="h-3 rounded bg-slate-100" :style="{ width: `${85 - n * 8}%` }" /><div class="h-2.5 w-1/4 rounded bg-slate-100" /></div>
      </div>
    </div>
  </div>

  <div v-else-if="!visibles.length" class="card">
    <EmptyState v-if="filtresActifs" icon="search" title="Aucun résultat" text="Aucune entrée ne correspond à ces filtres. Élargissez la période, changez de type ou modifiez la recherche.">
      <button type="button" class="btn-ghost btn-sm" @click="reinitialiser"><Icon name="x" :size="13" /> Réinitialiser les filtres</button>
    </EmptyState>
    <EmptyState v-else icon="history" title="Aucune entrée" text="Rien n'a été enregistré pour ce projet. Les changements du CRM, les décisions et les rapports apparaîtront ici." />
  </div>

  <!-- Chronologie par jour -->
  <div v-else class="space-y-8 transition-opacity" :class="maj ? 'opacity-60' : ''" :aria-busy="maj">
    <p class="sr-only" role="status" aria-live="polite">{{ visibles.length }} entrée{{ visibles.length > 1 ? 's' : '' }} affichée{{ visibles.length > 1 ? 's' : '' }}</p>
    <section v-for="g in groupes" :key="g.cle" :aria-label="g.jourLib">
      <h2 class="mb-3 flex items-center gap-3 text-sm font-semibold capitalize text-slate-700">
        <span>{{ g.jourLib }}</span><span class="h-px flex-1 bg-line" />
        <span class="text-xs font-medium normal-case tabular-nums text-slate-500">{{ g.items.length }} entrée{{ g.items.length > 1 ? 's' : '' }}</span>
      </h2>
      <ol class="card divide-y divide-line">
        <li v-for="(e, i) in g.items" :key="e.date + i" class="flex items-start gap-4 px-5 py-3.5 transition-colors hover:bg-slate-50/70">
          <span class="mt-0.5 grid size-8 shrink-0 place-items-center rounded-xl" :class="meta(e.type).badge" :title="meta(e.type).l">
            <Icon :name="meta(e.type).i" :size="15" /><span class="sr-only">{{ meta(e.type).l }}</span>
          </span>
          <div class="min-w-0 flex-1">
            <p class="break-anywhere text-sm leading-relaxed text-slate-900">
              <template v-for="(m, k) in morceaux(e.texte)" :key="k"><RouterLink v-if="m.id" :to="`/tickets/${m.id}`" class="rounded bg-brand-50 px-1 font-semibold text-brand-700 hover:underline focus-visible:outline-2 focus-visible:outline-brand-600">{{ m.t }}</RouterLink><template v-else>{{ m.t }}</template></template>
            </p>
            <p class="mt-0.5 text-xs text-slate-500">
              <span class="font-medium text-slate-600">{{ e.auteur }}</span>
              <span class="sm:hidden"> · {{ heure(e.date) }}</span>
            </p>
          </div>
          <!-- Heure + ancienneté : une seule colonne, au lieu de trois répétitions de la date -->
          <div class="hidden shrink-0 text-right sm:block" :title="fmtDateTime(e.date)">
            <p class="text-sm font-medium tabular-nums text-slate-700">{{ heure(e.date) }}</p>
            <p class="text-xs text-slate-500">{{ ilYa(e.date) }}</p>
          </div>
        </li>
      </ol>
    </section>
  </div>
</template>