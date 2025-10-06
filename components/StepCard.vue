<template>
  <div class="relative">
    <div class="border-2 border-brand-yellow rounded-full w-[260px] h-[260px] sm:w-[280px] sm:h-[280px] md:w-[240px] md:h-[240px] lg:w-[280px] lg:h-[280px] flex flex-col items-center justify-center px-6 py-8 bg-white">
      <div class="text-5xl sm:text-6xl md:text-5xl lg:text-6xl font-bold mb-3 md:mb-4">{{ number }}</div>
      <div class="text-center text-sm sm:text-base md:text-sm lg:text-base leading-tight">
        <slot />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  number: string
}>()
</script>
