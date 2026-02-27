<template>
  <div>
    <h2
      class="text-lg font-semibold text-white sm:text-xl lg:text-2xl"
      :id="anchor"
    >
      {{ title }}
    </h2>
    <p class="mt-1 text-sm text-slate-200/70 sm:text-base">
      {{ subtitle }}
    </p>
  </div>
</template>

<script setup>
const props = defineProps({
  title: { type: String, required: true },
  subtitle: { type: String, required: true },
});

const anchor = computed(() => {
  const map = {
    Skills: "skills",
    Certifications: "certifications",
  };
  return map[props.title] ?? undefined;
});

import { computed } from "vue";
</script>   