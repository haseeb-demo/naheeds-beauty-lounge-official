<script setup lang="ts">
import { ref } from 'vue'

const business = {
  title: 'Naheeds Beauty Lounge Official',
  category: 'Beauty salon',
  address: 'Shop 9-A, Karki Plaza, G-10 Markaz G 10 Markaz G-10, Islamabad, 44000, Pakistan',
  phone: '+92 333 3182111',
  rating: 4.3,
  reviewCount: 72,
  mapLink: 'https://www.google.com/maps/place/Naheeds+Beauty+Lounge+Official/data=!4m7!3m6!1s0x38dfbfc5cf51399f:0x1549f3670022d2bc!8m2!3d33.6775877!4d73.0165429',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdWB_u1zoU635MmobRwcxyQmZ3Ekta6B-S1jHJL49vzVtA-UJ6C7MUQhGLl2QdqPsaRwCF_a_Vi_JxDhAUjQf5YldBmo_GbkZYYDUKgCrUvwrT3ExR_TYxme_0s_X-nnz89Z201=w408-h306-k-no',
  hours: {
    Monday: '11 AM–10 PM',
    Tuesday: '11 AM–10 PM',
    Wednesday: '11 AM–10:30 PM',
    Thursday: '11 AM–10:30 PM',
    Friday: '11 AM–10:30 PM',
    Saturday: '11 AM–10:30 PM',
    Sunday: '11 AM–10 PM'
  },
  reviews: [
    {
      Name: 'Ayan khan Ayan khan',
      Rating: 5,
      Description: 'I have my hydra facial today...the results are amazing and I m satisfied with the staff treatment. Had a very nice experience at naheeds beauty lounge. Every service is very professional and relaxing. Will visit again for sure.',
      When: '2 years ago'
    },
    {
      Name: 'Samana Syed',
      Rating: 1,
      Description: 'I went to this place with expectations high... Not recommended at all!',
      When: '4 years ago'
    },
    {
      Name: 'Mian Jan',
      Rating: 1,
      Description: 'Worst place to get anything done. Spend 3hrs to get a simple job done...',
      When: '3 years ago'
    },
    {
      Name: 'Ramsha Batool',
      Rating: 1,
      Description: 'Worst experience of my life and worst treatment I ever got. I got your fake hydra facial 3 days ago...',
      When: '3 years ago'
    }
  ]
}

const mobileMenuOpen = ref(false)

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Visit ${business.title}, a premier beauty salon located at G-10 Markaz, Islamabad. Professional beauty services, hydra facials, hair care, and styling.`,
  ogTitle: business.title,
  ogDescription: `Professional beauty services at ${business.title}, G-10 Markaz, Islamabad.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})
</script>

