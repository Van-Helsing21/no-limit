<script setup>
import { ref, onMounted } from "vue";
import { RouterLink, RouterView } from "vue-router";
import { Button } from "@/components/ui/button";

// États de la séquence d'animation
const stage = ref("init"); // 'init' -> 'logo-center' -> 'logo-top' -> 'ready'

onMounted(() => {
  // Étape 1 : Apparition du logo en grand au centre
  setTimeout(() => {
    stage.value = "logo-center";
  }, 100);

  // Étape 2 : Réduction du logo et déplacement vers le haut
  setTimeout(() => {
    stage.value = "logo-top";
  }, 1500);

  // Étape 3 : Apparition des personnages et des boutons
  setTimeout(() => {
    stage.value = "ready";
  }, 2500);
});
</script>

<template>
  <div
    v-if="$route.name === 'home'"
    class="relative min-h-[100dvh] w-full overflow-x-hidden bg-slate-950 flex flex-col items-center justify-between select-none"
  >
    <!-- 1. BACKGROUND -->
    <div
      class="absolute inset-0 bg-cover bg-center bg-no-repeat transition-transform duration-[3000ms] ease-out"
      :class="
        stage === 'init' ? 'scale-110 opacity-0' : 'scale-100 opacity-100'
      "
      style="background-image: url(&quot;/assets/mobile/background.jpeg&quot;)"
    >
      <!-- Léger dégradé en bas pour faire ressortir les boutons -->
      <div
        class="absolute inset-0 bg-gradient-to-t from-black/70 via-transparent to-black/20"
      ></div>
    </div>

    <!-- 2. LOGO ANIMÉ ("NO LIMIT") -->
    <div
      class="fixed inset-0 z-20 flex justify-center px-4 pointer-events-none transition-all duration-1000 ease-in-out"
      :class="[
        stage === 'init' ? 'opacity-0 scale-125' : '',
        stage === 'logo-center' ? 'opacity-100 scale-100' : '',
        stage === 'logo-top' || stage === 'ready'
          ? 'opacity-100 scale-100'
          : '',
      ]"
    >
      <img
        src="/assets/mobile/logo_mobil.png"
        alt="No Limit Logo"
        class="object-contain drop-shadow-[0_10px_25px_rgba(0,0,0,0.85)] transition-all duration-1000 ease-in-out"
        :class="[
          stage === 'init' || stage === 'logo-center'
            ? 'h-[78dvh] w-[92vw] mt-[11dvh] max-w-[92vw]'
            : 'h-[40dvh] w-auto mt-2 max-w-[85vw]',
        ]"
      />
    </div>

    <!-- 3. PERSONNAGES + BOUTONS (Apparaissent en dernier) -->
    <div
      class="relative z-10 flex flex-col items-center justify-end w-full flex-1 min-h-0 transition-all duration-700 ease-out"
      :class="
        stage === 'ready'
          ? 'opacity-100 translate-y-0 scale-100'
          : 'opacity-0 translate-y-16 scale-95 pointer-events-none'
      "
    >
      <!-- Personnages -->
      <img
        src="/assets/mobile/characters.png"
        alt="Personnages No Limit"
        class="w-[380px] sm:w-[460px] md:w-[560px] h-[58vh] max-h-[58vh] object-contain object-bottom drop-shadow-[0_15px_30px_rgba(0,0,0,0.9)]"
      />

      <!-- Barre des 2 boutons style Fortnite -->
      <div
        class="z-30 flex flex-wrap items-center justify-center gap-3 sm:gap-5 pb-3 sm:pb-5 px-4"
      >
        <!-- Bouton 1 : Le groupe (Jaune Fortnite classique) -->
        <!-- Bouton 1 : Le groupe -->
        <Button
          as-child
          class="font-fortnite text-2xl sm:text-3xl font-black italic uppercase tracking-wide px-8 py-6 rounded-sm bg-slate-950/35 hover:bg-slate-950/60 border border-white/20 hover:border-white/45 shadow-[0_4px_20px_rgba(0,0,0,0.3)] backdrop-blur-md -skew-x-6 transform transition-all duration-200 hover:scale-105 active:scale-95"
        >
          <RouterLink to="/group">
            <span
              class="inline-block skew-x-6 bg-gradient-to-b from-yellow-200 via-amber-400 to-yellow-600 bg-clip-text text-transparent drop-shadow-[0_2px_4px_rgba(0,0,0,0.85)]"
            >
              Team
            </span>
          </RouterLink>
        </Button>

        <!-- Bouton 2 : Squad -->
        <Button
          as-child
          class="font-fortnite text-2xl sm:text-3xl font-black italic uppercase tracking-wide px-8 py-6 rounded-sm bg-slate-950/35 hover:bg-slate-950/60 border border-white/20 hover:border-white/45 shadow-[0_4px_20px_rgba(0,0,0,0.3)] backdrop-blur-md -skew-x-6 transform transition-all duration-200 hover:scale-105 active:scale-95"
        >
          <RouterLink to="/about">
            <span
              class="inline-block skew-x-6 bg-gradient-to-b from-yellow-200 via-amber-400 to-yellow-600 bg-clip-text text-transparent drop-shadow-[0_2px_4px_rgba(0,0,0,0.85)]"
            >
              Squad
            </span>
          </RouterLink>
        </Button>
      </div>
    </div>
  </div>
  <RouterView  />
</template>
