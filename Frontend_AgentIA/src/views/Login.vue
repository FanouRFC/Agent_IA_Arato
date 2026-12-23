<script setup lang="ts">
import { ref } from "vue";
import { useRouter } from "vue-router";
import { post } from "@/services/api";
import { useAuthStore } from "@/stores/auth";
import { useProjectStore } from "@/stores/project";
import { useToastStore } from "@/stores/toast";
import Icon from "@/components/Icon.vue";
import PasswordInput from "@/components/PasswordInput.vue";

const router = useRouter();
const auth = useAuthStore();
const project = useProjectStore();
const toast = useToastStore();
const email = ref(""),
  mdp = ref(""),
  mdp2 = ref(""),
  err = ref(""),
  busy = ref(false);
const mode = ref<"login" | "oubli">("login");
function aller(m: "login" | "oubli") {
  mode.value = m;
  err.value = "";
  mdp.value = "";
  mdp2.value = "";
}

async function go() {
  err.value = "";
  busy.value = true;
  try {
    const r = await post("/auth/login", {
      email: email.value,
      mot_de_passe: mdp.value,
    });
    auth.setSession(r.token, r.email, r.role);
    project.select(null);
    if(auth.isChefDeProjet){
      await router.push("/");
    }
    else{
      await router.push("/projets");
    }
  } catch (e: any) {
    err.value = e.message;
  }
  busy.value = false;
}

async function oubli() {
  err.value = "";
  if (mdp.value.length < 8) {
    err.value = "Le mot de passe doit contenir au moins 8 caractères.";
    return;
  }
  if (mdp.value !== mdp2.value) {
    err.value = "Les deux mots de passe ne correspondent pas.";
    return;
  }
  busy.value = true;
  try {
    await post("/auth/mot-de-passe-oublie", {
      email: email.value,
      mot_de_passe: mdp.value,
      confirmation: mdp2.value,
    });
    toast.ok("Mot de passe modifié. Vous pouvez vous connecter.");
    aller("login");
  } catch (e: any) {
    err.value = e.message;
  }
  busy.value = false;
}

const POINTS = [
  { ico: "file", t: "Cahier des charges", d: "L'IA propose, vous validez." },
  { ico: "activity", t: "Suivi en direct", d: "Synchronisé avec le CRM." },
  { ico: "shield", t: "Chiffres sûrs", d: "Calculés par le programme." },
];
</script>

