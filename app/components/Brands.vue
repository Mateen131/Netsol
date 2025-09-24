<template>
  <div
    class="clients-logos bannerClients bg-no-repeat bg-cover bg-center py-9 md:py-16"
    style="background-image:url(/images/brands/bgimage.jpeg);"
  >
    <!-- Heading -->
    <h3
      class="text-2xl md:text-3xl font-poppins-semibold font-bold text-center mb-8 text-gray-800"
    >
      The World's Leading Brands are Powered by NETSOL
    </h3>

    <!-- Logos Container -->
    <div class="w-full overflow-x-auto">
      <div class="flex flex-nowrap justify-start md:justify-center">
        <!-- Logos -->
        <div
          v-for="(logo, index) in logos"
          :key="index"
          class="client_logo_container flex-shrink-0 mx-4 sm:mx-6 w-24 sm:w-28 md:w-32 h-16 sm:h-20 md:h-24 flex items-center justify-center bg-white border border-gray-200 rounded-lg shadow-sm p-2"
        >
          <NuxtImg
            :src="`/images/Techimages/${logo}`"
            :alt="`Logo ${index}`"
            class="w-20 sm:w-24 md:w-28 h-12 sm:h-14 md:h-16 object-contain"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const logos = [
  'autonation.png',
  'bmw.png',
  'byd.png',
  'chase.png',
  'peterbilt.png',
  'volvo.png',
  'yamaha.png'
]
</script>
