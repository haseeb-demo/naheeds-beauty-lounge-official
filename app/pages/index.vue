<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

// Source of truth for business data
const business = {
  title: 'Naheeds Beauty Lounge Official',
  category: 'Beauty salon',
  categories: ['Beauty salon'],
  address: 'Shop 9-A, Karki Plaza, G-10 Markaz G 10 Markaz G-10, Islamabad, 44000, Pakistan',
  complete_address: {
    street: 'Shop 9-A, Karki Plaza',
    borough: 'G-10 Markaz G 10 Markaz G-10',
    city: 'Islamabad',
    postal_code: '44000',
    state: '',
    country: 'PK'
  },
  latitude: 33.6775877,
  longitude: 73.01654289999999,
  phone: '+92 333 3182111',
  plus_code: 'M2H8+2J Islamabad, Pakistan',
  review_count: 72,
  review_rating: 4.3,
  reviews_per_rating: {
    '1': 7,
    '2': 3,
    '3': 2,
    '4': 8,
    '5': 52
  },
  open_hours: {
    Monday: ['11 AM–10 PM'],
    Tuesday: ['11 AM–10 PM'],
    Wednesday: ['11 AM–10:30 PM'],
    Thursday: ['11 AM–10:30 PM'],
    Friday: ['11 AM–10:30 PM'],
    Saturday: ['11 AM–10:30 PM'],
    Sunday: ['11 AM–10 PM']
  },
  timezone: 'Asia/Karachi',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdWB_u1zoU635MmobRwcxyQmZ3Ekta6B-S1jHJL49vzVtA-UJ6C7MUQhGLl2QdqPsaRwCF_a_Vi_JxDhAUjQf5YldBmo_GbkZYYDUKgCrUvwrT3ExR_TYxme_0s_X-nnz89Z201=w408-h306-k-no',
  link: 'https://www.google.com/maps/place/Naheeds+Beauty+Lounge+Official/data=!4m7!3m6!1s0x38dfbfc5cf51399f:0x1549f3670022d2bc!8m2!3d33.6775877!4d73.0165429!16s%2Fg%2F11sgkfwk_v!19sChIJnzlRz8W_3zgRvNIiAGfzSRU?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  place_id: 'ChIJnzlRz8W_3zgRvNIiAGfzSRU',
  user_reviews: [
    {
      Name: 'Samana Syed',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXqPzN_Qj2eUapxKvVdZmbgRzWyfJWLMURCkOdZ7-shnQa0L9yg=s120-c-rp-mo-ba12-br100',
      Rating: 1,
      Description: 'Utter disaster!!!!\nI went to this place with expectations high but Naheed Lounge did broke my expectations!\n\nIn the morning, I called the Lounge owner, Naheed to take information on Hair packages. As a typical salon owner, she also said that hair highlights/streaking depends on hair lenght. I knew this so I told her honestly that though my hair is bouncy but when wet, my hair lenght can reach my armpit. She said "Okay. For armpit lenght we charge you 8k." I requested discount and she said she had offered me a package that includes Hair Highlights, Manicure, Pedicure, Haircut, and Massage.\n\nOn this, i agreeed readily and went to the salon.\n\nHowever, in reaching salon, the woman backed away from what she said on call. There, she demanded 10K because my hair is armpit lenght (THis was what she already knew!!!!).\n\nI did not say anything on this dishonesty or call it overcleverness. But then two more things broke my heart totally.\n\nThe salon is run by two sisters. Both pretend to be highly advanced but they know NOTHING. One of the sisters started working on my hair herself but she did not know HOW TO CUT DOWN HAIR. This is a basic thing and she already know that my hair was not virgin. (Even if she was unaware, she should be skillful enough to learn to cut my hair down.)\n\nFor 4-5 hours they made me wait for my hair to be cut down. Meanwhile this whole period, the whole staff kept saying: your hair was not virgin so that is why we are failing to cut them and color won\'t come...."\n\nAnyways, on the 5th to 6th attempt to cut my hair down, they decided to wash them off as is without applying the highlight colour.\n\nSo, I am send back home with just hair wash after cut down (bleaching) and straighting them.\n\nThirdy and the last thing, the Package offered in start was also BOGUS. IN end, they said we do not offer Mani or pedi to you. It is just Polish, and Massage that is it!!!!!!!\n\nTherefore girls, beware of false promises and undertrained and DISHONEST salon ownens. Once you go to them they will incrrease price at the cost of Poor Service!\n\nWhen I came home i realized my hair streaks at the back are different to the color on my front hair.\n\nNOT RECOMMENDED AT ALL!',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfS5TDPXM3p0coVyPeKHYu_1BB04uSINiW-tADuBzSa0ucsODyu4YirW_L4uggI7_uUDtef5PHEXwkwz27sbaGkLpPY-xtH8lf6tSBoRqsAg2BhuTHV7nnKp6v6C3jfNmXa4rOe=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLetGiCd2XprEOdb6Uz7zhy3w2pgRaVLlj-ZwN8bd7Ow4T7b3uGO_4V3b9uYkmS5AJeTvJxYKdXPZHz3AzntClBta89QP-_H773IMcqFgKESNMndX7fq3RhKNbzM9Us6Dsz3fzliOg=k-no'
      ],
      When: '4 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSURPcXR1SFlnEAE',
      rating_float: 1,
      language: 'en',
      text_original: 'Utter disaster!!!!\nI went to this place with expectations high but Naheed Lounge did broke my expectations!\n\nIn the morning, I called the Lounge owner, Naheed to take information on Hair packages. As a typical salon owner, she also said that hair highlights/streaking depends on hair lenght. I knew this so I told her honestly that though my hair is bouncy but when wet, my hair lenght can reach my armpit. She said "Okay. For armpit lenght we charge you 8k." I requested discount and she said she had offered me a package that includes Hair Highlights, Manicure, Pedicure, Haircut, and Massage.\n\nOn this, i agreeed readily and went to the salon.\n\nHowever, in reaching salon, the woman backed away from what she said on call. There, she demanded 10K because my hair is armpit lenght (THis was what she already knew!!!!).\n\nI did not say anything on this dishonesty or call it overcleverness. But then two more things broke my heart totally.\n\nThe salon is run by two sisters. Both pretend to be highly advanced but they know NOTHING. One of the sisters started working on my hair herself but she did not know HOW TO CUT DOWN HAIR. This is a basic thing and she already know that my hair was not virgin. (Even if she was unaware, she should be skillful enough to learn to cut my hair down.)\n\nFor 4-5 hours they made me wait for my hair to be cut down. Meanwhile this whole period, the whole staff kept saying: your hair was not virgin so that is why we are failing to cut them and color won\'t come...."\n\nAnyways, on the 5th to 6th attempt to cut my hair down, they decided to wash them off as is without applying the highlight colour.\n\nSo, I am send back home with just hair wash after cut down (bleaching) and straighting them.\n\nThirdy and the last thing, the Package offered in start was also BOGUS. IN end, they said we do not offer Mani or pedi to you. It is just Polish, and Massage that is it!!!!!!!\n\nTherefore girls, beware of false promises and undertrained and DISHONEST salon ownens. Once you go to them they will incrrease price at the cost of Poor Service!\n\nWhen I came home i realized my hair streaks at the back are different to the color on my front hair.\n\nNOT RECOMMENDED AT ALL!',
      text_translated: '',
      published_at: '2022-07-02T17:12:35.017422Z'
    },
    {
      Name: 'Mian Jan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLdHOeGsWv1KQsQLUl0hcx8p6Z7ob-HFkP3I5Ng82I4fda9-iE=s120-c-rp-mo-ba12-br100',
      Rating: 1,
      Description: 'Worst place to get anything done.\nThis is what they did to my girl hands, low quality wax and untrained staff.\nSpend 3hrs to get a simple job done and changed 5 staff members to experiment on her skin.\nSave yourself and don\'t visit this low standard place.\nTook more money then market prices and even then could not provide a good service.',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdx7G_IvkE1kKAqBpmu7tbZg1EMFqAVYq4AIaaMcRKJ0G4k9wdyE-YnOt8_0uASnQQlH_JpdWPs5xUeErAI8RPXCUAQ2a1T5-QTOf47DpiEgn4Gk5Co52afgiIxa6Ib-jKN_v_LKA=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLcrvl4bRPOJkdnZ02EO6Nc23P2XZn7mzrObkCuF2KGcoGT9Vum2dueds4-TW2rubhheUaqCAoY3mOYx1BsTRHoyZfpIB2nimSJYQ6Hohf2CawlVkeyOfXdx3XZa0KPTPBouNBM=k-no'
      ],
      When: '3 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSURCbDd6UE9BEAE',
      rating_float: 1,
      language: 'en',
      text_original: 'Worst place to get anything done.\nThis is what they did to my girl hands, low quality wax and untrained staff.\nSpend 3hrs to get a simple job done and changed 5 staff members to experiment on her skin.\nSave yourself and don\'t visit this low standard place.\nTook more money then market prices and even then could not provide a good service.',
      text_translated: '',
      published_at: '2023-01-30T22:09:48.520268Z'
    },
    {
      Name: 'Samana Syed',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocL_EC0H0bIe890HfbxWBSZXXzUVhx8hraTMpDBhepwB0tYIsA=s120-c-rp-mo-br100',
      Rating: 1,
      Description: 'Not happy with the service provided unprofessional treatment and undertrained staff esp. for hair services',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLf0SsjiX9FoH2SHOuS0aALKUEFCbPzADWXH4CGNK_5i4L0E5w3StS3mAfXkIdZOZT0PHARqnOfBosxDlmp8wCOPDykiMcxFiY4iSUDeXTdiytPtE2mQBEUfUU499zVlr3cF_LU=k-no'
      ],
      When: '4 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSURPcXFfZ1VnEAE',
      rating_float: 1,
      language: 'en',
      text_original: 'Not happy with the service provided unprofessional treatment and undertrained staff esp. for hair services',
      text_translated: '',
      published_at: '2022-07-02T17:36:36.377709Z'
    },
    {
      Name: 'Ayan khan Ayan khan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKipt_e7WVl9vPLk3sdM4jtatTu__AHDiXXgVQ3qrYd69yl6A=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I have my hydra facial today...the results are amazing and I m satisfied with the staff treatment.Had a very nice experience at naheeds beauty lounge. Every service is very professional and relaxing. Will visit again for sure.',
      Images: null,
      When: '2 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSUROajVMbVhREAE',
      rating_float: 5,
      language: 'en',
      text_original: 'I have my hydra facial today...the results are amazing and I m satisfied with the staff treatment.Had a very nice experience at naheeds beauty lounge. Every service is very professional and relaxing. Will visit again for sure.',
      text_translated: '',
      published_at: '2024-01-27T06:49:45.193105Z'
    },
    {
      Name: 'Ramsha Batool',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjWq1CBjlmktoD5ZGdidyZM2blTL4gSKqZUUtANglqTeURHIhVw=s120-c-rp-mo-ba12-br100',
      Rating: 1,
      Description: 'Worst experience of my life and worst treatment I ever got. I curse myself for visiting your parlour and can’t stop regretting. I got your fake hydra facial 3 days ago i had the worst terrible scariest experience of my life just 2 weeks before my wedding.\nFirstly, nobody used more than half of the machines or technology showed in the video on your page. Secondly all I had was harsh creams full of chemicals applied to my face that burnt my skin badly. I have dark marks on my face and my skin is peeling now. I have my wedding in 10 days and just because of you guys I’m going through so much stress to repair my skin. I had to consult dermatologist because of what you caused to my skin. Shame on you!\nI want to come and show you guys what my face looks like but thanks to you that I’m going through so much stress that I don’t even wanna get out of my house. Look at the pictures below and the prescription I’m following to fix my skin. You guys are extremely terrible and thanks for ruining my skin just before my wedding!',
      Images: null,
      When: '3 years ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSUQtejkzdzhBRRAB',
      rating_float: 1,
      language: 'en',
      text_original: 'Worst experience of my life and worst treatment I ever got. I curse myself for visiting your parlour and can’t stop regretting. I got your fake hydra facial 3 days ago i had the worst terrible scariest experience of my life just 2 weeks before my wedding.\nFirstly, nobody used more than half of the machines or technology showed in the video on your page. Secondly all I had was harsh creams full of chemicals applied to my face that burnt my skin badly. I have dark marks on my face and my skin is peeling now. I have my wedding in 10 days and just because of you guys I’m going through so much stress to repair my skin. I had to consult dermatologist because of what you caused to my skin. Shame on you!\nI want to come and show you guys what my face looks like but thanks to you that I’m going through so much stress that I don’t even wanna get out of my house. Look at the pictures below and the prescription I’m following to fix my skin. You guys are extremely terrible and thanks for ruining my skin just before my wedding!',
      text_translated: '',
      published_at: '2022-12-12T18:21:37.839533Z'
    }
  ]
}

