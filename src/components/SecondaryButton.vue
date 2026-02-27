<template>
  <a
    class="inline-flex items-center justify-center rounded-full border border-white/15 bg-white/5 px-4 py-2 text-sm font-semibold text-white transition hover:bg-white/10 sm:px-5 sm:py-2.5"
    :href="href"
    target="_blank"
    rel="noreferrer"
  >
    {{ label }}
  </a>
</template>

<script setup>
defineProps({
  href: { type: String, required: true },
  label: { type: String, required: true },
});
</script>