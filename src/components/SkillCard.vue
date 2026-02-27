<template>
  <div
    class="group rounded-2xl border border-white/10 bg-white/5 p-4 transition duration-300
           hover:-translate-y-1 hover:bg-white/7 sm:p-5"
  >
    <div class="flex items-center gap-4">
      <!-- icon badge (not empty looking) -->
      <div
        class="grid h-11 w-11 shrink-0 place-items-center rounded-xl border border-white/10 bg-slate-950/50"
        aria-hidden="true"
      >
        <div class="h-2.5 w-2.5 rounded-full bg-brand-500/80"></div>
      </div>

      <div class="min-w-0">
        <p class="text-base font-semibold text-white sm:text-lg">
          {{ title }}
        </p>
        <p class="mt-1 text-sm text-slate-200/70">
          {{ detail }}
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  title: { type: String, required: true },
  detail: { type: String, required: true },
});
</script>