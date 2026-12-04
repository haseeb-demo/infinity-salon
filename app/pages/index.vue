<script setup lang="ts">
import { computed } from 'vue'

// Business Data Source
const business = {
  title: "Infinity Salon",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "First Floor, Infinity Salon, Super Market, 6-C, Block F6c F 6 Markaz F-6, Islamabad, 44000, Pakistan",
  phone: "+92 332 5599944",
  review_count: 619,
  review_rating: 4.8,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdwx7WiKKZP2UDNhHcbhZSuj4UZbaFyQq8YJPf_3D8WcXH85eg7Fw-BYkTFe0tUaXb1i7Rkc66JoruGYsCevJRCUEZCiJzdeKeF1YcmkkcCUYfL1UCgCtavp6L0i8DEVHmwuRwKO2cAIEEC=w408-h544-k-no",
  open_hours: {
    "Monday": ["11:00 AM–7:30 PM"],
    "Tuesday": ["11:00 AM–7:30 PM"],
    "Wednesday": ["11:00 AM–7:30 PM"],
    "Thursday": ["11:00 AM–7:30 PM"],
    "Friday": ["11:00 AM–7:30 PM"],
    "Saturday": ["11:00 AM–7:30 PM"],
    "Sunday": ["11:00 AM–7:30 PM"]
  },
  user_reviews: [
    {
      "Name": "Sania Ayaz",
      "Rating": 5,
      "Description": "Had an amazing experience at Infinity Salon! I got my protein treatment, haircut, and blow-dry done by Shiza, and I couldn't be happier with the results. She was so professional, talented, and attentive throughout the process.",
      "When": "3 weeks ago"
    },
    {
      "Name": "Maham Khalid",
      "Rating": 5,
      "Description": "Ms Kainat here is THE BEST hairstylist. I don't trust many people with my hair but she is absolutely amazing!! Gotten it dyed twice and cut/styled many many times. She works very well with curly hair <3",
      "When": "3 months ago"
    },
    {
      "Name": "Kinza",
      "Rating": 5,
      "Description": "Got my gel nails done on my own natural nails by Sneha. She did a phenomenal job, such a sweet girl, was so cooperative in letting me decide what I wanted.",
      "When": "4 months ago"
    },
    {
      "Name": "ramin khan",
      "Rating": 5,
      "Description": "kainat did my layered haircut, and i absolutely loved it. she listened carefully to all my requests. i also got a pedicure from rida, and it was amazing, very thorough, relaxing.",
      "When": "10 months ago"
    }
  ],
  latitude: 33.730099599999996,
  longitude: 73.0768921,
  link: "https://www.google.com/maps/place/Infinity+Salon/data=!4m7!3m6!1s0x38dfbfb5bc402af3:0x68bea81d975b6d82!8m2!3d33.7300996!4d73.0768921!16s%2Fg%2F11rmjg2dn2!19sChIJ8ypAvLW_3zgRgm1blx2ovmg?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1"
}

// SEO
useSeoMeta({
  title: `${business.title} | Premium ${business.category} in Islamabad`,
  description: `Experience luxury beauty services at ${business.title} in Islamabad. Expert haircuts, protein treatments, nail art, and pedicures with a 4.8-star rating.`,
  ogTitle: business.title,
  ogDescription: `Premium ${business.category} services in F-6 Markaz, Islamabad.`,
  ogImage: business.thumbnail,
})

// MANDATORY: Never remove or modify this call.
defineOgImage('BusinessInfo.takumi', {}, {
  key: 'og',
  width: 1200,
  height: 630,
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800,
})

// Computed values
const services = [
  { title: 'Hair Styling & Cutting', description: 'Expert layered cuts, styling for curly hair, and professional blow-drys.', icon: 'i-lucide-scissors' },
  { title: 'Protein Treatments', description: 'Advanced hair care solutions and coloring for healthy, vibrant hair.', icon: 'i-lucide-sparkles' },
  { title: 'Nail Art & Care', description: 'Acrylics, gel nails on natural nails, and detailed nail artistry.', icon: 'i-lucide-hand' },
  { title: 'Spa & Pedicure', description: 'Relaxing, thorough pedicures and spa treatments for ultimate rejuvenation.', icon: 'i-lucide-flower-2' }
]

