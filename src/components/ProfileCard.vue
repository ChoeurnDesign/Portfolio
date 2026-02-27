<template>
  <div
    class="relative overflow-hidden rounded-2xl border border-white/10 bg-white/5 p-4 shadow-[var(--shadow-soft)] sm:p-5"
  >
    <div
      class="pointer-events-none absolute inset-0 bg-gradient-to-br from-brand-600/20 via-transparent to-transparent"
    ></div>

    <div class="relative">
      <div class="flex items-center gap-4">
        <!-- Portrait (small) -->
        <div
          class="relative shrink-0 w-14 overflow-hidden rounded-sm ring-1 ring-white/10 sm:w-16"
        >
          <div class="aspect-[3/4] w-full">
            <img
              class="h-full w-full object-cover object-top"
              :src="profile"
              alt="Chun Choeurn profile photo"
            />
          </div>
        </div>

        <div class="min-w-0">
          <p class="truncate text-base font-semibold text-white sm:text-lg">
            Chun Choeurn
          </p>

          <!-- UPDATED: no more repeating the "Year 4..." line -->
          <p class="mt-1 text-xs font-medium text-slate-100/90 sm:text-sm">
            Full‑Stack Developer (Laravel &amp; Vue) • Flutter
          </p>
        </div>
      </div>

      <div class="mt-4 grid grid-cols-2 gap-3">
        <Stat label="Learning & Projects" value="2+ years" />
        <Stat label="Focus" value="Web & Mobile" />
      </div>

      <div class="mt-4 rounded-xl border border-white/10 bg-slate-950/40 p-3">
        <p class="text-xs leading-relaxed text-slate-200/75 sm:text-sm">
          Skills: <span class="text-slate-100">Laravel</span>,
          <span class="text-slate-100">Vue.js</span>,
          <span class="text-slate-100">Flutter</span>.
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import profile from "../assets/profile.png";
import Stat from "./Stat.vue";
</script>