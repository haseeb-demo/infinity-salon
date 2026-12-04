<script setup lang="ts">
/**
 * Infinity Salon - Islamabad, Pakistan
 * Professional Beauty Salon in F-6 Markaz
 */

definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "Infinity Salon",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  rating: 4.8,
  reviewCount: 619,
  reviewsPerRating: {
    "1": 23,
    "2": 4,
    "3": 4,
    "4": 30,
    "5": 558
  },
  address: "First Floor, Super Market, 6-C, Block F6c F 6 Markaz F-6, Islamabad, 44000, Pakistan",
  phone: "+92 332 5599944",
  latitude: 33.7300996,
  longitude: 73.0768921,
  timezone: "Asia/Karachi",
  placeId: "ChIJ8ypAvLW_3zgRgm1blx2ovmg",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdwx7WiKKZP2UDNhHcbhZSuj4UZbaFyQq8YJPf_3D8WcXH85eg7Fw-BYkTFe0tUaXb1i7Rkc66JoruGYsCevJRCUEZCiJzdeKeF1YcmkkcCUYfL1UCgCtavp6L0i8DEVHmwuRwKO2cAIEEC=w1200-k-no",
  hours: {
    "Monday": ["11 AM–7:30 PM"],
    "Tuesday": ["11 AM–7:30 PM"],
    "Wednesday": ["11 AM–7:30 PM"],
    "Thursday": ["11 AM–7:30 PM"],
    "Friday": ["11 AM–7:30 PM"],
    "Saturday": ["11 AM–7:30 PM"],
    "Sunday": ["11 AM–7:30 PM"]
  },
  reviews: [
    {
      name: "Sania Ayaz",
      rating: 5,
      text: "Had an amazing experience at Infinity Salon! I got my protein treatment, haircut, and blow-dry done by Shiza, and I couldn't be happier with the results. She was so professional, talented, and attentive throughout the process. She understood exactly what I wanted and did an absolutely beautiful job. My hair feels amazing, and I absolutely love the final look!",
      publishedAt: "2026-11-07T15:56:18.02Z",
      avatar: "https://lh3.googleusercontent.com/a-/ALV-UjVfQlws49XUQ5PTiXx12cVgD8ukoJs3egdzbzgm23Nb0vFd-S6N=s120-c-rp-mo-br100"
    },
    {
      name: "Anya Akhtar",
      rating: 3,
      text: "I got a set of acrylics from Mishal and she is one of the most talented nail techs in all my years of getting my nails done. She nailed my inspo pic and colour matched perfectly. Service was 10/10.",
      publishedAt: "2026-08-28T10:30:34.215611Z",
      avatar: "https://lh3.googleusercontent.com/a/ACg8ocJgptJRFozzwc2ngQNEtv0nj6x9jwVFRTsnJJFchP_dVoXb8g=s120-c-rp-mo-ba12-br100"
    },
    {
      name: "Maham Khalid",
      rating: 5,
      text: "Ms Kainat here is THE BEST hairstylist. I don't trust many people with my hair but she is absolutely amazing!! Gotten it dyed twice and cut/styled many many times. She works very well with curly hair <3",
      publishedAt: "2026-08-14T09:10:19.851015Z",
      avatar: "https://lh3.googleusercontent.com/a-/ALV-UjVoDGe0c0ak7MhWFoN3KzjYeWqa_A1OrJNMkPXmRNDZtDTTbpdu-w=s120-c-rp-mo-ba12-br100"
    },
    {
      name: "Kinza",
      rating: 5,
      text: "Got my gel nails done on my own natural nails by Sneha. She did a phenomenal job, such a sweet girl, was so cooperative in letting me decide what I wanted. The staff is very accommodating!",
      publishedAt: "2026-07-27T21:20:14.895936Z",
      avatar: "https://lh3.googleusercontent.com/a/ACg8ocJiSziHcWvhsf7qCwQNg0-Bzg4FfXL7C75dQpBqgLE8INu2Ow=s120-c-rp-mo-br100"
    },
    {
      name: "Ramin Khan",
      rating: 5,
      text: "Kainat did my layered haircut, and i absolutely loved it. I also got a pedicure from Rida, and it was amazing, very thorough, relaxing, and done with great attention to detail. Overall, i had a great experience, the ambience was beautiful, and the salon itself is really pretty.",
      publishedAt: "2026-01-09T10:27:12.385837Z",
      avatar: "https://lh3.googleusercontent.com/a-/ALV-UjX4BATcopHOvn0GeRuCyc6tyduULQ1sCuSShB-Hemf4ylWt-WMB=s120-c-rp-mo-br100"
    }
  ]
}

