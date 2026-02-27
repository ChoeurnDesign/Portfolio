<template>
  <footer class="mt-10 border-t border-white/10 bg-slate-950/30">
    <div class="mx-auto w-full max-w-6xl px-4 py-8 sm:px-6 lg:px-8">
      <div class="flex flex-col gap-6 sm:flex-row sm:items-center sm:justify-between">
        <!-- Left -->
        <div>
          <p class="text-sm font-semibold text-white">Chun Choeurn</p>
          <p class="mt-1 text-xs text-slate-200/70">
            Full‑Stack Developer (Laravel &amp; Vue) • Flutter Mobile Developer
          </p>
        </div>

        <!-- Right links -->
        <div class="flex flex-wrap items-center gap-x-4 gap-y-2 text-sm">
          <a
            href="#"
            class="text-slate-200/70 underline-offset-4 hover:text-white hover:underline"
            @click.prevent="scrollToTop"
          >
            Back to top
          </a>
          <a
            :href="github"
            target="_blank"
            rel="noreferrer"
            class="text-slate-200/70 underline-offset-4 hover:text-white hover:underline"
          >
            GitHub
          </a>
          <a
            :href="telegram"
            target="_blank"
            rel="noreferrer"
            class="text-slate-200/70 underline-offset-4 hover:text-white hover:underline"
          >
            Telegram
          </a>
          <a
            :href="`mailto:${email}`"
            class="text-slate-200/70 underline-offset-4 hover:text-white hover:underline"
          >
            Email
          </a>
        </div>
      </div>

      <div class="mt-6 flex flex-col gap-2 border-t border-white/10 pt-4 sm:flex-row sm:items-center sm:justify-between">
        <p class="text-xs text-slate-200/60">
          © {{ year }} Chun Choeurn. All rights reserved.
        </p>

        <p class="text-xs text-slate-200/50">
          Built with Vue + Tailwind
        </p>
      </div>
    </div>
  </footer>
</template>

<script setup>
const year = new Date().getFullYear();

const github = "https://github.com/ChoeurnDesign";
const telegram = "https://t.me/chunchoeurn";
const email = "chunchoeurn99@gmail.com";

function scrollToTop() {
  window.scrollTo({ top: 0, behavior: "smooth" });
}
</script>