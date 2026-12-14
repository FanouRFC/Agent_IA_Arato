<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { post } from '@/services/api'
import { useToastStore } from '@/stores/toast'
import Icon from '@/components/Icon.vue'
import PasswordInput from '@/components/PasswordInput.vue'

const router = useRouter()
const toast = useToastStore()
const email = ref(''), mdp = ref(''), confirmation = ref(''), err = ref(''), busy = ref(false)

const role = ref<'membre' | 'chef_de_projet'>('membre')
const ROLES = [
  { k: 'membre', l: 'Membre', d: 'Suit les projets et les tickets.', i: 'user' },
  { k: 'chef_de_projet', l: 'Chef de projet', d: 'Pilote les projets et le cahier des charges.', i: 'file' },
] as const

async function go() {
  err.value = ''
  if (!/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(email.value.trim())) return (err.value = 'Adresse e-mail invalide.')
  if (mdp.value.length < 8) return (err.value = 'Le mot de passe doit contenir au moins 8 caractères.')
  if (mdp.value !== confirmation.value) return (err.value = 'La confirmation ne correspond pas au mot de passe.')
  busy.value = true
  try {
    await post('/auth/inscription', {
      email: email.value.trim(),
      mot_de_passe: mdp.value,
      role: role.value,
    })
    toast.ok('Compte créé. Un responsable doit l’activer avant votre première connexion.')
    await router.push('/login')
  } catch (e: any) { err.value = e.message }
  busy.value = false
}

const POINTS = [
  { ico: 'file', t: 'Cahier des charges', d: "L'IA propose, vous validez." },
  { ico: 'activity', t: 'Suivi en direct', d: 'Synchronisé avec le CRM.' },
  { ico: 'shield', t: 'Chiffres sûrs', d: 'Calculés par le programme.' },
]
</script>

<template>
  <div
    class="theme-clair relative flex min-h-dvh items-center justify-center bg-gradient-to-br from-[#1F265E] via-[#1B4385] to-[#4A9081] px-4 py-6"
  >
    <!-- Décor de fond -->
    <div class="pointer-events-none absolute inset-0 overflow-hidden" aria-hidden="true">
      <div
        class="absolute inset-0 opacity-[.15]"
        style="background-image: radial-gradient(#fff 1px, transparent 1px); background-size: 26px 26px;"
      />
      <div class="absolute -left-24 -top-24 size-96 rounded-full bg-[#82E5C3]/20 blur-3xl" />
      <div class="absolute -bottom-32 -right-20 size-[28rem] rounded-full bg-[#4F9FD6]/25 blur-3xl" />
    </div>

    <!-- Carte unique -->
    <main class="rise relative w-full max-w-lg overflow-hidden rounded-3xl bg-white shadow-2xl shadow-[#10163f]/40">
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
          <p class="display text-2xl leading-none text-slate-900 dark:text-white">TaskPilot</p>
          <p class="mt-1.5 text-sm text-slate-500 dark:text-slate-400">
            Pilotez vos projets, l'IA s'occupe des tickets.
          </p>
        </div>
      </header>

      <!-- Formulaire -->
      <form class="px-7 pb-7 pt-7 sm:px-9" @submit.prevent="go">
        <h1 class="display text-[1.75rem] leading-tight text-slate-900">Créer un compte</h1>
        <p class="mt-2 text-sm text-slate-500">
          Votre compte devra être activé par un responsable avant de pouvoir vous connecter.
        </p>

        <div class="mt-7 space-y-5">
          <div>
            <label class="label" for="ins-email">Adresse e-mail</label>
            <div class="relative">
              <Icon
                name="mail"
                :size="16"
                class="pointer-events-none absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400"
              />
              <input
                id="ins-email"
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

          <!-- Choix du rôle -->
          <div>
            <span class="label" id="ins-role">Vous êtes</span>
            <div role="radiogroup" aria-labelledby="ins-role" class="mt-1 grid grid-cols-2 gap-3">
              <button
                v-for="r in ROLES"
                :key="r.k"
                type="button"
                role="radio"
                :aria-checked="role === r.k"
                class="flex cursor-pointer flex-col items-start gap-1 rounded-xl border bg-white px-3.5 py-3 text-left transition focus-visible:outline-2 focus-visible:outline-azur"
                :class="role === r.k
                  ? 'border-azur ring-1 ring-azur'
                  : 'border-slate-200 hover:border-slate-300'"
                @click="role = r.k"
              >
                <span class="flex w-full items-center gap-2">
                  <Icon :name="r.i" :size="16" :class="role === r.k ? 'text-azur' : 'text-slate-400'" />
                  <b class="text-sm font-semibold text-slate-900">{{ r.l }}</b>
                  <Icon v-if="role === r.k" name="check" :size="14" class="ml-auto text-azur" />
                </span>
                <span class="text-[11px] leading-snug text-slate-500">{{ r.d }}</span>
              </button>
            </div>
          </div>

          <div>
            <label class="label" for="ins-mdp">Mot de passe</label>
            <PasswordInput
              id="ins-mdp"
              v-model="mdp"
              icon="lock"
              autocomplete="new-password"
              :minlength="8"
              placeholder="8 caractères minimum"
              required
            />
          </div>
          <div>
            <label class="label" for="ins-conf">Confirmation du mot de passe</label>
            <PasswordInput
              id="ins-conf"
              v-model="confirmation"
              icon="lock"
              autocomplete="new-password"
              placeholder="Répétez le mot de passe"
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
            :disabled="busy || !email || !mdp || !confirmation"
          >
            {{ busy ? 'Création…' : 'Créer le compte' }}
            <Icon v-if="!busy" name="right" :size="16" class="transition group-hover:translate-x-0.5" />
          </button>

          <p class="text-center text-sm text-slate-500">
            Déjà un compte ?
            <RouterLink
              to="/login"
              class="font-medium text-slate-900 underline decoration-azur decoration-2 underline-offset-4"
              >Se connecter</RouterLink
            >
          </p>
        </div>
      </form>

      <!-- Points forts -->
      <ul class="grid grid-cols-3 gap-2 border-t border-slate-100 bg-slate-50 px-4 py-4 sm:px-6">
        <li v-for="p in POINTS" :key="p.t" class="flex flex-col items-center px-1 text-center">
          <span class="grid size-8 place-items-center rounded-lg bg-white text-azur shadow-sm ring-1 ring-slate-200">
            <Icon :name="p.ico" :size="16" />
          </span>
          <b class="mt-2 text-xs font-semibold text-slate-700">{{ p.t }}</b>
          <span class="mt-0.5 text-[11px] leading-snug text-slate-500">{{ p.d }}</span>
        </li>
      </ul>

      <!-- Pied de carte -->
      <footer class="space-y-1.5 border-t border-slate-100 px-7 py-4 text-center sm:px-9">
        <p class="text-xs text-slate-500">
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