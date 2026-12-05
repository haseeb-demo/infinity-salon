<script setup lang="ts">
/**
 * Infinity Salon - Professional Beauty & Hair Salon in Islamabad
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Use live data if available, otherwise fallback to embedded data for SSR/initial load
const b = computed(() => liveData.value || {
  title: "Infinity Salon",
  category: "Beauty salon",
  address: "First Floor, Infinity Salon, Super Market, 6-C, Block F6c F 6 Markaz F-6, Islamabad, 44000, Pakistan",
  phone: "+92 332 5599944",
  review_rating: 4.8,
  review_count: 619,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdwx7WiKKZP2UDNhHcbhZSuj4UZbaFyQq8YJPf_3D8WcXH85eg7Fw-BYkTFe0tUaXb1i7Rkc66JoruGYsCevJRCUEZCiJzdeKeF1YcmkkcCUYfL1UCgCtavp6L0i8DEVHmwuRwKO2cAIEEC=w408-h544-k-no",
  complete_address: {
    city: "Islamabad",
    country: "PK",
    street: "First Floor, Super Market, 6-C",
    borough: "Block F6c F 6 Markaz F-6"
  },
  open_hours: {
    Monday: ["11 AM–7:30 PM"],
    Tuesday: ["11 AM–7:30 PM"],
    Wednesday: ["11 AM–7:30 PM"],
    Thursday: ["11 AM–7:30 PM"],
    Friday: ["11 AM–7:30 PM"],
    Saturday: ["11 AM–7:30 PM"],
    Sunday: ["11 AM–7:30 PM"]
  },
  user_reviews: [
    {
      Name: "Sania Ayaz",
      Rating: 5,
      Description: "Had an amazing experience at Infinity Salon! I got my protein treatment, haircut, and blow-dry done by Shiza. She was so professional, talented, and attentive.",
      published_at: "2026-11-07T15:56:18.02Z",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVfQlws49XUQ5PTiXx12cVgD8ukoJs3egdzbzgm23Nb0vFd-S6N=s120-c-rp-mo-br100"
    },
    {
      Name: "Maham Khalid",
      Rating: 5,
      Description: "Ms Kainat here is THE BEST hairstylist. Great service, skills and technique. Have been coming to her for years and will continue to do so!",
      published_at: "2026-08-14T09:10:19.851015Z",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVoDGe0c0ak7MhWFoN3KzjYeWqa_A1OrJNMkPXmRNDZtDTTbpdu-w=s120-c-rp-mo-ba12-br100"
    },
    {
      Name: "Kinza",
      Rating: 5,
      Description: "Got my gel nails done by Sneha. She did a phenomenal job, such a sweet girl. The staff is very accommodating!",
      published_at: "2026-07-27T21:20:14.895936Z",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJiSziHcWvhsf7qCwQNg0-Bzg4FfXL7C75dQpBqgLE8INu2Ow=s120-c-rp-mo-br100"
    }
  ],
  latitude: 33.7300996,
  longitude: 73.0768921
})

// --- SEO & Meta ---

const pageTitle = computed(() => `${b.value?.title || 'Infinity Salon'} | Premier Beauty Salon in Islamabad`)
const pageDesc = computed(() => `Infinity Salon in F-6 Markaz, Islamabad. Highly-rated (${b.value?.review_rating}/5) for expert haircuts, protein treatments, and professional nail care. Visit us today.`)

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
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

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// --- State & Helpers ---

const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const cleanStr = (v: any) => typeof v === 'string' ? v.trim() : ''
const formatPhone = (p: string) => p.replace(/\s+/g, '')

const navLinks = [
  { label: 'Services', to: '#services' },
  { label: 'About', to: '#about' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Visit', to: '#location' }
]

const services = [
  { name: 'Hair Care', items: ['Expert Haircuts', 'Protein Treatments', 'Professional Styling', 'Hair Coloring'] },
  { name: 'Nail Studio', items: ['Acrylic Extensions', 'Gel Polish', 'Custom Nail Art', 'Manicures'] },
  { name: 'Self Care', items: ['Premium Pedicures', 'Skin Treatments', 'Comfortable Ambience'] }
]

// --- Form Handling ---

const handleContactSubmit = () => {
  if (contactForm.website) {
    formStatus.value = 'success'
    return
  }

  if (!contactForm.name || !contactForm.email || !contactForm.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'info@infinitysalon.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans selection:bg-rose-100"
    style="
      --brand: #C88E8E; 
      --brand-dark: #A66B6B; 
      --brand-soft: #FDF2F2; 
      --brand-ink: #5F2D2D;
    "
  >
    <!-- Header -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-2xl font-serif font-bold tracking-tight text-(--brand-ink)">
          {{ b?.title || 'Infinity Salon' }}
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a 
            v-for="link in navLinks" 
            :key="link.to" 
            :href="link.to"
            class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors"
          >
            {{ link.label }}
          </a>
          <UButton 
            v-if="b?.phone"
            :to="`tel:${formatPhone(b.phone)}`"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6 rounded-full"
            size="lg"
          >
            Book Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600" 
          @click="toggleMenu"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 px-4 py-6 flex flex-col gap-4">
          <a 
            v-for="link in navLinks" 
            :key="link.to" 
            :href="link.to"
            class="text-lg font-medium px-2 py-1 text-slate-700"
            @click="closeMenu"
          >
            {{ link.label }}
          </a>
          <UButton 
            v-if="b?.phone"
            :to="`tel:${formatPhone(b.phone)}`"
            block
            class="bg-(--brand) text-white mt-2"
            size="xl"
          >
            Call to Book
          </UButton>
        </div>
      </Transition>
    </header>

    <main class="pt-20">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-50 min-h-[85vh] flex items-center">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
          <div class="z-10 text-center md:text-left">
            <UBadge 
              v-if="b?.review_rating"
              variant="subtle" 
              class="bg-(--brand-soft) text-(--brand-ink) border-(--brand-soft) mb-6 px-3 py-1 rounded-full font-medium"
            >
              <UIcon name="i-lucide-star" class="size-4 mr-1 text-yellow-500 fill-yellow-500" />
              {{ b.review_rating }} Rating ({{ b.review_count }}+ Reviews)
            </UBadge>
            
            <h1 class="text-5xl md:text-7xl font-serif font-bold text-slate-900 leading-[1.1] mb-6 text-balance">
              Professional Beauty Care at <span class="text-(--brand-ink)">Infinity</span>
            </h1>
            
            <p class="text-xl text-slate-600 mb-10 max-w-xl mx-auto md:mx-0 text-pretty">
              Discover premium hair, nail, and self-care treatments in the heart of Islamabad. Experience why hundreds of clients trust our expert stylists and technicians.
            </p>

            <div class="flex flex-col sm:flex-row items-center gap-4 justify-center md:justify-start">
              <UButton 
                v-if="b?.phone"
                :to="`tel:${formatPhone(b.phone)}`"
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-full h-14"
              >
                Book an Appointment
              </UButton>
              <UButton 
                to="#services"
                variant="ghost"
                size="xl"
                class="text-slate-600 hover:text-(--brand-ink) h-14"
              >
                View Services
              </UButton>
            </div>
          </div>

          <div class="relative">
            <div class="aspect-square rounded-2xl overflow-hidden shadow-2xl rotate-2 hover:rotate-0 transition-transform duration-500 bg-slate-200">
              <img 
                v-if="b?.thumbnail"
                :src="b.thumbnail" 
                :alt="b.title" 
                fetchpriority="high"
                loading="eager"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover"
                @error="(e: any) => e.target.style.display = 'none'"
              >
            </div>
            <!-- Aesthetic accents -->
            <div class="absolute -bottom-6 -left-6 size-32 bg-(--brand-soft) rounded-full -z-10"></div>
            <div class="absolute -top-6 -right-6 size-24 border-2 border-(--brand-soft) rounded-xl -z-10"></div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 flex flex-wrap justify-center md:justify-between gap-8 text-center md:text-left">
          <div v-if="b?.category" class="flex flex-col">
            <span class="text-xs uppercase tracking-widest text-slate-400 font-bold mb-1">Expertise</span>
            <span class="text-lg font-medium">{{ b.category }}</span>
          </div>
          <div v-if="b?.complete_address?.borough" class="flex flex-col">
            <span class="text-xs uppercase tracking-widest text-slate-400 font-bold mb-1">Location</span>
            <span class="text-lg font-medium">{{ b.complete_address.borough }}</span>
          </div>
          <div v-if="b?.review_count" class="flex flex-col">
            <span class="text-xs uppercase tracking-widest text-slate-400 font-bold mb-1">Reputation</span>
            <span class="text-lg font-medium">Over {{ b.review_count }} 5-Star Visits</span>
          </div>
          <div v-if="todayDay && b?.open_hours?.[todayDay]" class="flex flex-col">
            <span class="text-xs uppercase tracking-widest text-slate-400 font-bold mb-1">Today</span>
            <span class="text-lg font-medium">{{ b.open_hours[todayDay][0] }}</span>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-4xl font-serif font-bold mb-4">Exceptional Services</h2>
            <p class="text-slate-600 text-lg">Curated treatments designed to make you feel confident and refreshed. From transformative haircuts to flawless nail extensions.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div 
              v-for="service in services" 
              :key="service.name"
              class="group p-8 rounded-2xl bg-slate-50 hover:bg-(--brand-soft) transition-all duration-300 border border-transparent hover:border-(--brand-soft)"
            >
              <div class="size-14 bg-white rounded-xl shadow-sm flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon 
                  :name="service.name === 'Hair Care' ? 'i-lucide-scissors' : service.name === 'Nail Studio' ? 'i-lucide-sparkles' : 'i-lucide-heart'" 
                  class="size-7 text-(--brand-ink)"
                />
              </div>
              <h3 class="text-2xl font-serif font-bold mb-4">{{ service.name }}</h3>
              <ul class="space-y-3">
                <li v-for="item in service.items" :key="item" class="flex items-center text-slate-600">
                  <UIcon name="i-lucide-check" class="size-4 mr-3 text-(--brand)" />
                  {{ item }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-16 items-center">
          <div class="order-2 md:order-1">
            <h2 class="text-4xl font-serif font-bold mb-6">Expertise You Can Trust</h2>
            <p class="text-slate-600 text-lg mb-6 leading-relaxed">
              Located in Islamabad's F-6 Markaz, Infinity Salon is more than just a beauty destination. Our salon is built on a foundation of professional technique and personalized care.
            </p>
            <p class="text-slate-600 text-lg mb-8 leading-relaxed">
              Our team of talented stylists and technicians, including specialists frequently praised by our clients for their attention to detail and creative vision, use premium products to ensure lasting results.
            </p>
            <div class="grid grid-cols-2 gap-6">
              <div class="bg-white p-6 rounded-xl shadow-sm">
                <p class="text-3xl font-serif font-bold text-(--brand-ink) mb-1">4.8</p>
                <p class="text-sm text-slate-500 uppercase tracking-wider">Average Rating</p>
              </div>
              <div class="bg-white p-6 rounded-xl shadow-sm">
                <p class="text-3xl font-serif font-bold text-(--brand-ink) mb-1">600+</p>
                <p class="text-sm text-slate-500 uppercase tracking-wider">Happy Clients</p>
              </div>
            </div>
          </div>
          <div class="order-1 md:order-2 grid grid-cols-2 gap-4">
            <div class="space-y-4 pt-12">
              <img src="https://images.unsplash.com/photo-1560066984-138dadb4c035?q=80&w=800&auto=format&fit=crop" alt="Salon interior" class="rounded-2xl w-full aspect-[4/5] object-cover shadow-lg">
              <img src="https://images.unsplash.com/photo-1633681926022-84c23e8cb2d6?q=80&w=800&auto=format&fit=crop" alt="Hair styling" class="rounded-2xl w-full aspect-square object-cover shadow-lg">
            </div>
            <div class="space-y-4">
              <img src="https://images.unsplash.com/photo-1604654894610-df63bc536371?q=80&w=800&auto=format&fit=crop" alt="Nail care" class="rounded-2xl w-full aspect-square object-cover shadow-lg">
              <img src="https://images.unsplash.com/photo-1522337660859-02fbefca4702?q=80&w=800&auto=format&fit=crop" alt="Stylist working" class="rounded-2xl w-full aspect-[4/5] object-cover shadow-lg">
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-4xl font-serif font-bold mb-4">Selected Reviews</h2>
              <p class="text-slate-600 text-lg">Read what our clients have to say about their experience at Infinity Salon.</p>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 p-4 rounded-2xl">
              <div class="text-right">
                <p class="text-2xl font-bold">{{ b.review_rating }}</p>
                <p class="text-xs text-slate-400 uppercase font-bold">Google Rating</p>
              </div>
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(review, idx) in b.user_reviews?.slice(0, 6)" 
              :key="idx"
              class="p-8 rounded-2xl border border-slate-100 flex flex-col h-full bg-slate-50/50"
            >
              <div class="flex items-center gap-3 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="md"
                  class="bg-(--brand-soft)"
                />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400">{{ review.When || 'Recently' }}</p>
                </div>
              </div>
              <div class="flex text-yellow-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-slate-600 italic leading-relaxed line-clamp-6">
                "{{ review.Description || review.text_original || 'No details provided.' }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-12 gap-16">
          <!-- Hours -->
          <div class="lg:col-span-5">
            <h2 class="text-4xl font-serif font-bold mb-8">Visit Us</h2>
            <div class="bg-white rounded-2xl shadow-sm overflow-hidden p-8">
              <h3 class="text-xl font-bold mb-6 flex items-center">
                <UIcon name="i-lucide-clock" class="mr-2 text-(--brand)" />
                Opening Hours
              </h3>
              <div class="space-y-4">
                <div 
                  v-for="(hours, day) in b.open_hours" 
                  :key="day"
                  class="flex justify-between items-center py-2 border-b border-slate-50 last:border-0"
                  :class="{ 'text-(--brand-ink) font-bold': day === todayDay }"
                >
                  <span>{{ day }}</span>
                  <span class="text-slate-600">{{ hours[0] || 'Closed' }}</span>
                </div>
              </div>
              
              <div class="mt-8 pt-8 border-t border-slate-100 space-y-4">
                <div v-if="b.phone" class="flex items-start gap-4">
                  <div class="size-10 bg-(--brand-soft) rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm text-slate-400 font-bold uppercase tracking-wider">Call Us</p>
                    <a :href="`tel:${formatPhone(b.phone)}`" class="text-lg font-medium hover:text-(--brand-ink)">{{ b.phone }}</a>
                  </div>
                </div>
                <div v-if="b.address" class="flex items-start gap-4">
                  <div class="size-10 bg-(--brand-soft) rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm text-slate-400 font-bold uppercase tracking-wider">Location</p>
                    <p class="text-lg font-medium leading-tight">{{ b.address }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Map -->
          <div class="lg:col-span-7 h-[500px] lg:h-auto">
            <div class="w-full h-full rounded-2xl overflow-hidden shadow-sm bg-slate-200 relative group">
              <iframe
                v-if="b.latitude && b.longitude"
                :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longitude}`"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                class="absolute inset-0 grayscale group-hover:grayscale-0 transition-all duration-700"
              ></iframe>
              <div v-else class="absolute inset-0 flex items-center justify-center text-slate-400">
                <p>Location data unavailable.</p>
              </div>
              <UButton 
                v-if="b.link"
                :to="b.link"
                target="_blank"
                class="absolute bottom-6 right-6 bg-white text-slate-900 shadow-xl"
                size="lg"
              >
                Get Directions
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <h2 class="text-4xl font-serif font-bold mb-4">Send an Enquiry</h2>
            <p class="text-slate-600">Have a question or want to book a special service? Fill out the form below and we'll get back to you.</p>
          </div>

          <form @submit.prevent="handleContactSubmit" class="space-y-6">
            <!-- Honeypot -->
            <div class="hidden" aria-hidden="true">
              <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off">
            </div>

            <div class="grid md:grid-cols-2 gap-6">
              <div class="space-y-2">
                <label for="name" class="block text-sm font-bold uppercase tracking-wider text-slate-500">Name</label>
                <input 
                  id="name"
                  v-model="contactForm.name"
                  required
                  maxlength="100"
                  type="text" 
                  placeholder="Your full name"
                  class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all"
                >
              </div>
              <div class="space-y-2">
                <label for="email" class="block text-sm font-bold uppercase tracking-wider text-slate-500">Email</label>
                <input 
                  id="email"
                  v-model="contactForm.email"
                  required
                  maxlength="254"
                  type="email" 
                  placeholder="your@email.com"
                  class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all"
                >
              </div>
            </div>

            <div class="space-y-2">
              <label for="phone" class="block text-sm font-bold uppercase tracking-wider text-slate-500">Phone (Optional)</label>
              <input 
                id="phone"
                v-model="contactForm.phone"
                maxlength="30"
                type="tel" 
                placeholder="+92..."
                class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all"
              >
            </div>

            <div class="space-y-2">
              <label for="message" class="block text-sm font-bold uppercase tracking-wider text-slate-500">Message</label>
              <textarea 
                id="message"
                v-model="contactForm.message"
                required
                maxlength="2000"
                rows="5"
                placeholder="How can we help you?"
                class="w-full p-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all resize-none"
              ></textarea>
            </div>

            <div class="flex flex-col gap-4">
              <UButton 
                type="submit"
                :loading="formStatus === 'sending'"
                class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white h-14 rounded-full text-lg"
              >
                {{ formStatus === 'sending' ? 'Opening Email app...' : 'Submit Enquiry' }}
              </UButton>
              <p class="text-center text-xs text-slate-400 italic">
                This form prepares an email in your preferred mail application.
              </p>
            </div>

            <!-- Form Feedback -->
            <div 
              v-if="formStatus === 'success'" 
              class="p-6 bg-green-50 border border-green-100 rounded-2xl text-green-800 animate-in fade-in slide-in-from-top-2"
              aria-live="polite"
            >
              <p class="font-bold mb-1">Your message is ready!</p>
              <p>Your email app should have opened. If it didn't, please email us directly at {{ b.emails?.[0] || 'info@infinitysalon.com' }}.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-3 gap-16">
        <div>
          <p class="text-2xl font-serif font-bold mb-6 text-(--brand-soft)">{{ b.title }}</p>
          <p class="text-slate-400 mb-8 max-w-xs">
            Islamabad's destination for transformative beauty experiences. Expert hair, flawless nails, and unmatched service.
          </p>
          <div class="flex gap-4">
            <UButton v-if="b.phone" :to="`tel:${formatPhone(b.phone)}`" color="white" variant="ghost" icon="i-lucide-phone" />
            <UButton v-if="b.link" :to="b.link" target="_blank" color="white" variant="ghost" icon="i-lucide-map-pin" />
          </div>
        </div>

        <div>
          <h3 class="text-lg font-bold mb-6 uppercase tracking-widest text-slate-500">Quick Links</h3>
          <ul class="space-y-4">
            <li v-for="link in navLinks" :key="link.to">
              <a :href="link.to" class="text-slate-400 hover:text-white transition-colors">{{ link.label }}</a>
            </li>
          </ul>
        </div>

        <div>
          <h3 class="text-lg font-bold mb-6 uppercase tracking-widest text-slate-500">Contact Info</h3>
          <p class="text-slate-400 mb-4">{{ b.address }}</p>
          <p class="text-slate-400 mb-4">{{ b.phone }}</p>
          <div v-if="todayDay && b.open_hours?.[todayDay]" class="inline-block px-3 py-1 bg-slate-800 rounded-full text-sm text-slate-300">
            Open Today: {{ b.open_hours[todayDay][0] }}
          </div>
        </div>
      </div>
      <div class="max-w-7xl mx-auto px-4 mt-20 pt-8 border-t border-slate-800 text-slate-500 text-sm flex justify-between items-center">
        <p>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
        <p>Premium Service in Islamabad</p>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 p-4 gap-4">
        <UButton 
          v-if="b.phone"
          :to="`tel:${formatPhone(b.phone)}`"
          icon="i-lucide-phone"
          class="bg-(--brand) text-white h-12 justify-center"
        >
          Call Us
        </UButton>
        <UButton 
          v-if="b.link"
          :to="b.link"
          target="_blank"
          icon="i-lucide-map-pin"
          variant="outline"
          class="border-slate-200 text-slate-900 h-12 justify-center"
        >
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Colors for Tailwind v4 Compatibility */
:root {
  --brand: #C88E8E;
  --brand-dark: #A66B6B;
  --brand-soft: #FDF2F2;
  --brand-ink: #5F2D2D;
}

.text-balance { text-wrap: balance; }
.text-pretty { text-wrap: pretty; }

/* Ensure scroll margin for fixed header */
html {
  scroll-padding-top: 5rem;
}
</style>
