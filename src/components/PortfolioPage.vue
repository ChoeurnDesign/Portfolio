<template>
  <div>
    <SiteHeader />

    <main class="mx-auto w-full max-w-6xl px-4 sm:px-6 lg:px-8">
      <!-- HERO -->
      <section class="pt-6 sm:pt-10 lg:pt-14">
        <div
          class="grid grid-cols-1 items-center gap-6 sm:gap-8 lg:grid-cols-12 lg:gap-10"
        >
          <div class="lg:col-span-7">
            <h1
              class="mt-2 text-balance text-3xl leading-tight sm:text-4xl sm:leading-tight lg:text-5xl lg:leading-tight"
            >
              <span class="text-white">Chun Choeurn</span>
            </h1>

            <p
              class="mt-3 text-pretty text-sm font-medium text-slate-100/90 sm:text-base"
            >
              Full‑Stack Developer (Laravel &amp; Vue) • Flutter Mobile Developer
            </p>
            <p class="mt-2 text-pretty text-sm text-slate-200/75 sm:text-base">
              Year 4 (Semester II) ITE Student at RUPP.
            </p>

            <div
              class="mt-5 flex flex-col gap-3 sm:mt-6 sm:flex-row sm:items-center"
            >
              <PrimaryButton
                href="mailto:chunchoeurn99@gmail.com"
                label="Email Me"
              />
              <SecondaryButton
                href="https://github.com/ChoeurnDesign"
                label="GitHub"
              />
            </div>

            <div class="mt-6 grid grid-cols-1 gap-3 sm:mt-7 sm:grid-cols-2">
              <InfoChip label="Phone" :value="phone" />
              <InfoChip label="Email" :value="email" />
              <InfoChip label="GitHub" :value="github" :href="github" />
              <InfoChip label="Telegram" :value="telegram" :href="telegram" />
            </div>
          </div>

          <div class="lg:col-span-5">
            <ProfileCard />
          </div>
        </div>
      </section>

      <!-- ABOUT -->
    <section id="about" class="mt-10 sm:mt-12 lg:mt-16">
    <SectionTitle title="About" subtitle="A quick introduction." />

    <div class="rounded-2xl border border-white/10 bg-white/5 p-4 sm:p-5">
        <p class="text-sm leading-relaxed text-slate-200/80 sm:text-base">
        I’m a Year 4 ITE student at RUPP building full‑stack web applications with
        <span class="text-slate-100">Laravel</span> and
        <span class="text-slate-100">Vue.js</span>, and mobile apps with
        <span class="text-slate-100">Flutter</span>. I enjoy creating CRUD systems,
        dashboards, and clean user interfaces backed by MySQL.
        </p>

        <p class="mt-3 text-sm leading-relaxed text-slate-200/70 sm:text-base">
        I’m open to <span class="text-slate-100">junior roles</span> and
        <span class="text-slate-100">internship opportunities</span> where I can
        contribute and grow on real-world projects.
        </p>
    </div>
    </section>

      <!-- SKILLS -->
      <section class="mt-10 sm:mt-12 lg:mt-16">
        <SectionTitle
          title="Skills"
          subtitle="Core stack + tools I use in university and personal projects."
        />

        <!-- Core (only 3 cards) -->
        <div class="mt-5 grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
          <SkillCard title="Laravel" detail="Backend • APIs • MVC" />
          <SkillCard title="Vue.js" detail="SPA • Components • State" />
          <SkillCard title="Flutter" detail="Cross‑platform • Mobile UI" />
        </div>

        <!-- Extra skills (chips) -->
        <div
          class="mt-5 rounded-2xl border border-white/10 bg-white/5 p-4 sm:p-5"
        >
          <p class="text-sm font-semibold text-white">Also familiar with</p>

          <div class="mt-3 flex flex-wrap gap-2">
            <span
              class="rounded-full border border-white/10 bg-slate-950/40 px-3 py-1 text-xs text-slate-200/80"
            >
              HTML
            </span>
            <span
              class="rounded-full border border-white/10 bg-slate-950/40 px-3 py-1 text-xs text-slate-200/80"
            >
              CSS / Tailwind
            </span>
            <span
              class="rounded-full border border-white/10 bg-slate-950/40 px-3 py-1 text-xs text-slate-200/80"
            >
              JavaScript
            </span>
            <span
              class="rounded-full border border-white/10 bg-slate-950/40 px-3 py-1 text-xs text-slate-200/80"
            >
              MySQL
            </span>
            <span
              class="rounded-full border border-white/10 bg-slate-950/40 px-3 py-1 text-xs text-slate-200/80"
            >
              phpMyAdmin
            </span>
            <span
              class="rounded-full border border-white/10 bg-slate-950/40 px-3 py-1 text-xs text-slate-200/80"
            >
              Git / GitHub
            </span>
            <span
              class="rounded-full border border-white/10 bg-slate-950/40 px-3 py-1 text-xs text-slate-200/80"
            >
              Figma
            </span>
          </div>
        </div>
      </section>

      <!-- PROJECTS -->
      <section class="mt-10 sm:mt-12 lg:mt-16">
        <SectionTitle
          title="Best Projects"
          subtitle="Three projects that represent my skills best."
        />

        <div class="mt-5 grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
          <!-- GLISQ -->
          <a
            href="https://github.com/ChoeurnDesign/glisq"
            target="_blank"
            rel="noreferrer"
            class="group rounded-2xl border border-white/10 bg-white/5 p-4 transition duration-300 hover:-translate-y-1 hover:bg-white/7 sm:p-5"
          >
            <p class="text-base font-semibold text-white">
              GLISQ (Top 5 Winner • Entrepreneurship Spark)
            </p>
            <p class="mt-1 text-sm text-slate-200/70">
              Top 5 competition project for the “Technology + Agriculture” topic.
              Includes full CRUD for managing content/data and a modern UI.
            </p>

            <div class="mt-3 flex flex-wrap gap-2">
              <span
                class="rounded-full border border-white/10 bg-slate-950/40 px-2.5 py-1 text-[11px] text-slate-200/80"
              >
                Laravel
              </span>
              <span
                class="rounded-full border border-white/10 bg-slate-950/40 px-2.5 py-1 text-[11px] text-slate-200/80"
              >
                Vue.js
              </span>
              <span
                class="rounded-full border border-white/10 bg-slate-950/40 px-2.5 py-1 text-[11px] text-slate-200/80"
              >
                CRUD
              </span>
            </div>

            <p class="mt-3 text-xs text-slate-200/60">View on GitHub →</p>
          </a>

          <!-- E-COMMERCE -->
          <a
            href="https://github.com/ChoeurnDesign/e-commerce"
            target="_blank"
            rel="noreferrer"
            class="group rounded-2xl border border-white/10 bg-white/5 p-4 transition duration-300 hover:-translate-y-1 hover:bg-white/7 sm:p-5"
          >
            <p class="text-base font-semibold text-white">E‑Commerce Platform</p>
            <p class="mt-1 text-sm text-slate-200/70">
              Full CRUD e‑commerce system with role-based access: user, seller
              dashboard, and admin dashboard.
            </p>

            <div class="mt-3 flex flex-wrap gap-2">
              <span
                class="rounded-full border border-white/10 bg-slate-950/40 px-2.5 py-1 text-[11px] text-slate-200/80"
              >
                Laravel
              </span>
              <span
                class="rounded-full border border-white/10 bg-slate-950/40 px-2.5 py-1 text-[11px] text-slate-200/80"
              >
                Blade
              </span>
              <span
                class="rounded-full border border-white/10 bg-slate-950/40 px-2.5 py-1 text-[11px] text-slate-200/80"
              >
                Admin Panel
              </span>
              <span
                class="rounded-full border border-white/10 bg-slate-950/40 px-2.5 py-1 text-[11px] text-slate-200/80"
              >
                CRUD
              </span>
            </div>

            <p class="mt-3 text-xs text-slate-200/60">View on GitHub →</p>
          </a>

          <!-- INVENTORY APP -->
          <a
            href="https://github.com/ChoeurnDesign/inventory_app"
            target="_blank"
            rel="noreferrer"
            class="group rounded-2xl border border-white/10 bg-white/5 p-4 transition duration-300 hover:-translate-y-1 hover:bg-white/7 sm:p-5"
          >
            <p class="text-base font-semibold text-white">
              Inventory App (Flutter)
            </p>
            <p class="mt-1 text-sm text-slate-200/70">
              Cross‑platform inventory management app with CRUD features and admin
              dashboard for managing products/stock.
            </p>

            <div class="mt-3 flex flex-wrap gap-2">
              <span
                class="rounded-full border border-white/10 bg-slate-950/40 px-2.5 py-1 text-[11px] text-slate-200/80"
              >
                Flutter
              </span>
              <span
                class="rounded-full border border-white/10 bg-slate-950/40 px-2.5 py-1 text-[11px] text-slate-200/80"
              >
                Dart
              </span>
              <span
                class="rounded-full border border-white/10 bg-slate-950/40 px-2.5 py-1 text-[11px] text-slate-200/80"
              >
                Admin Panel
              </span>
              <span
                class="rounded-full border border-white/10 bg-slate-950/40 px-2.5 py-1 text-[11px] text-slate-200/80"
              >
                CRUD
              </span>
            </div>

            <p class="mt-3 text-xs text-slate-200/60">View on GitHub →</p>
          </a>
        </div>

        <div class="mt-5">
          <a
            class="text-sm font-medium text-brand-200 underline-offset-4 hover:underline"
            href="https://github.com/ChoeurnDesign"
            target="_blank"
            rel="noreferrer"
          >
            View all projects on GitHub →
          </a>
        </div>
      </section>

      <!-- CERTIFICATIONS -->
      <section class="mt-10 pb-14 sm:mt-12 sm:pb-16 lg:mt-16 lg:pb-20">
        <SectionTitle
          title="Certifications"
          subtitle="Selected achievements and certificates."
        />

        <div
          class="mt-5 grid grid-cols-1 items-start gap-4 sm:grid-cols-2 lg:grid-cols-3"
        >
          <CertificateCard
            title="Top 5 Winner (NICC)"
            :image="certNicc"
            alt="Top 5 Winner NICC certificate"
          />
          <CertificateCard
            title="DGC Professional"
            :image="certDgc"
            alt="DGC Professional certificate"
          />
          <CertificateCard
            title="Frontend Web Development"
            :image="certFrontend"
            alt="Frontend Web Development (HTML, CSS, Bootstrap, JavaScript, jQuery) certificate"
            date="March 15, 2024"
          />
        </div>
      </section>
    </main>

    <SiteFooter />
  </div>
</template>

<script setup>
import SiteHeader from "./SiteHeader.vue";
import SiteFooter from "./SiteFooter.vue";
import ProfileCard from "./ProfileCard.vue";
import SectionTitle from "./SectionTitle.vue";
import SkillCard from "./SkillCard.vue";
import CertificateCard from "./CertificateCard.vue";
import InfoChip from "./InfoChip.vue";
import PrimaryButton from "./PrimaryButton.vue";
import SecondaryButton from "./SecondaryButton.vue";

/**
 * These must match EXACT filenames inside src/assets/
 * Example: nicc.png (not NICC.png), dgc.png, frontend.png
 */
import certNicc from "../assets/nicc.png";
import certDgc from "../assets/dgc.png";
import certFrontend from "../assets/frontend.png";

const phone = "+855 70 229 710";
const email = "chunchoeurn99@gmail.com";
const github = "https://github.com/ChoeurnDesign";
const telegram = "https://t.me/chunchoeurn";
</script>