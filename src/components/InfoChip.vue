<template>
  <div class="rounded-2xl border border-white/10 bg-white/5 p-3 sm:p-4">
    <p class="text-[11px] text-slate-200/60 sm:text-xs">{{ label }}</p>

    <template v-if="href">
      <a
        class="mt-1 block truncate text-sm font-medium text-white underline decoration-white/20 underline-offset-4 hover:decoration-white/60 sm:text-base"
        :href="href"
        target="_blank"
        rel="noreferrer"
      >
        {{ value }}
      </a>
    </template>

    <template v-else>
      <p class="mt-1 truncate text-sm font-medium text-white sm:text-base">
        {{ value }}
      </p>
    </template>
  </div>
</template>

<script setup>
defineProps({
  label: { type: String, required: true },
  value: { type: String, required: true },
  href: { type: String, default: "" },
});
</script>