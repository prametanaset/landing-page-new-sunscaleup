<template>
  <div class="flex flex-col w-full">
    <div
      class="text-3xl md:text-3xl dark:text-white font-heading font-extrabold text-center"
    >
      Seamlessly integrates with how you work, write, and create
    </div>
    <section
      v-for="(sec, i) in sections"
      :key="i"
      class="max-w-6xl mx-auto w-full px-4 py-16 grid grid-cols-1 md:grid-cols-2 items-center gap-10"
    >
      <!-- Bento Grid -->
      <div
        :class="[sec.reverseOnMd ? 'order-1 md:order-1' : 'order-1 md:order-2']"
      >
        <div
          class="grid mx-auto max-w-4xl w-full gap-4 grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 auto-rows-[30rem]"
        >
          <BentoGridCard
            v-for="(feature, idx) in sec.features"
            :key="`${i}-${idx}`"
            :name="feature.name"
            :description="feature.description"
            :href="feature.href"
            :cta="feature.cta || 'Learn more'"
            :icon="feature.icon"
            :class="feature.class"
          >
            <template v-if="feature.image" #background>
              <div
                class="absolute inset-0 bg-center bg-cover opacity-70 transition duration-150 ease-in-out group-hover:opacity-20"
                :style="`background-image: url('${feature.image}')`"
              />
            </template>
          </BentoGridCard>
        </div>
      </div>

      <!-- Text -->
      <div
        :class="[
          sec.reverseOnMd
            ? 'order-2 md:order-2 text-center md:text-left'
            : 'order-2 md:order-1 text-center md:text-left',
        ]"
      >
        <h2
          class="text-3xl md:text-5xl font-heading font-extrabold dark:text-white"
        >
          {{ sec.heading }}
        </h2>
        <p class="text-base text-muted-foreground/90">{{ sec.body }}</p>
      </div>
    </section>
  </div>
</template>

<script lang="ts" setup>
import BentoGridCard from "../ui/bento-grid/BentoGridCard.vue";

type Feature = {
  name: string;
  description: string;
  href: string;
  cta: string; // <- ต้องเป็น string เสมอ
  image?: string;
  icon?: string;
  class?: any;
};

const featuresA: Feature[] = [
  {
    name: "Save your files",
    description: "We automatically save your files as you type.",
    href: "/",
    image:
      "https://images.pexels.com/photos/2762083/pexels-photo-2762083.jpeg?auto=compress&cs=tinysrgb&w=1260&h=750&dpr=1",
    cta: "Learn more",
  },
];

const featuresB: Feature[] = [
  {
    name: "Real-time sync",
    description: "Work seamlessly across devices in real time.",
    href: "/",
    image:
      "https://images.pexels.com/photos/1181673/pexels-photo-1181673.jpeg?auto=compress&cs=tinysrgb&w=1260&h=750&dpr=1",
    cta: "Learn more",
  },
];

const featuresC: Feature[] = [
  {
    name: "Sunscaleup Mail",
    description: "Work seamlessly across devices in real time.",
    href: "/",
    image:
      "/img/storage.png",
    cta: "Learn more",
  },
];

type Section = {
  kicker: string;
  heading: string;
  body: string;
  features: Feature[];
  reverseOnMd?: boolean;
};

const sections: Section[] = [
  {
    kicker: "การปรับใช้ทำได้ง่าย",
    heading: "ระบบที่ทันสมัย",
    body: "ออกแบบให้ติดตั้งรวดเร็ว ปรับแต่งยืดหยุ่น และต่อขยายได้ทันที",
    features: featuresA,
    reverseOnMd: true, // Bento ซ้าย
  },
  {
    kicker: "ปรับขนาดตามทีมของคุณ",
    heading: "โครงสร้างที่ยืดหยุ่น",
    body: "ขยายจากโปรเจ็กต์เดียวไปสู่หลายทีมได้อย่างราบรื่น พร้อมบันทึกอัตโนมัติทุกขั้นตอน",
    features: featuresB,
    reverseOnMd: false, // Bento ขวา
  },
  {
    kicker: "ปรับขนาดตามทีมของคุณ",
    heading: "โครงสร้างที่ยืดหยุ่น",
    body: "ขยายจากโปรเจ็กต์เดียวไปสู่หลายทีมได้อย่างราบรื่น พร้อมบันทึกอัตโนมัติทุกขั้นตอน",
    features: featuresC,
    reverseOnMd: true, // Bento ขวา
  },
];
</script>
