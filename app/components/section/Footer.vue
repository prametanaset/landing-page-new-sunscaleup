<!-- components/section/AppFooter.vue -->
<template>
  <footer class="w-full bg-transparent px-8 py-20">
        <Separator class="my-8 opacity-30" />

    <div
      class="max-w-7xl mx-auto text-sm text-neutral-500
             flex sm:flex-row flex-col justify-between items-start md:px-8"
    >
      <!-- Brand -->
      <div>
        <div class="mr-0 md:mr-4 md:flex mb-4">
          <NuxtLink
            to="/"
            class="font-normal flex space-x-2 items-center text-sm mr-4 px-2 py-1 relative z-20"
          >
            <img :src="logoSrc" alt="logo" width="30" height="30" />
            <span class="font-bold text-white text-2xl">{{ brandName }}</span>
          </NuxtLink>
        </div>
        <div class="mt-2 ml-2">
          © Copyright {{ year }}. All rights reserved.
        </div>
      </div>

      <!-- Link groups -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-10 items-start mt-10 sm:mt-0 md:mt-0">
        <div
          v-for="group in groups"
          :key="group.title"
          class="w-full flex justify-center space-y-4 flex-col"
        >
          <p class="text-neutral-600 dark:text-neutral-300 font-bold">
            {{ group.title }}
          </p>
          <!-- <ul class="list-none space-y-4">
            <li v-for="link in group.links" :key="link.label" class="list-none">
              <NuxtLink
                v-if="!isExternal(link.to)"
                :to="link.to"
                class="transition-colors text-neutral-600 dark:text-neutral-300 hover:text-neutral-800 dark:hover:text-neutral-50"
              >
                {{ link.label }}
              </NuxtLink>
              <a
                v-else
                :href="link.to"
                target="_blank"
                rel="noopener"
                class="transition-colors text-neutral-600 dark:text-neutral-300 hover:text-neutral-800 dark:hover:text-neutral-50"
              >
                {{ link.label }}
              </a>
            </li>
          </ul> -->
        </div>
      </div>
    </div>
    <p class="text-center mt-20 text-5xl md:text-9xl lg:text-[12rem] xl:text-[13rem] font-bold bg-clip-text text-transparent bg-gradient-to-b from-neutral-50 dark:from-neutral-950 to-neutral-200 dark:to-neutral-800 inset-x-0">{{ brandName }}</p>
  </footer>
</template>

<script setup lang="ts">
import { Separator } from "@/components/ui/separator";

interface LinkItem { label: string; to: string }
interface LinkGroup { title: string; links: LinkItem[] }

const props = withDefaults(defineProps<{
  brandName?: string;
  logoSrc?: string;
  year?: number;
  groups?: LinkGroup[];
}>(), {
  brandName: "Inspiria",
  logoSrc: "/logo.svg",
  // 👇 ใส่ปีปัจจุบันตรง ๆ ไม่ต้องพึ่งตัวแปร
  year: new Date().getFullYear(),
  groups: () => ([
    {
      title: "Pages",
      links: [
        { label: "All Products", to: "/" },
        { label: "Studio", to: "/" },
        { label: "Clients", to: "/" },
        { label: "Pricing", to: "/" },
        { label: "Blog", to: "/" },
      ],
    },
    {
      title: "Follow us on",
      links: [
        { label: "Facebook", to: "https://facebook.com" },
        { label: "Instagram", to: "https://instagram.com" },
        { label: "Twitter", to: "https://twitter.com" },
        { label: "LinkedIn", to: "https://linkedin.com" },
      ],
    },
    {
      title: "Legal",
      links: [
        { label: "Privacy Policy", to: "/privacy" },
        { label: "Terms of Service", to: "/terms" },
        { label: "Cookie Policy", to: "/cookies" },
      ],
    },
    {
      title: "Register",
      links: [
        { label: "Sign Up", to: "/signup" },
        { label: "Sign In", to: "/signin" },
        { label: "Forgot Password", to: "/forgot" },
      ],
    },
  ]),
});

function isExternal(to: string) {
  return /^https?:\/\//.test(to);
}

const { brandName, logoSrc, year, groups } = toRefs(props);
</script>
