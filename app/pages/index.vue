<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

// Safe helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// SEO & Head
const businessTitle = computed(() => cleanString(b.value?.title) || 'Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Care')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const phone = computed(() => cleanString(b.value?.phone))
const addressFull = computed(() => cleanString(b.value?.address))

const metaTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${city.value}`)
const metaDescription = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc
  return `Professional dental care services in ${city.value}. Contact us at ${phone.value || 'our clinic'} for appointments and consultations.`
})

useSeoMeta({
  title: metaTitle,
  description: metaDescription,
  ogTitle: metaTitle,
  ogDescription: metaDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDescription,
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Images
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
  defineWebPage({
    name: metaTitle
  }),
  defineWebSite({
    name: businessTitle
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street),
      addressLocality: city.value,
      addressRegion: cleanString(b.value?.complete_address?.state),
      postalCode: cleanString(b.value?.complete_address?.postal_code),
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    priceRange: cleanString(b.value?.price_range) || '$$'
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const handleSubmit = () => {
  if (form.value.website) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }

  const name = cleanString(form.value.name)
  const email = cleanString(form.value.email)
  const message = cleanString(form.value.message)

  if (!name || !email || !message) {
    formError.value = 'Please fill in all required fields.'
    formStatus.value = 'error'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formError.value = 'One or more fields exceed the maximum length.'
    formStatus.value = 'error'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formError.value = 'Please enter a valid email address.'
    formStatus.value = 'error'
    return
  }

  formError.value = ''
  formStatus.value = 'sending'

  const recipientEmail = phone.value ? '' : '' // If no direct email in b, leave empty or fallback
  // check emails array if available
  const emails = safeArray<string>(b.value?.emails)
  const targetEmail = emails[0] || 'info@dentalclinic.example'

  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(form.value.phone) || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoLink = `mailto:${targetEmail}?subject=${subject}&body=${body}`

  window.location.href = mailtoLink
  formStatus.value = 'success'
}

// Map coordinates safety
const hasCoords = computed(() => {
  const lat = Number(b.value?.latitude)
  const lng = Number(b.value?.longitude ?? b.value?.longtitude)
  return Number.isFinite(lat) && Number.isFinite(lng)
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude ?? b.value?.longtitude
  if (!hasCoords.value) return ''
  return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
})

const mapExternalUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (link) return link
  const lat = b.value?.latitude
  const lng = b.value?.longitude ?? b.value?.longtitude
  if (hasCoords.value) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressFull.value || businessTitle.value)}`
})

// Reviews processing
const allReviews = computed(() => {
  const revs = safeArray<any>(b.value?.user_reviews)
  const ext = safeArray<any>(b.value?.user_reviews_extended)
  const combined = [...revs, ...ext]
  const map = new Map()
  for (const r of combined) {
    const id = r.review_id || r.Name + r.published_at
    if (id && !map.has(id)) {
      map.set(id, r)
    }
  }
  return Array.from(map.values()).filter(r => {
    const txt = cleanString(r.text_original || r.text_translated || r.Description)
    return txt.length > 0
  }).slice(0, 6)
})

