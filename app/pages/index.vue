<template>
  <div>
    <div class="relative min-h-[100svh]">
      <SectionShowCase />
    </div>
     <div class="mt-20">
      <SectionReviews />
     </div>
    <div class="mt-40 flex flex-col gap-20 overflow-hidden md:px-10 relative">
     
      <!-- <SectionSafari /> -->
      <!-- <SectionFeatureCard /> -->
      <SectionBento />

      <!-- <SectionTrusted /> -->
    </div>
    <div class="mt-10">
          <SectionCardsCarousel />

    </div>
    <!-- <SectionTestimonials /> -->

  </div>
</template>

<script lang="ts" setup>
const colorMode = useColorMode();

onMounted(() => {
  colorMode.preference = "dark";
});
</script>

<style></style>
