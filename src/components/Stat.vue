<template>
  <div class="rounded-xl border border-white/10 bg-white/5 px-3 py-2">
    <p class="text-[11px] text-slate-200/60 sm:text-xs">{{ label }}</p>
    <p class="mt-0.5 text-sm font-semibold text-white sm:text-base">{{ value }}</p>
  </div>
</template>

<script setup>
defineProps({
  label: { type: String, required: true },
  value: { type: String, required: true },
});
</script>