const specialists = [
  { name: 'Kainat', role: 'Senior Hairstylist (Curly Hair Expert)' },
  { name: 'Shiza', role: 'Hair Treatment Specialist' },
  { name: 'Mishal', role: 'Nail Technician' },
  { name: 'Sneha', role: 'Nail Artist' }
]

const currentYear = new Date().getFullYear()

const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => { isMobileMenuOpen.value = !isMobileMenuOpen.value }

const scrollTo = (id: string) => {
  isMobileMenuOpen.value = false
  const el = document.getElementById(id)
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-gray-900 selection:bg-rose-100 selection:text-rose-900">
    <!-- Navigation -->
    <header class="sticky top-0 z-50 border-b border-gray-100 bg-white/80 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-rose-600 sm:text-2xl uppercase">{{ business.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden items-center gap-8 md:flex">
          <button @click="scrollTo('services')" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Services</button>
          <button @click="scrollTo('about')" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">About</button>
          <button @click="scrollTo('reviews')" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Reviews</button>
          <button @click="scrollTo('contact')" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Contact</button>
          <UButton
            icon="i-lucide-phone"
            size="md"
            color="rose"
            variant="solid"
            :to="`tel:${business.phone}`"
            class="rounded-full shadow-sm hover:shadow-rose-100 transition-all"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Nav Toggle -->
        <div class="md:hidden">
          <UButton
            :icon="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'"
            variant="ghost"
            color="gray"
            @click="toggleMobileMenu"
          />
        </div>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-y-1 opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-1 opacity-0"
      >
        <div v-if="isMobileMenuOpen" class="absolute inset-x-0 top-full bg-white px-4 py-6 shadow-xl md:hidden border-t border-gray-50">
          <div class="flex flex-col gap-4">
            <button @click="scrollTo('services')" class="text-lg font-medium text-gray-900 px-2 py-1">Services</button>
            <button @click="scrollTo('about')" class="text-lg font-medium text-gray-900 px-2 py-1">About</button>
            <button @click="scrollTo('reviews')" class="text-lg font-medium text-gray-900 px-2 py-1">Reviews</button>
            <button @click="scrollTo('contact')" class="text-lg font-medium text-gray-900 px-2 py-1">Contact</button>
            <hr class="border-gray-100" />
            <UButton
              block
              icon="i-lucide-phone"
              size="xl"
              color="rose"
              variant="solid"
              :to="`tel:${business.phone}`"
            >
              Call {{ business.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gray-50 py-16 sm:py-24 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="relative z-10 text-center lg:text-left">
              <UBadge color="rose" variant="subtle" size="lg" class="mb-6 rounded-full px-4">
                Top Rated {{ business.category }}
              </UBadge>
              <h1 class="text-4xl font-extrabold tracking-tight text-gray-900 sm:text-6xl">
                Elevate Your Natural <span class="text-rose-600">Beauty</span>
              </h1>
              <p class="mt-6 text-lg leading-8 text-gray-600 max-w-xl mx-auto lg:mx-0">
                Islamabad's premier destination for luxury hair treatments, professional styling, and exquisite nail care. Experience high-end service in a beautiful, welcoming ambience.
              </p>
              <div class="mt-10 flex flex-wrap items-center justify-center gap-4 lg:justify-start">
                <UButton
                  size="xl"
                  color="rose"
                  variant="solid"
                  :to="`tel:${business.phone}`"
                  class="rounded-full px-8 shadow-lg shadow-rose-100 hover:scale-105 transition-transform"
                >
                  Book Appointment
                </UButton>
                <div class="flex items-center gap-3 text-sm font-medium text-gray-700">
                  <div class="flex text-rose-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="h-5 w-5 fill-current" />
                  </div>
                  <span>{{ business.review_rating }} ({{ business.review_count }}+ Reviews)</span>
                </div>
              </div>
            </div>
            <div class="relative flex justify-center">
              <div class="relative w-full max-w-md overflow-hidden rounded-3xl shadow-2xl lg:max-w-lg">
                <img
                  :src="business.thumbnail"
                  :alt="business.title"
                  class="aspect-[3/4] w-full object-cover transition-transform duration-700 hover:scale-105"
                  loading="eager"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Trust Badges -->
      <section class="border-y border-gray-100 bg-white py-12">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-bold text-gray-900">{{ business.review_rating }}</span>
              <span class="text-sm font-medium text-gray-500">Google Rating</span>
            </div>
            <div class="flex flex-col items-center text-center border-l border-gray-100">
              <span class="text-3xl font-bold text-gray-900">{{ business.review_count }}</span>
              <span class="text-sm font-medium text-gray-500">Happy Clients</span>
            </div>
            <div class="flex flex-col items-center text-center border-l border-gray-100">
              <span class="text-3xl font-bold text-gray-900">Expert</span>
              <span class="text-sm font-medium text-gray-500">Beauty Staff</span>
            </div>
            <div class="flex flex-col items-center text-center border-l border-gray-100">
              <span class="text-3xl font-bold text-gray-900">Premium</span>
              <span class="text-sm font-medium text-gray-500">Experience</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="bg-white py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Our Specializations</h2>
            <p class="mt-4 text-lg text-gray-600">Tailored beauty services designed for your unique style.</p>
          </div>
          <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <div
              v-for="service in services"
              :key="service.title"
              class="group relative flex flex-col items-start gap-4 rounded-2xl border border-gray-100 bg-gray-50 p-8 transition-all hover:bg-white hover:shadow-xl"
            >
              <div class="rounded-xl bg-rose-50 p-3 text-rose-600 transition-colors group-hover:bg-rose-600 group-hover:text-white">
                <UIcon :name="service.icon" class="h-8 w-8" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">{{ service.title }}</h3>
              <p class="text-sm leading-relaxed text-gray-600">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Meet the Experts -->
      <section id="about" class="bg-gray-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-16 lg:grid-cols-2">
            <div class="order-2 lg:order-1">
              <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl mb-6">Experience Infinity</h2>
              <p class="text-lg text-gray-600 mb-8 leading-relaxed">
                Located in the heart of Islamabad's Super Market, Infinity Salon offers a sanctuary of beauty and relaxation. Our team of highly professional and talented specialists understands exactly what you want, delivering results that leave you feeling amazing and confident.
              </p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div v-for="expert in specialists" :key="expert.name" class="flex items-center gap-4 bg-white p-4 rounded-xl border border-gray-100">
                  <div class="h-12 w-12 rounded-full bg-rose-100 flex items-center justify-center text-rose-600 font-bold">
                    {{ expert.name[0] }}
                  </div>
                  <div>
                    <p class="font-bold text-gray-900">{{ expert.name }}</p>
                    <p class="text-xs text-gray-500 uppercase tracking-wider">{{ expert.role }}</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <div class="overflow-hidden rounded-2xl shadow-lg">
                  <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLcPvsPQJZdGr3Vu6ZUJEjd6F2l15eHKEXhyiVd0dtCrZdNjgJsQ429VzVd3rurVMtgRG-QVN79WCz1AANQjj_07QNxhnLKr75jGvtaT9TBqrFfBj6xuaeRhqyRy2YJouM56jpg3r7dX4sx0=k-no" alt="Salon Nails" class="w-full object-cover" />
                </div>
                <div class="bg-rose-600 p-8 rounded-2xl text-white text-center">
                  <p class="text-4xl font-bold">100%</p>
                  <p class="text-sm font-medium">Customer Focus</p>
                </div>
              </div>
              <div class="space-y-4">
                <div class="bg-gray-900 p-8 rounded-2xl text-white text-center">
                  <UIcon name="i-lucide-award" class="h-10 w-10 mx-auto mb-2 text-rose-400" />
                  <p class="text-lg font-bold">Premium Quality</p>
                </div>
                <div class="overflow-hidden rounded-2xl shadow-lg">
                  <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLdPRintBp7HGuJSjSq30YOuF5GvsVc8ytoiM84tJ_I7XmWdjwjIj2l4Ax8RNdQrQPaxlYMn7iWTLRu6sw1qJCja_3kGmwHskz-j13414KQqPgZasRaDfdSvBs_IaRRH2X1yEAlFIrBRoRWH=k-no" alt="Salon Hair" class="w-full object-cover" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="bg-white py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 flex flex-col items-center justify-between gap-6 md:flex-row md:items-end">
            <div class="text-center md:text-left">
              <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">What Our Clients Say</h2>
              <p class="mt-4 text-lg text-gray-600">Join over 600+ satisfied customers who trust Infinity Salon.</p>
            </div>
            <div class="flex items-center gap-4 rounded-2xl border border-gray-100 p-6">
              <div class="text-center">
                <p class="text-3xl font-bold text-gray-900">{{ business.review_rating }}</p>
                <div class="flex text-rose-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="h-4 w-4 fill-current" />
                </div>
              </div>
              <div class="h-10 w-px bg-gray-100" />
              <p class="text-sm text-gray-500">Based on 619 Google Reviews</p>
            </div>
          </div>

          <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div
              v-for="review in business.user_reviews"
              :key="review.Name"
              class="flex flex-col justify-between rounded-2xl border border-gray-100 bg-gray-50 p-8 transition-all hover:border-rose-100 hover:shadow-lg"
            >
              <div>
                <div class="mb-4 flex items-center justify-between">
                  <div class="flex text-rose-500">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="h-4 w-4 fill-current" />
                  </div>
                  <span class="text-xs font-medium text-gray-400">{{ review.When }}</span>
                </div>
                <p class="text-gray-700 italic leading-relaxed">"{{ review.Description }}"</p>
              </div>
              <div class="mt-8 flex items-center gap-3">
                <div class="h-10 w-10 rounded-full bg-gray-200 flex items-center justify-center font-bold text-gray-500">
                  {{ review.Name[0] }}
                </div>
                <span class="font-bold text-gray-900">{{ review.Name }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Map -->
      <section class="bg-gray-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2">
            <!-- Hours -->
            <div class="rounded-3xl bg-white p-8 shadow-sm border border-gray-100">
              <div class="mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="h-6 w-6 text-rose-600" />
                <h2 class="text-2xl font-bold text-gray-900">Opening Hours</h2>
              </div>
              <div class="space-y-4">
                <div v-for="(hours, day) in business.open_hours" :key="day" class="flex justify-between border-b border-gray-50 pb-4 last:border-0 last:pb-0">
                  <span class="font-medium text-gray-600">{{ day }}</span>
                  <span class="font-semibold text-gray-900">{{ hours[0] }}</span>
                </div>
              </div>
            </div>

            <!-- Location -->
            <div id="contact" class="flex flex-col justify-between rounded-3xl bg-gray-900 p-8 text-white shadow-2xl">
              <div>
                <div class="mb-8 flex items-center gap-3">
                  <UIcon name="i-lucide-map-pin" class="h-6 w-6 text-rose-400" />
                  <h2 class="text-2xl font-bold">Visit Us</h2>
                </div>
                <p class="text-lg text-gray-300 leading-relaxed">
                  {{ business.address }}
                </p>
                <div class="mt-8 space-y-4">
                  <div class="flex items-center gap-4 group">
                    <div class="h-10 w-10 rounded-full bg-white/10 flex items-center justify-center group-hover:bg-rose-600 transition-colors">
                      <UIcon name="i-lucide-phone" class="h-5 w-5" />
                    </div>
                    <a :href="`tel:${business.phone}`" class="text-xl font-bold hover:text-rose-400 transition-colors">{{ business.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="mt-12">
                <UButton
                  block
                  size="xl"
                  color="white"
                  variant="solid"
                  :to="business.link"
                  target="_blank"
                  icon="i-lucide-navigation"
                  class="rounded-xl font-bold"
                >
                  Get Directions on Google Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Final CTA -->
      <section class="relative isolate overflow-hidden bg-white py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="relative overflow-hidden rounded-3xl bg-rose-600 px-6 py-16 shadow-2xl sm:px-16 md:py-24 text-center">
            <h2 class="mx-auto max-w-2xl text-3xl font-bold tracking-tight text-white sm:text-4xl">
              Ready to look and feel your best?
            </h2>
            <p class="mx-auto mt-6 max-w-xl text-lg leading-8 text-rose-100">
              Book your appointment today and join the hundreds of clients who trust Infinity Salon for their beauty transformation.
            </p>
            <div class="mt-10 flex flex-col sm:flex-row items-center justify-center gap-6">
              <UButton
                size="xl"
                color="white"
                variant="solid"
                :to="`tel:${business.phone}`"
                class="rounded-full px-10 py-4 font-bold text-rose-600 hover:scale-105 transition-transform"
              >
                Call to Book Appointment
              </UButton>
              <a :href="business.link" target="_blank" class="text-sm font-semibold leading-6 text-white hover:text-rose-100">
                View on Google Maps <span aria-hidden="true">→</span>
              </a>
            </div>
            <!-- Decorative circle -->
            <div class="absolute -top-24 -right-24 h-64 w-64 rounded-full bg-rose-500/20 blur-3xl"></div>
            <div class="absolute -bottom-24 -left-24 h-64 w-64 rounded-full bg-rose-700/20 blur-3xl"></div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-gray-100 pt-16 pb-8">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="lg:col-span-1">
            <span class="text-xl font-bold text-rose-600 uppercase">{{ business.title }}</span>
            <p class="mt-4 text-sm text-gray-500 leading-relaxed">
              Premium beauty and hair services in F-6 Markaz, Islamabad. Excellence in hair styling, treatments, and nail artistry.
            </p>
          </div>
          <div>
            <h3 class="text-sm font-bold text-gray-900 uppercase tracking-widest mb-6">Quick Links</h3>
            <ul class="space-y-4 text-sm font-medium text-gray-500">
              <li><button @click="scrollTo('services')" class="hover:text-rose-600 transition-colors">Services</button></li>
              <li><button @click="scrollTo('about')" class="hover:text-rose-600 transition-colors">About Us</button></li>
              <li><button @click="scrollTo('reviews')" class="hover:text-rose-600 transition-colors">Client Reviews</button></li>
              <li><button @click="scrollTo('contact')" class="hover:text-rose-600 transition-colors">Location</button></li>
            </ul>
          </div>
          <div>
            <h3 class="text-sm font-bold text-gray-900 uppercase tracking-widest mb-6">Contact</h3>
            <ul class="space-y-4 text-sm text-gray-500">
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="h-4 w-4 text-rose-600" />
                <a :href="`tel:${business.phone}`" class="hover:text-rose-600">{{ business.phone }}</a>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="h-4 w-4 text-rose-600 mt-0.5" />
                <span>{{ business.address }}</span>
              </li>
            </ul>
          </div>
          <div>
            <h3 class="text-sm font-bold text-gray-900 uppercase tracking-widest mb-6">Reviews</h3>
            <div class="flex flex-col gap-2">
              <div class="flex items-center gap-2">
                <span class="text-2xl font-bold text-gray-900">{{ business.review_rating }}</span>
                <div class="flex text-rose-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="h-3 w-3 fill-current" />
                </div>
              </div>
              <p class="text-xs text-gray-400">Trusted by {{ business.review_count }}+ people in Islamabad</p>
            </div>
          </div>
        </div>
        <div class="mt-16 pt-8 border-t border-gray-50 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-gray-400">
          <p>© {{ currentYear }} {{ business.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a :href="business.link" target="_blank" class="hover:text-rose-600">Google Maps</a>
            <span class="text-gray-200">|</span>
            <span>Premium Beauty Salon</span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Smooth scrolling for the whole page */
html {
  scroll-behavior: smooth;
}

/* Custom focus styles for better accessibility */
button:focus-visible, a:focus-visible {
  outline: 2px solid theme('colors.rose.500');
  outline-offset: 2px;
}
</style>
