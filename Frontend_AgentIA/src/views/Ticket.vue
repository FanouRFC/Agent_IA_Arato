<script setup lang="ts">
import { computed, ref } from 'vue'
import { RouterLink, useRoute } from 'vue-router'
import { api, fmtDate, photoCrm, post, put, RISQUE, STATUT, tid } from '@/services/api'
import { usePolling } from '@/composables/usePolling'
import { useProjectStore } from '@/stores/project'
import { useToastStore } from '@/stores/toast'
import Avatar from '@/components/Avatar.vue'
import ConfirmModal from '@/components/ConfirmModal.vue'
import Icon from '@/components/Icon.vue'
import SituationBadge from '@/components/SituationBadge.vue'
import StatutBadge from '@/components/StatutBadge.vue'
import { useAuthStore } from '@/stores/auth'

const auth = useAuthStore()
/** Lecture seule : ticket fermé OU utilisateur qui n'est pas haut responsable. */
const peutModifier = computed(() => auth.isHautResponsable)
const verrouille = computed(() => !peutModifier.value || d.value?.ticket?.statut === 'ferme')

const id = Number(useRoute().params.id)
const toast = useToastStore()
const project = useProjectStore()
const d = ref<any>(null), err = ref(''), syn = ref<any>(null)
const nouvelle = ref(''), motif = ref(''), confirm = ref(false), busy = ref(false)
const confirmCloture = ref(false), busyCloture = ref(false)
const criteres = computed<string[]>(() => d.value?.criteres_acceptation ?? [])
const valides = computed<boolean[]>(() => d.value?.criteres_valides ?? [])
const nbValides = computed(() => valides.value.filter(Boolean).length)
const pctCrit = computed(() => (criteres.value.length ? Math.round((nbValides.value / criteres.value.length) * 100) : 0))
/** Clôture visible UNIQUEMENT si l'avancement CRM est à 100 % ET tous les critères sont cochés (règle vérifiée aussi par le serveur). */
const aCloturer = computed(() => !!d.value?.cloturable)
const busyCritere = ref(false)
async function cocher(i: number, valide: boolean) {
  if (!peutModifier.value || busyCritere.value || d.value?.ticket?.statut === 'ferme') return
  busyCritere.value = true
  try { await put(`/tickets/${id}/criteres/${i}/validation`, { valide }); await load() } catch (e: any) { toast.err(e.message) }
  busyCritere.value = false
}
/** Clôture : décision du haut responsable, jamais automatique. */
async function cloturer() {
  if (!peutModifier.value) return
  busyCloture.value = true
  try {
    await post(`/tickets/${id}/cloture`)
    toast.ok('Clôture validée : le ticket est fermé.')
    confirmCloture.value = false
    await load()
  } catch (e: any) { toast.err(e.message); confirmCloture.value = false }
  busyCloture.value = false
}

async function load() {
  try { d.value = await api(`/tickets/${id}/analyse`); err.value = '' } catch (e: any) { err.value = e.message }
  if (project.activeId) { try { syn.value = await api(`/projets/${project.activeId}/synthese`) } catch { /* facultatif */ } }
}
const iso = (n: Date) => `${n.getFullYear()}-${String(n.getMonth() + 1).padStart(2, '0')}-${String(n.getDate()).padStart(2, '0')}`
/** Date du jour (heure locale) : aucune échéance antérieure ne peut être choisie. */
const aujourdhui = iso(new Date())
const RAPIDES = [{ j: 1, l: '+1 jour' }, { j: 3, l: '+3 jours' }, { j: 7, l: '+1 semaine' }]
/** Raccourci de report : à partir de l'échéance actuelle (ou d'aujourd'hui si elle est passée). */
function rapide(j: number) {
  const base = new Date(String(d.value?.ticket?.echeance).slice(0, 10) + 'T00:00:00')
  const dep = base.getTime() > Date.now() ? base : new Date()
  dep.setDate(dep.getDate() + j)
  nouvelle.value = iso(dep)
}
const decalage = computed(() => {
  if (!nouvelle.value || !d.value) return null
  const a0 = new Date(String(d.value.ticket.echeance).slice(0, 10) + 'T00:00:00')
  return Math.round((+new Date(nouvelle.value + 'T00:00:00') - +a0) / 86400000)
})
async function changeEcheance() {
  if (!peutModifier.value) return
  if (nouvelle.value && nouvelle.value < aujourdhui) { toast.err("La nouvelle échéance ne peut pas être antérieure à aujourd'hui."); confirm.value = false; return }
  busy.value = true
  try {
    await put(`/tickets/${id}/echeance`, { nouvelle_date: nouvelle.value, motif: motif.value })
    toast.ok('Échéance modifiée et inscrite au journal.')
    nouvelle.value = motif.value = ''
    confirm.value = false
    await load()
    setTimeout(load, 2500)
  } catch (e: any) { toast.err(e.message); confirm.value = false }
  busy.value = false
}
usePolling(load, 5000)

