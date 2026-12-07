<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (rawData.value && typeof rawData.value === 'object' ? rawData.value : {}))

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Ayesha Dental & Medical Care')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental & Medical Clinic')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 333 7710269')
const businessRating = computed(() => safeNumber(b.value?.review_rating) || 4.9)
const businessReviewCount = computed(() => safeNumber(b.value?.review_count) || 31)

const addressObj = computed(() => (b.value?.complete_address && typeof b.value?.complete_address === 'object' ? b.value.complete_address : {}))
const city = computed(() => cleanString(addressObj.value.city) || 'Karachi')
const street = computed(() => cleanString(addressObj.value.street) || 'Malir Cantonment')
const fullAddress = computed(() => cleanString(b.value?.address) || 'Checkpost 6, Malir Link to Super Hwy, Karachi, Pakistan')

const lat = computed(() => safeNumber(b.value?.latitude) || 24.9272578)
const lng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude) || 67.1782489)
const mapEmbedUrl = computed(() => `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=15&output=embed`)
const mapExternalUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`)

const thumbnailImg = computed(() => cleanString(b.value?.thumbnail) || 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=1200&q=80')
const imagesList = computed(() => {
  const arr = safeArray<string>(b.value?.images).map(cleanString).filter(Boolean)
  if (arr.length > 0) return arr
  return [thumbnailImg.value]
})

const reviewsList = computed(() => {
  const revs = safeArray<any>(b.value?.user_reviews)
  return revs.filter(r => r && typeof r === 'object' && cleanString(r.Description || r.text_original))
})

const openHoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (oh && typeof oh === 'object') return oh as Record<string, string[]>
  return {
    Monday: ['2–10:30 PM'],
    Tuesday: ['2–10:30 PM'],
    Wednesday: ['2–10:30 PM'],
    Thursday: ['2–10:30 PM'],
    Friday: ['4–10:30 PM'],
    Saturday: ['2–10:30 PM'],
    Sunday: ['4–10:30 PM']
  }
})

const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const todayDayName = ref('')

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = days[new Date().getDay()]
  }
})

const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsiteHoneypot = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

const businessEmail = computed(() => {
  const emails = safeArray<string>(b.value?.emails)
  if (emails.length > 0) return cleanString(emails[0])
  return 'info@ayeshadental.example'
})

function submitContactForm(e: Event) {
  e.preventDefault()
  if (formWebsiteHoneypot.value.trim() !== '') {
    formStatus.value = 'success'
    formFeedback.value = 'Your message has been received successfully.'
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const phone = formPhone.value.trim()
  const message = formMessage.value.trim()

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formFeedback.value = 'Please provide a valid name (up to 100 characters).'
    return
  }
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formFeedback.value = 'Please provide a valid email address.'
    return
  }
  if (message.length === 0 || message.length > 2000) {
    formStatus.value = 'error'
    formFeedback.value = 'Please provide a message up to 2000 characters.'
    return
  }

  formStatus.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )
  const mailtoLink = `mailto:${businessEmail.value}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
    formFeedback.value = `Your email application should have opened. If it did not, please contact us directly at ${businessEmail.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedback.value = `Unable to launch email application. Please contact us directly at ${businessEmail.value}.`
  }
}

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${city.value}`,
  description: `Professional and compassionate dental & medical care in ${city.value}. Led by experienced doctors offering crown procedures, extractions, scaling, and general health support.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value}`,
  ogDescription: `Professional and compassionate dental & medical care in ${city.value}. Highly rated by patients for expert care and modern facilities.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value}`,
  twitterDescription: `Professional and compassionate dental & medical care in ${city.value}.`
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
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-500 selection:text-white" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-700 shadow-md">
      Skip to content
    </a>

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-xl border border-teal-200 shadow-xs">
            A
          </div>
          <div>
            <span class="block font-bold text-lg text-slate-900 tracking-tight leading-snug">{{ businessTitle }}</span>
            <span class="block text-xs font-medium text-slate-500 uppercase tracking-wider">{{ businessCategory }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-teal-600 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-600 transition-colors">Services</a>
          <a href="#gallery" class="hover:text-teal-600 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-teal-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-teal-600 transition-colors">Hours</a>
          <a href="#location" class="hover:text-teal-600 transition-colors">Location</a>
          <a href="#faq" class="hover:text-teal-600 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-700 hover:text-teal-600 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-teal-600" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:ring-offset-2">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          type="button" 
          @click="toggleMobileMenu" 
          class="md:hidden p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-slate-200 bg-white px-6 py-6 space-y-4 shadow-xl">
        <nav class="flex flex-col space-y-3 text-base font-medium text-slate-700">
          <a href="#about" @click="closeMobileMenu" class="hover:text-teal-600 py-1.5 border-b border-slate-100">About</a>
          <a href="#services" @click="closeMobileMenu" class="hover:text-teal-600 py-1.5 border-b border-slate-100">Services</a>
          <a href="#gallery" @click="closeMobileMenu" class="hover:text-teal-600 py-1.5 border-b border-slate-100">Gallery</a>
          <a href="#reviews" @click="closeMobileMenu" class="hover:text-teal-600 py-1.5 border-b border-slate-100">Reviews</a>
          <a href="#hours" @click="closeMobileMenu" class="hover:text-teal-600 py-1.5 border-b border-slate-100">Hours</a>
          <a href="#location" @click="closeMobileMenu" class="hover:text-teal-600 py-1.5 border-b border-slate-100">Location</a>
          <a href="#faq" @click="closeMobileMenu" class="hover:text-teal-600 py-1.5 border-b border-slate-100">FAQ</a>
          <a href="#contact" @click="closeMobileMenu" class="hover:text-teal-600 py-1.5">Contact Us</a>
        </nav>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
          <a :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-100 text-slate-800 font-medium">
            <UIcon name="i-lucide-phone" class="size-4 text-teal-600" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" @click="closeMobileMenu" class="flex items-center justify-center py-3 rounded-xl bg-(--brand) text-white font-medium shadow-sm">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-linear-to-b from-teal-50/50 via-white to-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-teal-100/80 text-teal-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4 text-teal-600" />
                <span>Verified Excellence in Care</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.15]">
                Professional Dental & Medical Care in <span class="text-teal-600">{{ city }}</span>
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 text-balance max-w-2xl leading-relaxed">
                Experience compassionate, top-quality dental treatments and healthcare services in a spotless, modern environment. Trusted by patients for meticulous care and expert procedures.
              </p>

              <!-- Rating badge pill -->
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <div class="flex items-center gap-2 px-4 py-2 rounded-2xl bg-white border border-slate-200 shadow-xs">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="font-bold text-slate-900">{{ businessRating }}</span>
                  <span class="text-slate-500 text-sm">({{ businessReviewCount }} verified reviews)</span>
                </div>
                <div class="flex items-center gap-2 text-slate-600 text-sm font-medium">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-teal-600" />
                  <span>{{ street }}, {{ city }}</span>
                </div>
              </div>

              <!-- CTA group -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:ring-offset-2">
                  <span>Book Appointment Now</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4 ml-2" />
                </a>
                <a :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-white hover:bg-slate-50 text-slate-800 font-semibold border border-slate-300 shadow-xs transition-all">
                  <UIcon name="i-lucide-phone-call" class="size-4 mr-2 text-teal-600" />
                  <span>Call {{ businessPhone }}</span>
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-teal-200/50 rounded-3xl blur-2xl -z-10"></div>
                <div class="rounded-3xl overflow-hidden border border-slate-200 shadow-2xl bg-white aspect-4/3">
                  <img 
                    :src="thumbnailImg" 
                    :alt="businessTitle"
                    fetchpriority="high"
                    loading="eager"
                    class="w-full h-full object-cover transform hover:scale-105 transition-transform duration-700"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                </div>
                <!-- Floating Trust Badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl border border-slate-100 shadow-xl hidden sm:flex items-center gap-3">
                  <div class="size-12 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center font-bold">
                    <UIcon name="i-lucide-award" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 font-semibold uppercase">Patient Satisfaction</p>
                    <p class="text-base font-bold text-slate-900">4.9 / 5.0 Star Rating</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-b border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-slate-100 [&:nth-child(even)]:border-l">
            <div class="px-4">
              <div class="size-10 mx-auto mb-2 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-5" />
              </div>
              <p class="text-sm font-semibold text-slate-900">Specialized Care</p>
              <p class="text-xs text-slate-500 mt-0.5">Dental & General Practice</p>
            </div>
            <div class="px-4">
              <div class="size-10 mx-auto mb-2 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <p class="text-sm font-semibold text-slate-900">Open 7 Days</p>
              <p class="text-xs text-slate-500 mt-0.5">Evening Hours Available</p>
            </div>
            <div class="px-4">
              <div class="size-10 mx-auto mb-2 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center">
                <UIcon name="i-lucide-accessibility" class="size-5" />
              </div>
              <p class="text-sm font-semibold text-slate-900">Accessible Facility</p>
              <p class="text-xs text-slate-500 mt-0.5">Wheelchair Accessible</p>
            </div>
            <div class="px-4">
              <div class="size-10 mx-auto mb-2 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center">
                <UIcon name="i-lucide-users" class="size-5" />
              </div>
              <p class="text-sm font-semibold text-slate-900">Experienced Team</p>
              <p class="text-xs text-slate-500 mt-0.5">Skilled Medical Doctors</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-teal-600 font-semibold text-sm tracking-wider uppercase">About Our Clinic</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight leading-snug">
                Dedicated to Your Family’s Health and Radiant Smiles
              </h2>
              <p class="text-slate-600 leading-relaxed text-base sm:text-lg">
                Located conveniently in {{ street }}, {{ city }}, <strong class="text-slate-800">{{ businessTitle }}</strong> provides professional medical and dental services tailored to your individual needs. Our clinic is equipped with advanced equipment and maintained to the highest standards of hygiene and cleanliness.
              </p>
              <p class="text-slate-600 leading-relaxed text-base">
                Patients consistently highlight our calm environment, gentle procedures, and thorough explanations provided by our experienced practitioners. Whether you require routine scaling, complex dental crowns, or tooth extractions, our team ensures a stress-free and comfortable experience from start to finish.
              </p>
              <div class="pt-2 flex items-center gap-6">
                <div>
                  <span class="block text-3xl font-extrabold text-teal-600">31+</span>
                  <span class="text-xs font-medium text-slate-500 uppercase">Verified Reviews</span>
                </div>
                <div class="h-10 w-px bg-slate-200"></div>
                <div>
                  <span class="block text-3xl font-extrabold text-teal-600">4.9</span>
                  <span class="text-xs font-medium text-slate-500 uppercase">Average Rating</span>
                </div>
                <div class="h-10 w-px bg-slate-200"></div>
                <div>
                  <span class="block text-3xl font-extrabold text-teal-600">7 Days</span>
                  <span class="text-xs font-medium text-slate-500 uppercase">Weekly Service</span>
                </div>
              </div>
            </div>
            
            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="rounded-2xl overflow-hidden shadow-md aspect-square bg-slate-100">
                    <img :src="thumbnailImg" alt="Clinic interior" class="w-full h-full object-cover" loading="lazy" @error="($event.target as HTMLElement).style.display = 'none'" />
                  </div>
                  <div class="p-6 rounded-2xl bg-teal-50 border border-teal-100 flex flex-col justify-center">
                    <UIcon name="i-lucide-check-circle-2" class="size-8 text-teal-600 mb-2" />
                    <h3 class="font-bold text-slate-900">Clean & Hygienic</h3>
                    <p class="text-xs text-slate-600 mt-1">Strict sterilization protocols for your safety.</p>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="p-6 rounded-2xl bg-slate-900 text-white flex flex-col justify-center shadow-lg">
                    <UIcon name="i-lucide-heart-handshake" class="size-8 text-teal-400 mb-2" />
                    <h3 class="font-bold text-white">Patient First</h3>
                    <p class="text-xs text-slate-300 mt-1">Gentle care designed to reduce anxiety.</p>
                  </div>
                  <div class="rounded-2xl overflow-hidden shadow-md aspect-square bg-slate-100">
                    <img :src="imagesList[0] || thumbnailImg" alt="Medical care" class="w-full h-full object-cover" loading="lazy" @error="($event.target as HTMLElement).style.display = 'none'" />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-slate-50 border-t border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <span class="text-teal-600 font-semibold text-sm tracking-wider uppercase">Our Professional Care</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Comprehensive Treatments Offered</h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Provided with advanced equipment and professional expertise in a comfortable environment.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-teal-50 text-teal-600 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Tooth Crowns & Restorations</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Durable, natural-looking tooth crowns and restorative procedures performed smoothly to protect and restore your bite.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-teal-700 bg-teal-50 px-2.5 py-1 rounded-full">Dental Clinic</span>
                <a href="#contact" class="text-sm font-semibold text-slate-900 hover:text-teal-600 flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-chevron-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-teal-50 text-teal-600 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Tooth Extractions</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Safe and gentle extractions performed with calm explanation and minimal discomfort, ensuring a stress-free experience.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-teal-700 bg-teal-50 px-2.5 py-1 rounded-full">Dental Clinic</span>
                <a href="#contact" class="text-sm font-semibold text-slate-900 hover:text-teal-600 flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-chevron-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-teal-50 text-teal-600 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Dental Scaling & Cleaning</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Professional scaling and hygiene cleaning using advanced equipment to maintain optimal oral health and bright smiles.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-teal-700 bg-teal-50 px-2.5 py-1 rounded-full">Dental Clinic</span>
                <a href="#contact" class="text-sm font-semibold text-slate-900 hover:text-teal-600 flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-chevron-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section (if images exist) -->
      <section v-if="imagesList.length > 0" id="gallery" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <span class="text-teal-600 font-semibold text-sm tracking-wider uppercase">Clinic Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Our Facility & Environment</h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Take a visual tour of our clean, well-maintained medical and dental care environment.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in imagesList.slice(0, 6)" :key="idx" class="rounded-3xl overflow-hidden border border-slate-200 shadow-xs aspect-4/3 bg-slate-100 group">
              <img 
                :src="img" 
                :alt="`${businessTitle} photo ${idx + 1}`"
                loading="lazy"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Highlights -->
      <section class="py-20 lg:py-28 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <span class="text-teal-400 font-semibold text-sm tracking-wider uppercase">Why Patients Choose Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Committed to Quality & Comfort</h2>
            <p class="text-slate-300 text-base sm:text-lg">
              Here is what sets our clinic apart, according to our valued patients.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-slate-800/80 p-8 rounded-3xl border border-slate-700">
              <div class="size-12 rounded-2xl bg-teal-500/10 text-teal-400 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-user-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">Skilled & Caring Doctors</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Patients frequently mention the professionalism and gentle demeanor of Dr. Qasim and Dr. Omer, who take time to explain every procedure clearly.
              </p>
            </div>

            <div class="bg-slate-800/80 p-8 rounded-3xl border border-slate-700">
              <div class="size-12 rounded-2xl bg-teal-500/10 text-teal-400 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-sparkle" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">Clean & Hygienic Environment</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Our clinic is meticulously maintained, ensuring a neat, spotless, and stress-free atmosphere for every patient visit.
              </p>
            </div>

            <div class="bg-slate-800/80 p-8 rounded-3xl border border-slate-700">
              <div class="size-12 rounded-2xl bg-teal-500/10 text-teal-400 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">Convenient Evening Hours</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                We operate 7 days a week with convenient afternoon and evening hours to fit easily into your busy schedule.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-teal-600 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Ready for Quality Dental & Medical Care?</h2>
          <p class="text-teal-100 max-w-xl mx-auto text-base sm:text-lg">
            Contact us today to book your appointment or speak with our friendly staff.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a href="#contact" class="px-8 py-3.5 rounded-xl bg-white text-teal-900 font-bold shadow-lg hover:bg-slate-100 transition-colors">
              Book Appointment
            </a>
            <a :href="`tel:${businessPhone}`" class="px-8 py-3.5 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-semibold border border-teal-500 transition-colors">
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <span class="text-teal-600 font-semibold text-sm tracking-wider uppercase">Patient Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Selected Reviews</h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
              </div>
              <span class="font-bold text-slate-900 text-lg">{{ businessRating }}</span>
              <span class="text-slate-500">out of 5.0 ({{ businessReviewCount }} total reviews)</span>
            </div>
          </div>

          <div v-if="reviewsList.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in reviewsList.slice(0, 6)" :key="rev.review_id || idx" class="bg-slate-50 p-8 rounded-3xl border border-slate-200 flex flex-col justify-between shadow-xs">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="rev.ProfilePicture" 
                      :src="rev.ProfilePicture" 
                      :alt="rev.Name || 'Reviewer'" 
                      class="size-12 rounded-full object-cover border border-slate-200"
                      loading="lazy"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="size-12 rounded-full bg-teal-100 text-teal-700 font-bold flex items-center justify-center">
                      {{ (rev.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-base">{{ rev.Name || 'Patient' }}</h3>
                      <p class="text-xs text-slate-500">{{ rev.When || 'Verified patient' }}</p>
                    </div>
                  </div>
                </div>

                <div class="flex text-amber-400">
                  <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>

                <p class="text-slate-700 text-sm leading-relaxed line-clamp-6">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>

              <div v-if="rev.reply_text_original" class="mt-6 pt-4 border-t border-slate-200 text-xs text-slate-600 bg-white p-3 rounded-xl border border-slate-100">
                <span class="font-semibold text-teal-700 block mb-0.5">Response from owner:</span>
                "{{ rev.reply_text_original }}"
              </div>
            </div>
          </div>
          <div v-else class="text-center text-slate-500">
            <p>Reviews are currently being loaded or unavailable.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-slate-50 border-t border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-teal-600 font-semibold text-sm tracking-wider uppercase">Availability</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Opening Hours</h2>
              <p class="text-slate-600 text-base">
                We are open 7 days a week to accommodate your healthcare needs. Visit us during our operational hours or call to confirm availability.
              </p>
              <div class="p-6 rounded-2xl bg-white border border-slate-200 shadow-xs space-y-4">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 font-semibold uppercase">Emergency Contact</p>
                    <a :href="`tel:${businessPhone}`" class="text-base font-bold text-slate-900 hover:text-teal-600">{{ businessPhone }}</a>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl border border-slate-200 shadow-sm overflow-hidden">
                <div class="p-6 bg-slate-900 text-white font-bold text-lg flex items-center justify-between">
                  <span>Weekly Schedule</span>
                  <span class="text-xs px-3 py-1 rounded-full bg-teal-500/20 text-teal-300">Timezone: {{ b.timezone || 'Asia/Karachi' }}</span>
                </div>
                <div class="divide-y divide-slate-100">
                  <div v-for="day in daysOfWeek" :key="day" class="px-6 py-4 flex items-center justify-between text-sm" :class="{ 'bg-teal-50/50 font-semibold': todayDayName === day }">
                    <span class="text-slate-800 flex items-center gap-2">
                      {{ day }}
                      <span v-if="todayDayName === day" class="text-xs px-2 py-0.5 rounded-md bg-teal-600 text-white">Today</span>
                    </span>
                    <span class="text-slate-600">
                      {{ (openHoursMap[day] && openHoursMap[day].length > 0) ? openHoursMap[day].join(', ') : 'Closed' }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <span class="text-teal-600 font-semibold text-sm tracking-wider uppercase">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Our Location</h2>
            <p class="text-slate-600 text-base sm:text-lg">
              {{ fullAddress }}
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-4 space-y-6">
              <div class="bg-slate-50 p-8 rounded-3xl border border-slate-200 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Address</h3>
                    <p class="text-sm text-slate-600 mt-1 leading-relaxed">{{ fullAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Phone</h3>
                    <a :href="`tel:${businessPhone}`" class="text-sm text-teal-600 font-semibold hover:underline mt-1 block">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="pt-4 border-t border-slate-200">
                  <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-sm transition-colors">
                    <UIcon name="i-lucide-navigation" class="size-4" />
                    <span>Get Directions on Google Maps</span>
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-8">
              <div class="rounded-3xl overflow-hidden border border-slate-200 shadow-md h-[400px] bg-slate-100">
                <iframe 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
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
      <section id="faq" class="py-20 lg:py-28 bg-slate-50 border-t border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <span class="text-teal-600 font-semibold text-sm tracking-wider uppercase">Got Questions?</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Frequently Asked Questions</h2>
            <p class="text-slate-600 text-base">
              Find answers to common questions about our clinic, services, and visits.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-lg">
                <span>What treatments does the clinic offer?</span>
                <span class="size-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-600 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-base leading-relaxed">
                We specialize in comprehensive dental and medical care, including tooth crowns, tooth extractions, scaling and cleaning, and professional consultations led by experienced doctors such as Dr. Qasim and Dr. Omer.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-lg">
                <span>What are your opening hours?</span>
                <span class="size-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-600 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-base leading-relaxed">
                We are open 7 days a week. Monday through Thursday and Saturday we open from 2 PM to 10:30 PM, and Friday and Sunday from 4 PM to 10:30 PM.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-lg">
                <span>Where is the clinic located?</span>
                <span class="size-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-600 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-base leading-relaxed">
                Our clinic is located at {{ fullAddress }}. We feature wheelchair-accessible seating and a clean, comfortable environment.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-lg">
                <span>How can I book an appointment?</span>
                <span class="size-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-600 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-base leading-relaxed">
                You can easily book an appointment by calling us directly at {{ businessPhone }} or by filling out the contact form on this page to send us a direct message.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-16">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-teal-600 font-semibold text-sm tracking-wider uppercase">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Contact Our Clinic</h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Have questions or want to schedule an appointment? Reach out to us via phone or use the form to send an enquiry.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-center gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-200">
                  <div class="size-12 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 font-semibold uppercase">Call Us</p>
                    <a :href="`tel:${businessPhone}`" class="font-bold text-slate-900 hover:text-teal-600">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-200">
                  <div class="size-12 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 font-semibold uppercase">Location</p>
                    <p class="font-bold text-slate-900 text-sm">{{ fullAddress }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-200 shadow-sm">
                <h3 class="text-2xl font-bold text-slate-900 mb-2">Send Us a Message</h3>
                <p class="text-slate-600 text-sm mb-8">
                  Fill out the form below and your email app will open ready to send your enquiry.
                </p>

                <form @submit="submitContactForm" class="space-y-6" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input type="text" id="website-hp" v-model="formWebsiteHoneypot" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-slate-700">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="formName" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-sm"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-slate-700">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="formEmail" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="formPhone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 333 1234567"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-slate-700">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="formMessage" 
                      required 
                      rows="4"
                      maxlength="2000"
                      placeholder="Please let us know how we can help you..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-sm resize-y"
                    ></textarea>
                  </div>

                  <div v-if="formFeedback" class="p-4 rounded-xl text-sm" :class="formStatus === 'error' ? 'bg-red-50 text-red-700 border border-red-200' : 'bg-teal-50 text-teal-800 border border-teal-200'" aria-live="polite">
                    {{ formFeedback }}
                  </div>

                  <div>
                    <button 
                      type="submit" 
                      class="w-full py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-base shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:ring-offset-2 flex items-center justify-center gap-2"
                    >
                      <span>Send Message</span>
                      <UIcon name="i-lucide-send" class="size-4" />
                    </button>
                    <p class="text-xs text-slate-500 text-center mt-3">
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
    <footer class="bg-slate-900 text-white pt-16 pb-24 lg:pb-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 pb-12 border-b border-slate-800">
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold text-xl">
                A
              </div>
              <span class="font-bold text-lg text-white tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-slate-400 text-sm leading-relaxed">
              Professional dental and medical care in {{ city }}. Dedicated to patient comfort, hygiene, and clinical excellence.
            </p>
          </div>

          <div>
            <h3 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Quick Links</h3>
            <ul class="space-y-2 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
            </ul>
          </div>

          <div>
            <h3 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Contact Info</h3>
            <ul class="space-y-3 text-sm text-slate-400">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-teal-400 shrink-0 mt-1" />
                <span>{{ fullAddress }}</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-teal-400 shrink-0" />
                <a :href="`tel:${businessPhone}`" class="hover:text-white">{{ businessPhone }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Hours</h3>
            <p class="text-sm text-slate-400 leading-relaxed">
              Open 7 days a week.<br/>
              Mon–Thu & Sat: 2:00 PM – 10:30 PM<br/>
              Fri & Sun: 4:00 PM – 10:30 PM
            </p>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Professional {{ businessCategory }} in {{ city }}.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-2xl">
      <a :href="`tel:${businessPhone}`" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-100 text-slate-900 font-semibold text-sm border border-slate-200">
        <UIcon name="i-lucide-phone" class="size-4 text-teal-600" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-sm">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
