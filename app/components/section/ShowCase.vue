<template>
  <AuroraBackground class="absolute inset-0 min-h-screen overflow-y-hidden">
    <div class="absolute inset-0 bg-black/20 z-0"></div>

    <Motion
      as="div"
      :initial="{ opacity: 0, y: 40, filter: 'blur(10px)' }"
      :while-in-view="{ opacity: 1, y: 0, filter: 'blur(0px)' }"
      :transition="{ delay: 0.3, duration: 0.8, ease: 'easeInOut' }"
      class="flex flex-col items-center justify-center gap-4 z-[1] max-w-4xl px-4 sm:mt-64 mt-48"
    >
      <div
        class="text-center text-5xl sm:text-6xl md:text-7xl dark:text-white font-heading font-extrabold tracking-tighter"
      >
        e-Tax ไม่ใช่แค่ระบบใหม่ แต่คืออนาคตของธุรกิจไทย
      </div>
      <div
        class="text-lg text-muted-foreground font-medium text-center max-w-2xl"
      >
        กันยายน 2568 — เตรียมตัวให้พร้อมสำหรับการเปลี่ยนแปลงครั้งใหญ่
      </div>
      <!-- <NuxtLink to="https://www.dev.sunscaleup.com/login" target="_blank"> -->
        <RainbowButton class="mt-4">พบกันเร็วๆนี้</RainbowButton>
      <!-- </NuxtLink> -->
    </Motion>
    <!-- Motion #2: Showcase Image + BorderBeam -->
    <Motion
      as="section"
      :initial="{ opacity: 0, y: 30, filter: 'blur(8px)' }"
      :while-in-view="{ opacity: 1, y: 0, filter: 'blur(0px)' }"
      :transition="{ delay: 0.4, duration: 0.8, ease: 'easeInOut' }"
      class="mx-auto mt-16 max-w-4xl px-4 z-[1]"
    >
      <div class="relative w-full overflow-hidden rounded-xl">
        <img
          data-nuxt-img
          srcset="
            /img/login.png 1x,
            /img/login.png 2x
          "
          src="/img/login.png"
          alt="Showcase"
          class="block w-full rounded-xl"
        />

        <!-- BorderBeam (ถ้าคอมโพเนนต์รองรับ className/class ให้ส่ง z-index ด้วย) -->
        <BorderBeam
          :size="250"
          :duration="6"
          :delay="9"
          :border-width="2"
          class="pointer-events-none z-20"
        />

        <!-- Gradient ทับเฉพาะด้านล่างของรูป -->
        <div
          class="pointer-events-none absolute inset-x-0 bottom-0 h-24 md:h-28 bg-gradient-to-b from-transparent via-black/40 to-black rounded-b-xl z-10"
        ></div>
      </div>
    </Motion>
    <div
      class="absolute bottom-0 w-full h-96 bg-gradient-to-t from-background to-transparent z-2"
    ></div>
  </AuroraBackground>
</template>

<script setup lang="ts">
import { Motion } from "motion-v";
</script>