<template>
  <div
    class="theme-clair relative flex min-h-dvh items-center justify-center bg-gradient-to-br from-[#1F265E] via-[#1B4385] to-[#4A9081] px-4 py-6"
  >
    <!-- Décor de fond -->
    <div
      class="pointer-events-none absolute inset-0 overflow-hidden"
      aria-hidden="true"
    >
      <div
        class="absolute inset-0 opacity-[.15]"
        style="
          background-image: radial-gradient(#fff 1px, transparent 1px);
          background-size: 26px 26px;
        "
      />
      <div
        class="absolute -left-24 -top-24 size-96 rounded-full bg-[#82E5C3]/20 blur-3xl"
      />
      <div
        class="absolute -bottom-32 -right-20 size-[28rem] rounded-full bg-[#4F9FD6]/25 blur-3xl"
      />
    </div>

    <!-- Carte unique : tout est dedans -->
    <main
      class="rise relative w-full max-w-lg overflow-hidden rounded-3xl bg-white shadow-2xl shadow-[#10163f]/40"
    >
      <!-- En-tête de marque -->
      <header
        class="flex items-center gap-4 border-b-3 border-slate-100 bg-white px-7 py-5 sm:px-9 dark:border-slate-700 dark:bg-slate-900"
      >
        <img
          src="../assets/img/logo.png"
          alt="Logo TaskPilot"
          class="size-16 shrink-0 select-none object-contain"
          width="64"
          height="64"
        />
        <div class="min-w-0">
          <p
            class="display text-2xl leading-none text-slate-900 dark:text-white"
          >
            TaskPilot
          </p>
          <p class="mt-1.5 text-sm text-slate-500 dark:text-slate-400">
            Pilotez vos projets, l'IA s'occupe des tickets.
          </p>
        </div>
      </header>

      <!-- Formulaires -->
      <div class="px-7 pb-7 pt-7 sm:px-9">
        <!-- Connexion -->
        <form v-if="mode === 'login'" @submit.prevent="go">
          <h1 class="display text-[1.75rem] leading-tight text-slate-900">
            Connexion
          </h1>
          <p class="mt-2 text-sm text-slate-500">
            Retrouvez le suivi de vos projets : cahiers des charges, tickets,
            risques et recommandations.
          </p>

          <div class="mt-7 space-y-5">
            <div>
              <label class="label" for="email">Adresse e-mail</label>
              <div class="relative">
                <Icon
                  name="mail"
                  :size="16"
                  class="pointer-events-none absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400"
                />
                <input
                  id="email"
                  v-model="email"
                  type="email"
                  class="input py-2.5 pl-10"
                  autocomplete="email"
                  placeholder="vous@exemple.mg"
                  autofocus
                  required
                />
              </div>
            </div>
            <div>
              <div class="flex items-center justify-between">
                <label class="label" for="mdp">Mot de passe</label>
                <button
                  type="button"
                  class="text-xs font-medium text-slate-500 underline decoration-azur decoration-2 underline-offset-4 hover:text-slate-900"
                  @click="aller('oubli')"
                >
                  Mot de passe oublié ?
                </button>
              </div>
              <PasswordInput
                id="mdp"
                v-model="mdp"
                icon="lock"
                autocomplete="current-password"
                placeholder="Votre mot de passe"
                required
              />
            </div>
            <p
              v-if="err"
              class="flex items-center gap-2 rounded-xl border border-red-200 bg-red-50 px-3 py-2 text-sm text-red-700"
              role="alert"
            >
              <Icon name="alert" :size="16" />{{ err }}
            </p>
            <button
              class="btn-primary press group w-full py-3 text-[15px]"
              :disabled="busy || !email || !mdp"
            >
              {{ busy ? "Connexion…" : "Se connecter"
              }}<Icon
                v-if="!busy"
                name="right"
                :size="16"
                class="transition group-hover:translate-x-0.5"
              />
            </button>
            <p class="text-center text-sm text-slate-500">
              Pas encore de compte ?
              <RouterLink
                to="/inscription"
                class="font-medium text-slate-900 underline decoration-azur decoration-2 underline-offset-4"
                >Créer un compte</RouterLink
              >
            </p>
          </div>
        </form>

        <!-- Mot de passe oublié -->
        <form v-else @submit.prevent="oubli">
          <h1 class="display text-[1.75rem] leading-tight text-slate-900">
            Mot de passe oublié
          </h1>
          <p class="mt-2 text-sm text-slate-500">
            Saisissez votre e-mail et choisissez un nouveau mot de passe.
          </p>

          <div class="mt-7 space-y-5">
            <div>
              <label class="label" for="email-oubli">Adresse e-mail</label>
              <div class="relative">
                <Icon
                  name="mail"
                  :size="16"
                  class="pointer-events-none absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400"
                />
                <input
                  id="email-oubli"
                  v-model="email"
                  type="email"
                  class="input py-2.5 pl-10"
                  autocomplete="email"
                  placeholder="vous@exemple.mg"
                  autofocus
                  required
                />
              </div>
            </div>
            <div>
              <label class="label" for="nmdp">Nouveau mot de passe</label>
              <PasswordInput
                id="nmdp"
                v-model="mdp"
                icon="lock"
                autocomplete="new-password"
                placeholder="Au moins 8 caractères"
                required
              />
            </div>
            <div>
              <label class="label" for="nmdp2">Confirmer le mot de passe</label>
              <PasswordInput
                id="nmdp2"
                v-model="mdp2"
                icon="lock"
                autocomplete="new-password"
                placeholder="Retapez le mot de passe"
                required
              />
            </div>
            <p
              v-if="err"
              class="flex items-center gap-2 rounded-xl border border-red-200 bg-red-50 px-3 py-2 text-sm text-red-700"
              role="alert"
            >
              <Icon name="alert" :size="16" />{{ err }}
            </p>
            <button
              class="btn-primary press w-full py-3 text-[15px]"
              :disabled="busy || !email || !mdp || !mdp2"
            >
              {{ busy ? "Enregistrement…" : "Changer le mot de passe" }}
            </button>
            <p class="text-center text-sm">
              <button
                type="button"
                class="font-medium text-slate-900 underline decoration-azur decoration-2 underline-offset-4"
                @click="aller('login')"
              >
                Retour à la connexion
              </button>
            </p>
          </div>
        </form>
      </div>

      <!-- Points forts -->
      <ul
        class="grid grid-cols-3 gap-2 border-t border-slate-100 bg-slate-50 px-4 py-4 sm:px-6"
      >
        <li
          v-for="p in POINTS"
          :key="p.t"
          class="flex flex-col items-center px-1 text-center"
        >
          <span
            class="grid size-8 place-items-center rounded-lg bg-white text-azur shadow-sm ring-1 ring-slate-200"
            ><Icon :name="p.ico" :size="16"
          /></span>
          <b class="mt-2 text-xs font-semibold text-slate-700">{{ p.t }}</b>
          <span class="mt-0.5 text-[11px] leading-snug text-slate-500">{{
            p.d
          }}</span>
        </li>
      </ul>

      <!-- Pied de carte -->
      <footer
        class="space-y-1.5 border-t border-slate-100 px-7 py-4 text-center sm:px-9"
      >
        <!-- <p class="flex items-center justify-center gap-1.5 text-xs text-slate-400"><Icon name="lock" :size="12" /> Connexion sécurisée, accès réservé aux comptes responsables</p> -->
        <p v-if="mode === 'login'" class="text-xs text-slate-500">
          Équipe du CRM ?
          <RouterLink
            to="/crm"
            class="font-medium text-slate-900 underline decoration-azur decoration-2 underline-offset-4"
            >Ouvrir le simulateur CRM</RouterLink
          >
        </p>
      </footer>
    </main>
  </div>
</template>