<template>
  <div class="min-h-screen bg-gray-50 text-gray-900 font-sans selection:bg-rose-100 selection:text-rose-900">
    <!-- Navigation / Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center space-x-3">
          <div class="w-10 h-10 rounded-full bg-rose-50 flex items-center justify-center text-rose-600 font-bold text-lg border border-rose-100">
            N
          </div>
          <div>
            <span class="text-lg font-bold tracking-tight text-gray-900 block leading-tight">Naheeds Beauty Lounge</span>
            <span class="text-xs text-rose-600 font-medium tracking-wide uppercase">Official • Islamabad</span>
          </div>
        </div>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center space-x-8">
          <a href="#about" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Hours</a>
          <a href="#contact" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center space-x-4">
          <a :href="`tel:${business.phone}`" class="inline-flex items-center justify-center px-4 py-2 border border-rose-200 text-sm font-medium rounded-full text-rose-700 bg-rose-50 hover:bg-rose-100 transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <div class="md:hidden flex items-center">
          <UButton variant="ghost" color="neutral" icon="i-lucide-menu" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Toggle Menu" />
        </div>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-gray-200 px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600">Hours</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-600">Contact</a>
        <div class="pt-2">
          <a :href="`tel:${business.phone}`" class="w-full inline-flex items-center justify-center px-4 py-2 border border-rose-200 text-sm font-medium rounded-full text-rose-700 bg-rose-50 hover:bg-rose-100 transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <!-- Hero Section -->
    <section class="relative overflow-hidden bg-gradient-to-b from-rose-50/50 via-white to-white py-20 lg:py-32">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          <div class="lg:col-span-7 space-y-6">
            <div class="inline-flex items-center space-x-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide">
              <UIcon name="i-lucide-sparkles" class="w-3.5 h-3.5" />
              <span>G-10 Markaz, Islamabad</span>
            </div>
            
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight leading-tight">
              Elevate Your Beauty at <span class="text-rose-600">Naheeds Beauty Lounge</span>
            </h1>

            <p class="text-lg text-gray-600 max-w-2xl leading-relaxed">
              Experience professional salon care, rejuvenating facials, hair styling, and beauty treatments tailored to perfection in the heart of Islamabad.
            </p>

            <div class="flex flex-col sm:flex-row items-stretch sm:items-center space-y-3 sm:space-y-0 sm:space-x-4 pt-2">
              <a :href="`tel:${business.phone}`" class="inline-flex items-center justify-center px-6 py-3.5 border border-transparent text-base font-medium rounded-xl text-white bg-rose-600 hover:bg-rose-700 shadow-sm transition-all">
                <UIcon name="i-lucide-phone-call" class="w-5 h-5 mr-2" />
                Book Appointment
              </a>
              <a :href="business.mapLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 border border-gray-300 text-base font-medium rounded-xl text-gray-700 bg-white hover:bg-gray-50 transition-all">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-gray-500" />
                Get Directions
              </a>
            </div>

            <div class="pt-6 border-t border-gray-200 flex items-center space-x-6 text-sm text-gray-500">
              <div class="flex items-center space-x-1.5">
                <div class="flex text-amber-400">
                  <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
                <span class="font-bold text-gray-900">{{ business.rating }}</span>
                <span>({{ business.reviewCount }} Google Reviews)</span>
              </div>
              <div class="flex items-center space-x-1.5">
                <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-rose-500" />
                <span>Shop 9-A, Karki Plaza</span>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5">
            <div class="relative mx-auto max-w-md lg:max-w-none">
              <div class="absolute -inset-1.5 bg-gradient-to-r from-rose-500 to-pink-500 rounded-3xl blur-opacity-30 opacity-20 blur-xl"></div>
              <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-white border border-gray-100 aspect-[4/3]">
                <img :src="business.thumbnail" alt="Naheeds Beauty Lounge" class="w-full h-full object-cover" loading="lazy" />
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Highlights Section -->
    <section class="py-12 bg-white border-y border-gray-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-center md:text-left">
          <div class="flex items-center space-x-4 justify-center md:justify-start">
            <div class="w-12 h-12 rounded-xl bg-rose-50 flex items-center justify-center text-rose-600 shrink-0">
              <UIcon name="i-lucide-award" class="w-6 h-6" />
            </div>
            <div>
              <h3 class="text-base font-semibold text-gray-900">Professional Services</h3>
              <p class="text-sm text-gray-500">Dedicated care for skin and hair</p>
            </div>
          </div>
          <div class="flex items-center space-x-4 justify-center md:justify-start">
            <div class="w-12 h-12 rounded-xl bg-rose-50 flex items-center justify-center text-rose-600 shrink-0">
              <UIcon name="i-lucide-star" class="w-6 h-6" />
            </div>
            <div>
              <h3 class="text-base font-semibold text-gray-900">Rated 4.3 / 5</h3>
              <p class="text-sm text-gray-500">Based on verified customer feedback</p>
            </div>
          </div>
          <div class="flex items-center space-x-4 justify-center md:justify-start">
            <div class="w-12 h-12 rounded-xl bg-rose-50 flex items-center justify-center text-rose-600 shrink-0">
              <UIcon name="i-lucide-clock" class="w-6 h-6" />
            </div>
            <div>
              <h3 class="text-base font-semibold text-gray-900">Open 7 Days a Week</h3>
              <p class="text-sm text-gray-500">Convenient daily hours in G-10 Markaz</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          <div class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center space-x-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide">
              <span>About Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              Your Premier Beauty Destination in Islamabad
            </h2>
            <p class="text-base text-gray-600 leading-relaxed">
              Located conveniently at Shop 9-A, Karki Plaza, G-10 Markaz, Islamabad, Naheeds Beauty Lounge Official offers dedicated beauty and personal care treatments. Whether you are looking for a refreshing facial, professional hair styling, or grooming services, our team is here to provide quality attention.
            </p>
            <div class="grid grid-cols-2 gap-4 pt-4">
              <div class="p-4 bg-white rounded-xl border border-gray-200">
                <span class="block text-2xl font-bold text-rose-600">G-10</span>
                <span class="text-sm text-gray-500">Prime Markaz Location</span>
              </div>
              <div class="p-4 bg-white rounded-xl border border-gray-200">
                <span class="block text-2xl font-bold text-rose-600">7 Days</span>
                <span class="text-sm text-gray-500">Weekly Availability</span>
              </div>
            </div>
          </div>
          <div class="lg:col-span-6">
            <div class="rounded-2xl overflow-hidden shadow-lg border border-gray-200 bg-white p-2">
              <img :src="business.thumbnail" alt="Salon interior" class="w-full h-80 object-cover rounded-xl" loading="lazy" />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Services / Offerings Section -->
    <section id="services" class="py-20 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto mb-16">
          <span class="px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide">Our Offerings</span>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight mt-3">Beauty & Salon Services</h2>
          <p class="text-base text-gray-600 mt-3">Professional treatments designed to help you look and feel your absolute best.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="bg-gray-50 p-8 rounded-2xl border border-gray-200 hover:shadow-md transition-shadow">
            <div class="w-12 h-12 rounded-xl bg-rose-100 flex items-center justify-center text-rose-600 mb-6">
              <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-2">Facials & Skincare</h3>
            <p class="text-gray-600 text-sm leading-relaxed">
              Rejuvenating facial treatments, skin care care packages, and specialized cleansing sessions to restore your glow.
            </p>
          </div>

          <div class="bg-gray-50 p-8 rounded-2xl border border-gray-200 hover:shadow-md transition-shadow">
            <div class="w-12 h-12 rounded-xl bg-rose-100 flex items-center justify-center text-rose-600 mb-6">
              <UIcon name="i-lucide-scissors" class="w-6 h-6" />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-2">Hair Styling & Care</h3>
            <p class="text-gray-600 text-sm leading-relaxed">
              Professional haircuts, styling, coloring, highlights, and specialized treatments tailored to your hair type.
            </p>
          </div>

          <div class="bg-gray-50 p-8 rounded-2xl border border-gray-200 hover:shadow-md transition-shadow">
            <div class="w-12 h-12 rounded-xl bg-rose-100 flex items-center justify-center text-rose-600 mb-6">
              <UIcon name="i-lucide-heart" class="w-6 h-6" />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-2">Grooming & Packages</h3>
            <p class="text-gray-600 text-sm leading-relaxed">
              Complete salon care packages, massages, polishing, and beauty maintenance services for all occasions.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Why Choose Us -->
    <section class="py-20 bg-rose-50/50 border-y border-gray-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-3xl mx-auto text-center mb-16">
          <span class="px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide">Why Choose Us</span>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight mt-3">The Naheeds Experience</h2>
          <p class="text-base text-gray-600 mt-3">Committed to providing relaxing treatments and reliable beauty care.</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <div class="bg-white p-6 rounded-xl border border-gray-200">
            <div class="w-10 h-10 rounded-lg bg-rose-50 text-rose-600 flex items-center justify-center mb-4">
              <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
            </div>
            <h3 class="font-bold text-gray-900 mb-1">Central Location</h3>
            <p class="text-sm text-gray-600">Conveniently situated in G-10 Markaz, Islamabad.</p>
          </div>

          <div class="bg-white p-6 rounded-xl border border-gray-200">
            <div class="w-10 h-10 rounded-lg bg-rose-50 text-rose-600 flex items-center justify-center mb-4">
              <UIcon name="i-lucide-calendar" class="w-5 h-5" />
            </div>
            <h3 class="font-bold text-gray-900 mb-1">Open Daily</h3>
            <p class="text-sm text-gray-600">Flexible hours from morning until late evening every day.</p>
          </div>

          <div class="bg-white p-6 rounded-xl border border-gray-200">
            <div class="w-10 h-10 rounded-lg bg-rose-50 text-rose-600 flex items-center justify-center mb-4">
              <UIcon name="i-lucide-phone-call" class="w-5 h-5" />
            </div>
            <h3 class="font-bold text-gray-900 mb-1">Direct Booking</h3>
            <p class="text-sm text-gray-600">Quick phone consultations and appointment bookings.</p>
          </div>

          <div class="bg-white p-6 rounded-xl border border-gray-200">
            <div class="w-10 h-10 rounded-lg bg-rose-50 text-rose-600 flex items-center justify-center mb-4">
              <UIcon name="i-lucide-smile" class="w-5 h-5" />
            </div>
            <h3 class="font-bold text-gray-900 mb-1">Welcoming Environment</h3>
            <p class="text-sm text-gray-600">A clean and comfortable lounge dedicated to your comfort.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Customer Reviews / Testimonials -->
    <section id="reviews" class="py-20 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto mb-16">
          <span class="px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide">Testimonials</span>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight mt-3">Customer Reviews</h2>
          <p class="text-base text-gray-600 mt-3">See what our clients have shared about their experiences with us.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <div v-for="(review, index) in business.reviews" :key="index" class="bg-gray-50 p-6 sm:p-8 rounded-2xl border border-gray-200 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between mb-4">
                <span class="font-bold text-gray-900">{{ review.Name }}</span>
                <span class="text-xs text-gray-400">{{ review.When }}</span>
              </div>
              <div class="flex text-amber-400 mb-3">
                <UIcon v-for="n in review.Rating" :key="n" name="i-lucide-star" class="w-4 h-4 fill-current" />
              </div>
              <p class="text-gray-600 text-sm leading-relaxed italic">"{{ review.Description }}"</p>
            </div>
            <div class="pt-4 mt-4 border-t border-gray-200 text-xs text-gray-400 flex items-center justify-between">
              <span>Google Review</span>
              <span class="font-medium text-gray-500">Verified Client</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Opening Hours & Location Section -->
    <section id="hours" class="py-20 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
          <!-- Opening Hours -->
          <div class="lg:col-span-6 bg-white p-8 rounded-2xl border border-gray-200 shadow-sm">
            <div class="flex items-center space-x-3 mb-6">
              <div class="w-10 h-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="w-5 h-5" />
              </div>
              <h3 class="text-2xl font-bold text-gray-900">Opening Hours</h3>
            </div>
            <div class="space-y-3">
              <div v-for="(time, day) in business.hours" :key="day" class="flex justify-between py-2.5 border-b border-gray-100 text-sm">
                <span class="font-medium text-gray-900">{{ day }}</span>
                <span class="text-gray-600">{{ time }}</span>
              </div>
            </div>
          </div>

          <!-- Location & Contact -->
          <div id="contact" class="lg:col-span-6 bg-white p-8 rounded-2xl border border-gray-200 shadow-sm flex flex-col justify-between">
            <div>
              <div class="flex items-center space-x-3 mb-6">
                <div class="w-10 h-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                </div>
                <h3 class="text-2xl font-bold text-gray-900">Visit & Contact</h3>
              </div>
              <div class="space-y-4 text-sm text-gray-600 mb-8">
                <div class="flex items-start space-x-3">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-rose-600 shrink-0 mt-0.5" />
                  <span>{{ business.address }}</span>
                </div>
                <div class="flex items-center space-x-3">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-rose-600 shrink-0" />
                  <a :href="`tel:${business.phone}`" class="font-medium text-gray-900 hover:text-rose-600">{{ business.phone }}</a>
                </div>
              </div>
            </div>

            <div class="space-y-3">
              <a :href="`tel:${business.phone}`" class="w-full inline-flex items-center justify-center px-6 py-3.5 border border-transparent text-base font-medium rounded-xl text-white bg-rose-600 hover:bg-rose-700 shadow-sm transition-all">
                <UIcon name="i-lucide-phone-call" class="w-5 h-5 mr-2" />
                Call {{ business.phone }}
              </a>
              <a :href="business.mapLink" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center px-6 py-3.5 border border-gray-300 text-base font-medium rounded-xl text-gray-700 bg-white hover:bg-gray-50 transition-all">
                <UIcon name="i-lucide-navigation" class="w-5 h-5 mr-2 text-gray-500" />
                Get Directions on Google Maps
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-12 border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center space-x-3">
              <div class="w-8 h-8 rounded-full bg-rose-600 flex items-center justify-center text-white font-bold text-sm">
                N
              </div>
              <span class="text-lg font-bold text-white tracking-tight">{{ business.title }}</span>
            </div>
            <p class="text-sm text-gray-400 max-w-sm">
              Your professional beauty salon in G-10 Markaz, Islamabad, offering dedicated skin care, hair styling, and beauty services.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Location & Contact</h4>
            <p class="text-sm text-gray-400">Shop 9-A, Karki Plaza, G-10 Markaz, Islamabad</p>
            <p class="text-sm font-medium text-white">{{ business.phone }}</p>
          </div>
        </div>

        <div class="pt-8 border-t border-gray-800 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p class="mt-2 sm:mt-0">Designed for professional salon experiences.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
