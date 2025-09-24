<script setup>
import { ref } from "vue";
import { ChevronDownIcon, Bars3Icon, XMarkIcon } from "@heroicons/vue/24/solid";

const openDropdown = ref(null);
const mobileMenuOpen = ref(false);

function toggleDropdown(name) {
  openDropdown.value = openDropdown.value === name ? null : name;
}

function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value;
}
</script>

<template>
  <header class="fixed top-0 left-0 w-full h-[65px] bg-white z-50 shadow">
    <div class="flex justify-between items-center px-4 md:px-12 h-full">
      <!-- Logo -->
      <div class="flex items-center space-x-2">
        <NuxtImg src="/images/Header/h-logo.png" alt="Logo" width="60" height="55" />
        <span class="text-xl md:text-2xl font-bold text-gray-600">NETSOL</span>
      </div>

      <!-- Desktop Navigation -->
      <nav class="hidden md:flex items-center space-x-6 lg:space-x-8">
        <!-- Platform -->
        <div class="relative">
          <button
            @click="toggleDropdown('platform')"
            class="flex text-sm lg:text-base text-gray-600 items-center"
          >
            Platform
            <ChevronDownIcon
              class="w-4 h-4 ml-1 transition-transform"
              :class="{ 'rotate-180': openDropdown === 'platform' }"
            />
          </button>
          <div
            v-if="openDropdown === 'platform'"
            class="absolute bg-white rounded shadow-lg mt-2 w-44 z-10"
          >
            <div class="text-xs">
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Transcend Platform</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Digital Retail</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Intermediary Portals</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Originations</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Servicing</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Wholesale Finance</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Mobility Solutions</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">AI Labs</a>
            </div>
          </div>
        </div>

        <!-- MarketPlace -->
        <button class="text-sm lg:text-base text-gray-600">MarketPlace</button>

        <!-- Consultancy -->
        <div class="relative">
          <button
            @click="toggleDropdown('Consultancy')"
            class="flex text-sm lg:text-base text-gray-600 items-center"
          >
            Consultancy
            <ChevronDownIcon
              class="w-4 h-4 ml-1 transition-transform"
              :class="{ 'rotate-180': openDropdown === 'Consultancy' }"
            />
          </button>
          <div
            v-if="openDropdown === 'Consultancy'"
            class="absolute bg-white rounded shadow-lg mt-2 w-44 z-10"
          >
            <div class="text-xs">
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Information Security</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Digital Solutions</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">AI, ML & Data Analytics</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Generative AI</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Policy & Strategy</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Emerging Technologies</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Cloud Services</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Data Engineering</a>
            </div>
          </div>
        </div>

        <!-- Solutions -->
        <div class="relative">
          <button
            @click="toggleDropdown('Solutions')"
            class="flex text-sm lg:text-base text-gray-600 items-center"
          >
            Solutions
            <ChevronDownIcon
              class="w-4 h-4 ml-1 transition-transform"
              :class="{ 'rotate-180': openDropdown === 'Solutions' }"
            />
          </button>
          <div
            v-if="openDropdown === 'Solutions'"
            class="absolute bg-white rounded shadow-lg mt-2 w-44 z-10"
          >
            <div class="text-xs">
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Automotive Finance</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Equipment Finance</a>
            </div>
          </div>
        </div>

        <button class="text-sm lg:text-base text-gray-600">Insights</button>

        <!-- About Us -->
        <div class="relative">
          <button
            @click="toggleDropdown('About Us')"
            class="flex text-sm lg:text-base text-gray-600 items-center"
          >
            About Us
            <ChevronDownIcon
              class="w-4 h-4 ml-1 transition-transform"
              :class="{ 'rotate-180': openDropdown === 'About Us' }"
            />
          </button>
          <div
            v-if="openDropdown === 'About Us'"
            class="absolute bg-white rounded shadow-lg mt-2 w-44 z-10"
          >
            <div class="text-xs">
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Why Netsole</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Board Of Directors</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Management Team</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">News</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Investors</a>
              <a href="#" class="block px-4 py-2 hover:bg-gray-100">Careers</a>
            </div>
          </div>
        </div>

        <button class="text-sm lg:text-base text-gray-600">Contact Us</button>

        <!-- Flag -->
        <div class="flex items-center">
          <NuxtImg
            src="/images/Header/usa-flag.png"
            alt="Flag"
            class="w-8 h-8 rounded-full border border-gray-400"
          />
        </div>
      </nav>

      <!-- Mobile Hamburger -->
      <button class="md:hidden" @click="toggleMobileMenu">
        <Bars3Icon v-if="!mobileMenuOpen" class="w-7 h-7 text-gray-600" />
        <XMarkIcon v-else class="w-7 h-7 text-gray-600" />
      </button>
    </div>

    <!-- Mobile Menu -->
    <div v-if="mobileMenuOpen" class="md:hidden bg-white shadow-lg p-4 space-y-3">
      <a href="#" class="block text-gray-600">Platform</a>
      <a href="#" class="block text-gray-600">MarketPlace</a>
      <a href="#" class="block text-gray-600">Consultancy</a>
      <a href="#" class="block text-gray-600">Solutions</a>
      <a href="#" class="block text-gray-600">Insights</a>
      <a href="#" class="block text-gray-600">About Us</a>
      <a href="#" class="block text-gray-600">Contact Us</a>
    </div>
  </header>
</template>
