<script setup>
import { onMounted, onUnmounted, ref } from "vue";
import { RouterLink } from "vue-router";

import {
  Carousel,
  CarouselContent,
  CarouselItem,
} from "@/components/ui/carousel";
import {
  Menubar,
  MenubarContent,
  MenubarItem,
  MenubarMenu,
  MenubarTrigger,
} from "@/components/ui/menubar";
import data from "@/lib/store";

const teams = data.teams;
const activeIndex = ref(0);
const hasEntered = ref(false);
const carouselApi = ref(null);
const musicAudio = ref(null);
const isMusicPlaying = ref(false);
let waitingForMusicGesture = false;

function removeMusicGestureListeners() {
  window.removeEventListener("pointerdown", handleMusicGesture);
  window.removeEventListener("keydown", handleMusicGesture);
}

async function playBackgroundMusic() {
  if (!musicAudio.value) return;

  try {
    await musicAudio.value.play();
    isMusicPlaying.value = true;
    waitingForMusicGesture = false;
    removeMusicGestureListeners();
  } catch {
    isMusicPlaying.value = false;
    waitingForMusicGesture = true;
    window.addEventListener("pointerdown", handleMusicGesture, { once: true });
    window.addEventListener("keydown", handleMusicGesture, { once: true });
  }
}

function handleMusicGesture() {
  if (waitingForMusicGesture) playBackgroundMusic();
}

function toggleBackgroundMusic() {
  if (isMusicPlaying.value) {
    musicAudio.value?.pause();
    isMusicPlaying.value = false;
    waitingForMusicGesture = false;
    removeMusicGestureListeners();
    return;
  }

  waitingForMusicGesture = false;
  removeMusicGestureListeners();
  playBackgroundMusic();
}

function teamAnchor(team) {
  return team.title
    .normalize("NFD")
    .replace(/[\u0300-\u036f]/g, "")
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, "-")
    .replace(/^-|-$/g, "");
}

function syncCarouselWithHash() {
  const anchor = window.location.hash.slice(1);
  const index = teams.findIndex((team) => teamAnchor(team) === anchor);

  if (index !== -1) {
    carouselApi.value?.scrollTo(index);
  }
}

function navigateToTeam(index, team) {
  const hash = `#${teamAnchor(team)}`;

  if (window.location.hash !== hash) {
    window.history.pushState(null, "", hash);
  }

  carouselApi.value?.scrollTo(index);
}

onMounted(() => {
  playBackgroundMusic();
  setTimeout(() => {
    hasEntered.value = true;
  }, 100);
  window.addEventListener("popstate", syncCarouselWithHash);
  window.addEventListener("hashchange", syncCarouselWithHash);
});

onUnmounted(() => {
  removeMusicGestureListeners();
  window.removeEventListener("popstate", syncCarouselWithHash);
  window.removeEventListener("hashchange", syncCarouselWithHash);
});

function handleCarouselInit(api) {
  carouselApi.value = api;
  const updateActiveIndex = () => {
    activeIndex.value = api.selectedScrollSnap();
  };

  updateActiveIndex();
  api.on("select", updateActiveIndex);
  syncCarouselWithHash();
}
</script>