// Current day highlight
const currentDay = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  currentDay.value = days[d.getDay()]
})
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-cyan-100 selection:text-cyan-900">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-semibold tracking-tight text-zinc-900 flex items-center gap-2">
          <span class="size-8 rounded-lg bg-cyan-600 text-white flex items-center justify-center font-bold text-sm">
            {{ businessTitle.charAt(0) }}
          </span>
          <span>{{ businessTitle }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-cyan-600 transition-colors">About</a>
          <a href="#services" class="hover:text-cyan-600 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-cyan-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-cyan-600 transition-colors">Hours</a>
          <a href="#location" class="hover:text-cyan-600 transition-colors">Location</a>
          <a href="#faq" class="hover:text-cyan-600 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="text-sm font-medium text-zinc-900 hover:text-cyan-600 flex items-center gap-1.5">
            <UIcon name="i-lucide-phone" class="size-4 text-cyan-600" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium hover:bg-cyan-700 transition-colors shadow-xs">
            Contact Us
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-cyan-600" @click="closeMobileMenu">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-cyan-600" @click="closeMobileMenu">Services</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-cyan-600" @click="closeMobileMenu">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-cyan-600" @click="closeMobileMenu">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-cyan-600" @click="closeMobileMenu">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-zinc-700 hover:text-cyan-600" @click="closeMobileMenu">FAQ</a>
        <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
          <a v-if="phone" :href="`tel:${phone}`" class="flex items-center gap-2 text-base font-medium text-zinc-900">
            <UIcon name="i-lucide-phone" class="size-5 text-cyan-600" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center w-full py-3 rounded-lg bg-cyan-600 text-white font-medium text-center" @click="closeMobileMenu">
            Contact Us
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-gradient-to-b from-cyan-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-100 text-cyan-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-award" class="size-3.5" />
                <span>{{ businessCategory }} in {{ city }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ businessTitle }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 text-pretty max-w-2xl">
                Providing professional, dedicated dental care and patient-focused treatments in {{ city }}. Your smile is our top priority.
              </p>
              
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-cyan-600 text-white font-medium hover:bg-cyan-700 transition-colors shadow-sm">
                  Book an Appointment
                </a>
                <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl border border-zinc-300 text-zinc-700 font-medium hover:bg-zinc-50 transition-colors">
                  <UIcon name="i-lucide-phone" class="size-4 mr-2 text-cyan-600" />
                  Call {{ phone }}
                </a>
              </div>

              <!-- Highlights Row -->
              <div class="pt-8 border-t border-zinc-200/80 flex flex-wrap items-center gap-6 text-sm text-zinc-600">
                <div v-if="b?.review_rating" class="flex items-center gap-1.5 font-medium text-zinc-900">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span>{{ b.review_rating }} / 5.0</span>
                  <span v-if="b?.review_count" class="text-zinc-500 font-normal">({{ b.review_count }} reviews)</span>
                </div>
                <div v-if="city" class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-cyan-600" />
                  <span>{{ city }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-zinc-200 bg-zinc-100 aspect-4/3 lg:aspect-square flex items-center justify-center">
                <img
                  v-if="b?.thumbnail || (Array.isArray(b?.images) && b.images[0])"
                  :src="b.thumbnail || b.images[0]"
                  :alt="businessTitle"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="p-8 text-center space-y-4">
                  <div class="size-16 rounded-2xl bg-cyan-100 text-cyan-600 mx-auto flex items-center justify-center">
                    <UIcon name="i-lucide-stethoscope" class="size-8" />
                  </div>
                  <h3 class="font-semibold text-zinc-800 text-lg">{{ businessTitle }}</h3>
                  <p class="text-sm text-zinc-500 max-w-xs mx-auto">Committed to clinical excellence and compassionate patient care.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Quick Stats Bar -->
      <section class="border-y border-zinc-100 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-zinc-400 font-medium">Category</p>
              <p class="text-base font-semibold text-zinc-900">{{ businessCategory }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-zinc-400 font-medium">Location</p>
              <p class="text-base font-semibold text-zinc-900">{{ city || 'Available' }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-zinc-400 font-medium">Rating</p>
              <p class="text-base font-semibold text-zinc-900">{{ b?.review_rating ? `${b.review_rating} / 5 Stars` : 'Verified' }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-zinc-400 font-medium">Direct Line</p>
              <p class="text-base font-semibold text-zinc-900">{{ phone || 'Contact Online' }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-cyan-600 font-semibold">About Us</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Dedicated to your oral health and comfortable smile</h3>
            <p class="text-lg text-zinc-600">
              {{ cleanString(b?.description) || `Located in ${city}, ${businessTitle} provides professional dental treatments tailored to each patient's individual needs in a welcoming and clean environment.` }}
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-100 space-y-4">
              <div class="size-12 rounded-xl bg-cyan-600/10 text-cyan-600 flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h4 class="text-lg font-semibold text-zinc-900">Professional Standards</h4>
              <p class="text-sm text-zinc-600 leading-relaxed">
                We adhere to strict hygiene and clinical standards to ensure safe and reliable dental care for all visitors.
              </p>
            </div>
            <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-100 space-y-4">
              <div class="size-12 rounded-xl bg-cyan-600/10 text-cyan-600 flex items-center justify-center">
                <UIcon name="i-lucide-user-check" class="size-6" />
              </div>
              <h4 class="text-lg font-semibold text-zinc-900">Patient-Centric Care</h4>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Reviewers frequently highlight our welcoming environment, professional attention, and considerate approach to treatments.
              </p>
            </div>
            <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-100 space-y-4">
              <div class="size-12 rounded-xl bg-cyan-600/10 text-cyan-600 flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h4 class="text-lg font-semibold text-zinc-900">Convenient Location</h4>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Easily accessible in {{ city }}, serving local residents with dependable dental services and flexible consultation options.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-cyan-600 font-semibold">Our Offerings</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Professional Dental Services</h3>
            <p class="text-lg text-zinc-600">
              Specialized clinical dental services tailored to maintain and restore your dental health.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-10 rounded-lg bg-cyan-50 text-cyan-600 flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-5" />
              </div>
              <h4 class="text-xl font-semibold text-zinc-900">Routine Checkups & Cleaning</h4>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Comprehensive examinations, preventative cleanings, and professional oral health assessments to keep your smile bright and healthy.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-10 rounded-lg bg-cyan-50 text-cyan-600 flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-5" />
              </div>
              <h4 class="text-xl font-semibold text-zinc-900">Restorative Care</h4>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Treatments designed to repair damaged teeth, relieve discomfort, and restore full dental functionality with durable materials.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4">
              <div class="size-10 rounded-lg bg-cyan-50 text-cyan-600 flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-5" />
              </div>
              <h4 class="text-xl font-semibold text-zinc-900">Consultation & Advice</h4>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Expert professional consultations to discuss treatment options, ongoing care plans, and answers to your dental health questions.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section (if images exist) -->
      <section v-if="Array.isArray(b?.images) && b.images.length >= 3" class="py-20 lg:py-28 bg-white border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-cyan-600 font-semibold">Gallery</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Glimpse of Our Clinic</h3>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in b.images.slice(0, 9)" :key="idx" class="rounded-xl overflow-hidden aspect-4/3 bg-zinc-100 border border-zinc-200 shadow-xs">
              <img
                :src="img"
                :alt="`${businessTitle} photo ${idx + 1}`"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-cyan-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">Ready to visit {{ businessTitle }}?</h2>
          <p class="text-cyan-100 text-lg max-w-2xl mx-auto text-pretty">
            Contact us today to schedule your consultation or ask any questions about our dental services in {{ city }}.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-4">
            <a href="#contact" class="px-8 py-3.5 rounded-xl bg-white text-cyan-900 font-medium hover:bg-cyan-50 transition-colors shadow-sm">
              Send an Enquiry
            </a>
            <a v-if="phone" :href="`tel:${phone}`" class="px-8 py-3.5 rounded-xl border border-cyan-700 text-white font-medium hover:bg-cyan-800 transition-colors">
              Call {{ phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section v-if="allReviews.length > 0" id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-cyan-600 font-semibold">Testimonials</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Selected Customer Reviews</h3>
            <p v-if="b?.review_rating" class="text-zinc-600 flex items-center justify-center gap-2">
              <span class="font-semibold text-zinc-900 text-xl">{{ b.review_rating }}</span>
              <span class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </span>
              <span class="text-sm">Based on {{ b?.review_count || allReviews.length }} reviews</span>
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, index) in allReviews" :key="review.review_id || index" class="p-8 rounded-2xl bg-zinc-50 border border-zinc-100 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-zinc-400 font-medium">{{ review.published_at ? new Date(review.published_at).toLocaleDateString() : (review.When || '') }}</span>
                </div>
                <p class="text-zinc-700 text-sm leading-relaxed italic">
                  "{{ review.text_original || review.text_translated || review.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-zinc-200/60">
                <img
                  v-if="review.ProfilePicture"
                  :src="review.ProfilePicture"
                  :alt="review.Name || 'Reviewer'"
                  class="size-10 rounded-full object-cover bg-zinc-200"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="size-10 rounded-full bg-cyan-100 text-cyan-800 font-semibold flex items-center justify-center text-sm">
                  {{ (review.Name || 'A').charAt(0) }}
                </div>
                <div>
                  <p class="text-sm font-semibold text-zinc-900">{{ review.Name || 'Verified Patient' }}</p>
                  <p class="text-xs text-zinc-500">Google Review</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-cyan-600 font-semibold">Schedule</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Opening Hours</h3>
            <p class="text-zinc-600">Plan your visit to {{ businessTitle }}.</p>
          </div>

          <div class="max-w-xl mx-auto bg-white rounded-2xl border border-zinc-200 shadow-xs overflow-hidden">
            <div v-if="b?.open_hours && Object.keys(b.open_hours).length > 0" class="divide-y divide-zinc-100">
              <div
                v-for="(hours, day) in b.open_hours"
                :key="day"
                class="flex items-center justify-between px-6 py-4 text-sm"
                :class="{ 'bg-cyan-50/50 font-semibold text-cyan-900': currentDay === day }"
              >
                <span class="text-zinc-700 flex items-center gap-2">
                  <span v-if="currentDay === day" class="size-2 rounded-full bg-cyan-600"></span>
                  {{ day }}
                </span>
                <span class="text-zinc-900 font-medium">{{ hours }}</span>
              </div>
            </div>
            <div v-else class="p-8 text-center text-zinc-600 space-y-2">
              <p class="font-medium text-zinc-900">Hours not specified</p>
              <p class="text-sm">Please contact us directly at <a v-if="phone" :href="`tel:${phone}`" class="text-cyan-600 underline">{{ phone }}</a> to verify our current operating hours.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="addressFull || hasCoords" id="location" class="py-20 lg:py-28 bg-white border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-cyan-600 font-semibold">Location</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Visit Our Clinic</h3>
            <p v-if="addressFull" class="text-zinc-600 text-lg">{{ addressFull }}</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-100 space-y-6">
                <div class="space-y-2">
                  <h4 class="text-lg font-semibold text-zinc-900">Address Details</h4>
                  <p class="text-sm text-zinc-600 leading-relaxed">{{ addressFull || `${city}, Pakistan` }}</p>
                </div>

                <div v-if="phone" class="space-y-2">
                  <h4 class="text-lg font-semibold text-zinc-900">Phone</h4>
                  <a :href="`tel:${phone}`" class="text-sm text-cyan-600 hover:underline font-medium block">{{ phone }}</a>
                </div>

                <div class="pt-4 border-t border-zinc-200">
                  <a
                    :href="mapExternalUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center justify-center w-full px-4 py-3 rounded-xl bg-cyan-600 text-white font-medium hover:bg-cyan-700 transition-colors shadow-xs"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4 mr-2" />
                    Get Directions on Google Maps
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-zinc-200 shadow-md h-[400px] bg-zinc-100">
                <iframe
                  v-if="hasCoords"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen="false"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center space-y-3">
                  <UIcon name="i-lucide-map-pin" class="size-10 text-cyan-600" />
                  <p class="font-semibold text-zinc-900">Map location available via external link</p>
                  <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="text-sm text-cyan-600 underline font-medium">
                    Open in Google Maps
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-cyan-600 font-semibold">FAQ</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Frequently Asked Questions</h3>
            <p class="text-zinc-600">Quick answers about our dental services and clinic location.</p>
          </div>

          <div class="max-w-3xl mx-auto space-y-4">
            <details class="group bg-white rounded-xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex cursor-pointer items-center justify-between font-semibold text-zinc-900 text-lg">
                <span>How can I book an appointment?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                You can easily contact us directly by phone at {{ phone || 'our listed number' }} or by using the contact form on this page to send an enquiry.
              </p>
            </details>

            <details class="group bg-white rounded-xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex cursor-pointer items-center justify-between font-semibold text-zinc-900 text-lg">
                <span>Where is the clinic located?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We are located at {{ addressFull || `${city}, Pakistan` }}. You can use the map in our location section for detailed directions.
              </p>
            </details>

            <details class="group bg-white rounded-xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex cursor-pointer items-center justify-between font-semibold text-zinc-900 text-lg">
                <span>What dental services do you provide?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We provide professional clinical dental care, including routine examinations, cleanings, restorative treatments, and patient consultations.
              </p>
            </details>

            <details class="group bg-white rounded-xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex cursor-pointer items-center justify-between font-semibold text-zinc-900 text-lg">
                <span>How can I reach out in case of questions?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                Feel free to call us at {{ phone || 'our phone number' }} or submit an enquiry through our contact form. We are always glad to assist you.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-cyan-600 font-semibold">Contact Us</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Get in Touch</h3>
            <p class="text-zinc-600">We are here to answer your questions and assist with your dental care needs.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-100 space-y-6">
                <h4 class="text-xl font-semibold text-zinc-900">Contact Information</h4>
                
                <div v-if="phone" class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-cyan-100 text-cyan-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-400 font-medium">Phone</p>
                    <a :href="`tel:${phone}`" class="text-zinc-900 font-medium hover:text-cyan-600">{{ phone }}</a>
                  </div>
                </div>

                <div v-if="addressFull" class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-cyan-100 text-cyan-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-400 font-medium">Address</p>
                    <p class="text-zinc-900 font-medium leading-relaxed">{{ addressFull }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-cyan-100 text-cyan-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-400 font-medium">Status</p>
                    <p class="text-zinc-900 font-medium">Professional Dental Clinic</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-zinc-50 p-8 sm:p-10 rounded-2xl border border-zinc-100 shadow-xs">
                <form class="space-y-6" @submit.prevent="handleSubmit">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-medium text-zinc-900">Your Name <span class="text-red-500">*</span></label>
                      <input
                        id="name"
                        v-model="form.name"
                        type="text"
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 placeholder:text-zinc-400 focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-transparent text-sm"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-medium text-zinc-900">Email Address <span class="text-red-500">*</span></label>
                      <input
                        id="email"
                        v-model="form.email"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 placeholder:text-zinc-400 focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-transparent text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone-input" class="block text-sm font-medium text-zinc-900">Phone Number (Optional)</label>
                    <input
                      id="phone-input"
                      v-model="form.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 1234567"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 placeholder:text-zinc-400 focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-transparent text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-medium text-zinc-900">Message <span class="text-red-500">*</span></label>
                    <textarea
                      id="message"
                      v-model="form.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Please let us know how we can help you..."
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 placeholder:text-zinc-400 focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-transparent text-sm"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm" aria-live="polite">
                    {{ formError }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm space-y-1" aria-live="polite">
                    <p class="font-semibold">Your email app should have opened with your message ready.</p>
                    <p class="text-xs">If it did not open automatically, please contact us directly at <span class="font-medium">info@dentalclinic.example</span> or call <span class="font-medium">{{ phone }}</span>.</p>
                  </div>

                  <div class="space-y-3">
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full py-3.5 px-6 rounded-xl bg-cyan-600 text-white font-medium hover:bg-cyan-700 transition-colors shadow-sm disabled:opacity-50 cursor-pointer"
                    >
                      Send Message via Email App
                    </button>
                    <p class="text-xs text-zinc-500 text-center">
                      This form opens your email app with your message ready to send.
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
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-12 mb-12">
          <div class="space-y-4">
            <h3 class="text-white font-semibold text-lg flex items-center gap-2">
              <span class="size-6 rounded-md bg-cyan-600 text-white flex items-center justify-center text-xs font-bold">
                {{ businessTitle.charAt(0) }}
              </span>
              <span>{{ businessTitle }}</span>
            </h3>
            <p class="text-sm text-zinc-400 leading-relaxed max-w-sm">
              Professional dental care and patient-focused treatments in {{ city }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="phone">Phone: <a :href="`tel:${phone}`" class="text-white hover:underline">{{ phone }}</a></li>
              <li v-if="addressFull">Address: {{ addressFull }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-4">
            <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="hover:text-zinc-400">Google Maps Profile</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a
        v-if="phone"
        :href="`tel:${phone}`"
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-cyan-600 text-white font-medium text-sm shadow-sm"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a
        href="#contact"
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl border border-zinc-300 text-zinc-900 font-medium text-sm bg-white"
      >
        <UIcon name="i-lucide-mail" class="size-4 text-cyan-600" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
