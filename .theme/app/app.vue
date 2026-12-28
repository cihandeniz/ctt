<template>
  <header class="mx-auto flex max-w-352 flex-wrap items-center gap-x-6 px-6 py-4">
    <NuxtLink to="/" class="flex items-center gap-3 font-mono text-xl font-bold text-strong">
      <img src="/logo.svg" alt="" class="h-7">
      CTT
    </NuxtLink>
    <button
      type="button"
      aria-label="Menu"
      :aria-expanded="open"
      class="ml-auto cursor-pointer px-2 text-2xl leading-none text-strong hover:text-brand md:hidden"
      @click="open = !open"
    >
      {{ open ? "×" : "☰" }}
    </button>
    <nav
      class="flex gap-x-6 max-md:w-full max-md:flex-col max-md:gap-y-2 max-md:pt-4 md:ml-auto"
      :class="{ 'max-md:hidden': !open }"
      @click="open = false"
    >
      <NuxtLink v-for="[title, path] in menu" :key="path" :to="path" exact-active-class="text-brand!">{{ title }}</NuxtLink>
      <div class="flex gap-x-6">
        <a v-for="{ icon, title, url } in links" :key="icon" :href="url" :title="title" :aria-label="title">
          <Icon :name="icon" />
        </a>
      </div>
    </nav>
  </header>
  <NuxtPage />
  <div class="mt-12 border-t border-line">
    <footer class="mx-auto flex max-w-352 flex-wrap justify-between gap-6 px-6 py-6 font-mono text-sm text-dim">
      <div>
        <NuxtLink to="/" class="flex items-center gap-2 font-bold text-strong opacity-50 grayscale hover:opacity-100">
          <img src="/logo.svg" alt="" class="h-4">
          CTT
        </NuxtLink>
        <p class="mt-4 mb-0">
          Copyright (c) 2026 Mouseless -
          <a :href="`${repository}/blob/main/LICENSE`" class="text-dim hover:text-brand">AGPL-3.0-only</a>
        </p>
      </div>
      <nav class="sm:text-right">
        <NuxtLink
          v-for="[title, path] in menu"
          :key="path"
          :to="path"
          class="block py-0.5 text-dim hover:text-brand"
          exact-active-class="text-brand!"
        >
          {{ title }}
        </NuxtLink>
        <a
          v-for="{ icon, text, url } in links"
          :key="icon"
          :href="url"
          class="block py-0.5 text-dim hover:text-brand"
        >
          <Icon :name="icon" /> {{ text }}
        </a>
      </nav>
    </footer>
  </div>
</template>
<script setup lang="ts">
import { repository, room } from "~~/pages";

const open = ref(false);
const menu = [
  ["Language", "/lang"],
  ["Examples", "/lang/examples"],
  ["Tool", "/docs/tool"],
  ["Agents", "/lang/agents/language"],
  ["Release notes", "/docs/release-notes"]
];
const links = [
  { icon: "github", title: "GitHub", text: "mouseless/ctt", url: repository },
  { icon: "matrix", title: "Matrix", text: room, url: `https://matrix.to/#/${room}` }
] as const;
</script>
