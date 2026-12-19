<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import { Button } from '@/components/ui/button'

import bgImg from '/assets/background_mobil.png'
import logoImg from '/assets/logo_mobil.png'
import charsImg from '/assets/caractere_mobil.png'

const step = ref(0)
const activeChars = ref([false, false, false, false, false])
const mouseOffset = ref({ x: 0, y: 0 })
let timers = []

// Zones de découpe pour isoler chaque personnage de caractere_mobil.png
// (top right bottom left)
const characters = [
  { name: 'Chevalier', clip: 'inset(18% 72% 45% 0%)' },   // Gauche
  { name: 'Guerrière', clip: 'inset(8% 44% 62% 28%)' },   // Haut centre-gauche
  { name: 'Kimono',    clip: 'inset(10% 24% 60% 51%)' },  // Haut centre-droite
  { name: 'Leader',    clip: 'inset(30% 34% 34% 36%)' },  // Centre bas
  { name: 'Panda',     clip: 'inset(22% 0% 45% 66%)' }    // Droite
]

const clearTimers = () => {
  timers.forEach((id) => clearTimeout(id))
  timers = []
}

const schedule = (fn, delay) => {
  const id = setTimeout(fn, delay)
  timers.push(id)
}

const playIntro = () => {
  clearTimers()
  step.value = 0
  activeChars.value = [false, false, false, false, false]

  // 1. Background
  schedule(() => { step.value = 1 }, 200)

  // 2. Logo NO LIMIT
  schedule(() => { step.value = 2 }, 1100)

  // 3. Apparition des personnages un par un avec le même effet d'impact que le logo
  characters.forEach((_, index) => {
    schedule(() => {
      activeChars.value[index] = true
    }, 2000 + index * 550)
  })

  // 4. Boutons d'action
  schedule(() => { step.value = 4 }, 4900)
}

onMounted(() => {
  playIntro()
})

onBeforeUnmount(() => {
  clearTimers()
})

const handleMouseMove = (e) => {
  const { innerWidth, innerHeight } = window
  const x = (e.clientX / innerWidth - 0.5) * 14
  const y = (e.clientY / innerHeight - 0.5) * 14
  mouseOffset.value = { x, y }
}
</script>

