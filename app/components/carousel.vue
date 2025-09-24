<template>
  <section
    class="relative py-12 sm:py-16 lg:py-24 px-4 sm:px-6 lg:px-12 bg-cover bg-center bg-no-repeat overflow-hidden"
    style="background-image: url('/images/Slider/bg.png'); "
  >
    <!-- Background Pattern -->
    <div class="absolute inset-0 z-0 w-full">
      <div class="h-full w-full opacity-30 absolute inset-0"></div>
      <div class="h-full w-full opacity-5">
        <svg class="h-full w-full" xmlns="http://www.w3.org/2000/svg">
          <pattern id="grid-pattern" x="0" y="0" width="10" height="10" patternUnits="userSpaceOnUse">
            <path d="M 10 0 L 0 0 0 10" fill="none" stroke="#6b7280" stroke-width="0.5" />
          </pattern>
          <rect width="100%" height="100%" fill="url(#grid-pattern)" />
        </svg>
      </div>
    </div>

    <!-- Slider Wrapper -->
    <div class="relative z-10 overflow-hidden">
      <div
        class="flex transition-transform duration-500 ease-in-out"
        :style="{ transform: `translateX(-${activeIndex * 100}%)` }"
      >
        <div
          v-for="(testimonial, index) in testimonials"
          :key="index"
          class="flex-shrink-0 w-full min-w-full max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-2 gap-8 items-center px-4 sm:px-6 lg:px-12"
        >
          <!-- Text Content -->
          <div class="text-left space-y-6">
            <h2 v-if="testimonial.heading" class="text-gray-800 text-2xl sm:text-3xl lg:text-4xl font-qualy">
              {{ testimonial.heading }}
            </h2>
            <blockquote class="mt-4 text-lg sm:text-xl text-gray-700 leading-relaxed">
              “{{ testimonial.quote }}”
            </blockquote>
            <div class="mt-4 space-y-1">
              <p class="text-2xl sm:text-3xl text-gray-700 font-qualy">
                {{ testimonial.author }}
              </p>
              <p class="text-base sm:text-lg text-gray-600">
                {{ testimonial.title }}
              </p>
            </div>
          </div>

          <!-- Image -->
          <div class="mt-8 lg:mt-0 flex justify-center lg:justify-end relative">
            <img
              :src="testimonial.image"
              :alt="testimonial.author"
              class="w-64 sm:w-72 md:w-80 lg:w-96 h-auto rounded-2xl shadow-xl object-contain"
            />

            <!-- Play button only on last slide -->
            <a
              v-if="index === testimonials.length - 1"
              href="https://youtu.be/UxYxR0L8ypA"
              target="_blank"
              class="absolute bottom-6 left-6 group"
            >
              <div
                class="w-14 h-14 sm:w-16 sm:h-16 bg-white rounded-full flex items-center justify-center shadow-lg transition-transform duration-300 group-hover:scale-110"
              >
                <svg class="h-6 w-6 sm:h-8 sm:w-8 text-blue-500" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M8 5v14l11-7z" />
                </svg>
              </div>
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Dots Navigation -->
  <div class="flex justify-center mt-6 sm:mt-10 space-x-2 sm:space-x-3">
    <button
      v-for="(testimonial, index) in testimonials"
      :key="index"
      @click="goToSlide(index)"
      class="h-2 rounded-full transition-all duration-300"
      :class="{
        'w-8 sm:w-10 bg-blue-500': activeIndex === index,
        'w-4 sm:w-6 bg-gray-300': activeIndex !== index
      }"
    ></button>
  </div>
</template>

<script setup>
import { ref } from "vue";

const activeIndex = ref(0);

const testimonials = [
  {
    heading: "Another Success Story with NETSOL",
    quote:
      "At MINI, we decided it was time to create an end-to-end purchasing and finance journey for the consumer and it was important to create something more than a lead generator to facilitate the complete transaction for any MINI customer, any place, any time. Our partnership with NETSOL has enabled us not only to catch up with industry leaders, but also to set new benchmarks in digital auto-retail, which the usual suspects in the industry could not provide.",
    author: "Mike Peyton",
    title: "Chief Motorer and Vice-President of MINI of the Americas",
    image: "/Images/Slider/pic.png",
  },
  {
    quote:
      "We are pleased to be working with NETSOL as our strategic platform partner. NETSOL’s smart technology solutions are well-recognized in the finance and leasing space and deploying Transcend Finance (Formerly known as Ascent) enables us to maintain a competitive edge in today’s highly dynamic marketplace. With its powerful configuration engines, Ascent will streamline our processes, enabling faster on-boarding of new partners and speed up new product introductions across markets.",
    author: "Henrik Staulund",
    title: "Chief Commercial Officer at Ikano Bank",
    image: "/Images/Slider/henrik.png",
  },
  {
    heading: "Haydock Financial Finds Success with NETSOL's Marketplace",
    quote:
      "I'd absolutely recommend both Appex Now and NETSOL. The products are brilliant. It works fantastically well. And, NETSOL has been responsive to our needs. Quickly made any changes that we required.",
    author: "Mike Boyes",
    title: "Head of Vendor, Haydock Finance",
    image: "/Images/Slider/mike_boyes.webp",
  },
];

const goToSlide = (index) => {
  activeIndex.value = index;
};
</script>
