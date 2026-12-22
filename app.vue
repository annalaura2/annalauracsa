<template>
  <NuxtRouteAnnouncer />
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>

<script setup lang="ts">
useSeoMeta({
  title: "Anna Laura | Full-Stack Developer",
  ogTitle: "Anna Laura | Full-Stack Developer",
  description: "Olá! Eu sou a Anna, uma desenvolvedora full-stack.",
  ogDescription: "Conheça meu trabalho como desenvolvedora.",
  ogType: "website",
  ogUrl: "https://annalauracsa.vercel.app/",
  ogLocale: "pt_BR",
});
</script>