<template>
  <section
    @mousemove="handleMouseMove"
    class="relative min-h-screen w-full overflow-hidden bg-slate-950 flex flex-col justify-between select-none"
  >
    <!-- FOND ÉTENDU FLOUTÉ (Écrans larges / PC) -->
    <div class="absolute inset-0 hidden md:block overflow-hidden pointer-events-none">
      <img
        :src="bgImg"
        alt=""
        class="h-full w-full object-cover scale-125 blur-2xl opacity-45"
      />
      <div class="absolute inset-0 bg-slate-950/60" />
    </div>

    <!-- CONTENEUR PRINCIPAL DES CALQUES -->
    <div class="absolute inset-0 mx-auto w-full max-w-[540px] md:max-w-[600px] h-full overflow-hidden md:shadow-[0_0_80px_rgba(0,0,0,0.9)]">

      <!-- CALQUE 1 : Background -->
      <div
        class="absolute inset-0 transition-all duration-[1800ms] ease-out"
        :class="step >= 1 ? 'opacity-100' : 'opacity-0'"
        :style="{
          transform: `scale(${step >= 1 ? 1.05 : 1.22}) translate(${mouseOffset.x * -0.35}px, ${mouseOffset.y * -0.35}px)`
        }"
      >
        <img
          :src="bgImg"
          alt="Décor No Limit"
          class="h-full w-full object-cover object-center"
        />
      </div>

      <!-- CALQUE 2 : Logo NO LIMIT -->
      <div
        class="absolute inset-0 pointer-events-none transition-all duration-[1300ms] ease-out"
        :class="
          step >= 2
            ? 'opacity-100 filter drop-shadow-[0_0_24px_rgba(168,85,247,0.5)]'
            : 'opacity-0'
        "
        :style="{
          transform: `scale(${step >= 2 ? 1 : 1.38}) translate(${mouseOffset.x * 0.25}px, ${step >= 2 ? mouseOffset.y * 0.25 : -36}px)`
        }"
      >
        <div
          class="h-full w-full"
          :class="{ 'animate-float-logo': step >= 2 }"
        >
          <img
            :src="logoImg"
            alt="Logo No Limit"
            class="h-full w-full object-cover object-center"
          />
        </div>
      </div>

      <!-- CALQUE 3 : Chaque personnage apparaît indépendamment comme le logo -->
      <div
        v-for="(char, index) in characters"
        :key="char.name"
        class="absolute inset-0 pointer-events-none transition-all duration-[1300ms] ease-out"
        :class="activeChars[index] ? 'opacity-100' : 'opacity-0'"
        :style="{
          clipPath: char.clip,
          transform: `scale(${activeChars[index] ? 1 : 1.38}) translate(${mouseOffset.x * 0.65}px, ${activeChars[index] ? mouseOffset.y * 0.65 : -36}px)`
        }"
      >
        <div
          class="h-full w-full"
          :class="{ 'animate-float-chars': activeChars[index] }"
        >
          <img
            :src="charsImg"
            :alt="char.name"
            class="h-full w-full object-cover object-center"
          />
        </div>
      </div>

      <!-- Dégradé bas pour fondre le sol rocheux avec l'UI -->
      <div class="absolute inset-x-0 bottom-0 h-48 bg-gradient-to-t from-slate-950 via-slate-950/60 to-transparent pointer-events-none" />
    </div>

    <!-- BOUTON DISCRET POUR REJOUER L'ANIMATION -->
    <header
      class="relative z-10 w-full max-w-[600px] mx-auto flex justify-end p-5 transition-all duration-1000"
      :class="step >= 4 ? 'opacity-100 translate-y-0' : 'opacity-0 -translate-y-4'"
    >
      <Button
        variant="ghost"
        size="sm"
        @click="playIntro"
        class="bg-slate-950/60 text-slate-300 hover:text-amber-300 hover:bg-slate-900/90 backdrop-blur-md border border-slate-800 text-xs"
      >
        Rejouer
      </Button>
    </header>

    <!-- ZONE D'ACTION EN BAS -->
    <div
      class="relative z-10 w-full max-w-md mx-auto px-4 pb-8 transition-all duration-1000 ease-out"
      :class="step >= 4 ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10'"
    >
      <div class="rounded-xl border border-amber-500/30 bg-slate-950/80 backdrop-blur-md p-5 shadow-2xl shadow-purple-950/60 flex flex-col gap-4 text-center">
        <div>
          <h1 class="text-xl font-extrabold tracking-wide text-transparent bg-clip-text bg-gradient-to-r from-amber-300 via-yellow-200 to-purple-400">
            BIENVENUE CHEZ NO LIMIT
          </h1>
          <p class="text-xs text-slate-300 mt-1">
            Découvre l'équipe, nos membres et rejoins l'aventure.
          </p>
        </div>

        <div class="flex flex-col sm:flex-row gap-3">
          <Button
            class="flex-1 bg-gradient-to-r from-purple-600 to-indigo-600 hover:from-purple-500 hover:to-indigo-500 text-white font-semibold shadow-lg shadow-purple-600/30 border border-purple-400/30"
            @click="$emit('enter')"
          >
            Entrer
          </Button>

          <Button
            variant="outline"
            class="flex-1 border-amber-400/40 bg-slate-900/80 text-amber-200 hover:bg-amber-400/10 hover:text-amber-100"
            @click="$emit('team')"
          >
            Voir le staff
          </Button>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
@keyframes floatLogo {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-7px);
  }
}

@keyframes floatChars {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-5px);
  }
}

.animate-float-logo {
  animation: floatLogo 6.5s ease-in-out infinite;
}

.animate-float-chars {
  animation: floatChars 6.5s ease-in-out infinite;
  animation-delay: -2.2s;
}
</style>