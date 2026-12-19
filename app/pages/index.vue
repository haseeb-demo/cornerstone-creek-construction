<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

/**
 * ARCHETYPE: Home & Trade Services (Construction)
 * VISUAL DIRECTION: Solid, trustworthy, architectural, high-contrast
 * ACCENT COLOR: Deep Slate Blue (Professional & Sturdy)
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Data Normalization Helpers ---
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const b = computed(() => {
  const data = live.value || {}
  return {
    title: cleanString(data.title) || 'Cornerstone Creek Construction',
    category: cleanString(data.category) || 'General Contractor',
    categories: safeArray<string>(data.categories).filter(c => cleanString(c)),
    phone: cleanString(data.phone),
    website: cleanString(data.web_site),
    rating: data.review_rating || null,
    reviewCount: data.review_count || 0,
    description: cleanString(data.description),
    timezone: cleanString(data.timezone) || 'America/Los_Angeles',
    thumbnail: data.thumbnail || '',
    images: safeArray<string>(data.images).filter(i => typeof i === 'string'),
    reviews: safeArray<any>(data.user_reviews || data.user_reviews_extended).filter(r => r?.Rating || r?.Description),
    address: data.complete_address || {},
    email: safeArray<string>(data.emails)?.[0] || '',
    latitude: typeof data.latitude === 'number' ? data.latitude : null,
    longitude: typeof (data.longitude || data.longtitude) === 'number' ? (data.longitude || data.longtitude) : null
  }
})

// --- SEO & Metadata ---
const pageTitle = computed(() => `${b.value.title} | ${b.value.category} in California`)
const pageDescription = computed(() => {
  const cats = b.value.categories.slice(0, 3).join(', ')
  return `Cornerstone Creek Construction specializes in ${cats || 'General Contracting'}. Quality home building and remodeling services with a focus on durability and craft.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'HomeAndConstructionBusiness',
    name: b.value.title,
    telephone: b.value.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.address?.street || '',
      addressLocality: b.value.address?.city || '',
      addressRegion: b.value.address?.state || '',
      postalCode: b.value.address?.postal_code || '',
      addressCountry: b.value.address?.country || ''
    },
    geo: b.value.latitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    aggregateRating: b.value.rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

// --- UI State ---
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// --- Contact Form Logic ---
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const handleFormSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = b.value.email || 'info@cornerstonecreek.construction'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- Dynamic Styling ---
const brandVars = {
  '--brand': '#1e293b',      // Slate 800
  '--brand-dark': '#0f172a', // Slate 900
  '--brand-soft': '#f8fafc', // Slate 50
  '--brand-ink': '#334155'   // Slate 700
}

// Helpers
const formatPhone = (p: string) => p.replace(/\D/g, '')
</script>

<template>
  <div :style="brandVars" class="min-h-dvh font-sans text-slate-900 selection:bg-slate-200 scroll-smooth">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-md rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-slate-900 shrink-0">
          CORNERSTONE<span class="text-slate-500 font-medium">CREEK</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-slate-600 transition-colors">About</a>
          <a href="#services" class="text-sm font-medium hover:text-slate-600 transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium hover:text-slate-600 transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-slate-600 transition-colors">Contact</a>
          <UButton 
            v-if="b.phone"
            :to="`tel:${formatPhone(b.phone)}`"
            variant="solid" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Nav -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="isMenuOpen"
          id="mobile-menu"
          class="absolute top-full left-0 w-full bg-white border-b border-slate-100 p-6 md:hidden shadow-xl"
        >
          <div class="flex flex-col gap-5">
            <a @click="isMenuOpen = false" href="#about" class="text-lg font-medium">About Us</a>
            <a @click="isMenuOpen = false" href="#services" class="text-lg font-medium">Services</a>
            <a @click="isMenuOpen = false" href="#reviews" class="text-lg font-medium">Customer Reviews</a>
            <a @click="isMenuOpen = false" href="#contact" class="text-lg font-medium">Contact & Enquiries</a>
            <hr class="border-slate-100">
            <div class="flex flex-col gap-3">
              <UButton 
                v-if="b.phone"
                :to="`tel:${formatPhone(b.phone)}`"
                block
                class="bg-(--brand) text-white h-12 rounded-lg"
              >
                {{ b.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 min-h-[80dvh] flex items-center overflow-hidden">
        <!-- Background Layer -->
        <div class="absolute inset-0 z-0">
          <img 
            src="https://images.unsplash.com/photo-1541888946425-d81bb19480c5?auto=format&fit=crop&q=80&w=2000" 
            alt="New residential construction project in progress"
            class="w-full h-full object-cover opacity-40"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          >
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/40 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 w-full py-20">
          <div class="max-w-3xl">
            <UBadge 
              v-if="b.category"
              variant="subtle" 
              class="mb-6 bg-slate-100/10 text-white border-slate-500/30 uppercase tracking-widest text-[10px] px-3 py-1"
            >
              Professional {{ b.category }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-bold text-white tracking-tight mb-6 text-balance">
              {{ b.title }}
            </h1>
            <p class="text-xl md:text-2xl text-slate-300 mb-10 leading-relaxed text-pretty">
              Quality general contracting and custom home remodeling. Building lasting structures and strong community foundations.
            </p>
            <div class="flex flex-wrap gap-4">
              <UButton 
                href="#contact"
                size="xl"
                class="bg-white text-slate-900 hover:bg-slate-100 px-8 py-4 rounded-xl font-bold"
              >
                Get a Quote
              </UButton>
              <UButton 
                v-if="b.phone"
                :to="`tel:${formatPhone(b.phone)}`"
                size="xl"
                variant="outline"
                class="text-white border-white/30 hover:bg-white/10 px-8 py-4 rounded-xl font-bold"
              >
                Call (559) 799-7207
              </UButton>
            </div>
            
            <div v-if="b.rating" class="mt-12 flex items-center gap-4 text-white">
              <div class="flex gap-1 text-yellow-400">
                <UIcon name="i-lucide-star" class="size-5 fill-current" v-for="i in 5" :key="i" :class="{ 'opacity-30': i > Math.floor(b.rating) }" />
              </div>
              <span class="text-sm font-medium">{{ b.rating }} / 5 rating from our clients</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats Bar -->
      <section class="bg-white py-12 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-for="(stat, idx) in [
              { label: 'Rating', value: b.rating ? `${b.rating}/5` : '4.0' },
              { label: 'Reviews', value: b.reviewCount > 0 ? b.reviewCount : 'Verified' },
              { label: 'Services', value: b.categories.length || 'Full Range' },
              { label: 'Region', value: 'California' }
            ]" :key="idx" class="text-center md:text-left">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">{{ stat.label }}</p>
              <p class="text-2xl font-bold text-slate-900">{{ stat.value }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-(--brand-soft) scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="relative aspect-4/5 rounded-2xl overflow-hidden shadow-2xl">
              <img 
                v-if="b.thumbnail"
                :src="b.thumbnail" 
                :alt="`${b.title} worksite`"
                class="w-full h-full object-cover"
                loading="lazy"
                referrerpolicy="no-referrer"
              >
              <img 
                v-else
                src="https://images.unsplash.com/photo-1503387762-592dea58ef23?auto=format&fit=crop&q=80&w=1200" 
                alt="Modern architectural construction"
                class="w-full h-full object-cover"
                loading="lazy"
              >
              <div class="absolute bottom-6 left-6 right-6 bg-white p-6 rounded-xl shadow-lg">
                <p class="text-sm font-semibold text-slate-500 uppercase tracking-wider mb-2">Our Mission</p>
                <p class="text-lg italic text-slate-800">"Building with integrity, precision, and an unwavering commitment to quality."</p>
              </div>
            </div>
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6 leading-tight">
                Crafting the future of residential construction.
              </h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  {{ b.description || `${b.title} is a dedicated general contractor serving the California community. We bring years of structural expertise to every project, whether it's a complete new build or a precision remodel.` }}
                </p>
                <p>
                  Our approach is built on transparency and communication. We understand that your home is your most significant investment, and we treat every square foot with the respect and professional care it deserves.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div v-for="feat in ['Quality Craftsmanship', 'Timely Completion', 'Licensed & Insured', 'Client-First Focus']" :key="feat" class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-slate-900 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-3.5 text-white" />
                  </div>
                  <span class="text-slate-800 font-medium">{{ feat }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Our Specializations</h2>
            <p class="text-lg text-slate-500 max-w-2xl mx-auto">From foundation to roof, we provide comprehensive contracting services for modern homeowners.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(service, idx) in [
              { title: 'Home Building', desc: 'Custom residential construction tailored to your lifestyle and architectural vision.', icon: 'i-lucide-home' },
              { title: 'Kitchen Remodeling', desc: 'Modernizing the heart of your home with high-end finishes and functional design.', icon: 'i-lucide-utensils' },
              { title: 'Bathroom Renovations', desc: 'Transforming bathrooms into personal sanctuaries with premium tile work and fixtures.', icon: 'i-lucide-droplets' },
              { title: 'Roofing Solutions', desc: 'Durable, weather-resistant roofing systems installed with structural precision.', icon: 'i-lucide-umbrella' },
              { title: 'Room Additions', desc: 'Expanding your living space with seamless structural additions that match your home.', icon: 'i-lucide-maximize' },
              { title: 'General Contracting', desc: 'Comprehensive project management for complex construction and repair needs.', icon: 'i-lucide-settings' }
            ]" :key="idx" class="group p-8 rounded-2xl bg-white border border-slate-100 hover:border-slate-200 hover:shadow-xl transition-all duration-300">
              <div class="size-12 rounded-xl bg-slate-50 flex items-center justify-center mb-6 group-hover:bg-slate-900 group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-500 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-24 overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 relative z-10">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-xl">
              <h2 class="text-3xl md:text-4xl font-bold mb-4">Trusted by Local Residents</h2>
              <p class="text-slate-400 text-lg">We take pride in our reputation for reliability. Here is what our clients have to say about working with Cornerstone Creek Construction.</p>
            </div>
            <div v-if="b.rating" class="flex flex-col items-center md:items-end">
              <div class="text-5xl font-bold mb-2">{{ b.rating }}.0</div>
              <div class="flex gap-1 text-yellow-400 mb-1">
                <UIcon name="i-lucide-star" class="size-6 fill-current" v-for="i in 5" :key="i" :class="{ 'opacity-30': i > Math.floor(b.rating) }" />
              </div>
              <p class="text-sm text-slate-400">Based on verified customer feedback</p>
            </div>
          </div>

          <div v-if="b.reviews.length" class="grid md:grid-cols-2 gap-8">
            <div v-for="(review, idx) in b.reviews.slice(0, 4)" :key="idx" class="bg-white/5 border border-white/10 p-8 rounded-2xl backdrop-blur-xs">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name || 'Client'"
                  size="lg"
                  class="bg-slate-800"
                />
                <div>
                  <p class="font-bold text-white">{{ review.Name || 'Local Client' }}</p>
                  <p class="text-xs text-slate-500">{{ review.When || 'Recently' }}</p>
                </div>
              </div>
              <div class="flex gap-1 text-yellow-400 mb-4">
                <UIcon name="i-lucide-star" class="size-4 fill-current" v-for="i in 5" :key="i" :class="{ 'opacity-20': i > (review.Rating || 5) }" />
              </div>
              <p class="text-slate-300 italic leading-relaxed">
                {{ review.Description || review.text_original || 'Professional service and excellent communication throughout the construction process. Highly recommended for home building projects.' }}
              </p>
            </div>
          </div>
          <div v-else class="text-center py-12 bg-white/5 rounded-2xl border border-dashed border-white/20">
            <p class="text-slate-400 italic">No public reviews available yet. Contact us for local references.</p>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid md:grid-cols-2 gap-16">
            <!-- Contact Info & Map -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit or Contact Us</h2>
              <div class="space-y-6 mb-10">
                <div class="flex gap-4">
                  <div class="size-10 rounded-full bg-slate-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5 text-slate-900" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Phone</p>
                    <a v-if="b.phone" :href="`tel:${formatPhone(b.phone)}`" class="text-xl font-bold hover:text-slate-600">
                      {{ b.phone }}
                    </a>
                    <p v-else class="text-slate-500">Contact by email for phone enquiries</p>
                  </div>
                </div>
                
                <div v-if="b.address?.city || b.latitude" class="flex gap-4">
                  <div class="size-10 rounded-full bg-slate-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-slate-900" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Service Area</p>
                    <p class="text-xl font-bold text-slate-900">
                      {{ b.address?.city || 'California' }}, {{ b.address?.state || 'USA' }}
                    </p>
                    <p class="text-slate-500">Serving residential projects throughout the region.</p>
                  </div>
                </div>
              </div>

              <!-- Map Placeholder/Iframe -->
              <div v-if="b.latitude && b.longitude" class="rounded-2xl overflow-hidden shadow-lg border border-slate-100 h-80">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=NO_API_KEY_NEEDED&q=${b.latitude},${b.longitude}`"
                ></iframe>
              </div>
            </div>

            <!-- FAQ -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Frequently Asked Questions</h2>
              <div class="space-y-4">
                <UAccordion 
                  :items="[
                    { label: 'What types of projects do you handle?', content: 'We are a full-service general contractor. We handle everything from minor kitchen and bathroom remodels to large-scale custom home construction and structural roofing.' },
                    { label: 'Are you licensed and insured?', content: 'Yes, we are a fully licensed and insured construction company operating in accordance with California state regulations for residential contracting.' },
                    { label: 'How do I get an estimate?', content: 'You can call us directly or use the contact form below. We typically schedule a site visit to understand the scope and provide a detailed, transparent proposal.' },
                    { label: 'What is your typical project timeline?', content: 'Timelines vary by scope. Small remodels may take 2-4 weeks, while custom homes take several months. We provide a projected schedule during the contract phase.' }
                  ]"
                  class="border-none"
                  :ui="{ 
                    item: { base: 'border-b border-slate-100 last:border-0 py-4' },
                    trigger: { base: 'text-left font-bold text-slate-900 text-lg hover:text-slate-600 py-4' }
                  }"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="py-24 bg-(--brand-soft) scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="max-w-5xl mx-auto bg-white rounded-3xl shadow-2xl overflow-hidden">
            <div class="grid md:grid-cols-5">
              <div class="md:col-span-2 bg-slate-900 p-10 text-white">
                <h2 class="text-3xl font-bold mb-6">Let's build together.</h2>
                <p class="text-slate-400 mb-10">Have a project in mind? Fill out the form and our team will get back to you to discuss the details.</p>
                
                <div class="space-y-8">
                  <div class="flex items-start gap-4">
                    <UIcon name="i-lucide-clock" class="size-6 text-white shrink-0 mt-1" />
                    <div>
                      <p class="font-bold">Operating Hours</p>
                      <p class="text-slate-400 text-sm">Mon - Fri: 8am - 5pm</p>
                      <p class="text-slate-400 text-sm">Sat - Sun: By Appointment</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <UIcon name="i-lucide-mail" class="size-6 text-white shrink-0 mt-1" />
                    <div>
                      <p class="font-bold">Direct Email</p>
                      <p class="text-slate-400 text-sm">{{ b.email || 'enquiries@cornerstonecreek.construction' }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="md:col-span-3 p-10">
                <div v-if="formStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center py-12">
                  <div class="size-16 bg-green-100 text-green-600 rounded-full flex items-center justify-center mb-6">
                    <UIcon name="i-lucide-check-circle" class="size-10" />
                  </div>
                  <h3 class="text-2xl font-bold mb-2">Message Prepared</h3>
                  <p class="text-slate-500 mb-6 max-w-sm">Your email application should have opened. If not, please send your enquiry directly to <strong>{{ b.email || 'our office' }}</strong>.</p>
                  <UButton @click="formStatus = 'idle'" variant="soft" color="slate">Send another message</UButton>
                </div>

                <form v-else @submit.prevent="handleFormSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                      <input 
                        v-model="form.name"
                        id="name" 
                        type="text" 
                        required 
                        maxlength="100"
                        placeholder="John Doe"
                        class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-slate-900 focus:ring-1 focus:ring-slate-900 outline-hidden transition-all"
                      >
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                      <input 
                        v-model="form.email"
                        id="email" 
                        type="email" 
                        required 
                        maxlength="254"
                        placeholder="john@example.com"
                        class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-slate-900 focus:ring-1 focus:ring-slate-900 outline-hidden transition-all"
                      >
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      v-model="form.phone"
                      id="phone" 
                      type="tel" 
                      maxlength="30"
                      placeholder="(555) 000-0000"
                      class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-slate-900 focus:ring-1 focus:ring-slate-900 outline-hidden transition-all"
                    >
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Your Message</label>
                    <textarea 
                      v-model="form.message"
                      id="message" 
                      required 
                      rows="4"
                      maxlength="2000"
                      placeholder="Tell us about your project..."
                      class="w-full p-4 rounded-xl border border-slate-200 focus:border-slate-900 focus:ring-1 focus:ring-slate-900 outline-hidden transition-all resize-none"
                    ></textarea>
                  </div>

                  <div class="pt-4">
                    <UButton 
                      type="submit"
                      size="xl"
                      block
                      :loading="formStatus === 'sending'"
                      class="bg-slate-900 text-white h-14 rounded-xl font-bold shadow-lg hover:shadow-slate-200 transition-all"
                    >
                      Prepare Email Message
                    </UButton>
                    <p class="text-center text-[10px] text-slate-400 mt-4 uppercase tracking-widest">
                      Form opens your default email application
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 pt-20 pb-28 md:pb-12">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2">
            <h2 class="text-2xl font-bold text-white mb-6">CORNERSTONE<span class="text-slate-500">CREEK</span></h2>
            <p class="max-w-sm mb-8 leading-relaxed">
              Professional general contracting services focusing on residential home building, remodeling, and structural repair in California.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b.phone" :to="`tel:${formatPhone(b.phone)}`" icon="i-lucide-phone" variant="soft" color="slate" square class="rounded-full" />
              <UButton v-if="b.website" :to="b.website" target="_blank" icon="i-lucide-globe" variant="soft" color="slate" square class="rounded-full" />
            </div>
          </div>
          <div>
            <h4 class="text-sm font-bold text-white uppercase tracking-widest mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-sm font-bold text-white uppercase tracking-widest mb-6">Connect</h4>
            <div class="space-y-4 text-sm">
              <p class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ b.phone || '(559) 799-7207' }}
              </p>
              <p class="flex items-center gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                California, USA
              </p>
            </div>
          </div>
        </div>
        
        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-6 text-xs uppercase tracking-widest">
          <p>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span>License: General Contractor</span>
            <span>Insured & Bonded</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-100 px-4 py-3 pb-[env(safe-area-inset-bottom,12px)] z-50 flex gap-3 shadow-[0_-10px_30px_rgba(0,0,0,0.05)]">
      <UButton 
        v-if="b.phone"
        :to="`tel:${formatPhone(b.phone)}`"
        size="lg"
        block
        class="bg-slate-900 text-white rounded-xl font-bold flex-1 h-12"
      >
        <UIcon name="i-lucide-phone" />
        Call
      </UButton>
      <UButton 
        href="#contact"
        size="lg"
        block
        class="bg-slate-100 text-slate-900 rounded-xl font-bold flex-1 h-12"
      >
        <UIcon name="i-lucide-calendar" />
        Quote
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e293b;
  --brand-dark: #0f172a;
  --brand-soft: #f8fafc;
  --brand-ink: #334155;
}

body {
  margin: 0;
  -webkit-font-smoothing: antialiased;
}
</style>
