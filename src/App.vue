<script setup lang="ts">
import { isImmersive } from '~/composables/immersive'
</script>

<template>
  <TheHeader v-if="!isImmersive" />
  <!-- <div class="flex flex-1 overflow-hidden bg-gray-50 pt-16 dark:bg-gray-900">
    <div
      class="relative mx-auto h-full w-full max-w-screen-2xl overflow-y-auto bg-gray-50 dark:bg-gray-900 dark:text-white"
    />
  </div> -->
  <div class="flex flex-1 overflow-hidden bg-gray-50 leading-8 dark:bg-gray-900" :class="isImmersive ? '' : 'pb-4 pt-16'">
    <div class="relative mx-auto h-full w-full max-w-screen-2xl overflow-y-auto bg-gray-50 dark:bg-gray-900 dark:text-white">
      <RouterView />
    </div>
  </div>

  <TheFooter v-if="!isImmersive" />
</template>