// Brand theme style variables
const brandStyle = {
  '--brand': '#be123c',
  '--brand-dark': '#9f1239',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

// Mobile navigation menu state
const mobileMenuOpen = ref(false)

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Keydown handler for Escape key
const handleKeyDown = (event: KeyboardEvent) => {
  if (event.key === 'Escape') {
    closeMobileMenu()
  }
}

// Track expanded review cards for text truncation toggle
const expandedReviews = ref<Record<string, boolean>>({})
const toggleReviewExpand = (reviewId: string) => {
  expandedReviews.value[reviewId] = !expandedReviews.value[reviewId]
}

// Hydration safe today's hours computation
const todayDayName = ref<string | null>(null)
const todayHoursText = ref<string | null>(null)

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
  try {
    const dayName = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    }).format(new Date())
    
    todayDayName.value = dayName
    if (business.open_hours && business.open_hours[dayName as keyof typeof business.open_hours]) {
      const hours = business.open_hours[dayName as keyof typeof business.open_hours]
      todayHoursText.value = hours ? hours.join(', ') : null
    }
  } catch {
    todayDayName.value = null
    todayHoursText.value = null
  }
})

// Cleaned Address
const fullFormattedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    'G-10 Markaz',
    business.complete_address.city,
    business.complete_address.postal_code,
    'Pakistan'
  ].filter(Boolean)
  return parts.join(', ')
})

