<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
const title = computed(() => `${b.value?.title || 'Dental Clinic'} | ${b.value?.category || 'Dental Services'} in ${b.value?.complete_address?.city || 'Karachi'}`)
const description = computed(() => `Professional and gentle dental care in Karachi. Rated ${b.value?.review_rating || 5} stars by ${b.value?.review_count || 0}+ patients. Book your appointment today.`)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: title.value,
  meta: [{ name: 'description', content: description.value }]
})

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: description.value
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// State
const isMobileMenuOpen = ref(false)
const formState = reactive({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

// Helpers
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const safeArray = <T>(val: unknown): T[] => (Array.isArray(val) ? (val as T[]) : [])

// Contact Form
const submitForm = () => {
  if (formState.website) return // Honeypot
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${formState.name} via the website`)
  const body = encodeURIComponent(`Name: ${formState.name}\nEmail: ${formState.email}\nPhone: ${formState.phone}\n\nMessage:\n${formState.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@shahmedical.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="bg-white text-gray-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur border-b border-gray-200">
      <nav class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <span class="text-xl font-bold text-gray-900">{{ b?.title || 'Clinic' }}</span>
        
        <div class="hidden md:flex gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-gray-600 hover:text-(--brand)">{{ link.name }}</a>
        </div>
        
        <UButton :to="`tel:${b?.phone}`" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMobileMenuOpen" class="md:hidden border-t bg-white p-4 flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMobileMenuOpen = false" class="text-lg font-medium">{{ link.name }}</a>
      </div>
    </header>

    <main id="main">
      <section class="py-24 bg-gray-50 text-center px-4">
        <h1 class="text-4xl md:text-6xl font-bold tracking-tight text-gray-900 mb-6">{{ b?.title }}</h1>
        <p class="text-xl text-gray-600 max-w-2xl mx-auto mb-10">Professional and gentle dental care in Karachi. Providing high-quality treatments with modern equipment and a focus on patient comfort.</p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <UButton href="#contact" class="px-8 py-3 bg-(--brand) text-lg">Book an Appointment</UButton>
          <UButton href="#services" variant="soft" class="px-8 py-3 text-lg">View Services</UButton>
        </div>
      </section>

      <section id="services" class="py-20 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12">Our Services</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="service in ['Dental Checkup', 'Scaling & Polishing', 'Composite Filling', 'Root Canal Therapy', 'Teeth Whitening']" :key="service" class="p-6 rounded-xl border border-gray-100 shadow-sm hover:shadow-md transition">
            <h3 class="text-xl font-semibold mb-3">{{ service }}</h3>
            <p class="text-gray-600">Professional {{ service.toLowerCase() }} using modern equipment and sterile techniques for your optimal health.</p>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in safeArray(b?.user_reviews).slice(0, 4)" :key="review.review_id" class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-semibold">{{ review.Name }}</p>
                  <p class="text-sm text-gray-500">{{ review.When }}</p>
                </div>
              </div>
              <p class="text-gray-700 italic line-clamp-4">"{{ review.Description || review.text_original }}"</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12">Get in Touch</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h3 class="text-xl font-semibold mb-6">Clinic Information</h3>
            <div class="space-y-4 text-gray-600">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
              <div class="mt-8">
                <h4 class="font-semibold text-gray-900 mb-2">Opening Hours</h4>
                <div v-for="(hours, day) in b?.open_hours" :key="day" class="text-sm">
                  <span class="font-medium">{{ day }}:</span> {{ hours.join(', ') }}
                </div>
              </div>
            </div>
          </div>

          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-xl border border-gray-100 shadow-sm">
            <input type="hidden" name="website" v-model="formState.website" tabindex="-1" aria-hidden="true" />
            <div class="space-y-4">
              <div>
                <label class="block text-sm font-medium mb-1" for="name">Name</label>
                <input id="name" v-model="formState.name" required class="w-full p-2 border rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1" for="email">Email</label>
                <input id="email" type="email" v-model="formState.email" required class="w-full p-2 border rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1" for="message">Message</label>
                <textarea id="message" v-model="formState.message" required class="w-full p-2 border rounded-md h-32" />
              </div>
              <button type="submit" :disabled="status === 'sending'" class="w-full py-3 bg-(--brand) text-white font-bold rounded-md hover:bg-(--brand-dark)">Submit Enquiry</button>
              <p class="text-xs text-gray-500 mt-2">This form opens your email app with your message ready to send. If it does not, contact us directly.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 bg-gray-900 text-gray-400 text-center text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full flex bg-white border-t border-gray-200 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center py-4 text-(--brand) font-semibold border-r">Call</a>
      <a href="#contact" class="flex-1 text-center py-4 text-(--brand) font-semibold">Book</a>
    </div>
  </div>
</template>

<style>
.bg-(--brand) { background-color: var(--brand); }
.text-(--brand) { color: var(--brand); }
.hover\:bg-(--brand-dark):hover { background-color: var(--brand-dark); }
.bg-(--brand-soft) { background-color: var(--brand-soft); }
</style>