// Chronologie unique : statuts, motifs (attente / retard) et avancements déclarés
const chrono = computed(() => {
  if (!d.value) return []
  const ev: any[] = []
  for (const h of d.value.historique.statuts) ev.push({ date: h.date, kind: h.type_motif ?? 'statut', h })
  for (const a of d.value.historique.avancements) ev.push({ date: a.date, kind: 'avancement', a })
  return ev.sort((x, y) => +new Date(y.date) - +new Date(x.date))
})
const nbAttentes = computed(() => d.value?.historique.statuts.filter((h: any) => h.type_motif === 'attente').length ?? 0)

/** Cloche : ce que la synthèse de l'agent contient sur CETTE tâche. */
const signaux = computed(() => {
  const l: string[] = []
  const nbReco = (syn.value?.recommandations ?? []).filter((r: any) => r.id_ticket === id).length || (d.value?.recommandations ?? []).filter((r: any) => !r.decision).length
  if (nbReco) l.push(`${nbReco} recommandation${nbReco > 1 ? 's' : ''} à décider`)
  const p = (syn.value?.synthese?.priorites ?? []).find((x: any) => x.id === id)
  if (p) l.push(`Priorité n° ${p.rang ?? ''}`.trim() + (p.raisons?.[0] ? ` · ${p.raisons[0]}` : ''))
  const r = (syn.value?.synthese?.risques ?? []).find((x: any) => x.id === id)
  if (r) l.push(`Prédiction : risque ${r.risque === 'eleve' ? 'élevé' : 'modéré'}`)
  return l
})
const paragraphes = computed(() => String(d.value?.ticket?.description ?? '').split(/\n+/).map((p: string) => p.trim()).filter(Boolean))
const ACCENT: Record<string, string> = { en_retard: '#E8503A', a_surveiller: '#E9A23B', ferme: '#8A9BB5' }
const accent = computed(() => ACCENT[d.value?.calculs?.situation] ?? '#2A9D8F')
const a = computed(() => d.value?.analyse)
const KIND: Record<string, { bg: string; ico: string; lib: string }> = {
  statut: { bg: '#163A8A', ico: 'check', lib: 'Statut' },
  avancement: { bg: '#2A9D8F', ico: 'activity', lib: 'Avancement' },
  attente: { bg: '#E9A23B', ico: 'clock', lib: 'Mise en attente' },
  retard: { bg: '#E8503A', ico: 'alert', lib: 'Retard' },
}
const FILTRES = [
  { k: 'tout', l: 'Tout', vide: 'Aucun événement enregistré.' },
  { k: 'statut', l: 'Statuts', vide: 'Aucun changement de statut enregistré.' },
  { k: 'avancement', l: 'Avancements', vide: "Aucune mise à jour d'avancement enregistrée." },
  { k: 'attente', l: 'Attentes', vide: "Ce ticket n'a jamais été mis en attente." },
  { k: 'retard', l: 'Retards', vide: "Aucun motif de retard n'a été renseigné pour ce ticket." },
]
const filtre = ref('tout')
const recentD = ref(true)
const toutVoir = ref(false)
const LIMITE = 8
const garde = (e: any, k: string) => k === 'tout' || e.kind === k
const vus = computed(() => { const l = chrono.value.filter((e) => garde(e, filtre.value)); return recentD.value ? l : [...l].reverse() })
const vusAff = computed(() => (toutVoir.value ? vus.value : vus.value.slice(0, LIMITE)))
const nb = (k: string) => chrono.value.filter((e) => garde(e, k)).length
const videMsg = computed(() => FILTRES.find((f) => f.k === filtre.value)?.vide ?? '')
const jourLabel = (s: string) => {
  const j = new Date(s); j.setHours(0, 0, 0, 0)
  const t = new Date(); t.setHours(0, 0, 0, 0)
  const diff = Math.round((+t - +j) / 86400000)
  return diff === 0 ? "Aujourd'hui" : diff === 1 ? 'Hier' : fmtDate(s)
}
const jourSous = (s: string) => new Date(s).toLocaleDateString('fr-FR', { weekday: 'long' })
const groupes = computed(() => {
  const m = new Map<string, { label: string; sous: string; items: any[] }>()
  for (const e of vusAff.value) {
    const k = String(e.date).slice(0, 10)
    if (!m.has(k)) m.set(k, { label: jourLabel(e.date), sous: jourSous(e.date), items: [] })
    m.get(k)!.items.push(e)
  }
  return [...m.values()]
})
const heure = (s: string) => new Date(s).toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' })
const ETAPES = [{ k: 'nouveau', l: 'Nouveau' }, { k: 'ouvert', l: 'Ouvert' }, { k: 'en_cours', l: 'En cours' }, { k: 'ferme', l: 'Fermé' }]
const etapeCourante = computed(() => { const st = d.value?.ticket.statut; const i = ETAPES.findIndex((x) => x.k === (st === 'en_attente' ? 'en_cours' : st)); return i < 0 ? 0 : i })
const enAttente = computed(() => d.value?.ticket.statut === 'en_attente')
const fait = (i: number) => i < etapeCourante.value || (i === etapeCourante.value && d.value?.ticket.statut === 'ferme')
const dateEtape = (k: string) => {
  const h = d.value?.historique.statuts.filter((x: any) => x.statut === k && !x.type_motif).sort((x: any, y: any) => +new Date(x.date) - +new Date(y.date))[0]
  return h ? fmtDate(h.date) : ''
}