// Formatted Tel URL
const phoneTelUrl = computed(() => {
  const cleaned = business.phone.replace(/[^0-9+]/g, '')
  return `tel:${cleaned}`
})

// Google Maps Directions URL
const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
    if (business.place_id) {
      url += `&destination_place_id=${business.place_id}`
    }
    return url
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullFormattedAddress.value)}`
})

// Maps Embed URL
const mapEmbedUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return ''
})

// Offerings derived from review feedback and category
const offeringsList = computed(() => [
  {
    title: 'Hydra Facial Treatments',
    description: 'Skincare and facial treatments requested by clients visiting the G-10 Markaz lounge.'
  },
  {
    title: 'Hair Services & Cutting',
    description: 'Hair cutting, washing, blow-drying, straightening, and streaking services.'
  },
  {
    title: 'Nail & Hand Care',
    description: 'Polish, manicure, pedicure, and specialized hand care packages.'
  },
  {
    title: 'Relaxation & Massage',
    description: 'Body massage and shoulder polish sessions included in salon packages.'
  }
])

// Collect review images safely with deduplication
const galleryPhotos = computed(() => {
  const photos: { url: string; alt: string; author: string }[] = []
  
  if (business.user_reviews) {
    for (const r of business.user_reviews) {
      if (r.Images && Array.isArray(r.Images)) {
        for (let i = 0; i < r.Images.length; i++) {
          const imgUrl = r.Images[i]
          if (imgUrl && !photos.some(p => p.url === imgUrl)) {
            photos.push({
              url: imgUrl,
              alt: `Photo shared by ${r.Name} in a Google review`,
              author: r.Name
            })
          }
        }
      }
    }
  }
  
  // Add thumbnail as fallback photo if present
  if (business.thumbnail && !photos.some(p => p.url === business.thumbnail)) {
    photos.unshift({
      url: business.thumbnail,
      alt: `${business.title} – ${business.category}`,
      author: 'Lounge'
    })
  }

  return photos.slice(0, 8)
})

// Image load error handler
const handleImageError = (event: Event) => {
  const target = event.target as HTMLImageElement
  if (target) {
    const container = target.closest('.image-card') || target
    container.classList.add('hidden')
  }
}

// Date formatter helper
const formatPublishedDate = (isoString: string) => {
  if (!isoString) return ''
  try {
    const date = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(date)
  } catch {
    return ''
  }
}

// Ratings calculation
const ratingDistribution = computed(() => {
  const total = business.review_count || 1
  const counts = business.reviews_per_rating
  return [
    { stars: 5, count: counts['5'] || 0, percent: Math.round(((counts['5'] || 0) / total) * 100) },
    { stars: 4, count: counts['4'] || 0, percent: Math.round(((counts['4'] || 0) / total) * 100) },
    { stars: 3, count: counts['3'] || 0, percent: Math.round(((counts['3'] || 0) / total) * 100) },
    { stars: 2, count: counts['2'] || 0, percent: Math.round(((counts['2'] || 0) / total) * 100) },
    { stars: 1, count: counts['1'] || 0, percent: Math.round(((counts['1'] || 0) / total) * 100) }
  ]
})

// Hours structured map
const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'] as const
const hoursTableRows = computed(() => {
  return daysOrder.map(day => ({
    day,
    hours: business.open_hours[day] ? business.open_hours[day].join(', ') : 'Closed',
    isToday: todayDayName.value === day
  }))
})

// SEO & Metadata setup
useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `${business.title} is a ${business.category} located at Karki Plaza, G-10 Markaz, Islamabad. Phone: ${business.phone}. Rated ${business.review_rating} stars on Google based on ${business.review_count} reviews.`,
  ogTitle: `${business.title} | ${business.category} in Islamabad`,
  ogDescription: `Visit ${business.title} at G-10 Markaz, Islamabad. ${business.review_rating} Google rating (${business.review_count} reviews). Call ${business.phone} for appointments.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | ${business.category} in Islamabad`,
  twitterDescription: `${business.title} in G-10 Markaz, Islamabad. Phone: ${business.phone}.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Schema.org LocalBusiness structured data
useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    category: business.category,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    url: business.link,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-white text-gray-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip to main content link for keyboard accessibility -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:shadow-md focus:rounded-sm"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-gray-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between">
        <!-- Logo / Business Title -->
        <a href="#hero" class="text-lg sm:text-xl font-bold tracking-tight text-gray-900 hover:text-(--brand-ink) transition-colors">
          {{ business.title }}
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-6 text-sm font-medium text-gray-600" aria-label="Main Navigation">
          <a href="#hero" class="hover:text-(--brand-ink) transition-colors py-1 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Home</a>
          <a href="#about" class="hover:text-(--brand-ink) transition-colors py-1 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors py-1 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Services</a>
          <a href="#gallery" class="hover:text-(--brand-ink) transition-colors py-1 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Photos</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors py-1 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors py-1 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Hours</a>
          <a href="#contact" class="hover:text-(--brand-ink) transition-colors py-1 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Contact</a>
        </nav>

        <!-- Desktop Primary Call-to-Action -->
        <div class="hidden md:flex items-center gap-3">
          <a
            :href="phoneTelUrl"
            class="inline-flex items-center justify-center gap-2 px-4 py-2.5 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) active:scale-[0.98] transition-all rounded-xs shadow-xs focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <div class="flex items-center gap-2 md:hidden">
          <a
            :href="phoneTelUrl"
            class="inline-flex items-center justify-center p-2 text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xs shadow-xs focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
            aria-label="Call business"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
          </a>

          <button
            type="button"
            class="inline-flex items-center justify-center p-2 rounded-xs text-gray-700 hover:text-gray-900 hover:bg-gray-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-menu"
            :aria-label="mobileMenuOpen ? 'Close menu' : 'Open menu'"
            @click="toggleMobileMenu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        id="mobile-menu"
        v-show="mobileMenuOpen"
        class="md:hidden border-b border-gray-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a
          href="#hero"
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand-ink) hover:bg-gray-50 px-3 rounded-xs"
          @click="closeMobileMenu"
        >
          Home
        </a>
        <a
          href="#about"
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand-ink) hover:bg-gray-50 px-3 rounded-xs"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand-ink) hover:bg-gray-50 px-3 rounded-xs"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a
          href="#gallery"
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand-ink) hover:bg-gray-50 px-3 rounded-xs"
          @click="closeMobileMenu"
        >
          Photos
        </a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand-ink) hover:bg-gray-50 px-3 rounded-xs"
          @click="closeMobileMenu"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand-ink) hover:bg-gray-50 px-3 rounded-xs"
          @click="closeMobileMenu"
        >
          Hours
        </a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand-ink) hover:bg-gray-50 px-3 rounded-xs"
          @click="closeMobileMenu"
        >
          Contact
        </a>

        <div class="pt-2 flex flex-col gap-2">
          <a
            :href="phoneTelUrl"
            class="flex items-center justify-center gap-2 w-full py-3 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xs shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
          <a
            :href="directionsUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="flex items-center justify-center gap-2 w-full py-3 text-base font-semibold text-gray-700 bg-gray-100 hover:bg-gray-200 rounded-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="scroll-mt-24 bg-gradient-to-b from-rose-50/50 via-white to-white py-12 sm:py-20 lg:py-24 border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6">
              <!-- Category badge -->
              <div class="inline-flex items-center gap-2 px-3 py-1 text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) rounded-full border border-rose-200/60">
                <UIcon name="i-lucide-scissors" class="size-3.5" aria-hidden="true" />
                <span>{{ business.category }} · Islamabad</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-gray-900 text-balance leading-tight">
                {{ business.title }}
              </h1>

              <!-- Subheading -->
              <p class="text-base sm:text-lg text-gray-600 text-pretty max-w-2xl">
                Beauty salon and lounge located at Shop 9-A, Karki Plaza, G-10 Markaz, Islamabad. Serving clients with hair styling, skincare facials, nails, and pampering packages.
              </p>

              <!-- Star Rating Summary -->
              <div class="flex flex-wrap items-center gap-3 pt-1">
                <div class="flex items-center gap-1 text-amber-500" aria-label="Rating 4.3 out of 5 stars">
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" aria-hidden="true" />
                  <span class="font-bold text-gray-900 text-base sm:text-lg ml-1">{{ business.review_rating }}</span>
                </div>
                <span class="text-gray-300">•</span>
                <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) underline decoration-gray-300 underline-offset-4">
                  Based on {{ business.review_count }} Google reviews
                </a>
              </div>

              <!-- Call to Actions -->
              <div class="pt-4 flex flex-col sm:flex-row gap-3 sm:items-center">
                <a
                  :href="phoneTelUrl"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) active:scale-[0.98] transition-all rounded-xs shadow-sm focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
                >
                  <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  <span>Call {{ business.phone }}</span>
                </a>

                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 text-base font-semibold text-gray-800 bg-gray-100 hover:bg-gray-200 active:scale-[0.98] transition-all rounded-xs focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-gray-400"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-gray-600" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Quick Info List -->
              <div class="pt-6 border-t border-gray-100 grid grid-cols-1 sm:grid-cols-2 gap-3 text-sm text-gray-600">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                  <span>G-10 Markaz, Islamabad</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                  <span>Open 7 Days a Week</span>
                </div>
              </div>
            </div>

            <!-- Hero Image Frame -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md bg-white p-3 rounded-sm border border-gray-200 shadow-md">
                <div class="aspect-4/3 overflow-hidden rounded-xs bg-gray-100 relative image-card">
                  <img
                    :src="business.thumbnail"
                    :alt="`${business.title} – ${business.category}`"
                    width="408"
                    height="306"
                    decoding="async"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    class="w-full h-full object-cover"
                    @error="handleImageError"
                  />
                </div>
                <div class="mt-3 px-1 flex justify-between items-center text-xs text-gray-500">
                  <span class="font-medium text-gray-700">{{ business.title }}</span>
                  <span>Islamabad, PK</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-gray-900 text-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-gray-800">
            <div class="pt-2 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-amber-400 flex items-center justify-center gap-1">
                <span>{{ business.review_rating }}</span>
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
              </div>
              <p class="text-xs sm:text-sm text-gray-400 mt-1">Google Rating</p>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-white">
                {{ business.review_count }}
              </div>
              <p class="text-xs sm:text-sm text-gray-400 mt-1">Total Reviews</p>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-base sm:text-lg font-bold text-gray-200 truncate px-2">
                G-10 Markaz
              </div>
              <p class="text-xs sm:text-sm text-gray-400 mt-1">Location Sector</p>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-base sm:text-lg font-bold text-emerald-400 truncate px-2">
                <span v-if="todayHoursText">Today: {{ todayHoursText }}</span>
                <span v-else>11 AM – 10 PM</span>
              </div>
              <p class="text-xs sm:text-sm text-gray-400 mt-1">
                <span v-if="todayDayName">{{ todayDayName }} Schedule</span>
                <span v-else>Daily Opening</span>
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-20 bg-white border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-12">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">About the Lounge</h2>
            <p class="text-2xl sm:text-3xl font-bold text-gray-900 text-balance">
              Beauty Lounge &amp; Salon Services in G-10 Markaz
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-4 text-gray-600 leading-relaxed text-base sm:text-lg">
              <p>
                <strong class="text-gray-900 font-semibold">{{ business.title }}</strong> is a established {{ business.category.toLowerCase() }} operating at Shop 9-A, Karki Plaza in the G-10 Markaz sector of Islamabad, Pakistan.
              </p>
              <p>
                Client feedback highlights appointments for skincare facials (including hydra facials), hair treatments, cutting, streaking, manicures, pedicures, and body massage packages.
              </p>
              
              <div class="pt-4 space-y-3">
                <div class="flex items-start gap-3">
                  <div class="p-2 bg-(--brand-soft) text-(--brand-ink) rounded-xs shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900 text-sm">Location</h3>
                    <p class="text-sm text-gray-600">{{ fullFormattedAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-2 bg-(--brand-soft) text-(--brand-ink) rounded-xs shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900 text-sm">Direct Phone</h3>
                    <p class="text-sm text-gray-600">{{ business.phone }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-gray-50 p-6 sm:p-8 rounded-sm border border-gray-200 space-y-6">
              <h3 class="text-lg font-bold text-gray-900 flex items-center gap-2">
                <UIcon name="i-lucide-info" class="size-5 text-(--brand-ink)" aria-hidden="true" />
                <span>Key Information</span>
              </h3>

              <dl class="space-y-4 text-sm divide-y divide-gray-200/80">
                <div class="pt-3 flex justify-between">
                  <dt class="text-gray-500">Business Name</dt>
                  <dd class="font-medium text-gray-900 text-right">{{ business.title }}</dd>
                </div>
                <div class="pt-3 flex justify-between">
                  <dt class="text-gray-500">Category</dt>
                  <dd class="font-medium text-gray-900 text-right">{{ business.category }}</dd>
                </div>
                <div class="pt-3 flex justify-between">
                  <dt class="text-gray-500">Google Rating</dt>
                  <dd class="font-medium text-gray-900 text-right">{{ business.review_rating }} / 5.0 ({{ business.review_count }} reviews)</dd>
                </div>
                <div class="pt-3 flex justify-between">
                  <dt class="text-gray-500">City &amp; Country</dt>
                  <dd class="font-medium text-gray-900 text-right">Islamabad, Pakistan</dd>
                </div>
                <div class="pt-3 flex justify-between">
                  <dt class="text-gray-500">Plus Code</dt>
                  <dd class="font-medium text-gray-900 text-right">{{ business.plus_code }}</dd>
                </div>
              </dl>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-20 bg-gray-50/50 border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-3 mb-12">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Services &amp; Packages</h2>
            <p class="text-2xl sm:text-3xl font-bold text-gray-900">
              Services Mentioned by Clients
            </p>
            <p class="text-sm text-gray-600">
              Services and package options as described in client feedback and lounge communications.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div
              v-for="(item, idx) in offeringsList"
              :key="idx"
              class="bg-white p-6 rounded-sm border border-gray-200/80 shadow-xs flex gap-4 items-start"
            >
              <div class="p-3 bg-(--brand-soft) text-(--brand-ink) rounded-xs shrink-0">
                <UIcon name="i-lucide-sparkles" class="size-5" aria-hidden="true" />
              </div>
              <div class="space-y-1">
                <h3 class="text-base font-bold text-gray-900">{{ item.title }}</h3>
                <p class="text-sm text-gray-600 leading-relaxed">{{ item.description }}</p>
              </div>
            </div>
          </div>

          <div class="mt-10 p-6 bg-white border border-rose-100 rounded-sm text-center max-w-2xl mx-auto space-y-3">
            <p class="text-sm text-gray-700">
              For specific package pricing, hair length evaluations, and appointment availability, call the lounge directly.
            </p>
            <a
              :href="phoneTelUrl"
              class="inline-flex items-center gap-2 text-sm font-bold text-(--brand-ink) hover:underline"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>Inquire by phone: {{ business.phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Photos Gallery Section -->
      <section id="gallery" v-if="galleryPhotos.length > 0" class="scroll-mt-24 py-16 sm:py-20 bg-white border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-3 mb-12">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Photos</h2>
            <p class="text-2xl sm:text-3xl font-bold text-gray-900">
              Photos Shared by Guests on Google
            </p>
            <p class="text-xs text-gray-500">
              Customer photos uploaded to the Google Maps listing for {{ business.title }}.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
            <div
              v-for="(photo, index) in galleryPhotos"
              :key="index"
              class="image-card bg-gray-100 rounded-xs overflow-hidden border border-gray-200 group relative aspect-4/3"
            >
              <img
                :src="photo.url"
                :alt="photo.alt"
                width="400"
                height="300"
                decoding="async"
                loading="lazy"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                @error="handleImageError"
              />
              <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/70 via-black/30 to-transparent p-3 text-white text-xs opacity-90">
                <span class="truncate block">Shared by {{ photo.author }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-20 bg-gray-50/50 border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-3 mb-12">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Client Feedback</h2>
            <p class="text-2xl sm:text-3xl font-bold text-gray-900">
              Selected Reviews on Google
            </p>
            <p class="text-sm text-gray-600">
              Displaying original customer feedback from Google Maps (Overall {{ business.review_rating }} / 5.0 across {{ business.review_count }} reviews).
            </p>
          </div>

          <!-- Rating Overview & Breakdown -->
          <div class="bg-white p-6 sm:p-8 rounded-sm border border-gray-200 mb-12 max-w-3xl mx-auto">
            <div class="grid grid-cols-1 md:grid-cols-12 gap-8 items-center">
              
              <div class="md:col-span-4 text-center md:text-left space-y-2">
                <div class="text-5xl font-extrabold text-gray-900">{{ business.review_rating }}</div>
                <div class="flex items-center justify-center md:justify-start gap-1 text-amber-400">
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 text-gray-300" aria-hidden="true" />
                </div>
                <p class="text-xs text-gray-500">Based on {{ business.review_count }} total ratings</p>
              </div>

              <div class="md:col-span-8 space-y-2">
                <div v-for="row in ratingDistribution" :key="row.stars" class="flex items-center gap-3 text-xs">
                  <span class="w-12 text-gray-600 font-medium shrink-0">{{ row.stars }} stars</span>
                  <div class="grow h-2.5 bg-gray-100 rounded-full overflow-hidden">
                    <div
                      class="h-full bg-amber-400 rounded-full"
                      :style="{ width: `${row.percent}%` }"
                    ></div>
                  </div>
                  <span class="w-8 text-right text-gray-500 shrink-0">{{ row.count }}</span>
                </div>
              </div>

            </div>
          </div>

          <!-- Reviews List -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div
              v-for="review in business.user_reviews"
              :key="review.review_id"
              class="bg-white p-6 rounded-sm border border-gray-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <!-- Reviewer Header -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar
                      :src="review.ProfilePicture"
                      :alt="review.Name"
                      size="md"
                      class="shrink-0 bg-rose-100 text-rose-800 font-bold"
                    />
                    <div>
                      <h3 class="text-sm font-bold text-gray-900">{{ review.Name }}</h3>
                      <p class="text-xs text-gray-400">{{ formatPublishedDate(review.published_at) }}</p>
                    </div>
                  </div>

                  <!-- Star Rating -->
                  <div class="flex items-center gap-0.5 text-amber-400" :aria-label="`Rating ${review.Rating} out of 5 stars`">
                    <UIcon
                      v-for="star in 5"
                      :key="star"
                      name="i-lucide-star"
                      :class="['size-4', star <= review.Rating ? 'fill-amber-400 text-amber-400' : 'text-gray-200']"
                      aria-hidden="true"
                    />
                  </div>
                </div>

                <!-- Review Content -->
                <div class="text-xs sm:text-sm text-gray-700 leading-relaxed whitespace-pre-line">
                  <p :class="{ 'line-clamp-4': !expandedReviews[review.review_id] }">
                    {{ review.text_original || review.Description }}
                  </p>
                  
                  <button
                    v-if="(review.text_original || review.Description).length > 220"
                    type="button"
                    class="mt-2 text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
                    @click="toggleReviewExpand(review.review_id)"
                  >
                    {{ expandedReviews[review.review_id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>

              <!-- Attached Review Photos -->
              <div v-if="review.Images && review.Images.length > 0" class="pt-2 border-t border-gray-100">
                <p class="text-xs font-semibold text-gray-500 mb-2">Photos attached by reviewer:</p>
                <div class="flex gap-2 overflow-x-auto pb-1">
                  <img
                    v-for="(img, idx) in review.Images"
                    :key="idx"
                    :src="img"
                    :alt="`Photo ${idx + 1} by ${review.Name}`"
                    width="120"
                    height="90"
                    decoding="async"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                    class="size-16 object-cover rounded-xs border border-gray-200 shrink-0"
                    @error="handleImageError"
                  />
                </div>
              </div>
            </div>
          </div>

          <!-- Link to all Google Reviews -->
          <div class="mt-10 text-center">
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 text-sm font-semibold text-gray-700 hover:text-(--brand-ink) border border-gray-300 hover:border-(--brand) bg-white px-5 py-2.5 rounded-xs transition-colors"
            >
              <span>View listing &amp; all reviews on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-20 bg-white border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-3 mb-12">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Schedule</h2>
            <p class="text-2xl sm:text-3xl font-bold text-gray-900">
              Opening Hours
            </p>
            <p class="text-sm text-gray-600">
              Lounge operating schedule for {{ business.title }} in Islamabad ({{ business.timezone }}).
            </p>
          </div>

          <div class="max-w-xl mx-auto bg-gray-50 rounded-sm border border-gray-200 p-6 sm:p-8">
            <div class="divide-y divide-gray-200">
              <div
                v-for="row in hoursTableRows"
                :key="row.day"
                class="py-3.5 flex justify-between items-center text-sm"
                :class="{ 'bg-(--brand-soft) px-3 -mx-3 rounded-xs font-bold text-(--brand-ink)': row.isToday }"
              >
                <div class="flex items-center gap-2">
                  <span :class="row.isToday ? 'text-(--brand-ink)' : 'text-gray-900'">{{ row.day }}</span>
                  <span v-if="row.isToday" class="text-xs px-2 py-0.5 bg-(--brand) text-white rounded-full uppercase font-bold tracking-wider">Today</span>
                </div>
                <span :class="row.isToday ? 'text-(--brand-ink)' : 'text-gray-700'">{{ row.hours }}</span>
              </div>
            </div>

            <p class="mt-6 text-xs text-center text-gray-500">
              Hours may vary on public holidays. Please call ahead to confirm specific timings.
            </p>
          </div>
        </div>
      </section>

      <!-- Location & Visit Us Section -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-20 bg-gray-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-3 mb-12">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Contact &amp; Visit</h2>
            <p class="text-2xl sm:text-3xl font-bold text-gray-900">
              Visit Us in G-10 Markaz
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <!-- Contact Details -->
            <div class="lg:col-span-5 bg-white p-6 sm:p-8 rounded-sm border border-gray-200 space-y-6 shadow-xs">
              <div>
                <h3 class="text-lg font-bold text-gray-900 mb-1">{{ business.title }}</h3>
                <p class="text-sm text-gray-600">{{ business.category }} · Islamabad</p>
              </div>

              <div class="space-y-4 text-sm">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h4 class="font-bold text-gray-900">Address</h4>
                    <p class="text-gray-600 leading-relaxed">{{ fullFormattedAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h4 class="font-bold text-gray-900">Phone</h4>
                    <a :href="phoneTelUrl" class="text-(--brand-ink) hover:underline font-semibold">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h4 class="font-bold text-gray-900">Daily Opening</h4>
                    <p class="text-gray-600">Monday – Sunday from 11:00 AM</p>
                  </div>
                </div>
              </div>

              <!-- Action Buttons -->
              <div class="pt-4 border-t border-gray-100 flex flex-col gap-3">
                <a
                  :href="phoneTelUrl"
                  class="flex items-center justify-center gap-2 w-full py-3 px-4 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xs shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
                  <span>Call {{ business.phone }}</span>
                </a>

                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex items-center justify-center gap-2 w-full py-3 px-4 text-sm font-semibold text-gray-700 bg-gray-100 hover:bg-gray-200 rounded-xs transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4 text-gray-600" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7 bg-white p-2 rounded-sm border border-gray-200 shadow-xs h-[380px] sm:h-[420px]">
              <iframe
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl"
                class="w-full h-full rounded-xs border-0"
                loading="lazy"
                title="Map showing Naheeds Beauty Lounge Official in G-10 Markaz Islamabad"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center bg-gray-100 p-6 text-center">
                <UIcon name="i-lucide-map-pin" class="size-8 text-gray-400 mb-2" aria-hidden="true" />
                <p class="text-sm font-semibold text-gray-700">{{ fullFormattedAddress }}</p>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="mt-3 text-xs text-(--brand-ink) underline">
                  Open directions on Google Maps
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer Section -->
    <footer class="bg-gray-900 text-gray-400 py-12 border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          
          <!-- Column 1: Info -->
          <div class="space-y-3">
            <h3 class="text-lg font-bold text-white">{{ business.title }}</h3>
            <p class="text-xs text-gray-400 leading-relaxed">
              {{ business.category }} located at Shop 9-A, Karki Plaza, G-10 Markaz, Islamabad, Pakistan.
            </p>
            <p class="text-xs text-gray-500">
              Google Rating: {{ business.review_rating }} / 5.0 ({{ business.review_count }} reviews)
            </p>
          </div>

          <!-- Column 2: Quick Links -->
          <div class="space-y-3">
            <h4 class="text-sm font-bold text-gray-200 uppercase tracking-wider">Quick Navigation</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#hero" class="hover:text-white transition-colors">Home</a></li>
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Location &amp; Contact</a></li>
            </ul>
          </div>

          <!-- Column 3: Direct Contact -->
          <div class="space-y-3 text-xs">
            <h4 class="text-sm font-bold text-gray-200 uppercase tracking-wider">Contact Information</h4>
            <p class="text-gray-300">{{ fullFormattedAddress }}</p>
            <p>
              Phone:
              <a :href="phoneTelUrl" class="text-rose-400 hover:underline">{{ business.phone }}</a>
            </p>
            <p class="pt-2">
              <a
                :href="business.link"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-1 text-gray-300 hover:text-white underline"
              >
                <span>View on Google Maps</span>
                <UIcon name="i-lucide-external-link" class="size-3" aria-hidden="true" />
              </a>
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-gray-800 text-center text-xs text-gray-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
