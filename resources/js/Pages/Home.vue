<script setup>
import { ref } from "vue";
import { Head } from "@inertiajs/vue3";

const menuOpen = ref(false);

const navigation = [
  { label: "Notre association", href: "#presentation" },
  { label: "Nos missions", href: "#missions" },
  { label: "Nos activités", href: "#activites" },
  { label: "Vie du quartier", href: "#vie-associative" },
  { label: "Adhésion", href: "#adhesion" },
];

const missions = [
  {
    title: "Favoriser le lien social",
    description:
      "Créer des occasions de rencontre et d’échange entre les habitants.",
    icon: "M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2 M9 11a4 4 0 1 0 0-8 4 4 0 0 0 0 8 M22 21v-2a4 4 0 0 0-3-3.87 M16 3.13a4 4 0 0 1 0 7.75",
  },
  {
    title: "Encourager la solidarité",
    description:
      "Développer des actions d’entraide et de soutien entre les membres de la communauté.",
    icon: "M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z",
  },
  {
    title: "Promouvoir le partage",
    description:
      "Faciliter la transmission de connaissances, de compétences et d’expériences.",
    icon: "M12 7v14 M3 18a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h5a4 4 0 0 1 4 4 4 4 0 0 1 4-4h5a1 1 0 0 1 1 1v13a1 1 0 0 1-1 1h-6a3 3 0 0 0-3 3 3 3 0 0 0-3-3Z",
  },
  {
    title: "Animer la vie locale",
    description:
      "Organiser des événements, des ateliers et des activités accessibles au plus grand nombre.",
    icon: "M8 2v4 M16 2v4 M3 10h18 M5 4h14a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2",
  },
  {
    title: "Encourager l’engagement citoyen",
    description:
      "Donner à chacun la possibilité de participer à des initiatives collectives.",
    icon: "M4 15s1-1 4-1 5 2 8 2 4-1 4-1V3s-1 1-4 1-5-2-8-2-4 1-4 1z M4 22v-7",
  },
];

const activities = [
  {
    title: "Ateliers participatifs",
    tag: "Partage de savoirs",
    description:
      "Des ateliers ouverts aux adhérents et aux habitants permettant de partager des compétences et de découvrir de nouvelles activités.",
    image: "/images/activities/atelier-participatif.webp",
    alt: "Participants réunis autour d’un atelier participatif",
  },
  {
    title: "Actions solidaires",
    tag: "Entraide",
    description:
      "Des initiatives collectives destinées à encourager l’entraide et à accompagner les personnes rencontrant des difficultés ponctuelles.",
    image: "/images/solidarity/collecte-solidaire.webp",
    alt: "Collecte solidaire organisée par les membres de l’association",
  },
  {
    title: "Rencontres et événements",
    tag: "Convivialité",
    description:
      "Des moments de convivialité organisés régulièrement afin de favoriser les échanges et les rencontres entre les habitants.",
    image: "/images/events/fete-quartier.webp",
    alt: "Fête de quartier réunissant les habitants",
  },
  {
    title: "Projets collectifs",
    tag: "Vie locale",
    description:
      "Des projets imaginés et réalisés avec la participation des adhérents et des bénévoles pour améliorer la vie locale.",
    image: "/images/community/repas-partage.webp",
    alt: "Repas partagé entre habitants du quartier",
  },
];

const gallery = [
  {
    image: "/images/about/engagement-benevole.webp",
    alt: "Bénévoles engagés dans une action de l’association",
    caption: "L’engagement des bénévoles",
    featured: true,
  },
  {
    image: "/images/activities/atelier-numerique.webp",
    alt: "Atelier numérique animé pour les habitants",
    caption: "Atelier numérique",
  },
  {
    image: "/images/solidarity/entraide.webp",
    alt: "Membres de l’association pratiquant l’entraide",
    caption: "Entraide au quotidien",
  },
  {
    image: "/images/community/reunion-bureau.webp",
    alt: "Réunion du bureau de l’association",
    caption: "Réunion du bureau",
  },
  {
    image: "/images/solidarity/colis-solidaires.webp",
    alt: "Préparation de colis solidaires",
    caption: "Colis solidaires",
  },
];

