<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

// 1. Core Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Business Data Normalization & Safety Helpers
const b = computed(() => live.value || null)

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

// 3. Computed Business Facts
const businessName = computed(() => cleanString(b.value?.title) || 'Cornerstone Creek Construction')
const category = computed(() => cleanString(b.value?.category) || 'General Contractor')
const phone = computed(() => cleanString(b.value?.phone))
const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))
const categories = computed(() => safeArray<string>(b.value?.categories).filter(c => cleanString(c)))

// 4. Visual Identity & Brand Styling
const accentColor = {
  brand: '#0f172a',      // Slate 900
  brandDark: '#020617',  // Slate 950
  brandSoft: '#f8fafc',  // Slate 50
  brandInk: '#1e293b',   // Slate 800
}

// 5. Navigation & UI State
const isMenuOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const navLinks = computed(() => {
  const links = [
    { label: 'About', href: '#about' },
    { label: 'Services', href: '#services' },
  ]
  if (allImages.value.length >= 3) links.push({ label: 'Projects', href: '#gallery' })
  if (reviews.value.length > 0) links.push({ label: 'Reviews', href: '#reviews' })
  links.push({ label: 'Contact', href: '#contact' })
  return links
})

// 6. Image Handling
const allImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  safeArray<string>(b.value?.images).forEach(img => {
    if (img && !imgs.includes(img)) imgs.push(img)
  })
  // Add customer review images if available
  safeArray<any>(b.value?.user_reviews).forEach(rev => {
    safeArray<string>(rev?.Images).forEach(img => {
      if (img && !imgs.includes(img)) imgs.push(img)
    })
  })
  return imgs.slice(0, 9)
})

const heroImage = computed(() => allImages.value[0] || 'https://images.unsplash.com/photo-1541915051-d26174369bc2?q=80&w=2000&auto=format&fit=crop')

// 7. Reviews
const reviews = computed(() => {
  const raw = [...safeArray<any>(b.value?.user_reviews), ...safeArray<any>(b.value?.user_reviews_extended)]
  const seen = new Set()
  return raw.filter(r => {
    if (!r?.review_id || seen.has(r.review_id)) return false
    seen.add(r.review_id)
    return cleanString(r.text_original || r.text_translated || r.Description)
  }).slice(0, 6)
})

// 8. Contact Form Logic
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const businessEmail = computed(() => safeArray<string>(b.value?.emails)[0] || '')

const handleContactSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:${businessEmail.value}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// 9. SEO & Metadata
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Central California')
const seoTitle = computed(() => `${businessName.value} | ${category.value} in ${city.value}`)
const seoDesc = computed(() => `Cornerstone Creek Construction is a premier ${category.value} specializing in ${categories.value.slice(0,3).join(', ')}. Quality craftsmanship in ${city.value}.`)

