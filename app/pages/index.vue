<script setup lang="ts">
/**
 * Naheeds Beauty Lounge Official - Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 * 
 * Technical Note: Avoids custom directives to prevent SSR/Prerender errors 
 * like "Cannot read properties of undefined (reading 'getSSRProps')".
 */

import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useHead, 
  useSeoMeta, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage,
  defineWebSite,
  defineOgImage,
  definePageMeta 
} from '#imports'

// Page configuration
definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source for business facts
const b = computed(() => live.value || {
  title: "Naheeds Beauty Lounge Official",
  category: "Beauty salon",
  address: "Shop 9-A, Karki Plaza, G-10 Markaz, Islamabad",
  phone: "+92 333 3182111",
  review_rating: 4.3,
  review_count: 72,
  timezone: "Asia/Karachi"
})

// --- Helpers & Normalization ---
const cleanStr = (v: any) => typeof v === 'string' ? v.trim().replace(/\s+/g, ' ') : ''
const isValidStr = (v: any) => !!cleanStr(v) && cleanStr(v).toLowerCase() !== 'n/a'
const safeArr = <T>(v: any): T[] => Array.isArray(v) ? v : []

// --- State Management ---
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const mounted = ref(false)

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]

  // Close menu on escape
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// --- SEO & Metadata ---
const pageTitle = computed(() => {
  const city = b.value?.complete_address?.city || 'Islamabad'
  return `${b.value?.title || 'Naheeds Beauty Lounge'} | ${b.value?.category || 'Beauty Salon'} in ${city}`
})

