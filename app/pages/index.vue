

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value)

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const res = value.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const businessTitle = computed(() => cleanString(b.value?.title) || "SHAH'S Medical & Dental Complex")
const businessCategory = computed(() => cleanString(b.value?.category) || "Dental clinic")
const businessPhone = computed(() => cleanString(b.value?.phone) || "+92 317 0156063")
const businessThumbnail = computed(() => cleanString(b.value?.thumbnail) || "https://lh3.googleusercontent.com/grass-cs/AABkmLfh9Kq3M_rtKeIg7JXESL3eAWYI0cIynW8uGVy51yR66nDdKzB3u_jMmGkzvHMn2IZPkPsfVRTrS2cggkPwDTrg2oC9s98kGJEObI00PEfuzGppsMjLS2dTYUCPwARVov0Rwip_5p9XFKJ4=w450-h240-k-no")

const addressObj = computed(() => b.value?.complete_address || {})
const fullAddress = computed(() => {
  const ad = addressObj.value
  const parts = [ad.street, ad.borough, ad.city, ad.postal_code, ad.country].filter(Boolean)
  if (parts.length > 0) return parts.join(', ')
  return cleanString(b.value?.address) || "Korangi, Karachi, Pakistan"
})

const cityBorough = computed(() => {
  const ad = addressObj.value
  return ad.city || ad.borough || "Karachi"
})

const reviewCount = computed(() => safeNumber(b.value?.review_count) || 15)
const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 5)

const reviews = computed(() => safeArray(b.value?.user_reviews))

const openHours = computed(() => b.value?.open_hours || {
  "Monday": ["6:30 PM–12 AM"],
  "Tuesday": ["6:30 PM–12 AM"],
  "Wednesday": ["6:30 PM–12 AM"],
  "Thursday": ["6:30 PM–12 AM"],
  "Friday": ["6:30 PM–12 AM"],
  "Saturday": ["6:30 PM–12 AM"],
  "Sunday": ["3–6 PM"]
})

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const currentDay = ref('')
onMounted(() => {
  try {
    const d = new Date()
    const options = { weekday: 'long', timeZone: cleanString(b.value?.timezone) || 'Asia/Karachi' } as const
    currentDay.value = new Intl.DateTimeFormat('en-US', options).format(d)
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDay.value = days[new Date().getDay()] || ''
  }
})

