<template>
  <div class="min-h-screen w-full flex flex-col">
    <!-- Header -->
    <header
      class="bg-background sticky inset-x-0 top-0 z-50 flex items-center gap-2 border-b"
    >
      <LiquidGlass
        container-class="fixed z-[99998] top-[env(safe-area-inset-top)] md:top-4 left-1/2 -translate-x-1/2 transform-gpu
                   w-full max-w-[48rem] px-4 md:px-6 py-3
                   flex flex-row items-center justify-between gap-3
                   flex-nowrap whitespace-nowrap"
      >
        <div class="flex items-center justify-between min-w-0 flex-1">
          <img src="/logo/logo_sunscaleup.png" alt="Logo" class="h-6 w-auto" />
          <Button
            class="shrink-0"
            variant="ghost"
            size="icon"
            aria-label="Open menu"
          >
            <AlignJustify class="size-5" />
          </Button>
        </div>
      </LiquidGlass>
    </header>

    <!-- Cursor -->
    <!-- <FluidCursor class="z-[7]"/> -->

    <!-- Full viewport section -->
    <main class="flex-1">
      <slot />
    </main>
    <SectionFooter
      logo-src="https://inspiria.pages.dev/logo.svg"
      brand-name="Sunscaleup"
      :year="2040"
    />
  </div>
</template>

<script lang="ts" setup>
import { AlignJustify } from "lucide-vue-next";
</script>