const pageDesc = computed(() => {
  const rating = b.value?.review_rating ? `Rated ${b.value.review_rating}/5. ` : ''
  return `${rating}Professional beauty services in ${b.value?.complete_address?.city || 'Islamabad'}. Specializing in hydra facials, hair styling, and professional treatments.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Schema.org
useSchemaOrg([
  defineWebSite({ name: b.value?.title }),
  defineWebPage(),
  defineLocalBusiness({
    name: b.value?.title,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: b.value?.latitude && b.value?.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value?.phone,
    priceRange: '$$',
    aggregateRating: b.value?.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

// --- Form Logic ---
const handleContact = () => {
  if (formStatus.value === 'sending') return
  formError.value = ''

  // Honeypot
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic Validation
  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(form.value.email)) {
    formError.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'

  // Prepare mailto link
  const businessEmail = safeArr(b.value?.emails)[0] || 'naheedbeauty@example.com'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} - Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailtoUrl = `mailto:${businessEmail}?subject=${subject}&body=${body}`
  
  // Open email client
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- Dynamic Content Helpers ---
const reviews = computed(() => {
  const all = safeArr(b.value?.user_reviews)
  return all.filter(r => r.Rating >= 4 || !!r.Description).slice(0, 6)
})

const services = [
  { name: 'Hydra Facial', icon: 'i-lucide-sparkles', desc: 'Deep cleansing and skin rejuvenation mentioned specifically by our clients.' },
  { name: 'Hair Services', icon: 'i-lucide-scissors', desc: 'Professional hair styling, cutting, and coloring treatments.' },
  { name: 'Manicure & Pedicure', icon: 'i-lucide-hand', desc: 'Expert nail care and relaxation for hands and feet.' },
  { name: 'Skin Care', icon: 'i-lucide-smile', desc: 'Specialized facial treatments and professional skin consultation.' }
]

const mapsUrl = computed(() => {
  if (b.value?.latitude && b.value?.longitude) {
    return `https://www.google.com/maps/search/?api=1&query=${b.value.latitude},${b.value.longitude}`
  }
  return b.value?.link || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value?.address || '')}`
})
</script>

<template>
  <!-- Root Wrapper with Brand Variables -->
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-rose-100 selection:text-rose-900"
       style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #881337;">

    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md focus:outline-(--brand)">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="fixed top-0 left-0 right-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <nav class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">NAHEEDS</span>
          <span class="hidden sm:block text-zinc-400">|</span>
          <span class="hidden sm:block text-sm font-medium uppercase tracking-widest text-zinc-500">Beauty Lounge</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton :to="`tel:${b.phone}`" color="black" variant="solid" class="rounded-full px-6">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden size-10 flex items-center justify-center rounded-full hover:bg-zinc-100 transition-colors"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 translate-y-2"
      >
        <div v-if="isMenuOpen" class="md:hidden absolute top-full left-0 right-0 bg-white border-b border-zinc-100 shadow-xl p-6 flex flex-col gap-4">
          <a href="#about" @click="closeMenu" class="text-lg font-medium py-2">About</a>
          <a href="#services" @click="closeMenu" class="text-lg font-medium py-2">Services</a>
          <a href="#reviews" @click="closeMenu" class="text-lg font-medium py-2">Reviews</a>
          <a href="#contact" @click="closeMenu" class="text-lg font-medium py-2">Contact</a>
          <div class="pt-4 flex flex-col gap-3">
            <UButton :to="`tel:${b.phone}`" size="xl" block class="rounded-lg bg-(--brand) text-white font-semibold">
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content" class="pt-18">
      <!-- Hero Section -->
      <section class="relative min-h-[80dvh] flex items-center overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 py-20 w-full grid lg:grid-cols-2 gap-12 items-center">
          <div class="space-y-8 z-10">
            <div class="inline-flex items-center gap-2 bg-rose-50 text-(--brand-ink) px-3 py-1 rounded-full text-sm font-semibold">
              <UIcon name="i-lucide-map-pin" class="size-4" />
              <span>G-10 Markaz, Islamabad</span>
            </div>
            
            <h1 class="text-5xl md:text-7xl font-bold tracking-tight text-zinc-900 text-balance leading-[1.1]">
              {{ b.title }}
            </h1>
            
            <p class="text-xl text-zinc-600 max-w-lg leading-relaxed text-pretty">
              Your destination for professional beauty care. Experience our highly-rated Hydra Facials and personalized salon treatments tailored for your unique skin.
            </p>

            <div class="flex flex-wrap gap-4">
              <UButton :to="`tel:${b.phone}`" size="xl" class="rounded-full px-8 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14">
                Book an Appointment
              </UButton>
              <UButton href="#services" variant="outline" size="xl" class="rounded-full px-8 border-zinc-200 hover:bg-zinc-50 h-14">
                Explore Services
              </UButton>
            </div>

            <div v-if="b.review_rating" class="flex items-center gap-4 pt-4 border-t border-zinc-100">
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       :class="[i <= Math.floor(b.review_rating) ? 'text-amber-400 fill-amber-400' : 'text-zinc-200']"
                       class="size-5" />
              </div>
              <p class="text-sm font-medium text-zinc-600">
                <span class="text-zinc-900 font-bold">{{ b.review_rating }}</span> / 5 
                <span class="mx-1 text-zinc-300">•</span>
                {{ b.review_count }} Trusted Reviews
              </p>
            </div>
          </div>

          <div class="relative lg:h-full flex justify-center items-center">
            <div class="relative w-full aspect-square max-w-md">
              <!-- Decorative elements -->
              <div class="absolute -top-10 -right-10 size-64 bg-rose-100 rounded-full blur-3xl opacity-50" />
              <div class="absolute -bottom-10 -left-10 size-64 bg-zinc-100 rounded-full blur-3xl opacity-50" />
              
              <!-- Main Image -->
              <div class="relative rounded-2xl overflow-hidden shadow-2xl border-4 border-white aspect-[4/5] bg-zinc-100">
                <img 
                  v-if="b.thumbnail"
                  :src="b.thumbnail" 
                  :alt="b.title"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  decoding="async"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center text-zinc-400 gap-4">
                  <UIcon name="i-lucide-image" class="size-16" />
                  <span class="font-medium">Naheeds Beauty Lounge</span>
                </div>
              </div>

              <!-- Floating badge -->
              <div class="absolute -bottom-6 -right-6 bg-white p-4 rounded-xl shadow-lg border border-zinc-50 flex items-center gap-3">
                <div class="size-12 bg-rose-50 rounded-lg flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <div>
                  <p class="text-xs font-bold text-zinc-400 uppercase tracking-wider">Most Popular</p>
                  <p class="text-sm font-bold text-zinc-900">Hydra Facial</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-zinc-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="max-w-2xl mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Our Expertise</h2>
            <h3 class="text-4xl font-bold tracking-tight text-zinc-900 mb-6">Tailored treatments for a radiant you.</h3>
            <p class="text-lg text-zinc-600">From signature facials to expert hair styling, we provide a range of services designed to enhance your natural beauty.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.name" 
                 class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-all group border border-zinc-100">
              <div class="size-14 bg-zinc-50 rounded-xl flex items-center justify-center text-zinc-400 group-hover:bg-(--brand-soft) group-hover:text-(--brand-ink) transition-colors mb-6">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h4 class="text-xl font-bold text-zinc-900 mb-3">{{ service.name }}</h4>
              <p class="text-zinc-500 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Client Love</h2>
              <h3 class="text-4xl font-bold tracking-tight text-zinc-900">What our visitors say</h3>
            </div>
            <UButton v-if="b.link" :to="b.link" target="_blank" variant="ghost" color="black" class="font-bold">
              View all reviews <UIcon name="i-lucide-arrow-up-right" class="ml-1" />
            </UButton>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" 
                 class="bg-white p-6 rounded-2xl border border-zinc-100 flex flex-col gap-4">
              <div class="flex items-center gap-3">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold text-zinc-900 text-sm">{{ review.Name }}</p>
                  <p class="text-xs text-zinc-400">{{ review.When }}</p>
                </div>
                <div class="ml-auto flex">
                  <UIcon v-for="s in 5" :key="s" name="i-lucide-star" 
                         :class="[s <= review.Rating ? 'text-amber-400 fill-amber-400' : 'text-zinc-100']"
                         class="size-3" />
                </div>
              </div>
              <p class="text-zinc-600 text-sm leading-relaxed line-clamp-6 italic">
                "{{ review.Description || review.text_original }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Info & Hours -->
      <section class="py-24 bg-rose-50/50">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16">
          <!-- Hours -->
          <div class="bg-white p-10 rounded-3xl shadow-sm border border-rose-100">
            <div class="flex items-center gap-3 mb-8">
              <div class="size-10 bg-rose-100 rounded-lg flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-2xl font-bold">Opening Hours</h3>
            </div>
            
            <div class="space-y-4">
              <div v-for="(hours, day) in b.open_hours" :key="day" 
                   class="flex items-center justify-between py-2 border-b border-zinc-50 last:border-0"
                   :class="{'text-(--brand-ink) font-bold': today === day}">
                <span class="text-zinc-500" :class="{'text-zinc-900': today === day}">{{ day }}</span>
                <span class="text-right">
                  {{ safeArr(hours).join(', ') || 'Closed' }}
                  <UBadge v-if="today === day" size="xs" variant="subtle" class="ml-2">Today</UBadge>
                </span>
              </div>
            </div>
          </div>

          <!-- Location Details -->
          <div class="flex flex-col justify-center gap-8">
            <div>
              <h3 class="text-3xl font-bold mb-6">Visit our Lounge</h3>
              <p class="text-lg text-zinc-600 mb-8 leading-relaxed">
                We are conveniently located in Karki Plaza, G-10 Markaz. Our lounge offers a peaceful atmosphere for all your beauty needs.
              </p>
            </div>

            <div class="space-y-6">
              <div class="flex gap-4">
                <div class="size-12 rounded-xl bg-white shadow-sm border border-zinc-100 flex items-center justify-center text-zinc-400 shrink-0">
                  <UIcon name="i-lucide-map-pin" class="size-6" />
                </div>
                <div>
                  <p class="font-bold text-zinc-900">Address</p>
                  <p class="text-zinc-600">{{ b.address }}</p>
                </div>
              </div>

              <div class="flex gap-4">
                <div class="size-12 rounded-xl bg-white shadow-sm border border-zinc-100 flex items-center justify-center text-zinc-400 shrink-0">
                  <UIcon name="i-lucide-phone" class="size-6" />
                </div>
                <div>
                  <p class="font-bold text-zinc-900">Phone</p>
                  <p class="text-zinc-600">{{ b.phone }}</p>
                </div>
              </div>
            </div>

            <div class="pt-4">
              <UButton :to="mapsUrl" target="_blank" size="xl" class="rounded-xl px-8 bg-zinc-900 text-white font-bold h-14">
                Get Directions
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="bg-zinc-900 rounded-[2.5rem] overflow-hidden">
            <div class="grid lg:grid-cols-2">
              <div class="p-12 lg:p-20 flex flex-col justify-between">
                <div>
                  <h2 class="text-rose-400 font-bold uppercase tracking-widest text-sm mb-6">Contact Us</h2>
                  <h3 class="text-4xl md:text-5xl font-bold text-white mb-8 leading-tight">Ready to glow? Get in touch today.</h3>
                  <p class="text-zinc-400 text-lg leading-relaxed mb-12">
                    Have questions about our hydra facials or want to book a bridal package? Our team is here to assist you.
                  </p>
                </div>
                
                <div class="space-y-6">
                  <a :href="`tel:${b.phone}`" class="flex items-center gap-4 text-white hover:text-rose-400 transition-colors group">
                    <div class="size-12 rounded-full border border-zinc-800 flex items-center justify-center group-hover:border-rose-400">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <span class="text-xl font-medium">{{ b.phone }}</span>
                  </a>
                  <div class="flex items-center gap-4 text-white">
                    <div class="size-12 rounded-full border border-zinc-800 flex items-center justify-center">
                      <UIcon name="i-lucide-map" class="size-5" />
                    </div>
                    <span class="text-xl font-medium">G-10 Markaz, Islamabad</span>
                  </div>
                </div>
              </div>

              <!-- Form Side -->
              <div class="bg-zinc-800/50 p-12 lg:p-20">
                <form @submit.prevent="handleContact" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden">
                    <label for="website">Website</label>
                    <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-medium text-zinc-300">Name *</label>
                      <input id="name" v-model="form.name" required maxlength="100" type="text"
                             class="w-full bg-zinc-800 border border-zinc-700 rounded-xl px-4 py-3 text-white focus:outline-hidden focus:ring-2 focus:ring-rose-500/50 transition-all">
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-medium text-zinc-300">Email *</label>
                      <input id="email" v-model="form.email" required maxlength="254" type="email"
                             class="w-full bg-zinc-800 border border-zinc-700 rounded-xl px-4 py-3 text-white focus:outline-hidden focus:ring-2 focus:ring-rose-500/50 transition-all">
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="tel" class="text-sm font-medium text-zinc-300">Phone (Optional)</label>
                    <input id="tel" v-model="form.phone" maxlength="30" type="tel"
                           class="w-full bg-zinc-800 border border-zinc-700 rounded-xl px-4 py-3 text-white focus:outline-hidden focus:ring-2 focus:ring-rose-500/50 transition-all">
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-medium text-zinc-300">Message *</label>
                    <textarea id="message" v-model="form.message" required maxlength="2000" rows="4"
                              class="w-full bg-zinc-800 border border-zinc-700 rounded-xl px-4 py-3 text-white focus:outline-hidden focus:ring-2 focus:ring-rose-500/50 transition-all resize-none"></textarea>
                  </div>

                  <div v-if="formError" class="text-rose-400 text-sm font-medium">{{ formError }}</div>

                  <div class="pt-4">
                    <button type="submit" 
                            :disabled="formStatus === 'sending'"
                            class="w-full bg-rose-600 hover:bg-rose-500 disabled:opacity-50 disabled:cursor-not-allowed text-white font-bold py-4 rounded-xl transition-all shadow-lg shadow-rose-900/20">
                      {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Message' }}
                    </button>
                    <p class="text-zinc-500 text-xs mt-4 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <div v-if="formStatus === 'success'" class="bg-emerald-500/10 border border-emerald-500/20 rounded-xl p-4 text-emerald-400 text-sm text-center">
                    Your email app should have opened. If not, call us at {{ b.phone }}.
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Map Section -->
      <section class="h-[450px] w-full bg-zinc-100 relative">
        <iframe 
          v-if="b.latitude && b.longitude"
          class="absolute inset-0 w-full h-full border-0 grayscale hover:grayscale-0 transition-all duration-500"
          :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_NO_KEY_IF_POSSIBLE_OR_USE_ADDRESS&q=${encodeURIComponent(b.address)}&center=${b.latitude},${b.longitude}&zoom=15`"
          loading="lazy"
          referrerpolicy="no-referrer-when-downgrade"
        ></iframe>
        <!-- Fallback if iframe fails/no key: visual representation -->
        <div v-else class="w-full h-full flex items-center justify-center bg-zinc-50 flex-col gap-6 p-8 text-center">
           <div class="size-16 rounded-full bg-white shadow-md flex items-center justify-center text-(--brand-ink)">
             <UIcon name="i-lucide-map-pinned" class="size-8" />
           </div>
           <div>
             <h4 class="text-xl font-bold mb-2">Find us in G-10 Markaz</h4>
             <p class="text-zinc-500 max-w-sm">{{ b.address }}</p>
           </div>
           <UButton :to="mapsUrl" target="_blank" size="lg" color="black" class="rounded-full px-8">
             Open Google Maps
           </UButton>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white pt-20 pb-10 border-t border-zinc-100">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-20">
          <div class="md:col-span-2 space-y-6">
            <span class="text-2xl font-black text-(--brand-ink)">NAHEEDS.</span>
            <p class="text-zinc-500 max-w-sm leading-relaxed">
              Premium beauty lounge offering professional care, hydra facials, and styling in Islamabad. Our focus is your relaxation and radiant skin.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b.link" :to="b.link" target="_blank" icon="i-lucide-star" color="zinc" variant="ghost" />
              <UButton :to="`tel:${b.phone}`" icon="i-lucide-phone" color="zinc" variant="ghost" />
            </div>
          </div>
          
          <div>
            <p class="font-bold mb-6">Quick Links</p>
            <ul class="space-y-4 text-zinc-500 text-sm">
              <li><a href="#about" class="hover:text-rose-600 transition-colors">About Lounge</a></li>
              <li><a href="#services" class="hover:text-rose-600 transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-rose-600 transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-rose-600 transition-colors">Get in Touch</a></li>
            </ul>
          </div>

          <div>
            <p class="font-bold mb-6">Location</p>
            <p class="text-zinc-500 text-sm leading-relaxed mb-4">{{ b.address }}</p>
            <a :href="mapsUrl" target="_blank" class="text-sm font-bold text-(--brand-ink) hover:underline">Get Directions</a>
          </div>
        </div>

        <div class="flex flex-col md:flex-row justify-between items-center pt-10 border-t border-zinc-100 gap-4">
          <p class="text-zinc-400 text-xs">
            © {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.
          </p>
          <div class="flex gap-6 text-xs text-zinc-400">
            <span class="flex items-center gap-1">
              <UIcon name="i-lucide-shield-check" class="size-3" />
              Professional Service
            </span>
            <span class="flex items-center gap-1">
              <UIcon name="i-lucide-sparkles" class="size-3" />
              G-10 Markaz
            </span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 p-4 bg-white/80 backdrop-blur-lg border-t border-zinc-100 pb-[env(safe-area-inset-bottom,16px)]">
      <div class="flex gap-3">
        <UButton :to="`tel:${b.phone}`" size="xl" block class="rounded-xl flex-1 bg-zinc-900 text-white font-bold h-12">
          <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
        </UButton>
        <UButton :to="mapsUrl" target="_blank" size="xl" block class="rounded-xl flex-1 bg-(--brand) text-white font-bold h-12">
          <UIcon name="i-lucide-map" class="mr-2" /> Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Smooth anchor scrolling offset */
html {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
}

/* Custom Scrollbar */
::-webkit-scrollbar {
  width: 10px;
}
::-webkit-scrollbar-track {
  background: #f4f4f5;
}
::-webkit-scrollbar-thumb {
  background: #e4e4e7;
  border-radius: 5px;
}
::-webkit-scrollbar-thumb:hover {
  background: #d4d4d8;
}
</style>
