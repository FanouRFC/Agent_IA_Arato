<script setup lang="ts">
import { useConfirmStore } from '@/stores/confirm'
import { computed, onMounted, ref, watch } from "vue";
import { useRoute } from "vue-router";
import { api, fmtDateTime, photoCompte, post, put } from "@/services/api";
import { useAuthStore } from "@/stores/auth";
import { useToastStore } from "@/stores/toast";
import Avatar from "@/components/Avatar.vue";
import Icon from "@/components/Icon.vue";
import PageHeader from "@/components/PageHeader.vue";

const confirmer = useConfirmStore()
const toast = useToastStore();
const auth = useAuthStore();
const route = useRoute();
const tab = ref<"llm" | "comptes">(route.query.onglet === "comptes" ? "comptes" : "llm");
const TABS = [
  { k: "llm", l: "Modèle d'IA", i: "sparkles" },
  { k: "comptes", l: "Comptes", i: "user" },
] as const;
const llm = ref<{ hote: string; local: boolean; modele: string } | null>(null),
  chargement = ref(true);

// ----- Modèle d'IA : affichage du modèle actif (configuré côté serveur) + test de connexion -----
const test = ref<any>(null),
  testing = ref(false);

async function tester() {
  testing.value = true;
  test.value = null;
  try {
    test.value = await post("/admin/llm/test");
  } catch (e: any) {
    test.value = { ok: false, erreur: e.message };
  }
  testing.value = false;
}

