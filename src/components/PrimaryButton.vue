<template>
  <a
    class="inline-flex items-center justify-center rounded-full bg-brand-600 px-4 py-2 text-sm font-semibold text-white shadow-[var(--shadow-soft)] transition hover:bg-brand-500 sm:px-5 sm:py-2.5"
    :href="href"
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