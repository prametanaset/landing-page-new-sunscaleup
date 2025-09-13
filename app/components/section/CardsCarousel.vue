<template>
  <div
    class="flex flex-col items-center justify-center py-12 mx-auto"
  >
  <div
      class="text-3xl md:text-5xl dark:text-white font-heading font-extrabold text-center"
    >
      ดูไฮไลท์ต่างๆ
    </div>
    <AppleCardCarousel class=" overflow-visible">
      <AppleCarouselItem
        v-for="(card, index) in data"
        :key="index"
        :index="index"
      >
        <AppleCard :card="card" :index="index" :layout="true">
          <div
            :key="`dummy-content${index}`"
            class="mb-4 rounded-3xl bg-[#F5F5F7] p-8 md:p-14 dark:bg-neutral-800"
          >
            <p
              class="mx-auto max-w-3xl font-sans text-base text-neutral-600 md:text-2xl dark:text-neutral-400"
            >
              <span class="font-bold text-neutral-700 dark:text-neutral-200">
                The first rule of Apple club is that you boast about Apple club.
              </span>
              Keep a journal, quickly jot down a grocery list, and take amazing
              class notes. Want to convert those notes to text? No problem.
              Langotiya jeetu ka mara hua yaar is ready to capture every
              thought.
            </p>
            <img
              src="https://assets.aceternity.com/macbook.png"
              alt="Macbook mockup from Aceternity UI"
              height="500"
              width="500"
              class="mx-auto size-full object-contain md:size-1/2"
            />
          </div>
        </AppleCard>
      </AppleCarouselItem>
    </AppleCardCarousel>
  </div>
</template>

<script lang="ts" setup>
const data = [
  {
    category: "e-Tax",
    title: "ยื่นภาษีได้ง่ายในไม่กี่คลิก",
    src: "/img/mac.png",
  },
  {
    category: "Paperless",
    title: "ลดเอกสารกองโต สู่ระบบดิจิทัล 100%",
    src: "/img/paperless.jpg",
  },
  {
    category: "Compliance",
    title: "มาตรฐาน ETDA และสรรพากร ครบถ้วน",
    src: "https://hilight.thaicdn.net/img_cms2/user/pimor/2022/dairy/0_120.jpg",
  },
  {
    category: "Business",
    title: "ทำธุรกิจได้ต่อเนื่อง ไม่สะดุดเรื่องเอกสาร",
    src: "/img/hands-mobile.png",
  },
  {
    category: "SMEs & Hotels",
    title: "เหมาะกับ SME, โรงแรม และ OTOP",
    src: "/img/sme.jpg",
  },
  {
    category: "Join Us",
    title: "เติบโตไปกับ ScaleTax — ยุคใหม่ของ e-Tax ไทย",
    src: "/img/poster.png",
  },
];

</script>
