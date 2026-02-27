<template>
  <article
    class="overflow-hidden rounded-xl border border-white/10 bg-white/5 p-2 shadow-[var(--shadow-soft)]
           transition duration-300
           hover:-translate-y-1 hover:bg-white/7 hover:shadow-lg
           active:scale-[0.99]
           focus-within:ring-2 focus-within:ring-brand-500/40"
  >
    <!-- image (always color) -->
    <div class="relative overflow-hidden rounded-lg bg-white/90">
      <img
        class="h-auto w-full object-contain"
        :src="image"
        :alt="alt"
        loading="lazy"
      />
      <div class="pointer-events-none absolute inset-0 ring-1 ring-black/10"></div>
    </div>

    <div class="p-4 sm:p-5">
      <h3 class="text-sm font-semibold text-white sm:text-base">
        {{ title }}
      </h3>

      <!-- Updated text -->
      <p class="mt-1 text-xs text-slate-200/70 sm:text-sm">
        Certificate of Completion
      </p>

      <!-- Optional: show a date if provided -->
      <p v-if="date" class="mt-1 text-[11px] text-slate-200/60 sm:text-xs">
        Granted: {{ date }}
      </p>
    </div>
  </article>
</template>

<script setup>
defineProps({
  title: { type: String, required: true },
  image: { type: String, required: true },
  alt: { type: String, required: true },

  // Optional prop (safe to omit when using the component)
  date: { type: String, default: "" },
});
</script>