useSeoMeta({
  title: seoTitle.value,
  description: seoDesc.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image declarations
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
    name: businessName.value,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street),
      addressLocality: cleanString(b.value?.complete_address?.city),
      addressRegion: cleanString(b.value?.complete_address?.state),
      postalCode: cleanString(b.value?.complete_address?.postal_code),
      addressCountry: cleanString(b.value?.complete_address?.country)
    },
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined,
    telephone: phone.value,
    image: heroImage.value
  })
])

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div 
    class="min-h-dvh font-sans text-slate-900 selection:bg-slate-200"
    :style="{
      '--brand': accentColor.brand,
      '--brand-dark': accentColor.brandDark,
      '--brand-soft': accentColor.brandSoft,
      '--brand-ink': accentColor.brandInk
    }"
  >
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex flex-col">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">{{ businessName }}</span>
          <span class="text-xs uppercase tracking-widest text-slate-500 font-semibold">{{ category }}</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 bg-(--brand) text-white px-5 py-2.5 rounded-lg text-sm font-semibold hover:bg-(--brand-dark) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4" />
            {{ phone }}
          </a>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div 
        v-if="isMenuOpen" 
        id="mobile-menu"
        class="md:hidden bg-white border-b border-slate-200 px-4 py-6 space-y-4"
      >
        <a 
          v-for="link in navLinks" 
          :key="link.href" 
          :href="link.href" 
          @click="isMenuOpen = false"
          class="block text-lg font-medium text-slate-900 py-2"
        >
          {{ link.label }}
        </a>
        <a v-if="phone" :href="`tel:${phone}`" class="flex items-center justify-center gap-2 bg-(--brand) text-white p-4 rounded-xl font-bold">
          <UIcon name="i-lucide-phone" class="size-5" />
          {{ phone }}
        </a>
      </div>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative min-h-[80dvh] flex items-center overflow-hidden bg-slate-900">
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroImage" 
            :alt="businessName"
            class="w-full h-full object-cover opacity-50"
            fetchpriority="high"
            loading="eager"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-950 via-slate-900/40 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 text-white">
          <div class="max-w-3xl">
            <UBadge v-if="category" variant="soft" color="neutral" class="mb-6 uppercase tracking-widest px-4 py-1">
              {{ category }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-bold tracking-tight text-balance mb-8">
              {{ businessName }}
            </h1>
            <p class="text-xl md:text-2xl text-slate-300 text-pretty mb-10 leading-relaxed">
              Professional general contracting and remodeling services. We build lasting value into every home and project across the {{ city }} area.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4">
              <a href="#contact" class="inline-flex items-center justify-center gap-2 bg-(--brand) text-white px-8 py-4 rounded-xl text-lg font-bold hover:bg-(--brand-dark) transition-all shadow-xl">
                Get a Free Quote
                <UIcon name="i-lucide-arrow-right" class="size-5" />
              </a>
              <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center justify-center gap-2 bg-white/10 backdrop-blur-md text-white border border-white/20 px-8 py-4 rounded-xl text-lg font-bold hover:bg-white/20 transition-all">
                <UIcon name="i-lucide-phone" class="size-5" />
                {{ phone }}
              </a>
            </div>

            <div v-if="rating" class="mt-12 flex items-center gap-3">
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5" :class="i <= rating ? 'text-amber-400 fill-amber-400' : 'text-slate-500'" />
              </div>
              <span class="text-lg font-medium">{{ rating }}/5 based on {{ reviewCount }} reviews</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white py-12 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand-ink) mb-3" />
              <span class="text-sm font-semibold uppercase tracking-wider text-slate-500">Fully Licensed</span>
              <span class="text-lg font-bold">General Contractor</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand-ink) mb-3" />
              <span class="text-sm font-semibold uppercase tracking-wider text-slate-500">Service Area</span>
              <span class="text-lg font-bold">{{ city }}</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-hammer" class="size-8 text-(--brand-ink) mb-3" />
              <span class="text-sm font-semibold uppercase tracking-wider text-slate-500">Experience</span>
              <span class="text-lg font-bold">Quality Craftsmanship</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-star" class="size-8 text-(--brand-ink) mb-3" />
              <span class="text-sm font-semibold uppercase tracking-wider text-slate-500">Customer Rated</span>
              <span class="text-lg font-bold">{{ rating || 'Top' }} Star Service</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16 items-center">
            <div class="mb-12 lg:mb-0">
              <h2 class="text-sm font-bold uppercase tracking-widest text-(--brand-ink) mb-4">Our Foundations</h2>
              <h3 class="text-4xl font-bold tracking-tight mb-6">Building Excellence in {{ city }}</h3>
              <div class="space-y-4 text-lg text-slate-600 leading-relaxed">
                <p>
                  At {{ businessName }}, we believe that every construction project is a partnership between the builder and the homeowner. We specialize in transforming residential spaces into beautiful, functional environments that stand the test of time.
                </p>
                <p>
                  As a locally owned and operated general contractor, we understand the specific architectural styles and environmental considerations of the {{ city }} region. Our commitment to quality, transparency, and superior workmanship has made us a trusted name in home remodeling and new construction.
                </p>
                <div v-if="categories.length > 0" class="pt-6">
                  <p class="font-bold text-slate-900 mb-4">Our Core Specializations:</p>
                  <div class="flex flex-wrap gap-2">
                    <span v-for="cat in categories" :key="cat" class="bg-(--brand-soft) text-(--brand-ink) px-4 py-2 rounded-full text-sm font-semibold border border-slate-200">
                      {{ cat }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
            <div class="relative">
              <div class="aspect-square rounded-2xl overflow-hidden shadow-2xl">
                <img 
                  src="https://images.unsplash.com/photo-1503387762-592dea58ef21?q=80&w=1200&auto=format&fit=crop" 
                  alt="Construction Detail"
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
              <div class="absolute -bottom-8 -left-8 bg-(--brand) text-white p-8 rounded-2xl shadow-xl hidden sm:block">
                <p class="text-4xl font-bold mb-1">Local</p>
                <p class="text-slate-200">Expertise You Can Trust</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold uppercase tracking-widest text-(--brand-ink) mb-4">Our Services</h2>
            <h3 class="text-4xl font-bold tracking-tight mb-6">Comprehensive Construction Solutions</h3>
            <p class="text-lg text-slate-600">From foundation to roof, we handle every aspect of your project with meticulous attention to detail.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-10 rounded-2xl shadow-sm border border-slate-200 hover:shadow-md transition-shadow">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-home" class="size-8 text-(--brand-ink)" />
              </div>
              <h4 class="text-xl font-bold mb-4">Home Remodeling</h4>
              <p class="text-slate-600 mb-6">Complete residential transformations, specializing in kitchen and bathroom updates that increase your home's value and comfort.</p>
              <ul class="space-y-2 text-sm text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-500" /> Kitchen Remodeling</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-500" /> Bathroom Remodeling</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-500" /> Interior Finishing</li>
              </ul>
            </div>

            <div class="bg-white p-10 rounded-2xl shadow-sm border border-slate-200 hover:shadow-md transition-shadow">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-layers" class="size-8 text-(--brand-ink)" />
              </div>
              <h4 class="text-xl font-bold mb-4">Structural Services</h4>
              <p class="text-slate-600 mb-6">Robust construction services including roofing and structural home building designed for durability and aesthetic appeal.</p>
              <ul class="space-y-2 text-sm text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-500" /> Roofing Contractor</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-500" /> New Home Builder</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-500" /> Custom Construction</li>
              </ul>
            </div>

            <div class="bg-white p-10 rounded-2xl shadow-sm border border-slate-200 hover:shadow-md transition-shadow">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-briefcase" class="size-8 text-(--brand-ink)" />
              </div>
              <h4 class="text-xl font-bold mb-4">Project Management</h4>
              <p class="text-slate-600 mb-6">Full-cycle general contracting where we manage all subcontractors and timelines to ensure your project stays on track.</p>
              <ul class="space-y-2 text-sm text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-500" /> End-to-End Oversight</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-500" /> Subcontractor Vetting</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-green-500" /> Permit Coordination</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="allImages.length >= 3" id="gallery" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold uppercase tracking-widest text-(--brand-ink) mb-4">Our Work</h2>
            <h3 class="text-4xl font-bold tracking-tight">Project Showcase</h3>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in allImages" :key="idx" 
              class="relative aspect-square overflow-hidden rounded-xl bg-slate-100 group"
              :class="idx === 0 ? 'col-span-2 row-span-2' : ''"
            >
              <img 
                :src="img" 
                alt="Construction Project Photo"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section v-if="reviews.length > 0" id="reviews" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div class="max-w-xl">
              <h2 class="text-sm font-bold uppercase tracking-widest text-(--brand-ink) mb-4">Testimonials</h2>
              <h3 class="text-4xl font-bold tracking-tight">What Our Clients Say</h3>
            </div>
            <div v-if="rating" class="flex items-center gap-4 bg-white p-4 rounded-2xl shadow-sm border border-slate-200">
              <div class="text-3xl font-bold">{{ rating }}</div>
              <div>
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="i <= rating ? 'fill-amber-400' : 'text-slate-200'" />
                </div>
                <div class="text-sm text-slate-500">{{ reviewCount }} Google Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="rev in reviews" :key="rev.review_id" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 flex flex-col h-full">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
                <div>
                  <div class="font-bold text-slate-900">{{ rev.Name || 'Verified Homeowner' }}</div>
                  <div class="text-sm text-slate-500">{{ rev.When || 'Recent Client' }}</div>
                </div>
              </div>
              <div class="flex items-center text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="i <= (rev.rating_float || rev.Rating) ? 'fill-amber-400' : 'text-slate-200'" />
              </div>
              <p class="text-slate-600 leading-relaxed italic grow">
                "{{ rev.text_original || rev.text_translated || rev.Description }}"
              </p>
              <div class="mt-6 pt-6 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-bold uppercase tracking-widest text-slate-400">Project Verified</span>
                <UIcon name="i-lucide-quote" class="size-6 text-slate-100" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Info Column -->
            <div>
              <h2 class="text-sm font-bold uppercase tracking-widest text-(--brand-ink) mb-4">Get In Touch</h2>
              <h3 class="text-4xl font-bold tracking-tight mb-8">Ready to Start Your Project?</h3>
              <p class="text-lg text-slate-600 mb-12 leading-relaxed">
                Whether you have a fully designed plan or just the beginning of an idea, we're here to help. Contact us today for a consultation and estimate.
              </p>

              <div class="space-y-8">
                <div v-if="phone" class="flex items-start gap-4">
                  <div class="size-12 bg-(--brand-soft) rounded-lg flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Phone</h4>
                    <p class="text-slate-600 mb-1">Direct line for calls and texts</p>
                    <a :href="`tel:${phone}`" class="text-xl font-bold text-(--brand-ink) hover:underline">{{ phone }}</a>
                  </div>
                </div>

                <div v-if="businessEmail" class="flex items-start gap-4">
                  <div class="size-12 bg-(--brand-soft) rounded-lg flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Email</h4>
                    <p class="text-slate-600 mb-1">Send us your project details</p>
                    <a :href="`mailto:${businessEmail}`" class="text-xl font-bold text-(--brand-ink) hover:underline">{{ businessEmail }}</a>
                  </div>
                </div>

                <div v-if="b?.complete_address?.city" class="flex items-start gap-4">
                  <div class="size-12 bg-(--brand-soft) rounded-lg flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Service Area</h4>
                    <p class="text-slate-600">Proudly serving {{ city }} and surrounding Central Valley communities.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form Column -->
            <div class="bg-slate-50 p-8 md:p-12 rounded-3xl border border-slate-200">
              <div v-if="formStatus === 'success'" class="text-center py-12">
                <div class="size-20 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="size-10 text-green-600" />
                </div>
                <h4 class="text-2xl font-bold mb-4">Email Ready!</h4>
                <p class="text-slate-600 mb-8">
                  Your email application should have opened with the message ready. 
                  If it didn't, please contact us directly at <span class="font-bold">{{ businessEmail || phone }}</span>.
                </p>
                <UButton size="xl" variant="outline" color="neutral" @click="formStatus = 'idle'">
                  Send Another Message
                </UButton>
              </div>

              <form v-else @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
                
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      v-model="form.name" 
                      type="text" id="name" required maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:outline-hidden transition-all bg-white"
                      placeholder="Jane Doe"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      v-model="form.email" 
                      type="email" id="email" required maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:outline-hidden transition-all bg-white"
                      placeholder="jane@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    v-model="form.phone" 
                    type="tel" id="phone" maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:outline-hidden transition-all bg-white"
                    placeholder="(555) 000-0000"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Project Details *</label>
                  <textarea 
                    v-model="form.message" 
                    id="message" required maxlength="2000" rows="4"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:outline-hidden transition-all bg-white resize-none"
                    placeholder="Tell us about your remodeling or construction project..."
                  ></textarea>
                </div>

                <p class="text-xs text-slate-500 italic">
                  Note: This form will open your default email app with your message ready to send.
                </p>

                <button 
                  type="submit" 
                  :disabled="formStatus === 'sending'"
                  class="w-full bg-(--brand) text-white py-4 rounded-xl font-bold text-lg hover:bg-(--brand-dark) transition-all disabled:opacity-50 flex items-center justify-center gap-2"
                >
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                  {{ formStatus === 'sending' ? 'Preparing...' : 'Open Email App' }}
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- Map/Location Section -->
      <section v-if="b?.latitude" class="h-[500px] relative w-full bg-slate-200">
        <iframe
          width="100%"
          height="100%"
          frameborder="0"
          style="border:0"
          :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longitude || b.longtitude}`"
          allowfullscreen
          loading="lazy"
          referrerpolicy="no-referrer-when-downgrade"
          class="grayscale opacity-80"
        ></iframe>
        <div class="absolute inset-0 pointer-events-none bg-linear-to-b from-white via-transparent to-white"></div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <div class="text-2xl font-bold tracking-tight mb-6">{{ businessName }}</div>
            <p class="text-slate-400 max-w-sm mb-8 leading-relaxed">
              Professional general contractor serving {{ city }}. We provide expert home remodeling, roofing, and construction services with a commitment to quality.
            </p>
            <div v-if="phone" class="flex items-center gap-4">
              <a :href="`tel:${phone}`" class="size-10 bg-white/10 rounded-full flex items-center justify-center hover:bg-white/20 transition-colors">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
              <span class="font-bold">{{ phone }}</span>
            </div>
          </div>
          
          <div>
            <h4 class="font-bold mb-6 uppercase tracking-widest text-xs text-slate-500">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-400 hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 uppercase tracking-widest text-xs text-slate-500">Service Area</h4>
            <p class="text-slate-400 mb-2">{{ city }}</p>
            <p class="text-slate-400">Central California Regions</p>
          </div>
        </div>
        
        <div class="pt-8 border-t border-white/10 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-500 text-sm">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex gap-8">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="text-xs uppercase tracking-widest text-slate-500 hover:text-white transition-colors">
              View on Google Maps
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div v-if="phone" class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 p-4 pb-[env(safe-area-inset-bottom)] shadow-[0_-8px_30px_rgb(0,0,0,0.12)]">
      <div class="grid grid-cols-2 gap-4">
        <a :href="`tel:${phone}`" class="flex items-center justify-center gap-2 bg-(--brand) text-white h-12 rounded-xl font-bold">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Now
        </a>
        <a href="#contact" class="flex items-center justify-center gap-2 bg-slate-900 text-white h-12 rounded-xl font-bold">
          <UIcon name="i-lucide-mail" class="size-5" />
          Enquire
        </a>
      </div>
    </div>
  </div>
</template>
