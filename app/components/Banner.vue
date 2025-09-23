<template>
  <section class="w-full bg-white border-b mt-6 relative h-auto lg:h-[100vh]">
    <div class="max-w-7xl mx-auto lg:mx-[75px] px-6">
      <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-start py-12 md:py-16">

        <!-- Left column -->
        <div class="space-y-4 flex flex-col items-center text-center md:items-start md:text-left lg:self-start lg:mt-10">
          <p class="flex items-center justify-center md:justify-start text-[11px] font-poppins tracking-[1px] pt-[1px] text-gray-700 font-semibold border-l-0 lg:border-l-2 border-gray-300 pl-0 lg:pl-6">
            Shaping Smarter Finance
          </p>

          <div class="text-3xl md:text-4xl lg:text-[41px] tracking-[1px] pt-1 text-gray-700 font-medium font-qualy lg:leading-snug">
            AI-powered ecosystems
            that make commerce
            <span class="text-blue-500 font-qualy">transparent</span>
          </div>

          <div class="text-sm md:text-[15px] text-gray-600 sm:leading-7 md:leading-9 lg:leading-10 font-medium font-poppins max-w-xl">
            We remove complexity from the asset lifecycle with a
            <br class="hidden md:block" />
            composable platform that integrates effortlessly.
          </div>

          <div class="pt-[20px]"></div>

          <div class="w-full md:w-auto flex justify-center md:justify-start">
            <a href="#"
              class="relative inline-flex items-center justify-center w-full md:w-auto lg:w-64 px-6 md:px-12 lg:px-12 py-3 md:py-3 lg:py-2 bg-blue-700 text-white font-semibold rounded-xl shadow-lg transition-all duration-300 transform hover:scale-[1.03] h-auto md:h-auto lg:h-14">
              <span class="text-base md:text-lg lg:text-lg">Get in touch</span>
              <div class="absolute right-3 md:right-[12px] lg:right-[12px] top-1/2 -translate-y-1/2 w-9 h-9 bg-white rounded-xl flex items-center justify-center shadow-lg">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-black" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M17 7H7m10 0v10M17 7L7 17" />
                </svg>
              </div>
            </a>
          </div>
        </div>

        <!-- Right column -->
        <div class="flex justify-center md:justify-end items-start mt-2 mr-0 lg:mr-24">
          <NuxtImg
            src="/images/Banner/broker.png"
            alt="NETSOL"
            class="w-full max-w-[320px] sm:max-w-[380px] md:max-w-[400px] lg:max-w-[400px] object-contain"
            :width="400"
            :height="520"
          />
        </div>

      </div>
    </div>
  </section>
</template>

<script setup>
// No JS needed
</script>

<style scoped>
</style>