const lat = computed(() => safeNumber(b.value?.latitude) || 24.8367078)
const lng = computed(() => safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude) || 67.1677656)
const mapEmbedUrl = computed(() => {
  return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=15&output=embed`
})
const mapExternalUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`)

const mobileMenuOpen = ref(false)

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'success'>('idle')

function handleContactSubmit() {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }
  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const phone = cleanString(contactForm.value.phone)
  const message = cleanString(contactForm.value.message)

  if (!name || !email || !message) {
    return
  }

  const recipient = "info@shahmedicaldental.com" 
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`)

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth selection:bg-teal-100 selection:text-teal-900'
  },
  title: `${businessTitle.value} | ${businessCategory.value} in ${cityBorough.value}`,
  meta: [
    { name: 'description', content: `Professional ${businessCategory.value.toLowerCase()} located in ${fullAddress.value}. Rated ${reviewRating.value} out of 5 stars based on ${reviewCount.value} reviews. Experienced care and modern facilities.` },
    { property: 'og:title', content: `${businessTitle.value} | ${businessCategory.value}` },
    { property: 'og:description', content: `Professional ${businessCategory.value.toLowerCase()} located in ${cityBorough.value}. Book your appointment or consultation today.` },
    { property: 'og:type', content: 'website' },
    { name: 'twitter:card', content: 'summary_large_image' },
    { name: 'twitter:title', content: `${businessTitle.value} | ${businessCategory.value}` },
    { name: 'twitter:description', content: `Professional ${businessCategory.value.toLowerCase()} located in ${cityBorough.value}.` }
  ]
})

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

useSchemaOrg([
  defineWebPage({
    name: `${businessTitle.value} Homepage`
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    image: businessThumbnail.value,
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: addressObj.value.street || 'House no # 288, J-1, Korangi',
      addressLocality: cityBorough.value,
      postalCode: addressObj.value.postal_code || '74900',
      addressCountry: addressObj.value.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    }
  })
])
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased [--brand:#0f766e] [--brand-dark:#0d5f58] [--brand-soft:#f0fdfa] [--brand-ink:#115e59] relative">
    
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs group-hover:bg-teal-100 transition-colors">
            S
          </div>
          <div>
            <span class="block font-semibold text-base sm:text-lg text-slate-900 tracking-tight leading-tight">{{ businessTitle }}</span>
            <span class="block text-xs text-slate-500">{{ businessCategory }}</span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl border border-slate-200 text-sm font-medium text-slate-700 hover:bg-slate-50 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white text-sm font-medium shadow-sm transition-colors">
            <span>Book Appointment</span>
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle mobile menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden absolute top-20 inset-x-0 bg-white border-b border-slate-200 px-6 py-6 shadow-xl flex flex-col gap-4">
        <a href="#about" @click="mobileMenuOpen = false" class="text-base font-medium text-slate-700 hover:text-(--brand)">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="text-base font-medium text-slate-700 hover:text-(--brand)">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="text-base font-medium text-slate-700 hover:text-(--brand)">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="text-base font-medium text-slate-700 hover:text-(--brand)">Hours</a>
        <a href="#location" @click="mobileMenuOpen = false" class="text-base font-medium text-slate-700 hover:text-(--brand)">Location</a>
        <a href="#faq" @click="mobileMenuOpen = false" class="text-base font-medium text-slate-700 hover:text-(--brand)">FAQ</a>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
          <a :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 w-full py-3 rounded-xl border border-slate-200 text-sm font-medium text-slate-700">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" @click="mobileMenuOpen = false" class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white text-sm font-medium shadow-sm">
            <span>Book Appointment</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 lg:pt-24 lg:pb-32 overflow-hidden bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 flex flex-col items-start text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider mb-6">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Professional Clinical Care in {{ cityBorough }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 text-balance leading-[1.1] mb-6">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 text-pretty max-w-2xl mb-8 leading-relaxed">
                Dedicated healthcare and specialized dental treatments with a focus on patient comfort, precision, and top-tier hygiene standards. Experience personalized clinical care tailored to your needs.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 w-full sm:w-auto mb-10">
                <a href="#contact" class="inline-flex items-center justify-center gap-2 px-6.5 py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-base shadow-md transition-all">
                  <span>Book Appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-5" />
                </a>
                <a :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center gap-2 px-6.5 py-4 rounded-xl border border-slate-300 hover:bg-slate-50 text-slate-800 font-medium text-base transition-all">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>Call {{ businessPhone }}</span>
                </a>
              </div>

              <div class="flex items-center gap-6 pt-6 border-t border-slate-100 w-full">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <div>
                  <div class="text-sm font-bold text-slate-900">{{ reviewRating }}.0 / 5.0 Rating</div>
                  <div class="text-xs text-slate-500">Based on {{ reviewCount }} verified patient reviews</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl bg-slate-100 border border-slate-200 aspect-4/3 lg:aspect-square">
                <img 
                  :src="businessThumbnail" 
                  :alt="businessTitle"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/40 via-transparent to-transparent flex items-end p-6">
                  <div class="bg-white/90 backdrop-blur-md px-4 py-3 rounded-2xl border border-white/20 shadow-lg w-full flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <div class="size-10 rounded-xl bg-teal-600 text-white flex items-center justify-center">
                        <UIcon name="i-lucide-map-pin" class="size-5" />
                      </div>
                      <div>
                        <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wide">Location</span>
                        <span class="block text-sm font-bold text-slate-900">{{ cityBorough }}, Karachi</span>
                      </div>
                    </div>
                    <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="text-xs font-medium text-(--brand) hover:underline flex items-center gap-1">
                      <span>Directions</span>
                      <UIcon name="i-lucide-external-link" class="size-3.5" />
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-slate-200 bg-slate-50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 bg-white rounded-2xl border border-slate-200/60 shadow-xs">
              <div class="text-teal-600 mb-1 flex justify-center">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-slate-900">5.0 Star</div>
              <div class="text-xs text-slate-500 mt-0.5">Patient Satisfaction</div>
            </div>
            <div class="p-4 bg-white rounded-2xl border border-slate-200/60 shadow-xs">
              <div class="text-teal-600 mb-1 flex justify-center">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-slate-900">Spotless</div>
              <div class="text-xs text-slate-500 mt-0.5">Strict Hygiene Standards</div>
            </div>
            <div class="p-4 bg-white rounded-2xl border border-slate-200/60 shadow-xs">
              <div class="text-teal-600 mb-1 flex justify-center">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-slate-900">Evening Hours</div>
              <div class="text-xs text-slate-500 mt-0.5">Open Late Daily</div>
            </div>
            <div class="p-4 bg-white rounded-2xl border border-slate-200/60 shadow-xs">
              <div class="text-teal-600 mb-1 flex justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-slate-900">Gentle Care</div>
              <div class="text-xs text-slate-500 mt-0.5">Painless Procedures</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-5">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider mb-4">
                <span>About Our Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mb-6">
                Professional, transparent, and gentle medical & dental care
              </h2>
              <p class="text-slate-600 leading-relaxed mb-6">
                At {{ businessTitle }}, we believe in taking the time to explain every procedure thoroughly, ensuring you feel completely at ease before any treatment begins. Located in {{ cityBorough }}, our clinic is equipped with modern facilities and maintains uncompromising standards of hygiene and patient safety.
              </p>
              <ul class="space-y-3 mb-8">
                <li class="flex items-center gap-3 text-slate-700 font-medium">
                  <div class="size-5 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  <span>Detailed step-by-step procedure explanations</span>
                </li>
                <li class="flex items-center gap-3 text-slate-700 font-medium">
                  <div class="size-5 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  <span>State-of-the-art cleanliness and sterilization standards</span>
                </li>
                <li class="flex items-center gap-3 text-slate-700 font-medium">
                  <div class="size-5 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  <span>Relaxing environment with an excellent clinic view</span>
                </li>
              </ul>
              <a href="#contact" class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-sm transition-colors">
                <span>Schedule a Visit</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>

            <div class="lg:col-span-7">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div class="bg-slate-50 p-8 rounded-3xl border border-slate-200/80">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                    <UIcon name="i-lucide-stethoscope" class="size-6" />
                  </div>
                  <h3 class="text-lg font-bold text-slate-900 mb-2">Comprehensive Dental Care</h3>
                  <p class="text-sm text-slate-600 leading-relaxed">
                    From routine scaling, polishing, and composite fillings to advanced restorative treatments like root canals performed with gentle precision.
                  </p>
                </div>
                <div class="bg-slate-50 p-8 rounded-3xl border border-slate-200/80 sm:translate-y-8">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                    <UIcon name="i-lucide-shield-alert" class="size-6" />
                  </div>
                  <h3 class="text-lg font-bold text-slate-900 mb-2">Patient-Centric Comfort</h3>
                  <p class="text-sm text-slate-600 leading-relaxed">
                    We eliminate dental anxiety by walking you through every step, discussing costs and procedures transparently before starting.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings -->
      <section id="services" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1.5 rounded-full inline-block mb-3">Our Clinical Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-4">Specialized Treatments & Procedures</h2>
            <p class="text-slate-600 text-lg">Delivered with professional expertise, modern equipment, and rigorous hygiene protocols.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-slate-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-sparkles" class="size-7" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Scaling & Polishing</h3>
                <p class="text-slate-600 text-sm leading-relaxed mb-6">
                  Professional dental cleaning to remove stubborn plaque, tartar, and surface stains, restoring your natural smile and gum health.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500 uppercase tracking-wide">Preventative Care</span>
                <a href="#contact" class="text-sm font-medium text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-slate-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="size-7" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Composite Fillings</h3>
                <p class="text-slate-600 text-sm leading-relaxed mb-6">
                  Tooth-colored restorations designed to repair cavities or minor tooth damage seamlessly with exceptional precision and durability.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500 uppercase tracking-wide">Restorative Care</span>
                <a href="#contact" class="text-sm font-medium text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-slate-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-activity" class="size-7" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Root Canal Treatment</h3>
                <p class="text-slate-600 text-sm leading-relaxed mb-6">
                  Painless, comfortable root canal therapy performed with advanced modern equipment to save infected teeth and relieve pain entirely.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500 uppercase tracking-wide">Advanced Care</span>
                <a href="#contact" class="text-sm font-medium text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight mb-4">Ready to experience comfortable, professional care?</h2>
          <p class="text-teal-100 text-lg max-w-2xl mx-auto mb-8">Schedule your visit with Dr. Moiz Ali Shah at {{ businessTitle }}. Evening slots available daily.</p>
          <div class="flex flex-wrap items-center justify-center gap-4">
            <a href="#contact" class="px-8 py-4 rounded-xl bg-white text-teal-900 font-semibold text-base shadow-lg hover:bg-teal-50 transition-colors">
              Book Appointment Now
            </a>
            <a :href="`tel:${businessPhone}`" class="px-8 py-4 rounded-xl border border-white/30 text-white font-semibold text-base hover:bg-white/10 transition-colors">
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16">
            <div>
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1.5 rounded-full inline-block mb-3">Patient Feedback</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Selected reviews from verified patients</h2>
            </div>
            <div class="mt-6 md:mt-0 flex items-center gap-4 bg-slate-50 border border-slate-200 px-6 py-4 rounded-2xl">
              <div class="text-3xl font-extrabold text-slate-900">5.0</div>
              <div>
                <div class="flex items-center text-amber-400 mb-0.5">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <div class="text-xs text-slate-500 font-medium">Based on {{ reviewCount }} Google reviews</div>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="rev in reviews" :key="rev.review_id" class="bg-slate-50 p-8 rounded-3xl border border-slate-200/80 flex flex-col justify-between shadow-xs">
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="rev.ProfilePicture" 
                      :src="rev.ProfilePicture" 
                      :alt="rev.Name"
                      class="size-11 rounded-full object-cover border border-slate-200"
                      referrerpolicy="no-referrer"
                    />
                    <div v-else class="size-11 rounded-full bg-teal-700 text-white font-bold flex items-center justify-center">
                      {{ rev.Name?.charAt(0) || 'P' }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-base">{{ rev.Name }}</h3>
                      <span class="text-xs text-slate-500">{{ rev.When }}</span>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                </div>
                <p class="text-slate-600 text-sm leading-relaxed italic">
                  "{{ rev.text_original || rev.Description }}"
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-slate-200/60 flex items-center justify-between text-xs text-slate-400">
                <span>Verified Google Review</span>
                <a v-if="rev.author_url" :href="rev.author_url" target="_blank" rel="noopener noreferrer" class="hover:text-(--brand) inline-flex items-center gap-1">
                  <span>Source</span>
                  <UIcon name="i-lucide-external-link" class="size-3" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1.5 rounded-full inline-block mb-3">Schedule & Availability</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-4">Opening Hours</h2>
            <p class="text-slate-600 text-lg">Convenient evening hours designed to fit your busy schedule.</p>
          </div>

          <div class="bg-white rounded-3xl border border-slate-200/80 shadow-xs overflow-hidden max-w-2xl mx-auto">
            <div class="divide-y divide-slate-100">
              <div 
                v-for="day in daysOrder" 
                :key="day"
                class="px-8 py-5 flex items-center justify-between text-sm sm:text-base transition-colors"
                :class="{ 'bg-teal-50/60 font-semibold': currentDay === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-slate-900">{{ day }}</span>
                  <span v-if="currentDay === day" class="text-xs px-2 py-0.5 rounded-full bg-teal-600 text-white">Today</span>
                </div>
                <div class="text-slate-600 font-medium">
                  <span v-if="openHours[day] && openHours[day].length > 0">
                    {{ openHours[day].join(', ') }}
                  </span>
                  <span v-else class="text-rose-500 font-normal">Closed</span>
                </div>
              </div>
            </div>
            <div class="p-6 bg-slate-50 border-t border-slate-100 text-center text-xs text-slate-500">
              Times displayed in {{ b?.timezone || 'Asia/Karachi' }} timezone. Please call ahead to confirm holiday hours.
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1.5 rounded-full inline-block mb-3">Find Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-6">Visit Our Clinic</h2>
              
              <div class="space-y-6 mb-8">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base mb-1">Address</h3>
                    <p class="text-slate-600 text-sm leading-relaxed">{{ fullAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base mb-1">Phone</h3>
                    <a :href="`tel:${businessPhone}`" class="text-slate-600 text-sm hover:text-(--brand) transition-colors">{{ businessPhone }}</a>
                  </div>
                </div>
              </div>

              <a 
                :href="mapExternalUrl" 
                target="_blank" 
                rel="noopener noreferrer"
                class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-sm transition-colors"
              >
                <span>Open in Google Maps</span>
                <UIcon name="i-lucide-external-link" class="size-4" />
              </a>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden shadow-xl border border-slate-200 h-[450px] bg-slate-100">
                <iframe 
                  :src="mapEmbedUrl"
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="true" 
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Google Maps Location"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1.5 rounded-full inline-block mb-3">Common Questions</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-4">Frequently Asked Questions</h2>
            <p class="text-slate-600 text-lg">Everything you need to know about visiting our clinic.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-200/80 p-6 shadow-xs open:bg-teal-50/30 transition-colors">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We are open Monday through Saturday from 6:30 PM to 12 AM, and on Sundays from 3 PM to 6 PM. Evening slots are designed to accommodate your busy schedule.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200/80 p-6 shadow-xs open:bg-teal-50/30 transition-colors">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We are located at {{ fullAddress }}. You can easily find us on Google Maps or contact us directly at {{ businessPhone }} for directions.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200/80 p-6 shadow-xs open:bg-teal-50/30 transition-colors">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                You can schedule your visit by calling us directly at {{ businessPhone }} or by filling out the consultation form at the bottom of this page.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200/80 p-6 shadow-xs open:bg-teal-50/30 transition-colors">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none">
                <span>What dental services do you provide?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We offer professional scaling and polishing, composite fillings, and painless root canal treatments, all performed with strict hygiene and gentle care.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16">
            
            <div class="lg:col-span-5">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1.5 rounded-full inline-block mb-3">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-6">Book Your Appointment or Send an Enquiry</h2>
              <p class="text-slate-600 leading-relaxed mb-8">
                Have questions about our treatments or want to schedule a consultation with Dr. Moiz Ali Shah? Reach out to us via phone or use the contact form.
              </p>

              <div class="space-y-6">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-slate-400 uppercase tracking-wide">Call Us Directly</div>
                    <a :href="`tel:${businessPhone}`" class="text-lg font-bold text-slate-900 hover:text-(--brand) transition-colors">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-slate-400 uppercase tracking-wide">Location</div>
                    <span class="text-sm font-semibold text-slate-900">{{ fullAddress }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-200/80 shadow-xs">
              <h3 class="text-xl font-bold text-slate-900 mb-2">Send us a message</h3>
              <p class="text-sm text-slate-600 mb-8">Fill out the form below to prepare your message for our team.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div>
                    <label for="name" class="block text-sm font-semibold text-slate-700 mb-2">Your Name <span class="text-rose-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Atif Jamal"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-sm"
                    />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-semibold text-slate-700 mb-2">Email Address <span class="text-rose-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="atif@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-sm"
                    />
                  </div>
                </div>

                <div>
                  <label for="phone" class="block text-sm font-semibold text-slate-700 mb-2">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 300 1234567"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-sm"
                  />
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-slate-700 mb-2">Message / Appointment Request <span class="text-rose-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="I would like to book an appointment for scaling and polishing..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-sm"
                  ></textarea>
                </div>

                <div class="flex flex-col gap-4">
                  <button 
                    type="submit"
                    class="w-full py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-md transition-colors flex items-center justify-center gap-2 cursor-pointer min-h-[44px]"
                  >
                    <span>Open Email App with Message</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>

                  <p class="text-xs text-slate-500 text-center leading-relaxed">
                    This form opens your email app with your message ready to send.
                  </p>

                  <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-teal-50 border border-teal-200 text-teal-900 text-sm text-center">
                    Your email app should have opened. If it did not, contact us directly at <a :href="`tel:${businessPhone}`" class="underline font-semibold">{{ businessPhone }}</a>.
                  </div>
                </div>
              </form>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
          <div>
            <div class="flex items-center gap-3 mb-4">
              <div class="size-9 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold text-base">
                S
              </div>
              <span class="font-bold text-white text-base">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed mb-6">
              Professional medical and dental complex providing top-tier patient care and gentle treatments in {{ cityBorough }}.
            </p>
          </div>

          <div>
            <h3 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Quick Links</h3>
            <ul class="space-y-3 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
            </ul>
          </div>

          <div>
            <h3 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Contact Info</h3>
            <ul class="space-y-3 text-sm">
              <li><a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a></li>
              <li><span>{{ fullAddress }}</span></li>
            </ul>
          </div>

          <div>
            <h3 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Operating Hours</h3>
            <p class="text-sm text-slate-400 leading-relaxed mb-2">Monday – Saturday: 6:30 PM – 12 AM</p>
            <p class="text-sm text-slate-400 leading-relaxed">Sunday: 3 PM – 6 PM</p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Maps Profile</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed inset-x-0 bottom-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-xl">
      <a 
        :href="`tel:${businessPhone}`"
        class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl border border-slate-300 text-slate-800 font-semibold text-sm bg-white"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-teal-600" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact"
        class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-teal-600 text-white font-semibold text-sm shadow-sm"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>

  </div>
</template>