<template>
  <audio ref="musicAudio" src="/assets/music/group.mp3" loop preload="auto" />
  <Menubar
    class="fixed inset-x-0 top-0 z-50 flex h-auto justify-between border-0 bg-transparent p-4 shadow-none sm:px-6 sm:py-5"
  >
    <RouterLink
      to="/"
      aria-label="Retour à l’accueil"
      class="menu-logo inline-flex h-12 w-32 items-center justify-start sm:h-16 sm:w-40"
    >
      <img
        src="/assets/mobile/logo_mobile.png"
        alt="No Limit"
        class="max-h-full max-w-full object-contain drop-shadow-[0_2px_8px_rgba(0,0,0,0.9)]"
      />
    </RouterLink>
    <button
      type="button"
      :aria-label="
        isMusicPlaying ? 'Désactiver la musique' : 'Activer la musique'
      "
      :aria-pressed="isMusicPlaying"
      class="absolute right-16 top-1/2 z-[60] inline-flex h-9 w-9 -translate-y-1/2 items-center justify-center rounded-full text-amber-400 transition hover:text-amber-300 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-amber-400 sm:right-[4.5rem]"
      @click="toggleBackgroundMusic"
    >
      <svg
        v-if="isMusicPlaying"
        xmlns="http://www.w3.org/2000/svg"
        width="28"
        height="28"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="1.8"
        stroke-linecap="round"
        stroke-linejoin="round"
        aria-hidden="true"
      >
        <path d="M11 5 6 9H3v6h3l5 4z" />
        <path d="M15.5 8.5a5 5 0 0 1 0 7" />
        <path d="M19 5a10 10 0 0 1 0 14" />
      </svg>
      <svg
        v-else
        xmlns="http://www.w3.org/2000/svg"
        width="28"
        height="28"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="1.8"
        stroke-linecap="round"
        stroke-linejoin="round"
        aria-hidden="true"
      >
        <path d="M11 5 6 9H3v6h3l5 4z" />
        <path d="m22 9-6 6" />
        <path d="m16 9 6 6" />
      </svg>
    </button>
    <MenubarMenu>
      <MenubarTrigger
        aria-label="Ouvrir le menu"
        class="cursor-pointer text-amber-400 hover:bg-white/10 hover:text-amber-400 focus:bg-transparent focus:text-amber-400 data-[state=open]:bg-transparent data-[state=open]:text-amber-400"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="28"
          height="28"
          viewBox="0 0 24 24"
        >
          <path
            fill="none"
            stroke="currentColor"
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="1.5"
            d="M2.72 5.19h18.56M2.72 11.94h18.56M2.72 18.81h18.56"
          />
        </svg>
      </MenubarTrigger>
      <MenubarContent
        align="end"
        class="team-menu-content w-fit min-w-0 border-white/15 bg-black/60 text-white shadow-xl backdrop-blur-lg"
      >
        <MenubarItem
          v-for="(team, index) in teams"
          :key="team.id"
          as-child
          class="menu-item-link focus:bg-white/10 focus:text-white cursor-pointer"
          @select="navigateToTeam(index, team)"
        >
          <a :href="`#${teamAnchor(team)}`" @click.prevent>
            <iconify-icon
              :icon="team.icon"
              width="28px"
              height="28px"
              class="!h-12 !w-12 shrink-0 text-amber-400"
            />
          </a>
        </MenubarItem>
      </MenubarContent>
    </MenubarMenu>
  </Menubar>

  <main class="min-h-dvh bg-slate-950">
    <Carousel
      orientation="vertical"
      class="relative h-dvh w-full"
      :opts="{ align: 'start' }"
      @init-api="handleCarouselInit"
    >
      <CarouselContent class="h-full">
        <CarouselItem
          v-for="(team, index) in teams"
          :key="team.id"
          class="h-full p-0"
        >
          <section
            :id="teamAnchor(team)"
            class="team-slide relative h-full w-full overflow-hidden bg-slate-950"
            :class="{
              'team-slide--reverse': index % 2 === 1,
              'team-slide--active': hasEntered && index === activeIndex,
            }"
          >
            <div class="team-visual absolute inset-0">
              <img
                :src="team.url"
                alt=""
                aria-hidden="true"
                class="absolute inset-0 h-full w-full scale-110 object-cover opacity-60 blur-2xl"
              />
              <img
                :src="team.url"
                :alt="team.title"
                class="absolute inset-0 z-10 h-full w-full object-cover lg:object-contain"
              />
              <div
                class="team-shade pointer-events-none absolute inset-0 z-20 bg-gradient-to-t from-slate-950/90 via-slate-950/15 to-slate-950/10"
              />
            </div>

            <div
              class="team-caption absolute inset-x-0 bottom-0 z-20 px-6 pb-10 pt-32 sm:px-12 sm:pb-14"
            >
              <div class="mx-auto max-w-5xl">
                <h2
                  :id="`${teamAnchor(team)}-title`"
                  class="mb-3 font-gaming bg-gradient-to-b from-yellow-200 via-amber-400 to-yellow-600 bg-clip-text text-2xl font-black tracking-wide text-transparent drop-shadow-[0_2px_4px_rgba(0,0,0,0.85)] sm:text-4xl lg:text-5xl"
                >
                  {{ team.title }}
                </h2>
                <p
                  class="max-w-3xl bg-gradient-to-b from-yellow-200 via-amber-400 to-yellow-600 bg-clip-text text-lg leading-relaxed text-transparent drop-shadow-[0_2px_4px_rgba(0,0,0,0.85)] sm:text-xl lg:text-2xl"
                  v-html="team.description"
                />
              </div>
              <div v-if="team.discord" class="z-30 mt-6 flex justify-center">
                <a
                  :href="team.discord"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="discord-link inline-flex items-center justify-center bg-transparent p-2"
                >
                  <iconify-icon
                    :icon="team.iconDiscord"
                    width="120px"
                    height="60px"
                    class="text-amber-400"
                  />
                </a>
              </div>
            </div>
          </section>
        </CarouselItem>
      </CarouselContent>
    </Carousel>
  </main>
</template>

<style scoped>
.menu-logo {
  padding: 0;
}

.menu-logo:hover {
  background: transparent;
}

.menu-item-link {
  padding: 0;
  color: inherit;
}

.menu-item-link:hover:not(:focus) {
  background: transparent;
}

.discord-link:hover {
  background-color: transparent;
}

.team-visual {
  opacity: 0;
  transition: opacity 900ms ease;
}

.team-slide--active .team-visual {
  opacity: 1;
}

.team-caption {
  opacity: 0;
  transform: translateY(1rem);
  transition:
    opacity 700ms ease 650ms,
    transform 700ms ease 650ms;
}

.team-slide--active .team-caption {
  opacity: 1;
  transform: translateY(0);
}

@media (prefers-reduced-motion: reduce) {
  .team-visual,
  .team-caption {
    transition: none;
    transform: none;
  }
}

@media (min-width: 768px), (orientation: landscape) {
  .team-slide {
    display: grid;
    grid-template-areas: "visual caption";
    grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
    align-items: stretch;
  }

  .team-slide--reverse {
    grid-template-areas: "caption visual";
  }

  .team-visual {
    position: relative;
    grid-area: visual;
    min-width: 0;
    min-height: 0;
  }

  .team-shade {
    background: linear-gradient(90deg, rgb(2 6 23 / 12%), rgb(2 6 23 / 40%));
  }

  .team-slide--reverse .team-shade {
    background: linear-gradient(270deg, rgb(2 6 23 / 12%), rgb(2 6 23 / 40%));
  }

  .team-caption {
    position: relative;
    grid-area: caption;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    padding: clamp(1.5rem, 5vw, 5rem);
    background: linear-gradient(135deg, rgb(15 23 42 / 98%), rgb(2 6 23 / 98%));
  }
}
</style>