const permanences = [
  { day: "Mardi", hours: "14 h – 17 h" },
  { day: "Mercredi", hours: "14 h – 18 h" },
  { day: "Samedi", hours: "10 h – 12 h" },
];
</script>

<template>
  <div class="min-h-screen bg-cream text-navy-dark antialiased">
    <Head>
      <title>
        Les Liens du Quartier — Association de solidarité et de lien social à
        Val-de-Rivière
      </title>
      <meta
        name="description"
        content="Les Liens du Quartier, association loi 1901 créée en 2021 à Val-de-Rivière : ateliers participatifs, actions solidaires, rencontres et projets collectifs pour favoriser le lien social."
      />
      <link
        rel="shortcut icon"
        href="/images/association/logo.svg"
        type="image/x-icon"
      />
    </Head>

    <a
      href="#contenu"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-lg focus:bg-navy focus:px-4 focus:py-2 focus:text-sm focus:font-semibold focus:text-white"
    >
      Aller au contenu principal
    </a>

    <!-- En-tête -->
    <header
      class="sticky top-0 z-40 border-b border-navy/10 bg-cream/90 backdrop-blur-md"
    >
      <div
        class="mx-auto flex max-w-7xl items-center justify-between gap-4 px-4 py-3 sm:px-6 lg:px-8"
      >
        <a
          href="#accueil"
          class="flex items-center gap-3 rounded-lg focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-sky"
        >
          <img
            src="/images/association/logo.svg"
            alt=""
            class="h-11 w-11 shrink-0"
          />
          <span class="flex flex-col leading-tight">
            <span
              class="text-base font-bold tracking-tight text-navy sm:text-lg"
              >Les Liens du Quartier</span
            >
            <span class="text-xs font-medium text-navy/60"
              >Solidarité &amp; lien social</span
            >
          </span>
        </a>

        <nav
          class="hidden items-center gap-7 lg:flex"
          aria-label="Navigation principale"
        >
          <a
            v-for="item in navigation"
            :key="item.href"
            :href="item.href"
            class="text-sm font-medium text-navy/80 transition-colors hover:text-navy focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-sky"
          >
            {{ item.label }}
          </a>
        </nav>

        <div class="hidden items-center gap-3 lg:flex">
          <a
            href="#contact"
            class="rounded-full px-4 py-2.5 text-sm font-semibold text-navy transition-colors hover:bg-navy/5"
          >
            Nous contacter
          </a>
          <a
            href="#adhesion"
            class="rounded-full bg-navy px-5 py-2.5 text-sm font-semibold text-white shadow-sm transition-colors hover:bg-navy-dark"
          >
            Devenir adhérent
          </a>
        </div>

        <button
          type="button"
          class="inline-flex h-11 w-11 items-center justify-center rounded-lg text-navy transition-colors hover:bg-navy/5 lg:hidden"
          :aria-expanded="menuOpen"
          aria-controls="menu-mobile"
          :aria-label="menuOpen ? 'Fermer le menu' : 'Ouvrir le menu'"
          @click="menuOpen = !menuOpen"
        >
          <svg
            v-if="!menuOpen"
            class="h-6 w-6"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            aria-hidden="true"
          >
            <path d="M4 7h16 M4 12h16 M4 17h16" />
          </svg>
          <svg
            v-else
            class="h-6 w-6"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            aria-hidden="true"
          >
            <path d="M6 6l12 12 M18 6L6 18" />
          </svg>
        </button>
      </div>

      <nav
        v-if="menuOpen"
        id="menu-mobile"
        class="border-t border-navy/10 bg-cream px-4 pb-5 pt-3 lg:hidden"
        aria-label="Navigation mobile"
      >
        <div class="mx-auto flex max-w-7xl flex-col gap-1">
          <a
            v-for="item in navigation"
            :key="item.href"
            :href="item.href"
            class="rounded-lg px-3 py-3 text-base font-medium text-navy/90 transition-colors hover:bg-navy/5"
            @click="menuOpen = false"
          >
            {{ item.label }}
          </a>
          <div class="mt-3 flex flex-col gap-2 border-t border-navy/10 pt-4">
            <a
              href="#contact"
              class="rounded-full border border-navy/20 px-5 py-3 text-center text-sm font-semibold text-navy"
              @click="menuOpen = false"
            >
              Nous contacter
            </a>
            <a
              href="#adhesion"
              class="rounded-full bg-navy px-5 py-3 text-center text-sm font-semibold text-white"
              @click="menuOpen = false"
            >
              Devenir adhérent
            </a>
          </div>
        </div>
      </nav>
    </header>

    <main id="contenu">
      <!-- Hero -->
      <section
        id="accueil"
        class="relative isolate overflow-hidden bg-navy-dark"
      >
        <img
          src="/images/association/association-hero.webp"
          alt="Habitants réunis lors d’un moment de convivialité dans le quartier"
          class="absolute inset-0 -z-20 h-full w-full object-cover object-center"
        />
        <div
          class="absolute inset-0 -z-10 bg-gradient-to-r from-navy-dark/95 via-navy-dark/80 to-navy-dark/35"
        ></div>
        <div
          class="absolute inset-0 -z-10 bg-gradient-to-t from-navy-dark/70 via-transparent to-transparent"
        ></div>

        <div
          class="mx-auto max-w-7xl px-4 py-20 sm:px-6 sm:py-28 lg:px-8 lg:py-36"
        >
          <div class="max-w-2xl">
            <span
              class="inline-flex items-center gap-2 rounded-full border border-white/25 bg-white/10 px-4 py-1.5 text-xs font-semibold tracking-wide text-white/95 backdrop-blur-sm uppercase"
            >
              <span class="h-2 w-2 rounded-full bg-sun"></span>
              Association loi 1901 · Val-de-Rivière
            </span>

            <h1
              class="mt-7 text-4xl font-bold tracking-tight text-white sm:text-5xl lg:text-6xl"
            >
              Faire grandir les liens entre voisins
            </h1>

            <p class="mt-6 text-lg leading-relaxed text-white/85 sm:text-xl">
              Depuis 2021,
              <strong class="font-semibold text-white"
                >Les Liens du Quartier</strong
              >
              œuvrent en faveur du lien social, de la solidarité et de
              l’entraide entre les habitants, dans un esprit de partage, de
              respect et de convivialité.
            </p>

            <div class="mt-9 flex flex-col gap-3 sm:flex-row sm:items-center">
              <a
                href="#adhesion"
                class="inline-flex items-center justify-center gap-2 rounded-full bg-sun px-7 py-3.5 text-sm font-bold text-navy-dark shadow-lg transition-transform hover:-translate-y-0.5"
              >
                Rejoindre l’association
                <svg
                  class="h-4 w-4"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2.5"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  aria-hidden="true"
                >
                  <path d="M5 12h14 M13 6l6 6-6 6" />
                </svg>
              </a>
              <a
                href="#activites"
                class="inline-flex items-center justify-center rounded-full border border-white/40 bg-white/10 px-7 py-3.5 text-sm font-semibold text-white backdrop-blur-sm transition-colors hover:bg-white/20"
              >
                Découvrir nos activités
              </a>
            </div>
          </div>
        </div>

        <div class="border-t border-white/15 bg-navy-dark/45 backdrop-blur-sm">
          <dl
            class="mx-auto grid max-w-7xl grid-cols-2 gap-x-6 gap-y-6 px-4 py-6 sm:px-6 md:grid-cols-4 lg:px-8"
          >
            <div>
              <dt
                class="text-xs font-medium tracking-wide text-white/65 uppercase"
              >
                Création
              </dt>
              <dd class="mt-1 text-xl font-bold text-white">2021</dd>
            </div>
            <div>
              <dt
                class="text-xs font-medium tracking-wide text-white/65 uppercase"
              >
                Territoire
              </dt>
              <dd class="mt-1 text-xl font-bold text-white">Val-de-Rivière</dd>
            </div>
            <div>
              <dt
                class="text-xs font-medium tracking-wide text-white/65 uppercase"
              >
                Missions
              </dt>
              <dd class="mt-1 text-xl font-bold text-white">5 engagements</dd>
            </div>
            <div>
              <dt
                class="text-xs font-medium tracking-wide text-white/65 uppercase"
              >
                Cotisation annuelle
              </dt>
              <dd class="mt-1 text-xl font-bold text-white">15 €</dd>
            </div>
          </dl>
        </div>
      </section>

      <!-- Présentation -->
      <section
        id="presentation"
        class="mx-auto max-w-7xl px-4 py-20 sm:px-6 sm:py-24 lg:px-8"
      >
        <div class="grid items-center gap-10 lg:grid-cols-2 lg:gap-16">
          <div class="relative">
            <div class="overflow-hidden rounded-3xl shadow-xl shadow-navy/10">
              <img
                src="/images/community/vie-locale.webp"
                alt="Habitants participant à la vie locale"
                class="aspect-[16/11] w-full object-cover"
              />
            </div>
            <div
              class="absolute -bottom-5 right-5 rounded-2xl border border-navy/10 bg-white px-5 py-4 shadow-lg sm:right-8"
            >
              <p class="text-xs font-semibold tracking-wide text-sky uppercase">
                Notre raison d’être
              </p>
              <p class="mt-1 text-sm font-semibold text-navy">
                Grandir ensemble, au plus près du quartier
              </p>
            </div>
          </div>

          <div>
            <p
              class="flex items-center gap-2 text-xs font-bold tracking-widest text-sky uppercase"
            >
              <span class="h-px w-7 bg-sun"></span>
              Qui sommes-nous ?
            </p>
            <h2
              class="mt-4 text-3xl font-bold tracking-tight text-navy sm:text-4xl"
            >
              Une association née du désir de se retrouver
            </h2>
            <p class="mt-5 text-base leading-relaxed text-navy/75 sm:text-lg">
              Les Liens du Quartier est une association à but non lucratif qui
              organise des activités et des événements permettant de favoriser
              les rencontres, de lutter contre l’isolement et de développer des
              initiatives collectives.
            </p>
            <p class="mt-4 text-base leading-relaxed text-navy/75">
              Elle encourage la participation de chacun à la vie locale dans un
              esprit de partage, de respect et de convivialité. Adhérents,
              bénévoles et habitants contribuent ensemble à faire vivre le
              quartier.
            </p>

            <ul class="mt-8 grid gap-3 sm:grid-cols-2">
              <li
                class="flex items-center gap-3 rounded-xl border border-navy/10 bg-white px-4 py-3 text-sm font-medium text-navy"
              >
                <span
                  class="flex h-8 w-8 shrink-0 items-center justify-center rounded-lg bg-leaf/15 text-leaf"
                >
                  <svg
                    class="h-4 w-4"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2.5"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    aria-hidden="true"
                  >
                    <path d="M20 6 9 17l-5-5" />
                  </svg>
                </span>
                Association loi 1901
              </li>
              <li
                class="flex items-center gap-3 rounded-xl border border-navy/10 bg-white px-4 py-3 text-sm font-medium text-navy"
              >
                <span
                  class="flex h-8 w-8 shrink-0 items-center justify-center rounded-lg bg-leaf/15 text-leaf"
                >
                  <svg
                    class="h-4 w-4"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2.5"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    aria-hidden="true"
                  >
                    <path d="M20 6 9 17l-5-5" />
                  </svg>
                </span>
                Ouverte à tous les habitants
              </li>
              <li
                class="flex items-center gap-3 rounded-xl border border-navy/10 bg-white px-4 py-3 text-sm font-medium text-navy"
              >
                <span
                  class="flex h-8 w-8 shrink-0 items-center justify-center rounded-lg bg-leaf/15 text-leaf"
                >
                  <svg
                    class="h-4 w-4"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2.5"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    aria-hidden="true"
                  >
                    <path d="M20 6 9 17l-5-5" />
                  </svg>
                </span>
                Sans but lucratif
              </li>
              <li
                class="flex items-center gap-3 rounded-xl border border-navy/10 bg-white px-4 py-3 text-sm font-medium text-navy"
              >
                <span
                  class="flex h-8 w-8 shrink-0 items-center justify-center rounded-lg bg-leaf/15 text-leaf"
                >
                  <svg
                    class="h-4 w-4"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2.5"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    aria-hidden="true"
                  >
                    <path d="M20 6 9 17l-5-5" />
                  </svg>
                </span>
                Portée par les bénévoles
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Missions -->
      <section id="missions" class="border-y border-navy/10 bg-white">
        <div class="mx-auto max-w-7xl px-4 py-20 sm:px-6 sm:py-24 lg:px-8">
          <div class="max-w-2xl">
            <p
              class="flex items-center gap-2 text-xs font-bold tracking-widest text-sky uppercase"
            >
              <span class="h-px w-7 bg-sun"></span>
              Nos missions
            </p>
            <h2
              class="mt-4 text-3xl font-bold tracking-tight text-navy sm:text-4xl"
            >
              Cinq engagements pour le quartier
            </h2>
            <p class="mt-4 text-base leading-relaxed text-navy/70">
              L’association poursuit plusieurs objectifs pour renforcer la
              cohésion locale et permettre à chacun de prendre part à la vie
              collective.
            </p>
          </div>

          <div class="mt-12 grid gap-5 sm:grid-cols-2 lg:grid-cols-3">
            <article
              v-for="mission in missions"
              :key="mission.title"
              class="group rounded-2xl border border-navy/10 bg-cream/60 p-6 transition-all hover:-translate-y-1 hover:border-sky/30 hover:bg-white hover:shadow-lg hover:shadow-navy/5"
            >
              <span
                class="inline-flex h-12 w-12 items-center justify-center rounded-xl bg-navy text-sun transition-colors group-hover:bg-sky"
              >
                <svg
                  class="h-6 w-6"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.75"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  aria-hidden="true"
                >
                  <path :d="mission.icon" />
                </svg>
              </span>
              <h3 class="mt-5 text-lg font-bold text-navy">
                {{ mission.title }}
              </h3>
              <p class="mt-2 text-sm leading-relaxed text-navy/70">
                {{ mission.description }}
              </p>
            </article>
          </div>
        </div>
      </section>

      <!-- Activités -->
      <section
        id="activites"
        class="mx-auto max-w-7xl px-4 py-20 sm:px-6 sm:py-24 lg:px-8"
      >
        <div
          class="flex flex-col justify-between gap-6 md:flex-row md:items-end"
        >
          <div class="max-w-2xl">
            <p
              class="flex items-center gap-2 text-xs font-bold tracking-widest text-sky uppercase"
            >
              <span class="h-px w-7 bg-sun"></span>
              Nos activités
            </p>
            <h2
              class="mt-4 text-3xl font-bold tracking-tight text-navy sm:text-4xl"
            >
              Des rendez-vous tout au long de l’année
            </h2>
            <p class="mt-4 text-base leading-relaxed text-navy/70">
              Ateliers, entraide, fêtes et projets collectifs : chacun peut
              trouver sa place et contribuer à sa manière.
            </p>
          </div>
          <a
            href="#adhesion"
            class="inline-flex shrink-0 items-center gap-2 text-sm font-bold text-navy underline decoration-sun decoration-2 underline-offset-4 transition-colors hover:text-sky"
          >
            Participer aux activités
            <span aria-hidden="true">→</span>
          </a>
        </div>

        <div class="mt-12 grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
          <article
            v-for="activity in activities"
            :key="activity.title"
            class="group flex flex-col overflow-hidden rounded-2xl border border-navy/10 bg-white shadow-sm transition-all hover:-translate-y-1 hover:shadow-xl hover:shadow-navy/10"
          >
            <div class="relative overflow-hidden">
              <img
                :src="activity.image"
                :alt="activity.alt"
                class="aspect-[4/3] w-full object-cover transition-transform duration-500 group-hover:scale-105"
              />
              <span
                class="absolute left-4 top-4 rounded-full bg-white/95 px-3 py-1 text-xs font-bold text-navy shadow-sm"
              >
                {{ activity.tag }}
              </span>
            </div>
            <div class="flex flex-1 flex-col p-5">
              <h3 class="text-lg font-bold text-navy">{{ activity.title }}</h3>
              <p class="mt-2 flex-1 text-sm leading-relaxed text-navy/70">
                {{ activity.description }}
              </p>
            </div>
          </article>
        </div>
      </section>

      <!-- Galerie : vie du quartier -->
      <section id="vie-associative" class="bg-navy/95 text-white">
        <div class="mx-auto max-w-7xl px-4 py-20 sm:px-6 sm:py-24 lg:px-8">
          <div class="max-w-2xl">
            <p
              class="flex items-center gap-2 text-xs font-bold tracking-widest text-sun uppercase"
            >
              <span class="h-px w-7 bg-sun"></span>
              La vie du quartier
            </p>
            <h2 class="mt-4 text-3xl font-bold tracking-tight sm:text-4xl">
              Des visages, des gestes, des rencontres
            </h2>
            <p class="mt-4 text-base leading-relaxed text-white/75">
              Derrière chaque atelier, chaque colis et chaque réunion, ce sont
              des habitants qui se mobilisent pour faire vivre leur quartier.
            </p>
          </div>

          <div
            class="mt-12 grid grid-cols-2 gap-3 md:h-[440px] md:grid-cols-4 md:grid-rows-2 md:gap-4"
          >
            <figure
              v-for="photo in gallery"
              :key="photo.image"
              :class="
                photo.featured
                  ? 'group relative col-span-2 overflow-hidden rounded-2xl md:row-span-2'
                  : 'group relative overflow-hidden rounded-2xl'
              "
            >
              <img
                :src="photo.image"
                :alt="photo.alt"
                :class="
                  photo.featured
                    ? 'aspect-[16/10] h-full w-full object-cover transition-transform duration-500 group-hover:scale-105 md:aspect-auto'
                    : 'aspect-square h-full w-full object-cover transition-transform duration-500 group-hover:scale-105 md:aspect-auto'
                "
              />
              <figcaption
                class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-navy-dark/90 via-navy-dark/40 to-transparent px-4 pb-4 pt-10"
              >
                <span
                  :class="
                    photo.featured
                      ? 'text-base font-bold sm:text-lg'
                      : 'text-xs font-semibold sm:text-sm'
                  "
                >
                  {{ photo.caption }}
                </span>
              </figcaption>
            </figure>
          </div>
        </div>
      </section>

      <!-- Adhésion & Permanences -->
      <section
        id="adhesion"
        class="mx-auto max-w-7xl px-4 py-20 sm:px-6 sm:py-24 lg:px-8"
      >
        <div class="grid gap-6 lg:grid-cols-2 lg:gap-8">
          <div
            class="relative overflow-hidden rounded-3xl bg-navy p-8 text-white sm:p-10"
          >
            <div
              class="absolute -top-16 -right-16 h-56 w-56 rounded-full bg-sky/20 blur-2xl"
              aria-hidden="true"
            ></div>
            <p
              class="flex items-center gap-2 text-xs font-bold tracking-widest text-sun uppercase"
            >
              <span class="h-px w-7 bg-sun"></span>
              Rejoindre l’association
            </p>
            <h2
              class="relative mt-4 text-3xl font-bold tracking-tight sm:text-4xl"
            >
              L’adhésion est ouverte à tous
            </h2>
            <p
              class="relative mt-4 max-w-lg text-base leading-relaxed text-white/80"
            >
              Toute personne intéressée peut devenir adhérent et participer à la
              vie associative, aux activités et aux projets collectifs, selon
              ses disponibilités et ses envies.
            </p>

            <div
              class="relative mt-8 flex items-baseline gap-3 rounded-2xl border border-white/15 bg-white/10 px-5 py-4"
            >
              <span class="text-4xl font-bold text-sun">15 €</span>
              <span class="text-sm text-white/80">cotisation annuelle</span>
            </div>

            <a
              href="mailto:contact@lesliensduquartier.fr?subject=Demande%20d%27adh%C3%A9sion"
              class="relative mt-8 inline-flex items-center gap-2 rounded-full bg-sun px-7 py-3.5 text-sm font-bold text-navy-dark transition-transform hover:-translate-y-0.5"
            >
              Demander une adhésion
              <svg
                class="h-4 w-4"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2.5"
                stroke-linecap="round"
                stroke-linejoin="round"
                aria-hidden="true"
              >
                <path d="M5 12h14 M13 6l6 6-6 6" />
              </svg>
            </a>
          </div>

          <div class="rounded-3xl border border-navy/10 bg-white p-8 sm:p-10">
            <p
              class="flex items-center gap-2 text-xs font-bold tracking-widest text-sky uppercase"
            >
              <span class="h-px w-7 bg-sun"></span>
              Informations pratiques
            </p>
            <h2
              class="mt-4 text-2xl font-bold tracking-tight text-navy sm:text-3xl"
            >
              Horaires indicatifs des permanences
            </h2>
            <p class="mt-3 text-sm leading-relaxed text-navy/70">
              Passez nous voir pour poser vos questions, découvrir les activités
              ou proposer votre aide.
            </p>

            <dl
              class="mt-7 divide-y divide-navy/10 rounded-2xl border border-navy/10 bg-cream/70 px-5"
            >
              <div
                v-for="permanence in permanences"
                :key="permanence.day"
                class="flex items-center justify-between gap-4 py-4"
              >
                <dt class="text-sm font-semibold text-navy">
                  {{ permanence.day }}
                </dt>
                <dd class="text-sm font-medium text-navy/80">
                  {{ permanence.hours }}
                </dd>
              </div>
            </dl>

            <p class="mt-5 text-xs leading-relaxed text-navy/55">
              Ces horaires sont donnés à titre fictif et peuvent varier selon
              les activités organisées.
            </p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="border-t border-navy/10 bg-white">
        <div class="mx-auto max-w-7xl px-4 py-16 sm:px-6 sm:py-20 lg:px-8">
          <div
            class="flex flex-col items-start justify-between gap-8 lg:flex-row lg:items-center"
          >
            <div class="max-w-xl">
              <p
                class="flex items-center gap-2 text-xs font-bold tracking-widest text-sky uppercase"
              >
                <span class="h-px w-7 bg-sun"></span>
                Nous contacter
              </p>
              <h2
                class="mt-4 text-3xl font-bold tracking-tight text-navy sm:text-4xl"
              >
                Une question, une idée, une envie de participer ?
              </h2>
              <p class="mt-4 text-base leading-relaxed text-navy/70">
                Pour toute question, demande d’information ou proposition de
                collaboration, écrivez-nous.
              </p>
            </div>

            <div class="flex w-full flex-col gap-3 sm:w-auto">
              <a
                href="mailto:contact@lesliensduquartier.fr"
                class="inline-flex items-center justify-center gap-3 rounded-full bg-navy px-7 py-4 text-sm font-bold text-white shadow-sm transition-colors hover:bg-navy-dark"
              >
                <svg
                  class="h-5 w-5 text-sun"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.75"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  aria-hidden="true"
                >
                  <rect x="2" y="4" width="20" height="16" rx="2" />
                  <path d="m2 7 10 6 10-6" />
                </svg>
                contact@lesliensduquartier.fr
              </a>
              <p class="text-center text-xs font-medium text-navy/55">
                Val-de-Rivière, France · commune fictive
              </p>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Pied de page -->
    <footer class="bg-navy-dark text-white/75">
      <div class="mx-auto max-w-7xl px-4 py-12 sm:px-6 lg:px-8">
        <div
          class="flex flex-col justify-between gap-8 md:flex-row md:items-start"
        >
          <div class="max-w-sm">
            <div class="flex items-center gap-3">
              <img
                src="/images/association/logo.svg"
                alt=""
                class="h-10 w-10"
              />
              <span class="text-lg font-bold text-white"
                >Les Liens du Quartier</span
              >
            </div>
            <p class="mt-4 text-sm leading-relaxed">
              Solidarité, lien social, entraide et animation locale à
              Val-de-Rivière depuis 2021.
            </p>
          </div>

          <nav
            class="flex flex-wrap gap-x-6 gap-y-3 text-sm"
            aria-label="Navigation de pied de page"
          >
            <a
              v-for="item in navigation"
              :key="item.href"
              :href="item.href"
              class="transition-colors hover:text-white"
            >
              {{ item.label }}
            </a>
            <a href="#contact" class="transition-colors hover:text-white"
              >Contact</a
            >
          </nav>
        </div>

        <div
          class="mt-10 flex flex-col gap-3 border-t border-white/15 pt-6 text-xs sm:flex-row sm:items-center sm:justify-between"
        >
          <p>
            © {{ new Date().getFullYear() }} Les Liens du Quartier — Association
            loi 1901.
          </p>
          <p>
            Association entièrement fictive créée dans un cadre pédagogique et
            de démonstration.
          </p>
        </div>
      </div>
    </footer>
  </div>
</template>