// Accent palette: Sophisticated Rose & Zinc
const brandStyles = {
  '--brand': '#e11d48', // rose-600
  '--brand-dark': '#be123c', // rose-700
  '--brand-soft': '#fff1f2', // rose-50
  '--brand-ink': '#881337', // rose-900
}

const isMenuOpen = ref(false)
const todayWeekday = ref<string | null>(null)

onMounted(() => {
  try {
    todayWeekday.value = new Intl.DateTimeFormat('en-US', { 
      weekday: 'long', 
      timeZone: business.timezone 
    }).format(new Date())
  } catch (e) {
    todayWeekday.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

const telLink = computed(() => `tel:${business.phone.replace(/[^0-9+]/g, '')}`)
const directionsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.placeId}`)
const mapEmbedUrl = computed(() => `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`)

const services = [
  { name: 'Professional Haircuts', description: 'Expert styling and layered cuts tailored to your preferences.' },
  { name: 'Hair Color & Styling', description: 'Vibrant coloring, highlights, and specialized styling for all hair types.' },
  { name: 'Nail Artistry', description: 'Acrylics, gel nails, and precision manicures by talented technicians.' },
  { name: 'Protein Treatments', description: 'Deep conditioning and treatments to restore hair health and shine.' },
  { name: 'Pedicures', description: 'Thorough, relaxing foot care with attention to every detail.' }
]

const galleryImages = [
  { url: 'https://lh3.googleusercontent.com/grass-cs/AABkmLcPvsPQJZdGr3Vu6ZUJEjd6F2l15eHKEXhyiVd0dtCrZdNjgJsQ429VzVd3rurVMtgRG-QVN79WCz1AANQjj_07QNxhnLKr75jGvtaT9TBqrFfBj6xuaeRhqyRy2YJouM56jpg3r7dX4sx0=w800-k-no', alt: 'Nail art by Infinity Salon guests' },
  { url: 'https://lh3.googleusercontent.com/grass-cs/AABkmLeDPZgpPtzW9lX4tdxmsys74cCjYVtMbOayblb2xjZYf6AdN5LsNCWSDpb2FUgVsBJPF1P0RkYFu0gQpsf29RwvbcsI9CogM94J9MnHJ5IJjWWHjYg4jTZiKs4YMPjczqdQAaUoTAfasyM=w800-k-no', alt: 'Precision acrylic nails' },
  { url: 'https://lh3.googleusercontent.com/grass-cs/AABkmLfJYGZW3WpA-SwXe8cVVsg4DC-ULViYPo8yKnQvonviLZ7yJMqk_WlcQDagh5O7C3829CYXmVMQqx_Kz7_uQ__b2ZFCFmLh9Hh06erNXOOpplNloWblkQVDQJCKZmSRuZSDllOuIAFiCkI=w800-k-no', alt: 'Gel nail results' },
  { url: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdnrLQDvsh2mzpJsCzwp3b5h89LPUVn2CenjEFK4L9fILxrCoURHM_CWcO66WqtpRiLchLlDI5sDE_qK8NpxVzj7HKEOiFw5vKQjz2WQx8eeE8ou1pEhHE9eLvS1kWbAjUl6PS4ppfAhqTQ=w800-k-no', alt: 'Salon interior ambience' },
  { url: 'https://lh3.googleusercontent.com/grass-cs/AABkmLfvJbxQVMR93Kj2494LzewJBug3ssb5EY9W8LzCmz0XV7gXMAocVXw-vsxTwuRK_nvmajfBD_l8QHTaKfVvlV5rjeIk-RaeU1CNAcYH_mEKDbzgE3SOecs-gDSQRUB3zGFTKSplmb8EYOEk=w800-k-no', alt: 'Hair styling reference' }
]

const formatDate = (iso: string) => {
  const d = new Date(iso)
  return d.toLocaleDateString('en-US', { month: 'long', year: 'numeric' })
}

useSeoMeta({
  title: `${business.title} | Premium ${business.category} in Islamabad`,
  description: `Experience professional beauty services at ${business.title} in Islamabad's Super Market. Highly rated for expert haircuts, nail artistry, and protein treatments.`,
  ogTitle: `${business.title} | ${business.category} in Islamabad`,
  ogDescription: `Expert styling, manicures, and pedicures in F-6 Markaz. Join over 600 happy guests.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: 'First Floor, Super Market, 6-C, Block F6c F 6 Markaz F-6',
      addressLocality: 'Islamabad',
      postalCode: '44000',
      addressCountry: 'PK'
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.rating,
      reviewCount: business.reviewCount
    }
  })
])

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const navLinks = [
  { label: 'Home', to: '#home' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Contact', to: '#contact' }
]

const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

onMounted(() => {
  const handleEsc = (e: KeyboardEvent) => { if (e.key === 'Escape') closeMenu() }
  window.addEventListener('keydown', handleEsc)
  return () => window.removeEventListener('keydown', handleEsc)
})
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-[100] focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:rounded-sm">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 h-16 sm:h-20 flex items-center justify-between">
        <a href="#home" class="text-xl font-serif font-bold text-zinc-900 tracking-tight" @click="closeMenu">
          {{ business.title }}
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-zinc-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <a :href="telLink" class="inline-flex items-center justify-center px-5 py-2.5 bg-(--brand) hover:bg-(--brand-dark) text-white text-sm font-semibold rounded-full transition-all shadow-sm active:scale-95">
            Call to Book
          </a>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 text-zinc-600 hover:text-zinc-900 focus-visible:ring-2 focus-visible:ring-(--brand) rounded-sm"
          @click="toggleMenu"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute top-full left-0 w-full bg-white border-b border-zinc-100 shadow-xl md:hidden">
          <nav class="flex flex-col p-4 gap-2">
            <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="closeMenu" class="px-4 py-3 text-lg font-medium text-zinc-700 hover:bg-(--brand-soft) hover:text-(--brand-ink) rounded-lg transition-colors">
              {{ link.label }}
            </a>
            <a :href="telLink" class="mt-4 w-full inline-flex items-center justify-center py-4 bg-(--brand) text-white font-bold rounded-xl shadow-lg active:scale-95">
              Call {{ business.phone }}
            </a>
          </nav>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section id="home" class="relative overflow-hidden pt-12 pb-20 sm:pt-20 sm:pb-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-12 gap-12 lg:items-center">
          <div class="lg:col-span-7 max-w-2xl">
            <UBadge color="neutral" variant="soft" class="mb-6 font-semibold tracking-wider uppercase text-xs px-3 py-1">
              {{ business.category }}
            </UBadge>
            <h1 class="text-4xl sm:text-6xl font-serif font-bold text-zinc-900 leading-[1.1] mb-6">
              Infinity Salon <span class="block text-(--brand-ink)">Islamabad</span>
            </h1>
            <p class="text-lg sm:text-xl text-zinc-600 mb-10 leading-relaxed max-w-xl">
              Professional artistry for hair and nails in the heart of F-6 Markaz. Experience specialized treatments from Islamabad's top stylists.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4">
              <a :href="telLink" class="inline-flex items-center justify-center px-8 py-4 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-2xl transition-all shadow-lg hover:shadow-xl active:scale-95 group">
                Call to Book Appointment
                <UIcon name="i-lucide-arrow-right" class="ml-2 size-5 transition-transform group-hover:translate-x-1" />
              </a>
              <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-8 py-4 bg-white border-2 border-zinc-100 hover:border-(--brand-soft) hover:bg-zinc-50 text-zinc-700 font-bold rounded-2xl transition-all active:scale-95">
                <UIcon name="i-lucide-map-pin" class="mr-2 size-5 text-(--brand)" />
                Get Directions
              </a>
            </div>

            <div class="mt-10 flex items-center gap-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <p class="text-sm font-medium text-zinc-500">
                <span class="text-zinc-900 font-bold">{{ business.rating }} Rating</span> from {{ business.reviewCount }} happy guests
              </p>
            </div>
          </div>

          <div class="lg:col-span-5 relative">
            <div class="relative z-10 aspect-[3/4] rounded-3xl overflow-hidden shadow-2xl ring-1 ring-black/5">
              <img 
                :src="business.thumbnail" 
                :alt="`${business.title} Interior`"
                class="w-full h-full object-cover"
                width="1200"
                height="1600"
                loading="eager"
                fetchpriority="high"
                decoding="async"
                referrerpolicy="no-referrer"
                @error="(e: any) => e.target.parentElement.style.display = 'none'"
              />
            </div>
            <!-- Decorative Elements -->
            <div class="absolute -top-6 -right-6 size-32 bg-(--brand-soft) rounded-full -z-10 blur-2xl"></div>
            <div class="absolute -bottom-10 -left-10 size-48 bg-rose-100/50 rounded-full -z-10 blur-3xl"></div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-zinc-50 border-y border-zinc-100 py-10">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-if="todayWeekday" class="flex flex-col gap-1">
              <span class="text-xs font-bold text-zinc-400 uppercase tracking-widest">Today's Hours</span>
              <span class="text-base font-semibold text-zinc-900">{{ business.hours[todayWeekday as keyof typeof business.hours]?.[0] || '11 AM–7:30 PM' }}</span>
            </div>
            <div class="flex flex-col gap-1">
              <span class="text-xs font-bold text-zinc-400 uppercase tracking-widest">Location</span>
              <span class="text-base font-semibold text-zinc-900">F-6 Markaz, Islamabad</span>
            </div>
            <div class="flex flex-col gap-1">
              <span class="text-xs font-bold text-zinc-400 uppercase tracking-widest">Reviews</span>
              <span class="text-base font-semibold text-zinc-900">600+ Google Reviews</span>
            </div>
            <div class="flex flex-col gap-1">
              <span class="text-xs font-bold text-zinc-400 uppercase tracking-widest">Specialty</span>
              <span class="text-base font-semibold text-zinc-900">Hair & Nail Artistry</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900 mb-4">Our Services</h2>
            <p class="text-zinc-600 text-lg">Specialized beauty care delivered by a professional team with years of experience in Islamabad's premier salon circle.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="service in services" :key="service.name" class="p-8 bg-white border border-zinc-100 rounded-3xl shadow-sm hover:shadow-md transition-all hover:border-(--brand-soft) group">
              <div class="size-12 bg-(--brand-soft) text-(--brand-ink) rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900 mb-3">{{ service.name }}</h3>
              <p class="text-zinc-500 leading-relaxed">{{ service.description }}</p>
            </div>
            <!-- Booking Card -->
            <div class="p-8 bg-(--brand) text-white rounded-3xl shadow-xl flex flex-col justify-center">
              <h3 class="text-2xl font-bold mb-4">Ready for your transformation?</h3>
              <p class="text-white/80 mb-8">Call us to secure your preferred time slot with Shiza, Mishal, or Kainat.</p>
              <a :href="telLink" class="w-full py-4 bg-white text-(--brand-ink) font-bold rounded-xl text-center hover:bg-zinc-50 transition-colors">
                Call Now
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section class="py-24 bg-zinc-50">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="max-w-xl">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900 mb-4">Guest Gallery</h2>
              <p class="text-zinc-600">Real results shared by our guests from their visits to Infinity Salon.</p>
            </div>
            <p class="text-sm font-medium text-zinc-400">Photos shared by guests on Google</p>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="aspect-square rounded-2xl overflow-hidden group shadow-sm bg-zinc-200">
              <img 
                :src="img.url" 
                :alt="img.alt"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                width="400"
                height="400"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                @error="(e: any) => e.target.parentElement.style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-12 gap-16 items-start">
            <div class="lg:col-span-4 sticky top-32">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900 mb-6">Guest Reviews</h2>
              <div class="p-8 bg-white rounded-3xl border border-zinc-100 shadow-sm">
                <div class="text-center mb-8">
                  <div class="text-5xl font-bold text-zinc-900 mb-2">{{ business.rating }}</div>
                  <div class="flex justify-center text-amber-400 gap-1 mb-2">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
                  </div>
                  <div class="text-sm text-zinc-400 font-medium uppercase tracking-widest">Based on {{ business.reviewCount }} reviews</div>
                </div>
                <!-- Distribution -->
                <div class="space-y-3">
                  <div v-for="score in [5, 4, 3, 2, 1]" :key="score" class="flex items-center gap-4 text-sm">
                    <span class="w-2 font-bold text-zinc-600">{{ score }}</span>
                    <div class="flex-1 h-2 bg-zinc-100 rounded-full overflow-hidden">
                      <div 
                        class="h-full bg-amber-400 rounded-full" 
                        :style="{ width: `${(Number(business.reviewsPerRating[score.toString() as keyof typeof business.reviewsPerRating]) / business.reviewCount) * 100}%` }"
                      ></div>
                    </div>
                    <span class="w-8 text-zinc-400 text-right">{{ business.reviewsPerRating[score.toString() as keyof typeof business.reviewsPerRating] }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-8">
              <div class="space-y-8">
                <article v-for="review in business.reviews" :key="review.name" class="p-8 bg-white border border-zinc-100 rounded-3xl shadow-sm flex flex-col sm:flex-row gap-6">
                  <UAvatar 
                    :src="review.avatar" 
                    :alt="review.name" 
                    size="lg"
                    class="ring-2 ring-zinc-50 shrink-0"
                  />
                  <div class="flex-1">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
                      <div>
                        <h3 class="font-bold text-zinc-900 text-lg">{{ review.name }}</h3>
                        <div class="flex text-amber-400 gap-0.5">
                          <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-4', i <= review.rating ? 'fill-current' : 'opacity-20']" />
                        </div>
                      </div>
                      <time :datetime="review.publishedAt" class="text-xs font-semibold text-zinc-400 uppercase tracking-wider">
                        {{ formatDate(review.publishedAt) }}
                      </time>
                    </div>
                    <p class="text-zinc-600 leading-relaxed whitespace-pre-line text-pretty italic">
                      "{{ review.text }}"
                    </p>
                  </div>
                </article>
              </div>
              <div class="mt-12 text-center">
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center text-(--brand-ink) font-bold hover:underline gap-2">
                  Read all {{ business.reviewCount }} reviews on Google
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="bg-zinc-900 rounded-[2.5rem] overflow-hidden shadow-2xl">
            <div class="grid lg:grid-cols-2">
              <div class="p-10 sm:p-20 flex flex-col justify-center">
                <h2 class="text-3xl sm:text-5xl font-serif font-bold text-white mb-8">Visit Us</h2>
                <div class="space-y-10">
                  <div class="flex items-start gap-6">
                    <div class="size-12 bg-zinc-800 rounded-2xl flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                    </div>
                    <div>
                      <h3 class="text-white font-bold text-xl mb-2">Location</h3>
                      <p class="text-zinc-400 leading-relaxed max-w-sm">
                        {{ business.address }}
                      </p>
                      <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="mt-4 inline-flex items-center text-(--brand) font-bold hover:text-rose-400">
                        Get Directions
                        <UIcon name="i-lucide-arrow-right" class="ml-2 size-4" />
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-6">
                    <div class="size-12 bg-zinc-800 rounded-2xl flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                    </div>
                    <div>
                      <h3 class="text-white font-bold text-xl mb-2">Book by Phone</h3>
                      <p class="text-zinc-400 leading-relaxed">Call to reserve your session.</p>
                      <a :href="telLink" class="mt-2 block text-3xl font-serif font-bold text-white hover:text-(--brand) transition-colors">
                        {{ business.phone }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-6">
                    <div class="size-12 bg-zinc-800 rounded-2xl flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                    </div>
                    <div>
                      <h3 class="text-white font-bold text-xl mb-2">Opening Hours</h3>
                      <div class="grid grid-cols-2 gap-x-12 gap-y-1 text-zinc-400 text-sm">
                        <span v-for="(times, day) in business.hours" :key="day" class="flex flex-col">
                          <span :class="['font-bold', todayWeekday === day ? 'text-(--brand)' : 'text-zinc-300']">{{ day }}</span>
                          <span>{{ times[0] }}</span>
                        </span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div class="h-[400px] lg:h-auto min-h-[500px] relative bg-zinc-800 grayscale invert opacity-90 contrast-125">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  class="border-none"
                  allowfullscreen
                  loading="lazy"
                  :title="`Map showing ${business.title}`"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div class="absolute inset-0 pointer-events-none ring-1 ring-white/10 inset-px rounded-sm"></div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-50 border-t border-zinc-100 pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2">
            <a href="#home" class="text-2xl font-serif font-bold text-zinc-900 mb-6 block">
              {{ business.title }}
            </a>
            <p class="text-zinc-500 max-w-sm mb-8 leading-relaxed">
              Experience the finest in hair styling and nail care in Islamabad. Our talented artists bring years of expertise to every treatment.
            </p>
            <div class="flex gap-4">
              <a :href="telLink" class="size-10 bg-white border border-zinc-200 rounded-full flex items-center justify-center text-zinc-600 hover:bg-(--brand) hover:text-white transition-all shadow-sm">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
              <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="size-10 bg-white border border-zinc-200 rounded-full flex items-center justify-center text-zinc-600 hover:bg-(--brand) hover:text-white transition-all shadow-sm">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </a>
            </div>
          </div>

          <div>
            <h4 class="font-bold text-zinc-900 mb-6 uppercase tracking-widest text-xs">Quick Links</h4>
            <nav class="flex flex-col gap-4">
              <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-zinc-600 hover:text-(--brand-ink)">
                {{ link.label }}
              </a>
            </nav>
          </div>

          <div>
            <h4 class="font-bold text-zinc-900 mb-6 uppercase tracking-widest text-xs">Contact Information</h4>
            <address class="not-italic text-sm text-zinc-600 flex flex-col gap-4">
              <p class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-zinc-400" />
                {{ business.address }}
              </p>
              <p class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-zinc-400" />
                {{ business.phone }}
              </p>
              <p class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-4 shrink-0 text-zinc-400" />
                Open Daily · 11 AM–7:30 PM
              </p>
            </address>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-200 flex flex-col md:flex-row items-center justify-between gap-6 text-sm font-medium text-zinc-400">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-zinc-600">View on Google Maps</a>
            <span class="hidden md:block">|</span>
            <span>F-6 Markaz, Islamabad</span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Inter:wght@400;500;600;700&display=swap');

:root {
  font-family: 'Inter', sans-serif;
}

.font-serif {
  font-family: 'Playfair Display', serif;
}
</style>
