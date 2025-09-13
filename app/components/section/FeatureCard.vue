<template>
  <div class="max-w-6xl px-4 flex flex-col w-full mx-auto gap-4 py-12">
    <div class="text-lg text-muted-foreground font-light text-center">
      Sunscaleup Mail
    </div>
    <div
      class="text-3xl md:text-5xl dark:text-white font-heading font-extrabold text-center"
    >
      ระบบอีเมลที่ทรงพลังและใช้งานง่าย
    </div>
      <div
        class="col-span-10 col-start-2 grid grid-cols-1 items-center justify-items-start gap-8 md:grid-cols-2"
      >
        <div class="grid grid-cols-1 md:grid-cols-6 md:order-1">
          <div class="md:col-span-4 md:col-start-2">
            <h3 class="mb-4 text-3xl">Faster access to ChatGPT</h3>
            <div class="prose">
              <p class="[&amp;:not(:last-child)]:mb-sm">
                Open ChatGPT from any screen on your desktop with the keyboard
                shortcut. Use Option + Space on macOS or Alt + Space on Windows.
              </p>
            </div>
          </div>
        </div>
        <div class="h-full w-full md:order-2 rounded-md">
          <div class="h-full w-full ">
            <div
              class="mx-auto aspect-square h-full w-full pointer-events-none "
            >
              <iframe
                src="https://player.vimeo.com/video/1027847322?h=c23e4379ac&amp;loop=true&amp;controls=0&amp;autopause=0&amp;muted=1"
                allow="autoplay; fullscreen; picture-in-picture; clipboard-write"
                title="Launcher interface with a focus on launching ChatGPT. The interface has a clean design, with icons and search options displayed, showcasing a smooth, intuitive user experience."
                class="h-[65vh]  w-full rounded-md"
                data-ready="true"
              ></iframe>
            </div>
          </div>
        </div>
      </div>
    </div>
</template>

<script lang="ts" setup>
const notifications = [
  {
    title: "Your call has been confirmed.",
    description: "1 hour ago",
  },
  {
    title: "You have a new message!",
    description: "1 hour ago",
  },
  {
    title: "Your subscription is expiring soon!",
    description: "2 hours ago",
  },
];
</script>

<style></style>
