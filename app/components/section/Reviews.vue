<template>
  <div
    class="relative flex h-full w-full flex-col items-center justify-center overflow-hidden rounded-lg bg-background md:shadow-xl mx-auto"
  >
    <!-- First Marquee -->
    <Marquee
      pause-on-hover
      class="[--duration:20s]"
    >
      <ReviewCard
        v-for="review in firstRow"
        :key="review.body"
        :img="review.img"
        :name="review.name"
        :body="review.body"
      />
    </Marquee>

    <!-- Second Marquee (reverse) -->
    <Marquee
      reverse
      pause-on-hover
      class="[--duration:20s]"
    >
      <ReviewCard
        v-for="review in secondRow"
        :key="review.body"
        :img="review.img"
        :name="review.name"
        :body="review.body"
      />
    </Marquee>

    <!-- Left Gradient -->
    <div
      class="pointer-events-none absolute inset-y-0 left-0 w-1/3 bg-gradient-to-r from-white dark:from-background"
    ></div>

    <!-- Right Gradient -->
    <div
      class="pointer-events-none absolute inset-y-0 right-0 w-1/3 bg-gradient-to-l from-white dark:from-background"
    ></div>
  </div>
</template>

<script setup lang="ts">
import ReviewCard from '~/components/ui/marquee/ReviewCard.vue';
// Reviews data
const reviews = [
  {
    name: "e-Tax คืออะไร?",
    body: "ระบบออกและส่งใบกำกับภาษี/ใบแจ้งหนี้ในรูปแบบอิเล็กทรอนิกส์",
    img: "https://avatar.vercel.sh/jack",
  },
  {
    name: "ทำไมต้องใช้ e-Tax?",
    body: "ถูกกฎหมาย ประหยัดต้นทุน ลดกระดาษ และเพิ่มความน่าเชื่อถือ",
    img: "https://avatar.vercel.sh/jill",
  },
  {
    name: "ใครต้องใช้ e-Tax?",
    body: "ผู้ประกอบการจด VAT ทั้ง SME และบริษัทใหญ่",
    img: "https://avatar.vercel.sh/john",
  },
  {
    name: "e-Tax ถูกกฎหมายไหม?",
    body: "ถูกต้องตามประกาศกรมสรรพากรและมาตรฐาน ETDA",
    img: "https://avatar.vercel.sh/jane",
  },
  {
    name: "ต้องขอเครื่องหมาย Digital Signature (CA) ไหม?",
    body: "e-Tax Invoice by TimeStamp (ไม่ใช้ CA)",
    img: "https://avatar.vercel.sh/jenny",
  },
  {
    name: "ต้องใช้อุปกรณ์อะไร?",
    body: "คอมพิวเตอร์ อินเทอร์เน็ต และซอฟต์แวร์ที่รองรับ e-Tax XML/PDF",
    img: "https://avatar.vercel.sh/jane",
  },
  {
    name: " e-Tax เก็บเอกสารอย่างไร?",
    body: "เก็บไฟล์ XML + PDF/A-3 อย่างน้อย 5 ปี ตามกฎหมาย",
    img: "https://avatar.vercel.sh/jack",
  },
  {
    name: "ลูกค้ารับใบกำกับภาษีได้อย่างไร?",
    body: "ผ่านอีเมลหรือระบบ API/Portal ของผู้ให้บริการ",
    img: "https://avatar.vercel.sh/james",
  },
  {
    name: "ระบบ e-Tax ปลอดภัยไหม?",
    body: "ใช้การเข้ารหัส มาตรฐาน ETDA และ Timestamp",
    img: "https://avatar.vercel.sh/john",
  },
  {
    name: "เริ่มใช้ e-Tax ทำอย่างไร?",
    body: "สมัครเข้าระบบกรมสรรพากร เลือกผู้ให้บริการ หรือพัฒนาระบบเอง",
    img: "https://avatar.vercel.sh/jill",
  },
];

// Split reviews into two rows
const firstRow = ref(reviews.slice(0, reviews.length / 2));
const secondRow = ref(reviews.slice(reviews.length / 2));
</script>