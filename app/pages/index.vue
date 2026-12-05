<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  defineLocalBusiness, 
  defineWebPage, 
  defineWebSite, 
  useSchemaOrg,
  useSeoMeta,
  useHead,
  useFetch,
  definePageMeta,
  defineOgImage
} from '#imports'

// 1. Mandatory Nuxt Page Meta
definePageMeta({
  colorMode: 'light'
})

// 2. Data Fetching
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// 3. Fallback Data (embedded from prompt for initial render/safety)
const embeddedData = {
  "title": "Infinity Salon",
  "category": "Beauty salon",
  "address": "First Floor, Infinity Salon, Super Market, 6-C, Block F6c F 6 Markaz F-6, Islamabad, 44000, Pakistan",
  "phone": "+92 332 5599944",
  "review_rating": 4.8,
  "review_count": 619,
  "timezone": "Asia/Karachi",
  "latitude": 33.730099599999996,
  "longitude": 73.0768921,
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLdwx7WiKKZP2UDNhHcbhZSuj4UZbaFyQq8YJPf_3D8WcXH85eg7Fw-BYkTFe0tUaXb1i7Rkc66JoruGYsCevJRCUEZCiJzdeKeF1YcmkkcCUYfL1UCgCtavp6L0i8DEVHmwuRwKO2cAIEEC=w408-h544-k-no"
}

const b = computed(() => liveData.value || embeddedData)

// 4. Utility Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// 5. Computed Properties for logic
const businessTitle = computed(() => cleanString(b.value?.title) || 'Infinity Salon')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Beauty Salon')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const phoneRaw = computed(() => cleanString(b.value?.phone))
const phoneDisplay = computed(() => phoneRaw.value || 'Contact Us')

