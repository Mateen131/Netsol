<template>
  <section class="bg-customGray px-4 md:px-12 lg:px-20 py-10 border-t border-blue-600 ml-[65px] mr-[57px]">
    <div class="w-full flex flex-col lg:flex-row gap-10 items-center lg:items-start">
      
      <!-- Left: Car Image -->
      <div class="flex justify-center lg:w-2/5 w-full">
        <NuxtImg
          src="/images/TechImages/car1.png"
          class=" max-w-sm lg:max-w-full h-auto object-contain"
          alt="Car"
        />
      </div>

      <!-- Right: Text Content -->
      <div class="lg:w-3/5 w-full text-left">
        <!-- Heading -->
        <h2 class="text-2xl md:text-3xl lg:text-4xl text-gray-800 leading-snug font-qualy">
          Technology Partner to the 
          <span class="text-blue-600 font-qualy">World’s Leading Brands</span>
        </h2>

        <!-- Paragraphs -->
        <p class="mt-6 text-gray-700 leading-relaxed text-base md:text-lg">
          NETSOL Technologies builds AI-powered ecosystems that make finance, commerce, retail and servicing seamless for 
          OEMs, captives, banks, independent finance companies, dealers, and fleets, empowering consumers to buy, fund, use, 
          service, and renew assets with trust and transparency.
        </p>

        <p class="mt-4 text-gray-700 leading-relaxed text-base md:text-lg">
          With over 40 years of experience and operations in more than 40 countries, we deliver secure, composable platforms 
          that integrate seamlessly with partner systems, simplify the entire asset lifecycle, and deliver operational 
          efficiency at scale.
        </p>

        <!-- Stats Section -->
        <div class="mt-8 grid grid-cols-2 sm:grid-cols-2 md:grid-cols-4 gap-4">
          <div class="bg-custom-linear shadow-sm rounded-lg p-6 text-center">
            <p class="text-xl md:text-2xl font-bold text-gray-900">200+</p>
            <p class="mt-2 text-gray-700 text-sm">Customers Worldwide</p>
          </div>
          <div class="bg-custom-linear shadow-sm rounded-lg p-6 text-center">
            <p class="text-xl md:text-2xl font-bold text-gray-900">300+</p>
            <p class="mt-2 text-gray-700 text-sm">Successful Implementations</p>
          </div>
          <div class="bg-custom-linear shadow-sm rounded-lg p-6 text-center">
            <p class="text-xl md:text-2xl font-bold text-gray-900">$500B+</p>
            <p class="mt-2 text-gray-700 text-sm">Assets Managed Globally</p>
          </div>
          <div class="bg-custom-linear shadow-sm rounded-lg p-6 text-center">
            <p class="text-xl md:text-2xl font-bold text-gray-900">25+</p>
            <p class="mt-2 text-gray-700 text-sm">Years on NASDAQ: NTWK</p>
          </div>
        </div>

        <!-- Extra Text -->
        <p class="mt-8 text-gray-700 leading-relaxed text-base md:text-lg">
          As business models, channels, and technologies evolve, our commitment stays constant: 
          human-centered experiences, responsible AI, and measurable outcomes.
        </p>
        <p class="mt-4 text-gray-700 leading-relaxed text-base md:text-lg">
          Beyond software, we work as a strategic partner, offering deep domain expertise, implementation support, 
          and process optimization to help our clients modernize with confidence.
        </p>
      </div>
    </div>
  </section>
</template>