/* Classes Tailwind réutilisées (chaînes complètes pour que Tailwind les détecte) */
const K = {
  card: 'rounded-2xl border border-[#DDE6F0] bg-white shadow-[0_1px_2px_rgba(11,31,77,.04),0_8px_24px_-14px_rgba(11,31,77,.14)] dark:border-[#263558] dark:bg-[#121C33]',
  ink: 'text-[#0B1F4D] dark:text-[#E8EEFB]',
  muted: 'text-[#5D6F8F] dark:text-[#9FB0D0]',
  mist: 'bg-[#F2F6FA] dark:bg-[#17233F]',
  soft: 'bg-[#E6EEF8] dark:bg-[#1D2C4D]',
  line: 'border-[#DDE6F0] dark:border-[#263558]',
  ico: 'grid size-9 shrink-0 place-items-center rounded-[10px] bg-gradient-to-br from-[#163A8A] via-[#1F7AA0] to-[#5BBB8C] text-white',
  h2: 'display text-[1.0625rem] font-semibold text-[#0B1F4D] dark:text-[#E8EEFB]',
  champ: 'w-full rounded-[10px] border border-[#DDE6F0] bg-white px-3 py-2 text-sm text-[#0B1F4D] outline-none transition focus:border-[#2A9D8F] focus:ring-4 focus:ring-[#2A9D8F]/20 dark:border-[#263558] dark:bg-[#121C33] dark:text-[#E8EEFB]',
}
</script>