// ----- Comptes responsables -----
const comptes = ref<any[]>([]);
const photoBusy = ref(false), fichierPhoto = ref<HTMLInputElement>();
async function choisirPhoto(e: Event) {
  const f = (e.target as HTMLInputElement).files?.[0];
  (e.target as HTMLInputElement).value = "";
  if (!f) return;
  if (!/^image\//.test(f.type)) return toast.err("Choisissez une image (PNG, JPEG, WebP ou GIF).");
  if (f.size > 5 * 1024 * 1024) return toast.err("Image trop lourde (5 Mo maximum).");
  photoBusy.value = true;
  try {
    const fd = new FormData();
    fd.append("fichier", f);
    const r = await api("/compte/photo", { method: "POST", body: fd });
    auth.photo = r.photo;
    toast.ok("Photo de profil enregistrée.");
    await chargerComptes();
  } catch (e: any) { toast.err(e.message); }
  photoBusy.value = false;
}
async function retirerPhoto() {
  if (!(await confirmer.ask({ title: 'Supprimer votre photo de profil ?', confirmLabel: 'Supprimer' }))) return;
  photoBusy.value = true;
  try {
    const r = await api("/compte/photo", { method: "DELETE" });
    auth.photo = r.photo;
    toast.ok("Photo de profil supprimée.");
    await chargerComptes();
  } catch (e: any) { toast.err(e.message); }
  photoBusy.value = false;
}
const moi = computed(() => comptes.value.find((c) => c.moi));
async function chargerComptes() {
  try {
    comptes.value = await api("/comptes");
  } catch (e: any) {
    toast.err(e.message);
  }
}
/** Active ou désactive un compte déjà accepté (compte principal uniquement). */
async function basculerCompte(c: any) {
  if (!(await confirmer.ask({
    title: c.actif ? 'Désactiver ce compte ?' : 'Réactiver ce compte ?',
    message: c.actif ? `${c.email} ne pourra plus se connecter.` : `${c.email} pourra de nouveau se connecter.`,
    confirmLabel: c.actif ? 'Désactiver' : 'Réactiver',
  }))) return;
  try {
    await put(`/comptes/${c.id}/actif`, { actif: !c.actif });
    toast.ok(c.actif ? "Compte désactivé." : "Compte réactivé.");
    await chargerComptes();
  } catch (e: any) {
    toast.err(e.message);
  }
}

// ----- Demandes d'inscription : à accepter ou refuser par le compte principal -----
const demandes = ref<any[]>([]),
  demandeBusy = ref<number | null>(null);
async function chargerDemandes() {
  if (!moi.value?.principal) { demandes.value = []; return; }
  try {
    demandes.value = await api("/comptes/demandes");
  } catch (e: any) {
    toast.err(e.message);
  }
}
async function traiterDemande(d: any, accepter: boolean) {
  if (!(await confirmer.ask({
    title: accepter ? 'Accepter cette inscription ?' : 'Refuser cette inscription ?',
    message: accepter
      ? `${d.email} pourra se connecter avec les mêmes droits que vous.`
      : `La demande de ${d.email} sera supprimée.`,
    confirmLabel: accepter ? 'Accepter' : 'Refuser',
  }))) return;
  demandeBusy.value = d.id;
  try {
    await post(`/comptes/${d.id}/${accepter ? 'accepter' : 'refuser'}`);
    toast.ok(accepter ? "Compte accepté." : "Demande refusée.");
    await chargerComptes();
    await chargerDemandes();
  } catch (e: any) {
    toast.err(e.message);
  }
  demandeBusy.value = null;
}

async function load() {
  await chargerComptes();
  chargerDemandes();
  try {
    llm.value = await api("/admin/llm");
  } catch (e: any) {
    toast.err(e.message);
  }
  chargement.value = false;
}

watch(() => route.query.onglet, (o) => { if (o === "comptes") tab.value = "comptes"; });
onMounted(load);
</script>

<template>
  <div class="mx-auto max-w-6xl">
    <PageHeader
      title="Administration"
      subtitle="Réglages généraux de toute l'application : modèle d'IA et comptes."
    />

    <!-- Onglets -->
    <div
      class="mb-6 inline-flex rounded-xl bg-slate-100 p-1"
      role="tablist"
      aria-label="Sections d'administration"
    >
      <button
        v-for="t in TABS"
        :key="t.k"
        role="tab"
        :aria-selected="tab === t.k"
        class="inline-flex items-center gap-2 rounded-lg px-4 py-2 text-sm font-medium transition focus-visible:outline-2 focus-visible:outline-brand-600 cursor-pointer"
        :class="
          tab === t.k
            ? 'bg-white text-slate-900 shadow-sm'
            : 'text-slate-500 hover:text-slate-800'
        "
        @click="tab = t.k"
      >
        <Icon :name="t.i" :size="15" />{{ t.l }}
        <span
          v-if="t.k === 'comptes' && demandes.length"
          class="badge-blue"
          :aria-label="`${demandes.length} demande(s) d'inscription`"
        >{{ demandes.length }}</span>
      </button>
    </div>

    <!-- Chargement -->
    <div v-if="chargement" class="card card-pad flex items-center gap-3" role="status" aria-live="polite">
      <Icon name="refresh" :size="18" class="animate-spin text-brand-600" />
      <p class="muted">Chargement de l'administration…</p>
    </div>

    <template v-else>
      <!-- Modèle d'IA -->
      <section v-show="tab === 'llm'" class="space-y-4">
        <div v-if="llm" class="card">
          <header class="flex flex-wrap items-center gap-4 border-b border-line px-6 py-5">
            <span class="grid size-11 place-items-center rounded-xl bg-brand-50 text-brand-600"
              ><Icon :name="llm.local ? 'server' : 'cloud'" :size="22"
            /></span>
            <div class="min-w-0 flex-1">
              <h2 class="card-title">Modèle d'IA en ligne</h2>
              <p class="muted mt-0.5">
                Fournisseur : <b class="font-semibold text-slate-700">{{ llm.hote }}</b>
              </p>
            </div>
            <div class="text-right">
              <p class="eyebrow">Modèle actif</p>
              <p class="mt-0.5 inline-flex items-center gap-2 text-sm font-semibold text-slate-900">
                <span class="live-dot size-2 rounded-full bg-emerald-500" />{{ llm.modele }}
              </p>
            </div>
          </header>

          <div class="flex flex-wrap items-center gap-4 p-6">
            <button class="btn-primary" :disabled="testing" @click="tester">
              <Icon :name="testing ? 'refresh' : 'activity'" :size="16" :class="testing && 'animate-spin'" />
              {{ testing ? "Test en cours…" : "Tester la connexion" }}
            </button>
            <p
              v-if="test?.ok"
              class="inline-flex items-center gap-2 rounded-lg bg-emerald-50 px-3 py-2 text-sm text-emerald-800"
              role="status"
            >
              <Icon name="check" :size="16" />Connexion réussie · {{ test.modele }} · {{ test.latence_ms }} ms
            </p>
            <p
              v-else-if="test"
              class="inline-flex items-center gap-2 rounded-lg bg-red-50 px-3 py-2 text-sm text-red-800"
              role="alert"
            >
              <Icon name="alert" :size="16" />{{ test.erreur }}
            </p>
          </div>
        </div>
        <div v-else class="card card-pad text-sm text-slate-500">
          Impossible de lire la configuration du modèle d'IA.
        </div>
      </section>

      <!-- Comptes -->
      <section v-show="tab === 'comptes'" class="space-y-4">
        <!-- Mon profil : photo de profil (ajout et modification) -->
        <div v-if="moi" class="card flex flex-wrap items-center gap-5 p-6">
          <div class="relative">
            <Avatar :nom="moi.email" :src="photoCompte(moi.photo)" :size="84" />
            <button type="button" class="absolute -bottom-1 -right-1 grid size-8 place-items-center rounded-full border-2 border-white bg-brand-600 text-white shadow transition hover:bg-brand-700 disabled:opacity-50"
              :disabled="photoBusy" aria-label="Modifier la photo de profil" @click="fichierPhoto?.click()"><Icon :name="photoBusy ? 'refresh' : 'camera'" :size="15" :class="photoBusy && 'animate-spin'" /></button>
            <input ref="fichierPhoto" type="file" accept="image/png,image/jpeg,image/webp,image/gif" class="sr-only" @change="choisirPhoto" />
          </div>
          <div class="min-w-0 flex-1">
            <h2 class="card-title">Mon profil</h2>
            <p class="mt-0.5 truncate text-sm text-slate-600">{{ moi.email }}</p>
            <p class="mt-1 text-xs text-slate-400">PNG, JPEG, WebP ou GIF · 5 Mo maximum. Le mot de passe se change dans « Paramètres ».</p>
            <div class="mt-3 flex flex-wrap gap-2">
              <button type="button" class="btn-secondary btn-sm" :disabled="photoBusy" @click="fichierPhoto?.click()"><Icon name="camera" :size="14" />{{ moi.photo ? "Modifier la photo" : "Ajouter une photo" }}</button>
              <button v-if="moi.photo" type="button" class="btn-ghost btn-sm" :disabled="photoBusy" @click="retirerPhoto"><Icon name="trash" :size="14" />Retirer</button>
            </div>
          </div>
        </div>

        <!-- Demandes d'inscription : visibles uniquement par le compte principal -->
        <div v-if="moi?.principal && demandes.length" class="card border-amber-200">
          <header class="flex flex-wrap items-center gap-3 border-b border-line px-6 py-4">
            <h2 class="card-title">Demandes d'inscription</h2>
            <span class="badge-blue">{{ demandes.length }}</span>
          </header>
          <ul class="divide-y divide-slate-100">
            <li v-for="d in demandes" :key="d.id" class="flex flex-wrap items-center gap-4 px-6 py-3.5">
              <Avatar :nom="d.email" :size="36" />
              <div class="min-w-0 flex-1">
                <p class="truncate text-sm font-medium text-slate-900">{{ d.email }}</p>
                <p class="text-xs text-slate-400">Demandé le {{ fmtDateTime(d.date_creation) }}</p>
              </div>
              <button class="btn-ghost btn-sm" :disabled="demandeBusy === d.id" @click="traiterDemande(d, false)"><Icon name="x" :size="14" />Refuser</button>
              <button class="btn-primary btn-sm" :disabled="demandeBusy === d.id" @click="traiterDemande(d, true)"><Icon name="check" :size="14" />Accepter</button>
            </li>
          </ul>
        </div>

        <div v-if="auth.isHautResponsable" class="card">
          <header class="flex flex-wrap items-center gap-3 border-b border-line px-6 py-4">
            <h2 class="card-title">Comptes responsables</h2>
            <span class="badge-slate">{{ comptes.length }}</span>
          </header>
          <p class="border-b border-line bg-slate-50/60 px-6 py-2.5 text-xs text-slate-500">
            Les nouvelles inscriptions apparaissent dans « Demandes d'inscription » et doivent être acceptées par le compte principal. Ici, vous pouvez désactiver ou réactiver un compte déjà accepté.
          </p>
          <ul class="divide-y divide-slate-100">
            <li v-for="c in comptes" :key="c.id" class="flex flex-wrap items-center gap-4 px-6 py-3.5">
              <Avatar :nom="c.email" :src="photoCompte(c.photo)" :size="36" />
              <div class="min-w-0 flex-1">
                <p class="truncate text-sm font-medium text-slate-900">{{ c.email }}
                  <span v-if="c.moi" class="badge-blue ml-2">Vous</span>
                  <span v-if="c.principal" class="badge-slate ml-2">Principal</span>
                </p>
                <p class="text-xs text-slate-400">Créé le {{ fmtDateTime(c.date_creation) }}</p>
              </div>
              <span :class="c.actif ? 'badge-green' : 'badge-slate'">{{ c.actif ? "Actif" : "Désactivé" }}</span>
              <button v-if="moi?.principal && !c.principal" :class="c.actif ? 'btn-secondary btn-sm' : 'btn-primary btn-sm'" @click="basculerCompte(c)">{{ c.actif ? "Désactiver" : "Réactiver" }}</button>
            </li>
          </ul>
        </div>
      </section>
    </template>
  </div>
</template>