// 6. SEO & Meta
useSeoMeta({
  title: `${businessTitle.value} | Luxury ${businessCategory.value} in ${city.value}`,
  description: `Experience premium beauty services at ${businessTitle.value} in Islamabad. Rated ${b.value?.review_rating} stars with over ${b.value?.review_count} reviews. Specializing in hair, nails, and skin care.`,
  ogTitle: `${businessTitle.value} - Premier ${businessCategory.value}`,
  ogDescription: `Visit Islamabad's top-rated beauty salon for expert haircuts, professional coloring, and luxury nail art.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// 7. Mandatory OG Image Declarations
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

// 8. Structured Data
useSchemaOrg([
  defineWebSite({ name: businessTitle.value }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: businessTitle.value,
    image: b.value?.thumbnail,
    teleRel: phoneRaw.value,
    address: {
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: city.value,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK',
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude,
    },
    aggregateRating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count,
    }
  })
])

// 9. Component State
const isMobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactFormStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const date = new Date()
  const options: Intl.DateTimeFormatOptions = { weekday: 'long', timeZone: b.value?.timezone || 'Asia/Karachi' }
  todayDay.value = new Intl.DateTimeFormat('en-US', options).format(date)
})

// 10. Form Actions
const handleContactSubmit = () => {
  if (contactForm.value.website) {
    contactFormStatus.value = 'success'
    return
  }

  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) {
    return
  }

  contactFormStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone}\n\n` +
    `Message:\n${contactForm.value.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'infinitysalonpk@gmail.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    contactFormStatus.value = 'success'
  }, 500)
}

// 11. Data Processing for UI
const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  safeArray<any>(b.value?.user_reviews).forEach(rev => {
    safeArray<string>(rev.Images).forEach(img => {
      if (img && !imgs.includes(img)) imgs.push(img)
    })
  })
  return imgs.slice(0, 9)
})

const services = [
  { 
    name: 'Hair Styling & Cuts', 
    desc: 'Expert layered cuts and styling for all hair types, including curly hair specialists.',
    icon: 'i-lucide-scissors'
  },
  { 
    name: 'Protein Treatments', 
    desc: 'Professional hair restoration and protein treatments for silky, healthy locks.',
    icon: 'i-lucide-sparkles'
  },
  { 
    name: 'Nail Artistry', 
    desc: 'Premium acrylic sets, gel nails, and custom nail art by talented technicians.',
    icon: 'i-lucide-palette'
  },
  { 
    name: 'Hair Coloring', 
    desc: 'From subtle highlights to complete transformations using high-quality dyes.',
    icon: 'i-lucide-droplets'
  },
  { 
    name: 'Luxury Pedicures', 
    desc: 'Relaxing and thorough foot care sessions in a beautiful, calm environment.',
    icon: 'i-lucide-footprints'
  }
]

const reviews = computed(() => {
  return safeArray<any>(b.value?.user_reviews)
    .filter(r => cleanString(r.Description || r.text_original))
    .slice(0, 6)
})

const hours = computed(() => {
  const h = b.value?.open_hours
  if (!h) return []
  return ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'].map(day => ({
    day,
    time: Array.isArray(h[day]) ? h[day][0] : 'Closed',
    isToday: todayDay.value === day
  }))
})
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    style="
      --brand: #9F7E69;
      --brand-dark: #7D6151;
      --brand-soft: #F9F5F2;
      --brand-ink: #4A3728;
    "
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-md rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <div class="flex-shrink-0 flex items-center">
            <span class="text-xl md:text-2xl font-bold tracking-tight text-(--brand-ink) font-serif italic">
              Infinity Salon
            </span>
          </div>
          
          <!-- Desktop Nav -->
          <nav class="hidden md:flex space-x-8 items-center">
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
            <a href="#gallery" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Gallery</a>
            <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
            <a href="#contact" class="inline-flex items-center px-5 py-2.5 rounded-full bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark) transition-all shadow-sm">
              Book Appointment
            </a>
          </nav>

          <!-- Mobile Menu Button -->
          <div class="md:hidden">
            <button 
              @click="isMobileMenuOpen = !isMobileMenuOpen"
              class="p-2 rounded-md text-slate-600 hover:text-(--brand-ink) focus:outline-hidden"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 absolute w-full left-0 shadow-xl">
          <div class="px-4 pt-2 pb-6 space-y-2">
            <a @click="isMobileMenuOpen = false" href="#services" class="block px-3 py-4 text-base font-medium text-slate-700 border-b border-slate-50">Services</a>
            <a @click="isMobileMenuOpen = false" href="#about" class="block px-3 py-4 text-base font-medium text-slate-700 border-b border-slate-50">About</a>
            <a @click="isMobileMenuOpen = false" href="#gallery" class="block px-3 py-4 text-base font-medium text-slate-700 border-b border-slate-50">Gallery</a>
            <a @click="isMobileMenuOpen = false" href="#reviews" class="block px-3 py-4 text-base font-medium text-slate-700 border-b border-slate-50">Reviews</a>
            <a @click="isMobileMenuOpen = false" href="#contact" class="block px-3 py-4 text-base font-bold text-(--brand-ink)">Contact Us</a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
          <div class="max-w-xl">
            <div class="inline-flex items-center space-x-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mb-6">
              <UIcon name="i-lucide-star" class="size-3 fill-current" />
              <span>Top Rated in Islamabad</span>
            </div>
            <h1 class="text-4xl md:text-6xl font-serif font-bold text-slate-900 leading-[1.1] mb-6 text-balance">
              Expert Care for Your <span class="text-(--brand-ink) italic">Signature Look</span>
            </h1>
            <p class="text-lg md:text-xl text-slate-600 mb-10 text-pretty leading-relaxed">
              Welcome to {{ businessTitle }}, Islamabad's premier destination for professional hair styling, nail artistry, and luxury beauty treatments. Located in the heart of F-6 Markaz.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <a href="#contact" class="inline-flex justify-center items-center px-8 py-4 rounded-full bg-(--brand) text-white font-bold hover:bg-(--brand-dark) transition-all shadow-lg hover:shadow-xl hover:-translate-y-0.5 active:translate-y-0">
                Book Appointment
              </a>
              <a :href="`tel:${phoneRaw}`" class="inline-flex justify-center items-center px-8 py-4 rounded-full border-2 border-slate-200 text-slate-700 font-bold hover:bg-slate-50 transition-all">
                Call {{ phoneDisplay }}
              </a>
            </div>
            
            <div class="mt-12 flex items-center space-x-4">
              <div class="flex -space-x-2">
                <template v-for="i in 3" :key="i">
                  <div class="size-10 rounded-full border-2 border-white bg-slate-200 flex items-center justify-center overflow-hidden">
                    <img :src="reviews[i-1]?.ProfilePicture" class="size-full object-cover" alt="" v-if="reviews[i-1]?.ProfilePicture" />
                    <span v-else class="text-xs font-bold text-slate-400">IS</span>
                  </div>
                </template>
              </div>
              <div class="text-sm">
                <div class="flex items-center text-amber-500 font-bold">
                  <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="size-4 fill-current" />
                  <span class="ml-2 text-slate-900">{{ b.review_rating }} / 5.0</span>
                </div>
                <p class="text-slate-500">From over {{ b.review_count }} happy clients</p>
              </div>
            </div>
          </div>
          
          <div class="relative group">
            <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -rotate-2 group-hover:rotate-0 transition-transform duration-500"></div>
            <div class="relative aspect-4/5 rounded-2xl overflow-hidden shadow-2xl bg-slate-100 border border-slate-100">
              <img 
                v-if="b.thumbnail"
                :src="b.thumbnail" 
                :alt="businessTitle" 
                class="size-full object-cover"
                loading="eager"
                fetchpriority="high"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div v-else class="size-full flex items-center justify-center bg-slate-200">
                <UIcon name="i-lucide-image" class="size-16 text-slate-300" />
              </div>
            </div>
            <!-- Decorative badge -->
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-50 hidden sm:block">
              <div class="text-3xl font-serif font-bold text-(--brand-ink)">44000</div>
              <div class="text-xs text-slate-500 uppercase tracking-widest font-bold">Islamabad, PK</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Grid -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-serif font-bold mb-6 text-slate-900">Tailored Beauty Services</h2>
            <p class="text-slate-600 text-lg">Our talented team brings years of expertise in high-end styling and specialized treatments to ensure you leave feeling your absolute best.</p>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="service in services" :key="service.name" class="p-8 bg-white rounded-2xl shadow-sm hover:shadow-md transition-all border border-slate-100 group">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3 text-slate-900">{{ service.name }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-3xl md:text-4xl font-serif font-bold mb-8 text-slate-900">Where Elegance Meets Artistry</h2>
              <div class="space-y-6 text-slate-600 text-lg leading-relaxed">
                <p>Located in the heart of Islamabad's Super Market, {{ businessTitle }} has established itself as a beacon of luxury beauty. We are known for our meticulous attention to detail and personalized service.</p>
                <p>Our clients frequently praise our team's talent in hair transformations—specializing in layered cuts and protein treatments that revitalize your hair. We take pride in being a curly-hair friendly salon, offering specialized care and styling that celebrates natural textures.</p>
                <p>From the moment you walk into our beautifully designed space, our goal is to provide a relaxing and professional experience. Whether you're here for a complete makeover or a quick refresh, you're in expert hands.</p>
              </div>
              
              <div class="mt-10 grid grid-cols-2 gap-6">
                <div class="flex items-center space-x-3">
                  <div class="bg-emerald-50 text-emerald-600 p-2 rounded-full">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-bold text-slate-700">Expert Stylists</span>
                </div>
                <div class="flex items-center space-x-3">
                  <div class="bg-emerald-50 text-emerald-600 p-2 rounded-full">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-bold text-slate-700">Premium Products</span>
                </div>
                <div class="flex items-center space-x-3">
                  <div class="bg-emerald-50 text-emerald-600 p-2 rounded-full">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-bold text-slate-700">Modern Ambience</span>
                </div>
                <div class="flex items-center space-x-3">
                  <div class="bg-emerald-50 text-emerald-600 p-2 rounded-full">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-bold text-slate-700">Client Focused</span>
                </div>
              </div>
            </div>
            
            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <div class="aspect-square rounded-2xl overflow-hidden bg-slate-100 shadow-lg">
                   <img v-if="galleryImages[1]" :src="galleryImages[1]" alt="Service photo" class="size-full object-cover" referrerpolicy="no-referrer" />
                </div>
                <div class="aspect-4/5 rounded-2xl overflow-hidden bg-slate-100 shadow-lg">
                   <img v-if="galleryImages[2]" :src="galleryImages[2]" alt="Salon interior" class="size-full object-cover" referrerpolicy="no-referrer" />
                </div>
              </div>
              <div class="space-y-4">
                <div class="aspect-4/5 rounded-2xl overflow-hidden bg-slate-100 shadow-lg">
                   <img v-if="galleryImages[3]" :src="galleryImages[3]" alt="Beauty results" class="size-full object-cover" referrerpolicy="no-referrer" />
                </div>
                <div class="aspect-square rounded-2xl overflow-hidden bg-slate-100 shadow-lg">
                   <img v-if="galleryImages[4]" :src="galleryImages[4]" alt="Nail artistry" class="size-full object-cover" referrerpolicy="no-referrer" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div>
              <h2 class="text-3xl md:text-4xl font-serif font-bold mb-4">Voices of Our Clients</h2>
              <p class="text-slate-400 text-lg">A commitment to excellence that speaks for itself.</p>
            </div>
            <div class="bg-white/5 border border-white/10 p-6 rounded-2xl flex items-center space-x-6">
              <div class="text-center">
                <div class="text-3xl font-bold text-amber-400">{{ b.review_rating }}</div>
                <div class="text-[10px] uppercase font-bold text-slate-500 tracking-tighter">Avg Rating</div>
              </div>
              <div class="w-px h-10 bg-white/10"></div>
              <div class="text-center">
                <div class="text-3xl font-bold text-white">{{ b.review_count }}</div>
                <div class="text-[10px] uppercase font-bold text-slate-500 tracking-tighter">Reviews</div>
              </div>
            </div>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white/5 border border-white/10 p-8 rounded-2xl flex flex-col h-full">
              <div class="flex items-center space-x-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-white">{{ review.Name }}</div>
                  <div class="text-xs text-slate-500">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="s in review.Rating" :key="s" name="i-lucide-star" class="size-3 fill-current" />
              </div>
              <p class="text-slate-300 italic text-sm leading-relaxed mb-6 line-clamp-6">
                "{{ review.Description || review.text_original }}"
              </p>
              <div class="mt-auto pt-4 border-t border-white/5 flex items-center text-xs font-bold text-slate-500 uppercase tracking-widest">
                <UIcon name="i-lucide-quote" class="mr-2 size-3" />
                Verified Reviewer
              </div>
            </div>
          </div>
          
          <div class="mt-16 text-center" v-if="b.link">
            <a :href="b.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center space-x-2 text-slate-400 hover:text-white transition-colors">
              <span>View more reviews on Google</span>
              <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-serif font-bold text-slate-900 mb-4">Visual Reflections</h2>
            <p class="text-slate-600">A glimpse into our sanctuary of beauty and artistry.</p>
          </div>
          
          <div class="columns-1 sm:columns-2 lg:columns-3 gap-6 space-y-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="break-inside-avoid relative group rounded-2xl overflow-hidden shadow-sm bg-slate-100">
              <img 
                :src="img" 
                :alt="`Gallery image ${idx + 1}`" 
                class="w-full h-auto group-hover:scale-105 transition-transform duration-700" 
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-6">
                 <span v-if="idx > 0" class="text-[10px] text-white/80 font-bold uppercase tracking-widest bg-black/40 px-2 py-1 rounded backdrop-blur-sm">Client Inspiration</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Info Section (Hours & Map) -->
      <section class="bg-slate-50 py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-start">
            <!-- Opening Hours -->
            <div class="bg-white p-8 md:p-12 rounded-3xl shadow-sm border border-slate-100">
              <h2 class="text-2xl font-serif font-bold text-slate-900 mb-8 flex items-center">
                <UIcon name="i-lucide-clock" class="mr-3 size-6 text-(--brand-ink)" />
                Operating Hours
              </h2>
              <div class="space-y-4">
                <div 
                  v-for="item in hours" 
                  :key="item.day" 
                  class="flex justify-between items-center py-3 border-b border-slate-50 last:border-0"
                  :class="{ 'bg-(--brand-soft) -mx-4 px-4 rounded-xl font-bold text-(--brand-ink)': item.isToday }"
                >
                  <span class="text-slate-600" :class="{ 'text-(--brand-ink)': item.isToday }">{{ item.day }}</span>
                  <div class="flex items-center">
                    <span class="text-slate-900">{{ item.time }}</span>
                    <span v-if="item.isToday" class="ml-2 text-[10px] bg-(--brand) text-white px-1.5 py-0.5 rounded-full">Today</span>
                  </div>
                </div>
              </div>
              <div class="mt-10 p-6 bg-slate-50 rounded-2xl border border-slate-100">
                <h3 class="font-bold text-slate-900 mb-2">Planning your visit?</h3>
                <p class="text-sm text-slate-600 mb-6">We recommend booking in advance, especially for weekends and evenings.</p>
                <a href="#contact" class="text-sm font-bold text-(--brand-ink) flex items-center hover:underline">
                  Schedule your time now
                  <UIcon name="i-lucide-arrow-right" class="ml-2 size-4" />
                </a>
              </div>
            </div>

            <!-- Location -->
            <div class="h-full space-y-8">
              <div class="bg-white p-8 md:p-12 rounded-3xl shadow-sm border border-slate-100">
                <h2 class="text-2xl font-serif font-bold text-slate-900 mb-6 flex items-center">
                  <UIcon name="i-lucide-map-pin" class="mr-3 size-6 text-(--brand-ink)" />
                  Find Us
                </h2>
                <p class="text-slate-600 mb-8 leading-relaxed">
                  {{ b.address }}
                </p>
                <div class="aspect-video w-full bg-slate-200 rounded-2xl overflow-hidden relative shadow-inner border border-slate-100">
                  <iframe
                    v-if="b.latitude && (b.longitude || b.longtitude)"
                    :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_REAL_KEY_FOR_PROD&q=${b.latitude},${b.longitude || b.longtitude}`"
                    class="size-full border-0 grayscale contrast-125"
                    allowfullscreen=""
                    loading="lazy"
                    referrerpolicy="no-referrer-when-downgrade"
                  ></iframe>
                  <!-- Static Fallback Map UI if iframe needs API Key -->
                  <div class="absolute inset-0 flex flex-col items-center justify-center p-6 text-center">
                     <UIcon name="i-lucide-map" class="size-12 text-slate-400 mb-4" />
                     <a 
                      :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude || b.longtitude}`" 
                      target="_blank" 
                      rel="noopener noreferrer"
                      class="px-6 py-3 bg-slate-900 text-white rounded-full font-bold text-sm hover:bg-slate-800 transition-all flex items-center space-x-2"
                     >
                      <UIcon name="i-lucide-navigation" class="size-4" />
                      <span>Get Directions</span>
                     </a>
                  </div>
                </div>
              </div>
              
              <div class="flex flex-col sm:flex-row gap-6">
                <div class="flex-1 bg-white p-6 rounded-2xl border border-slate-100 flex items-center space-x-4">
                  <div class="bg-(--brand-soft) text-(--brand-ink) p-3 rounded-xl">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-[10px] text-slate-500 uppercase font-bold tracking-widest">Call Us</div>
                    <div class="font-bold text-slate-900">{{ phoneDisplay }}</div>
                  </div>
                </div>
                <div class="flex-1 bg-white p-6 rounded-2xl border border-slate-100 flex items-center space-x-4">
                  <div class="bg-(--brand-soft) text-(--brand-ink) p-3 rounded-xl">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <div class="text-[10px] text-slate-500 uppercase font-bold tracking-widest">Email Us</div>
                    <div class="font-bold text-slate-900">Contact Team</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-4xl mx-auto bg-white rounded-3xl shadow-2xl overflow-hidden border border-slate-100 flex flex-col md:flex-row">
            <div class="md:w-5/12 bg-slate-900 p-8 md:p-12 text-white flex flex-col justify-between">
              <div>
                <h2 class="text-3xl font-serif font-bold mb-6">Let's connect</h2>
                <p class="text-slate-400 mb-8 leading-relaxed">Have a question about our services or want to book a specialized treatment? Send us a message and we'll get back to you shortly.</p>
                
                <ul class="space-y-6">
                  <li class="flex items-start space-x-4">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                    <span class="text-sm text-slate-300">F-6 Markaz, Super Market, Islamabad</span>
                  </li>
                  <li class="flex items-start space-x-4">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                    <span class="text-sm text-slate-300">{{ phoneDisplay }}</span>
                  </li>
                  <li class="flex items-start space-x-4">
                    <UIcon name="i-lucide-instagram" class="size-5 text-(--brand)" />
                    <span class="text-sm text-slate-300">@infinitysalonpk</span>
                  </li>
                </ul>
              </div>
              
              <div class="mt-12 pt-8 border-t border-white/10">
                <p class="text-xs text-slate-500 font-bold uppercase tracking-widest">Ambience & Artistry</p>
              </div>
            </div>
            
            <div class="md:w-7/12 p-8 md:p-12">
              <div v-if="contactFormStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center space-y-4 py-12" aria-live="polite">
                <div class="size-16 bg-emerald-50 text-emerald-500 rounded-full flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-check" class="size-8" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900">Message Ready!</h3>
                <p class="text-slate-600 max-w-sm">Your email application should have opened. If it did not, please email us directly at infinitysalonpk@gmail.com.</p>
                <button @click="contactFormStatus = 'idle'" class="text-(--brand-ink) font-bold hover:underline mt-4">Send another message</button>
              </div>

              <form v-else @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="contactForm.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
                
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-xs font-bold text-slate-500 uppercase tracking-wider">Full Name</label>
                    <input 
                      v-model="contactForm.name"
                      type="text" 
                      id="name" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                      placeholder="Jane Doe"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-xs font-bold text-slate-500 uppercase tracking-wider">Email Address</label>
                    <input 
                      v-model="contactForm.email"
                      type="email" 
                      id="email" 
                      required 
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                      placeholder="jane@example.com"
                    />
                  </div>
                </div>
                
                <div class="space-y-2">
                  <label for="phone" class="text-xs font-bold text-slate-500 uppercase tracking-wider">Phone (Optional)</label>
                  <input 
                    v-model="contactForm.phone"
                    type="tel" 
                    id="phone" 
                    maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    placeholder="+92 332 ..."
                  />
                </div>
                
                <div class="space-y-2">
                  <label for="message" class="text-xs font-bold text-slate-500 uppercase tracking-wider">How can we help?</label>
                  <textarea 
                    v-model="contactForm.message"
                    id="message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all resize-none"
                    placeholder="Tell us about the services you're interested in..."
                  ></textarea>
                </div>
                
                <div class="pt-2">
                  <p class="text-xs text-slate-400 mb-6 flex items-center">
                    <UIcon name="i-lucide-info" class="mr-2 size-3" />
                    This form opens your email app with your message ready to send.
                  </p>
                  <button 
                    type="submit" 
                    :disabled="contactFormStatus === 'sending'"
                    class="w-full py-4 bg-(--brand) text-white font-bold rounded-xl hover:bg-(--brand-dark) transition-all shadow-lg hover:shadow-xl disabled:opacity-50 disabled:cursor-not-allowed"
                  >
                    <span v-if="contactFormStatus === 'sending'">Opening Mail...</span>
                    <span v-else>Send Message</span>
                  </button>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 border-t border-slate-100 pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 md:col-span-2 lg:col-span-1">
            <span class="text-2xl font-serif font-bold text-(--brand-ink) italic mb-6 block">Infinity Salon</span>
            <p class="text-slate-500 mb-8 leading-relaxed max-w-sm">Islamabad's award-winning beauty salon dedicated to premium hair styling, nail artistry, and bespoke beauty treatments in a sanctuary of calm.</p>
            <div class="flex space-x-4">
              <a href="#" class="size-10 rounded-full bg-white border border-slate-200 flex items-center justify-center text-slate-400 hover:text-(--brand-ink) hover:border-(--brand-ink) transition-all">
                <UIcon name="i-lucide-instagram" class="size-5" />
              </a>
              <a href="#" class="size-10 rounded-full bg-white border border-slate-200 flex items-center justify-center text-slate-400 hover:text-(--brand-ink) hover:border-(--brand-ink) transition-all">
                <UIcon name="i-lucide-facebook" class="size-5" />
              </a>
            </div>
          </div>
          
          <div>
            <h4 class="text-xs font-bold text-slate-900 uppercase tracking-widest mb-6">Services</h4>
            <ul class="space-y-4">
              <li v-for="s in services.slice(0, 4)" :key="s.name">
                <a href="#services" class="text-sm text-slate-500 hover:text-(--brand-ink) transition-colors">{{ s.name }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h4 class="text-xs font-bold text-slate-900 uppercase tracking-widest mb-6">Navigation</h4>
            <ul class="space-y-4">
              <li><a href="#about" class="text-sm text-slate-500 hover:text-(--brand-ink) transition-colors">About Us</a></li>
              <li><a href="#reviews" class="text-sm text-slate-500 hover:text-(--brand-ink) transition-colors">Client Reviews</a></li>
              <li><a href="#gallery" class="text-sm text-slate-500 hover:text-(--brand-ink) transition-colors">Visual Gallery</a></li>
              <li><a href="#contact" class="text-sm text-slate-500 hover:text-(--brand-ink) transition-colors">Appointments</a></li>
            </ul>
          </div>
          
          <div>
            <h4 class="text-xs font-bold text-slate-900 uppercase tracking-widest mb-6">Our Location</h4>
            <address class="not-italic text-sm text-slate-500 leading-relaxed mb-6">
              {{ b.address }}
            </address>
            <div class="text-sm font-bold text-slate-900">{{ phoneDisplay }}</div>
          </div>
        </div>
        
        <div class="pt-12 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-xs text-slate-400">© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex space-x-8">
            <span class="text-xs text-slate-400 uppercase tracking-tighter">Premium Beauty Care</span>
            <span class="text-xs text-slate-400 uppercase tracking-tighter">Islamabad, F-6</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 px-4 py-3 pb-[env(safe-area-inset-bottom,12px)] flex gap-3 shadow-2xl">
      <a 
        :href="`tel:${phoneRaw}`"
        class="flex-1 bg-slate-900 text-white rounded-full py-3 px-4 text-sm font-bold flex items-center justify-center space-x-2 shadow-lg"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Salon</span>
      </a>
      <a 
        href="#contact"
        class="flex-1 bg-(--brand) text-white rounded-full py-3 px-4 text-sm font-bold flex items-center justify-center space-x-2 shadow-lg"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Now</span>
      </a>
    </div>
  </div>
</template>

<style>
/* Custom Serif Font for elegance */
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;1,700&family=Inter:wght@400;500;600;700&display=swap');

:root {
  --brand: #9F7E69;
  --brand-dark: #7D6151;
  --brand-soft: #F9F5F2;
  --brand-ink: #4A3728;
}

.font-serif {
  font-family: 'Playfair Display', serif;
}

.font-sans {
  font-family: 'Inter', sans-serif;
}

/* Scroll padding for anchors */
html {
  scroll-padding-top: 5rem;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Fade in animation */
[data-enter] {
  animation: fadeUp 0.8s ease-out forwards;
}

@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