<template>
  <div class="mx-auto w-full max-w-6xl pb-12 text-[#0B1F4D] dark:text-[#E8EEFB]">
    <nav class="mb-4 flex items-center gap-2 text-[13px]" :class="K.muted" aria-label="Fil d'Ariane">
      <RouterLink to="/tableau" class="inline-flex items-center gap-1 rounded-full py-1 pl-1.5 pr-2.5 font-semibold text-[#1F5FA8] transition hover:bg-[#E6EEF8] dark:text-[#7FA9D6] dark:hover:bg-[#1D2C4D]"><Icon name="left" :size="15" /> Tableau de bord</RouterLink>
      <span aria-hidden="true">/</span><span class="font-semibold" :class="K.ink">{{ tid(id) }}</span>
    </nav>

    <div v-if="err" class="mb-4 flex flex-wrap items-center gap-3 rounded-xl border border-red-200 bg-red-50 p-4 text-sm text-red-800" role="alert">
      <Icon name="alert" :size="16" /><span class="flex-1">{{ err }}</span>
      <button class="btn-secondary btn-sm" @click="load">Réessayer</button>
    </div>

    <template v-if="d">
      <!-- CARTE PRINCIPALE -->
      <header class="relative mb-5 overflow-hidden px-5 pb-6 pt-7 sm:px-7" :class="K.card">
        <span class="absolute inset-x-0 top-0 h-1.5 bg-gradient-to-r from-[#163A8A] via-[#1F7AA0] to-[#5BBB8C]" aria-hidden="true" />

        <div class="flex flex-wrap items-start justify-between gap-6">
          <div class="min-w-0 flex-1">
            <div class="flex flex-wrap items-center gap-2">
              <span class="rounded-lg bg-[#0B1F4D] px-2.5 py-1 text-xs font-bold tabular-nums text-white">{{ tid(id) }}</span>
              <StatutBadge :statut="d.ticket.statut" />
              <SituationBadge :situation="d.calculs.situation" :label="d.calculs.libelle" />
              <span v-if="a" :class="RISQUE[a.risque]?.cls ?? 'badge-slate'">{{ RISQUE[a.risque]?.label ?? a.risque }}</span>
            </div>
            <h1 class="display mt-3.5 max-w-3xl text-balance text-2xl font-bold leading-tight tracking-tight sm:text-[2rem]">{{ d.ticket.titre }}</h1>
          </div>

          <div class="flex items-center gap-4">
            <!-- Cloche : visible au survol ET au clavier -->
            <div v-if="signaux.length" class="group relative">
              <RouterLink to="/situation" class="relative grid size-11 place-items-center rounded-[14px] text-[#163A8A] transition hover:bg-[#163A8A] hover:text-white focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#2A9D8F] dark:text-[#8FB0FF]" :class="K.soft"
                :aria-label="`L'agent a ${signaux.length} signal${signaux.length > 1 ? 'aux' : ''} sur cette tâche : ouvrir la synthèse`">
                <Icon name="bell" :size="20" />
                <span class="absolute -right-1.5 -top-1.5 grid h-5 min-w-5 place-items-center rounded-full border-2 border-white bg-[#2A9D8F] px-1 text-[11px] font-bold text-white dark:border-[#121C33]">{{ signaux.length }}</span>
              </RouterLink>
              <div class="pointer-events-none absolute right-0 top-[calc(100%+10px)] z-50 w-72 -translate-y-1 rounded-xl bg-[#0B1F4D] p-3.5 text-[13px] text-white opacity-0 shadow-xl transition group-focus-within:translate-y-0 group-focus-within:opacity-100 group-hover:translate-y-0 group-hover:opacity-100" role="tooltip">
                <b>Dans la synthèse de l'agent</b>
                <ul class="mt-1.5 grid gap-1 text-[#CFE0F5]"><li v-for="s in signaux" :key="s">{{ s }}</li></ul>
              </div>
            </div>

            <!-- Anneau d'avancement -->
            <div class="relative grid size-28 place-items-center drop-shadow-[0_4px_10px_rgba(42,157,143,.25)]">
              <svg viewBox="0 0 80 80" class="size-full -rotate-90" role="img" :aria-label="`Avancement ${d.ticket.avancement_declare} %`">
                <circle cx="40" cy="40" r="32" fill="none" class="stroke-[#E3EBF4] dark:stroke-[#263558]" stroke-width="7" />
                <circle cx="40" cy="40" r="32" fill="none" class="stroke-[#2A9D8F]" stroke-width="7" stroke-linecap="round"
                  :stroke-dasharray="201" :stroke-dashoffset="201 - (201 * d.ticket.avancement_declare) / 100" style="transition: stroke-dashoffset 900ms ease" />
              </svg>
                
              <div class="absolute text-center leading-none">
                <b class="display text-[1.75rem] font-bold tabular-nums">{{ d.ticket.avancement_declare }}<small class="ml-px text-xs font-semibold" :class="K.muted">%</small></b>
                <span class="mt-1 block text-[11px]" :class="K.muted">avancement</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Cycle de vie -->
        <ol class="mb-6 mt-7 flex border-t pt-5" :class="K.line" aria-label="Cycle de vie du ticket">
          <li v-for="(e, i) in ETAPES" :key="e.k" class="relative grid flex-1 justify-items-center gap-0.5 text-center" :aria-current="i === etapeCourante ? 'step' : undefined">
            <span v-if="i > 0" class="absolute right-1/2 top-[13px] h-[3px] w-full rounded-full"
              :class="fait(i - 1) || i === etapeCourante ? 'bg-gradient-to-r from-[#1F5FA8] to-[#2A9D8F]' : 'bg-[#DDE6F0] dark:bg-[#263558]'" aria-hidden="true" />
            <span class="relative z-10 grid size-7 place-items-center rounded-full border-2 text-xs font-bold"
              :class="fait(i) ? 'border-transparent bg-gradient-to-br from-[#1F5FA8] to-[#2A9D8F] text-white'
                : i === etapeCourante && enAttente ? 'border-[#E9A23B] bg-white text-[#B97709] shadow-[0_0_0_5px_rgba(233,162,59,.18)] dark:bg-[#121C33]'
                : i === etapeCourante ? 'border-[#2A9D8F] bg-white text-[#2A9D8F] shadow-[0_0_0_5px_rgba(42,157,143,.16)] dark:bg-[#121C33]'
                : 'border-[#DDE6F0] bg-white text-[#5D6F8F] dark:border-[#263558] dark:bg-[#121C33] dark:text-[#9FB0D0]'">
              <Icon v-if="fait(i)" name="check" :size="12" /><Icon v-else-if="i === etapeCourante && enAttente" name="clock" :size="12" /><template v-else>{{ i + 1 }}</template></span>
            <span class="text-[13px] font-semibold max-sm:text-[11px]" :class="fait(i) || i === etapeCourante ? K.ink : K.muted">{{ i === etapeCourante && enAttente ? 'En attente' : e.l }}</span>
            <span class="min-h-4 text-xs" :class="K.muted">{{ dateEtape(e.k) }}</span>
          </li>
        </ol>

        <!-- Situation : explication de l'agent -->
        <div v-if="a?.analyse" class="mb-6 max-w-3xl rounded-xl border-l-4 border-[#2A9D8F] bg-gradient-to-r from-[#EAF6F3] to-[#F2F7FB] px-4 py-3.5 text-[0.9rem] leading-relaxed text-[#1D3358] dark:from-[#4DB8A1]/15 dark:to-[#7FA9D6]/10 dark:text-[#C3D0EA]">
          <p class="mb-1 flex items-center gap-1.5 text-[13px] font-bold text-[#2A9D8F]"><Icon name="activity" :size="14" /> Situation</p>
          <p>{{ a.analyse }}</p>
        </div>

        <!-- Faits clés -->
        <dl class="grid grid-cols-1 overflow-hidden rounded-xl border sm:grid-cols-2 lg:grid-cols-4" :class="[K.line, K.mist]">
          <div class="min-w-0 border-t px-4 py-3.5 first:border-t-0 sm:border-l sm:border-t-0 sm:first:border-l-0 max-lg:sm:nth-[n+3]:border-t max-lg:sm:nth-[3]:border-l-0" :class="K.line">
            <dt class="mb-1.5 flex items-center gap-1.5 text-xs font-semibold" :class="K.muted"><Icon name="clock" :size="14" /> Échéance</dt>
            <dd class="text-[0.9rem] font-semibold">{{ fmtDate(d.ticket.echeance) }}<small class="block text-xs font-medium" :class="K.muted">{{ d.calculs.libelle }}</small></dd>
          </div>
          <div class="min-w-0 border-t px-4 py-3.5 sm:border-l sm:border-t-0 max-lg:sm:nth-[n+3]:border-t" :class="K.line">
            <dt class="mb-1.5 flex items-center gap-1.5 text-xs font-semibold" :class="K.muted"><Icon name="user" :size="14" /> Membres</dt>
            <dd v-if="d.membres.length" class="flex items-center gap-2.5 text-[0.9rem] font-semibold"><span class="flex -space-x-2"><Avatar v-for="m in d.membres" :key="m.id" :nom="m.nom" :src="photoCrm(m.photo)" :size="28" ring /></span><span class="truncate">{{ d.membres.map((m: any) => m.nom).join(', ') }}</span></dd>
            <dd v-else class="text-sm" :class="K.muted">Aucun membre rattaché</dd>
          </div>
          <div class="min-w-0 border-t px-4 py-3.5 sm:border-l-0 lg:border-l lg:border-t-0 max-lg:sm:nth-[n+3]:border-t" :class="K.line">
            <dt class="mb-1.5 flex items-center gap-1.5 text-xs font-semibold" :class="K.muted"><Icon name="link" :size="14" /> Dépend de</dt>
            <dd class="flex flex-wrap gap-1.5"><template v-if="d.depend_de.length"><RouterLink v-for="x in d.depend_de" :key="x.id" :to="`/tickets/${x.id}`" class="badge-slate transition hover:brightness-95">{{ tid(x.id) }}</RouterLink></template><span v-else class="text-sm" :class="K.muted">Aucune dépendance</span></dd>
          </div>
          <div class="min-w-0 border-t px-4 py-3.5 sm:border-l sm:border-t-0 max-lg:sm:nth-[n+3]:border-t" :class="K.line">
            <dt class="mb-1.5 flex items-center gap-1.5 text-xs font-semibold" :class="K.muted"><Icon name="alert" :size="14" /> Bloque</dt>
            <dd class="flex flex-wrap gap-1.5"><template v-if="d.bloque.length"><RouterLink v-for="x in d.bloque" :key="x.id" :to="`/tickets/${x.id}`" class="badge-amber transition hover:brightness-95">{{ tid(x.id) }}</RouterLink></template><span v-else class="text-sm" :class="K.muted">Aucune tâche bloquée</span></dd>
          </div>
        </dl>
      </header>

      <!-- CLÔTURE : décision humaine -->
      <section v-if="aCloturer" class="mb-5 rounded-2xl border-2 border-transparent bg-[linear-gradient(#fff,#fff),linear-gradient(135deg,#163A8A,#1F7AA0,#5BBB8C)] [background-clip:padding-box,border-box] [background-origin:border-box] p-6 dark:bg-[linear-gradient(#121C33,#121C33),linear-gradient(135deg,#163A8A,#1F7AA0,#5BBB8C)]" aria-labelledby="t-clo">
        <div class="flex flex-wrap items-center justify-between gap-4">
          <div class="flex min-w-64 flex-1 items-start gap-3">
            <span :class="K.ico"><Icon name="check" :size="17" /></span>
            <div>
              <h2 id="t-clo" :class="K.h2">Cette tâche peut être clôturée</h2>
              <p class="mt-0.5 text-[13px]" :class="K.muted">Avancement à 100 % et {{ criteres.length }} critère{{ criteres.length > 1 ? 's' : '' }} validé{{ criteres.length > 1 ? 's' : '' }}. Le ticket reste « {{ STATUT[d.ticket.statut] }} » tant que vous ne validez pas la clôture.</p>
            </div>
          </div>
          <button class="btn-primary" :disabled="!peutModifier"
            :title="peutModifier ? '' : 'Réservé au haut responsable'"
            @click="confirmCloture = true">Clôturer la tâche
          </button>
        </div>
      </section>

      <!-- CRITÈRES D'ACCEPTATION -->
      <section class="mb-5 p-5 sm:p-6" :class="K.card" aria-labelledby="t-crit">
        <header class="mb-4 flex items-center gap-3.5 border-b pb-4" :class="K.line">
          <span :class="K.ico"><Icon name="check" :size="17" /></span>
          <div class="min-w-0 flex-1"><h2 id="t-crit" :class="K.h2">Critères d'acceptation</h2><p class="mt-0.5 text-[13px]" :class="K.muted">Conditions vérifiables pour considérer la tâche comme terminée</p></div>
          <span class="rounded-full px-2.5 py-0.5 text-xs font-bold tabular-nums text-[#163A8A] dark:text-[#8FB0FF]" :class="K.soft" :title="`${nbValides} critère(s) validé(s) sur ${criteres.length}`">{{ nbValides }}/{{ criteres.length }}</span>
        </header>
        <div v-if="criteres.length" class="mb-4 h-1.5 overflow-hidden rounded-full" :class="K.soft" role="progressbar" :aria-valuenow="pctCrit" aria-valuemin="0" aria-valuemax="100" :aria-label="`${pctCrit} % des critères validés`">
          <div class="h-full rounded-full bg-gradient-to-r from-[#1F5FA8] to-[#5BBB8C] transition-all duration-500" :style="{ width: pctCrit + '%' }" />
        </div>
        <ul v-if="criteres.length" class="grid gap-2">
          <li v-for="(c, i) in criteres" :key="i">
            <label class="flex items-start gap-3 rounded-xl border px-4 py-3 transition"
              :class="[valides[i] ? 'border-[#BFE3D6] bg-[#F0FAF6] dark:border-[#2A9D8F]/40 dark:bg-[#2A9D8F]/10' : ['bg-white hover:border-[#1F5FA8] hover:bg-[#F2F6FA] dark:bg-[#121C33] dark:hover:bg-[#17233F]', K.line], (busyCritere || verrouille) ? 'cursor-not-allowed' : 'cursor-pointer']"
              :title="peutModifier ? '' : 'Réservé au haut responsable'">
              <input type="checkbox" class="mt-0.5 size-5 shrink-0 cursor-[inherit] accent-[#2A9D8F] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#2A9D8F]"
                :checked="valides[i]" :disabled="busyCritere || verrouille"
                :aria-label="'Critère ' + (i + 1) + ' validé'" @change="cocher(i, ($event.target as HTMLInputElement).checked)" />
              <p class="flex-1 text-[0.9rem] leading-normal" :class="valides[i] ? 'text-[#4A6B63] line-through decoration-[#2A9D8F]/50 dark:text-[#9FB0D0]' : K.ink">{{ c }}</p>
            </label>
          </li>
        </ul>
        <p v-else class="py-2 text-sm" :class="K.muted">Aucun critère défini pour cette tâche.</p>
        <p v-if="d.criteres_par_defaut" class="mt-3.5 text-xs italic" :class="K.muted">Critères proposés par défaut à partir de l'énoncé de la tâche.</p>
        <p v-if="d.critere_source" class="mt-2 text-xs italic" :class="K.muted">Source dans le cahier des charges : « {{ d.critere_source }} »</p>
      </section>

      <!-- DESCRIPTION et MODIFICATION côte à côte -->
      <section class="mb-5 p-5 sm:p-6" :class="K.card" aria-labelledby="t-desc">
          <header class="mb-4 flex items-center gap-3.5 border-b pb-4" :class="K.line"><span :class="K.ico"><Icon name="file" :size="17" /></span><div><h2 id="t-desc" :class="K.h2">Description de la tâche</h2><p class="mt-0.5 text-[13px]" :class="K.muted">Ce qui est attendu pour cette tâche</p></div></header>
          <div v-if="paragraphes.length" class="grid max-w-[68ch] gap-3">
            <p v-for="(p, i) in paragraphes" :key="i" class="leading-[1.7]" :class="i === 0 ? 'text-base font-medium ' + K.ink : 'text-[0.9rem] text-[#2C4166] dark:text-[#C3D0EA]'">{{ p }}</p>
          </div>
          <p v-else class="py-4 text-sm" :class="K.muted">Aucune description renseignée pour cette tâche.</p>
      </section>

      <section class="mb-5 p-5 sm:p-6" :class="K.card" aria-labelledby="t-mod">
          <header class="mb-4 flex items-center gap-3.5 border-b pb-4" :class="K.line"><span :class="K.ico"><Icon name="edit" :size="17" /></span><div><h2 id="t-mod" :class="K.h2">Modifier la tâche</h2><p class="mt-0.5 text-[13px]" :class="K.muted">Le changement d'échéance est inscrit au journal</p></div></header>
          <div class="flex items-center justify-between gap-4 rounded-xl border px-4 py-3.5 sm:max-w-md" :class="[K.line, K.mist]">
            <div><p class="text-xs font-semibold" :class="K.muted">Échéance actuelle</p><p class="display mt-0.5 text-xl font-bold">{{ fmtDate(d.ticket.echeance) }}</p></div>
            <SituationBadge :situation="d.calculs.situation" :label="d.calculs.libelle" />
          </div>
          <fieldset :disabled="verrouille" class="mt-5 grid gap-4 disabled:opacity-60 lg:grid-cols-[auto_minmax(0,1fr)_minmax(0,1.3fr)_auto] lg:items-start lg:gap-5">
            <div>
              <p class="mb-1.5 text-[13px] font-semibold">Décaler de</p>
              <div class="flex flex-wrap gap-1.5">
                <button v-for="r in RAPIDES" :key="r.j" type="button" class="rounded-full border bg-white px-3 py-1.5 text-[13px] font-semibold text-[#163A8A] transition hover:border-[#2A9D8F] hover:bg-[#E6EEF8] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#2A9D8F] dark:bg-[#121C33] dark:text-[#8FB0FF] dark:hover:bg-[#1D2C4D]" :class="K.line" @click="rapide(r.j)">{{ r.l }}</button>
              </div>
            </div>
            <div>
              <label for="ech" class="mb-1.5 block text-[13px] font-semibold">Ou choisir une date</label>
              <input id="ech" v-model="nouvelle" type="date" :class="K.champ" :min="aujourdhui" />
              <p v-if="decalage !== null && decalage !== 0 && nouvelle >= aujourdhui" class="mt-2 rounded-lg px-3 py-1.5 text-[13px]" :class="[K.soft, decalage < 0 && 'ring-1 ring-[#E9A23B]/50']">
                {{ fmtDate(d.ticket.echeance) }} → <b>{{ fmtDate(nouvelle) }}</b> ({{ decalage > 0 ? '+' : '' }}{{ decalage }} j)
              </p>
              <p v-if="nouvelle && nouvelle < aujourdhui" class="mt-1.5 text-xs text-red-700" role="alert">Choisissez une date à partir d'aujourd'hui.</p>
            </div>
            <div>
              <label for="mot" class="mb-1.5 block text-[13px] font-semibold">Motif <span class="font-normal" :class="K.muted">(obligatoire)</span></label>
              <input id="mot" v-model="motif" :class="K.champ" placeholder="Ex. dépendance externe non livrée" />
            </div>
            <button class="btn-primary w-full whitespace-nowrap lg:mt-[1.65rem] lg:w-auto"
            :disabled="!nouvelle || nouvelle < aujourdhui || motif.trim().length < 3" @click="confirm = true">Modifier l'échéance</button>
          </fieldset>
          <p v-if="d.ticket.statut === 'ferme'" class="mt-3 flex items-center gap-1.5 text-xs" :class="K.muted"><Icon name="lock" :size="12" /> Ticket fermé : l'échéance n'est plus modifiable.</p>
        </section>

      <!-- CHRONOLOGIE -->
      <section class="overflow-hidden" :class="K.card" aria-labelledby="t-chrono">
        <header class="flex flex-wrap items-center gap-3.5 px-5 pb-4 pt-5 sm:px-6">
          <span :class="K.ico"><Icon name="history" :size="17" /></span>
          <div class="min-w-0 flex-1">
            <h2 id="t-chrono" :class="K.h2">Chronologie du ticket</h2>
            <p class="mt-0.5 text-[13px]" :class="K.muted">{{ chrono.length }} événement{{ chrono.length > 1 ? 's' : '' }}<template v-if="nbAttentes"> · {{ nbAttentes }} mise{{ nbAttentes > 1 ? 's' : '' }} en attente</template></p>
          </div>
          <button type="button" class="rounded-full px-3 py-1.5 text-xs font-semibold text-[#163A8A] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#2A9D8F] dark:text-[#8FB0FF]" :class="K.soft" :title="recentD ? 'Du plus récent au plus ancien' : 'Du plus ancien au plus récent'" @click="recentD = !recentD">{{ recentD ? '↓ Récents d\'abord' : '↑ Anciens d\'abord' }}</button>
        </header>
        <div class="overflow-x-auto border-b px-5 pb-4 sm:px-6" :class="K.line">
          <div class="inline-flex gap-1 rounded-xl p-1" :class="K.soft" role="tablist" aria-label="Filtrer la chronologie">
            <button v-for="f in FILTRES" :key="f.k" type="button" role="tab" :aria-selected="filtre === f.k"
              class="inline-flex items-center gap-1.5 whitespace-nowrap rounded-[9px] px-3 py-1.5 text-[13px] font-semibold transition focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#2A9D8F]"
              :class="filtre === f.k ? 'bg-[#163A8A] text-white shadow-[0_2px_8px_-2px_rgba(22,58,138,.5)]' : K.muted + ' hover:text-[#0B1F4D] dark:hover:text-white'"
              @click="filtre = f.k; toutVoir = false">{{ f.l }}<b class="rounded-full px-1.5 text-[11px] tabular-nums" :class="filtre === f.k ? 'bg-white/20' : 'bg-[#0B1F4D]/10 dark:bg-white/10'">{{ nb(f.k) }}</b></button>
          </div>
        </div>
        <div class="p-5 sm:p-6">
          <template v-if="groupes.length">
            <div v-for="g in groupes" :key="g.label" class="[&+&]:mt-6">
              <p class="mb-3.5 flex items-baseline gap-2.5 text-[13px]" :class="K.muted"><b class="display text-[0.95rem] font-bold" :class="K.ink">{{ g.label }}</b><span class="capitalize">{{ g.sous }}</span></p>
              <ol class="grid">
                <li v-for="(e, i) in g.items" :key="g.label + i" class="relative grid grid-cols-[34px_1fr] gap-4 pb-4">
                  <span v-if="i < g.items.length - 1" class="absolute bottom-0.5 left-4 top-9 w-0.5 rounded-full bg-[#DDE6F0] dark:bg-[#263558]" aria-hidden="true" />
                  <span class="grid size-[34px] place-items-center rounded-full text-white ring-4 ring-white dark:ring-[#121C33]" :style="{ background: KIND[e.kind]!.bg }"><Icon :name="KIND[e.kind]!.ico" :size="15" /></span>
                  <div class="min-w-0 rounded-xl border px-4 py-2.5 text-sm text-[#2C4166] dark:text-[#C3D0EA]" :class="[K.line, K.mist]">
                    <div class="mb-0.5 flex items-center justify-between gap-2 text-xs font-bold text-[#163A8A] dark:text-[#8FB0FF]"><span>{{ KIND[e.kind]!.lib }}</span><time class="font-medium tabular-nums" :class="K.muted">{{ heure(e.date) }}</time></div>
                    <p v-if="e.kind === 'statut'">Passage à <b :class="K.ink">{{ STATUT[e.h.statut] ?? e.h.statut }}</b></p>
                    <template v-else-if="e.kind === 'avancement'">
                      <p>Avancement déclaré : <b :class="K.ink">{{ e.a.ancienne }} %</b> → <b :class="K.ink">{{ e.a.nouvelle }} %</b></p>
                      <div class="mt-2 h-1.5 overflow-hidden rounded-full bg-[#DBE5F1] dark:bg-[#263558]"><div class="h-full rounded-full bg-gradient-to-r from-[#1F5FA8] to-[#5BBB8C]" :style="{ width: e.a.nouvelle + '%' }" /></div>
                    </template>
                    <template v-else>
                      <p><b :class="K.ink">{{ e.kind === 'attente' ? "Motif d'attente" : 'Motif de retard' }}</b> · {{ e.h.motif }}</p>
                      <p v-if="e.h.date_resolution" class="mt-1 text-xs" :class="K.muted">Archivé le {{ fmtDate(e.h.date_resolution) }}</p>
                      <p v-else class="mt-1.5 inline-flex items-center gap-1 rounded-full bg-amber-50 px-2 py-0.5 text-xs font-medium text-amber-700"><Icon name="lock" :size="11" /> En cours (verrouillé)</p>
                    </template>
                  </div>
                </li>
              </ol>
            </div>
            <button v-if="vus.length > LIMITE" type="button" class="btn-secondary btn-sm mx-auto mt-4 flex" :aria-expanded="toutVoir" @click="toutVoir = !toutVoir">
              {{ toutVoir ? 'Voir moins' : `Voir les ${vus.length - LIMITE} autres événements` }}
              <Icon name="down" :size="14" class="transition-transform duration-300" :class="toutVoir && 'rotate-180'" />
            </button>
          </template>
          <div v-else class="py-10 text-center text-sm" :class="K.muted">
            <p>{{ videMsg }}</p>
            <button v-if="filtre !== 'tout' && chrono.length" type="button" class="btn-secondary btn-sm mt-3" @click="filtre = 'tout'">Afficher tous les événements ({{ chrono.length }})</button>
          </div>
        </div>
      </section>

      <ConfirmModal :open="confirmCloture" title="Valider la clôture du ticket" confirm-label="Clôturer" :busy="busyCloture" @confirm="cloturer" @cancel="confirmCloture = false">
        <p><b>{{ tid(id) }}</b> passera au statut « Fermé » (avancement déclaré : {{ d.ticket.avancement_declare }} %).</p>
        <p v-if="d.ticket.avancement_declare < 100" class="mt-1 text-amber-700">L'avancement déclaré n'est pas à 100 % : confirmez que le travail est bien terminé.</p>
        <p class="mt-1">Cette décision est inscrite au journal.</p>
      </ConfirmModal>

      <ConfirmModal :open="confirm" title="Confirmer le changement d'échéance" confirm-label="Modifier" :busy="busy" @confirm="changeEcheance" @cancel="confirm = false">
        <p>L'échéance de <b>{{ tid(id) }}</b> passera du <b>{{ fmtDate(d.ticket.echeance) }}</b> au <b>{{ fmtDate(nouvelle) }}</b>.</p>
        <p class="mt-1">Motif : « {{ motif }} ».</p>
      </ConfirmModal>
    </template>

    <div v-else-if="!err" class="space-y-4" role="status" aria-live="polite" aria-label="Chargement du ticket">
      <div class="h-88 animate-pulse rounded-2xl bg-[#E6EEF8] dark:bg-[#1D2C4D]" />
      <div class="grid gap-4 md:grid-cols-2"><div class="h-64 animate-pulse rounded-2xl bg-[#E6EEF8] dark:bg-[#1D2C4D]" /><div class="h-64 animate-pulse rounded-2xl bg-[#E6EEF8] dark:bg-[#1D2C4D]" /></div>
    </div>
  </div>
</template>