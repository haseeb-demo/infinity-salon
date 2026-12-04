<script setup lang="ts">
/**
 * Business Landing Page: Infinity Salon
 * Generated with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

// --- Business Data ---
const business = {
  title: "Infinity Salon",
  category: "Beauty salon",
  description: "Infinity Salon is a premium beauty destination in Islamabad, offering expert hair styling, professional nail artistry, and luxury beauty treatments. Located in the heart of F-6 Markaz, we pride ourselves on delivering a personalized experience that enhances your natural beauty.",
  phone: "+92 332 5599944",
  address: "First Floor, Infinity Salon, Super Market, 6-C, Block F6c F 6 Markaz F-6, Islamabad, 44000, Pakistan",
  rating: 4.8,
  reviewCount: 619,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdwx7WiKKZP2UDNhHcbhZSuj4UZbaFyQq8YJPf_3D8WcXH85eg7Fw-BYkTFe0tUaXb1i7Rkc66JoruGYsCevJRCUEZCiJzdeKeF1YcmkkcCUYfL1UCgCtavp6L0i8DEVHmwuRwKO2cAIEEC=w408-h544-k-no",
  hours: {
    "Monday": "11:00 AM – 7:30 PM",
    "Tuesday": "11:00 AM – 7:30 PM",
    "Wednesday": "11:00 AM – 7:30 PM",
    "Thursday": "11:00 AM – 7:30 PM",
    "Friday": "11:00 AM – 7:30 PM",
    "Saturday": "11:00 AM – 7:30 PM",
    "Sunday": "11:00 AM – 7:30 PM"
  },
  location: {
    lat: 33.7300996,
    lng: 73.0768921,
    mapsLink: "https://www.google.com/maps/place/Infinity+Salon/data=!4m7!3m6!1s0x38dfbfb5bc402af3:0x68bea81d975b6d82!8m2!3d33.7300996!4d73.0768921"
  },
  reviews: [
    {
      name: "Sania Ayaz",
      rating: 5,
      text: "Had an amazing experience at Infinity Salon! I got my protein treatment, haircut, and blow-dry done by Shiza, and I couldn't be happier with the results. My hair feels amazing, and I absolutely love the final look!",
      avatar: "https://lh3.googleusercontent.com/a-/ALV-UjVfQlws49XUQ5PTiXx12cVgD8ukoJs3egdzbzgm23Nb0vFd-S6N=s120-c-rp-mo-br100"
    },
    {
      name: "Maham Khalid",
      rating: 5,
      text: "Ms Kainat here is THE BEST hairstylist. I don't trust many people with my hair but she is absolutely amazing!! Gotten it dyed twice and cut/styled many many times. She works very well with curly hair.",
      avatar: "https://lh3.googleusercontent.com/a-/ALV-UjVoDGe0c0ak7MhWFoN3KzjYeWqa_A1OrJNMkPXmRNDZtDTTbpdu-w=s120-c-rp-mo-ba12-br100"
    },
    {
      name: "Kinza",
      rating: 5,
      text: "Got my gel nails done on my own natural nails by Sneha. She did a phenomenal job, such a sweet girl, was so cooperative in letting me decide what I wanted.",
      avatar: "https://lh3.googleusercontent.com/a/ACg8ocJiSziHcWvhsf7qCwQNg0-Bzg4FfXL7C75dQpBqgLE8INu2Ow=s120-c-rp-mo-br100"
    }
  ],
  services: [
    { title: "Hair Styling", desc: "Expert cuts, layered styling, and professional blow-dries tailored to your hair type.", icon: "i-lucide-scissors" },
    { title: "Hair Treatments", desc: "Premium protein treatments and coloring services using high-quality products.", icon: "i-lucide-sparkles" },
    { title: "Nail Artistry", desc: "Specialized gel nails, acrylics, and natural nail care by talented technicians.", icon: "i-lucide-palette" },
    { title: "Professional Makeup", desc: "Bespoke makeup looks for weddings, parties, and special events.", icon: "i-lucide-flower" },
    { title: "Pedicure & Spa", desc: "Relaxing and thorough foot care treatments for ultimate comfort.", icon: "i-lucide-smile" },
    { title: "Bridal Services", desc: "Comprehensive beauty packages for your most special day.", icon: "i-lucide-gem" }
  ]
};

// --- SEO Metadata ---
useSeoMeta({
  title: `${business.title} | Premium Beauty Salon in Islamabad`,
  description: business.description,
  ogTitle: `${business.title} - Beauty & Hair Care Excellence`,
  ogDescription: business.description,
  ogImage: business.thumbnail,
  twitterCard: 'summary_large_image',
});

// MANDATORY: Never remove or modify this call.
defineOgImage('BusinessInfo.takumi', {}, {
  key: 'og',
  width: 1200,
  height: 630
});

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800
});

// --- Logic & State ---
const isMenuOpen = ref(false);
const scrollY = ref(0);

const handleScroll = () => {
  scrollY.value = window.scrollY;
};

onMounted(() => {
  window.addEventListener('scroll', handleScroll);
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
});

const isHeaderSticky = computed(() => scrollY.value > 50);

const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'Services', href: '#services' },
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
];

const scrollTo = (href: string) => {
  isMenuOpen.value = false;
  const el = document.querySelector(href);
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' });
  }
};

// --- Helper Functions ---
const formatPhoneNumber = (phone: string) => phone.replace(/\s+/g, '');
const getCurrentDay = () => new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date());
const currentDay = getCurrentDay();
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-gray-900 antialiased selection:bg-rose-100 selection:text-rose-900">
    <!-- Navigation -->
    <header 
      :class="[
        'fixed top-0 z-50 w-full transition-all duration-300',
        isHeaderSticky ? 'bg-white/90 py-3 shadow-sm backdrop-blur-md' : 'bg-transparent py-5'
      ]"
    >
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-gray-900 sm:text-2xl">
            INFINITY<span class="text-rose-600">SALON</span>
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden items-center gap-8 md:flex">
          <button 
            v-for="link in navLinks" 
            :key="link.name"
            @click="scrollTo(link.href)"
            class="text-sm font-medium text-gray-600 transition-colors hover:text-rose-600"
          >
            {{ link.name }}
          </button>
          <UButton 
            color="rose" 
            variant="solid" 
            size="md"
            icon="i-lucide-phone"
            :to="`tel:${formatPhoneNumber(business.phone)}`"
            class="rounded-full px-6 font-semibold shadow-rose-100 shadow-lg transition-transform hover:scale-105"
          >
            Book Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <div class="md:hidden">
          <UButton
            color="gray"
            variant="ghost"
            square
            :icon="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'"
            @click="isMenuOpen = !isMenuOpen"
            aria-label="Toggle menu"
          />
        </div>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-y-[-100%] opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-[-100%] opacity-0"
      >
        <div v-if="isMenuOpen" class="absolute inset-x-0 top-full border-b border-gray-100 bg-white p-4 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <button 
              v-for="link in navLinks" 
              :key="link.name"
              @click="scrollTo(link.href)"
              class="flex items-center justify-between rounded-lg p-3 text-base font-medium text-gray-700 hover:bg-rose-50 hover:text-rose-600"
            >
              {{ link.name }}
              <UIcon name="i-lucide-chevron-right" class="h-4 w-4" />
            </button>
            <UButton 
              block
              color="rose" 
              size="lg"
              icon="i-lucide-phone"
              :to="`tel:${formatPhoneNumber(business.phone)}`"
              class="mt-2 rounded-xl font-bold"
            >
              Call to Book Appointment
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section id="home" class="relative flex min-h-[90vh] items-center overflow-hidden pt-20">
        <div class="absolute inset-0 z-0">
          <div class="absolute inset-0 bg-gradient-to-r from-white via-white/80 to-transparent"></div>
          <img 
            :src="business.thumbnail" 
            alt="Infinity Salon Interior" 
            class="h-full w-full object-cover object-center opacity-60 md:opacity-100 md:ml-[30%] lg:ml-[40%]"
          />
        </div>

        <div class="relative z-10 mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl animate-fade-in-up">
            <div class="mb-4 inline-flex items-center gap-2 rounded-full bg-rose-50 px-3 py-1 text-xs font-semibold tracking-wide text-rose-600 uppercase">
              <UIcon name="i-lucide-sparkles" class="h-3 w-3" />
              Expert Beauty Services
            </div>
            <h1 class="mb-6 text-5xl font-extrabold tracking-tight text-gray-900 sm:text-7xl">
              Unleash Your <br />
              <span class="bg-gradient-to-r from-rose-600 to-pink-500 bg-clip-text text-transparent">Inner Infinity</span>
            </h1>
            <p class="mb-10 text-lg leading-relaxed text-gray-600 sm:text-xl">
              {{ business.description }}
            </p>
            <div class="flex flex-col gap-4 sm:flex-row">
              <UButton 
                size="xl" 
                color="rose" 
                class="rounded-full px-8 shadow-rose-200 shadow-xl"
                @click="scrollTo('#services')"
              >
                Our Services
              </UButton>
              <UButton 
                size="xl" 
                variant="ghost" 
                color="gray" 
                class="rounded-full px-8 hover:bg-gray-50"
                :to="`tel:${formatPhoneNumber(business.phone)}`"
              >
                Contact Styling Team
              </UButton>
            </div>

            <!-- Trust Badges -->
            <div class="mt-12 flex flex-wrap items-center gap-8 border-t border-gray-100 pt-8">
              <div class="flex flex-col">
                <span class="text-2xl font-bold text-gray-900">{{ business.rating }}</span>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="h-4 w-4 fill-current" />
                </div>
                <span class="text-xs font-medium text-gray-500 uppercase tracking-tighter mt-1">{{ business.reviewCount }} Google Reviews</span>
              </div>
              <div class="h-10 w-px bg-gray-100"></div>
              <div class="flex flex-col">
                <span class="text-2xl font-bold text-gray-900">10+</span>
                <span class="text-xs font-medium text-gray-500 uppercase tracking-tighter">Professional Stylists</span>
              </div>
              <div class="h-10 w-px bg-gray-100"></div>
              <div class="flex flex-col">
                <span class="text-2xl font-bold text-gray-900">Islamabad</span>
                <span class="text-xs font-medium text-gray-500 uppercase tracking-tighter">F-6 Markaz Location</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Grid -->
      <section id="services" class="bg-gray-50 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 text-center">
            <h2 class="mb-4 text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Artistry & Care</h2>
            <p class="mx-auto max-w-2xl text-lg text-gray-600">
              We combine passion with precision to provide a wide range of premium salon services tailored just for you.
            </p>
          </div>

          <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div 
              v-for="service in business.services" 
              :key="service.title"
              class="group relative overflow-hidden rounded-3xl bg-white p-8 shadow-sm ring-1 ring-gray-100 transition-all duration-300 hover:-translate-y-1 hover:shadow-xl"
            >
              <div class="mb-6 flex h-14 w-14 items-center justify-center rounded-2xl bg-rose-50 text-rose-600 transition-colors group-hover:bg-rose-600 group-hover:text-white">
                <UIcon :name="service.icon" class="h-7 w-7" />
              </div>
              <h3 class="mb-3 text-xl font-bold text-gray-900">{{ service.title }}</h3>
              <p class="text-gray-600 leading-relaxed">{{ service.desc }}</p>
              <div class="mt-6 flex items-center text-sm font-semibold text-rose-600 transition-opacity opacity-0 group-hover:opacity-100">
                Learn More <UIcon name="i-lucide-arrow-right" class="ml-2 h-4 w-4" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="overflow-hidden py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-center gap-16 lg:flex-row">
            <div class="relative w-full lg:w-1/2">
              <div class="absolute -top-4 -left-4 h-full w-full rounded-3xl border-2 border-rose-100"></div>
              <img 
                src="https://lh3.googleusercontent.com/grass-cs/AABkmLeDPZgpPtzW9lX4tdxmsys74cCjYVtMbOayblb2xjZYf6AdN5LsNCWSDpb2FUgVsBJPF1P0RkYFu0gQpsf29RwvbcsI9CogM94J9MnHJ5IJjWWHjYg4jTZiKs4YMPjczqdQAaUoTAfasyM=k-no" 
                alt="Salon Work" 
                class="relative h-[500px] w-full rounded-3xl object-cover shadow-2xl"
              />
              <div class="absolute -right-8 -bottom-8 hidden h-32 w-32 items-center justify-center rounded-full bg-rose-600 p-4 text-center text-white shadow-xl sm:flex">
                <p class="text-sm font-bold uppercase tracking-tight">Best in F-6 Markaz</p>
              </div>
            </div>
            <div class="w-full lg:w-1/2">
              <h2 class="mb-6 text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Experience Beauty Beyond Limits</h2>
              <p class="mb-6 text-lg leading-relaxed text-gray-600">
                At Infinity Salon, we believe your hair and skin are the ultimate canvas. Our mission is to provide an oasis of calm where you can escape the daily hustle and emerge feeling confident and renewed.
              </p>
              <p class="mb-8 text-lg leading-relaxed text-gray-600">
                Our team, led by renowned stylists like Ms. Kainat and Ms. Shiza, specializes in modern techniques and personalized consultations to ensure you walk out with the perfect look.
              </p>
              <div class="grid gap-4 sm:grid-cols-2">
                <div class="flex items-center gap-3">
                  <div class="flex h-10 w-10 items-center justify-center rounded-full bg-green-50 text-green-600">
                    <UIcon name="i-lucide-check" class="h-5 w-5" />
                  </div>
                  <span class="font-medium text-gray-700">Expert Colorists</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="flex h-10 w-10 items-center justify-center rounded-full bg-green-50 text-green-600">
                    <UIcon name="i-lucide-check" class="h-5 w-5" />
                  </div>
                  <span class="font-medium text-gray-700">Certified Technicians</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="flex h-10 w-10 items-center justify-center rounded-full bg-green-50 text-green-600">
                    <UIcon name="i-lucide-check" class="h-5 w-5" />
                  </div>
                  <span class="font-medium text-gray-700">Premium Products</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="flex h-10 w-10 items-center justify-center rounded-full bg-green-50 text-green-600">
                    <UIcon name="i-lucide-check" class="h-5 w-5" />
                  </div>
                  <span class="font-medium text-gray-700">Lush Ambience</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Review Section -->
      <section id="reviews" class="bg-gray-50 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 flex flex-col items-center justify-between gap-6 md:flex-row">
            <div>
              <h2 class="mb-2 text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Client Testimonials</h2>
              <p class="text-lg text-gray-600">Hear from our satisfied clients who trust us with their transformation.</p>
            </div>
            <div class="flex items-center gap-4 rounded-2xl bg-white p-6 shadow-sm ring-1 ring-gray-100">
              <div class="text-right">
                <p class="text-2xl font-bold text-gray-900">{{ business.rating }}/5.0</p>
                <p class="text-xs font-semibold text-gray-500 uppercase tracking-widest">Google Rating</p>
              </div>
              <div class="h-10 w-px bg-gray-100"></div>
              <div class="flex -space-x-2">
                <img v-for="(rev, i) in business.reviews" :key="i" :src="rev.avatar" class="h-10 w-10 rounded-full border-2 border-white object-cover" />
              </div>
            </div>
          </div>

          <div class="grid gap-8 md:grid-cols-3">
            <div 
              v-for="review in business.reviews" 
              :key="review.name"
              class="flex flex-col justify-between rounded-3xl bg-white p-8 shadow-sm transition-shadow hover:shadow-lg"
            >
              <div>
                <div class="mb-4 flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="h-5 w-5 fill-current" />
                </div>
                <p class="mb-6 italic text-gray-700 leading-relaxed">"{{ review.text }}"</p>
              </div>
              <div class="flex items-center gap-4">
                <img :src="review.avatar" :alt="review.name" class="h-12 w-12 rounded-full object-cover shadow-sm" />
                <div>
                  <h4 class="font-bold text-gray-900">{{ review.name }}</h4>
                  <p class="text-xs text-gray-500">Verified Customer</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2">
            <!-- Opening Hours -->
            <div class="rounded-3xl bg-gray-900 p-8 text-white sm:p-12">
              <div class="mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="h-8 w-8 text-rose-500" />
                <h2 class="text-3xl font-bold tracking-tight">Visit Us</h2>
              </div>
              <div class="space-y-4">
                <div 
                  v-for="(time, day) in business.hours" 
                  :key="day"
                  class="flex items-center justify-between border-b border-gray-800 pb-4"
                  :class="{ 'text-rose-400 font-bold': day === currentDay }"
                >
                  <span class="text-lg">{{ day }}</span>
                  <span class="text-sm uppercase tracking-wide">{{ time }}</span>
                </div>
              </div>
              <div class="mt-12 rounded-2xl bg-gray-800 p-6 text-center">
                <p class="mb-2 text-sm text-gray-400">Ready to transform your look?</p>
                <p class="text-xl font-bold">Call Now: {{ business.phone }}</p>
              </div>
            </div>

            <!-- Location & Contact -->
            <div class="flex flex-col justify-center">
              <h2 class="mb-6 text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Prime Location in F-6 Markaz</h2>
              <p class="mb-10 text-lg text-gray-600 leading-relaxed">
                We are conveniently located on the First Floor of Super Market, Block F-6. Our central location makes us the perfect beauty stop during your shopping trips or lunch breaks.
              </p>
              
              <div class="mb-10 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="mt-1 rounded-full bg-rose-50 p-2 text-rose-600">
                    <UIcon name="i-lucide-map-pin" class="h-6 w-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-gray-900">Address</h4>
                    <p class="text-gray-600">{{ business.address }}</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="mt-1 rounded-full bg-rose-50 p-2 text-rose-600">
                    <UIcon name="i-lucide-phone" class="h-6 w-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-gray-900">Phone</h4>
                    <p class="text-gray-600">{{ business.phone }}</p>
                  </div>
                </div>
              </div>

              <UButton 
                block 
                size="xl" 
                color="rose" 
                variant="solid"
                icon="i-lucide-navigation"
                class="rounded-2xl py-4 font-bold shadow-lg shadow-rose-100"
                :to="business.location.mapsLink"
                target="_blank"
              >
                Get Directions on Google Maps
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Footer -->
      <section class="bg-rose-600 py-16">
        <div class="mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
          <h2 class="mb-6 text-3xl font-bold text-white sm:text-5xl">Your Transformation Awaits.</h2>
          <p class="mb-10 text-xl text-rose-100">Book your appointment today and experience the infinity of beauty.</p>
          <UButton 
            size="xl" 
            color="white" 
            class="rounded-full px-12 py-4 font-extrabold text-rose-600 shadow-2xl transition-transform hover:scale-105"
            :to="`tel:${formatPhoneNumber(business.phone)}`"
          >
            Call to Book Appointment
          </UButton>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-gray-100 pt-20 pb-10">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 sm:grid-cols-2 lg:grid-cols-4">
          <div class="lg:col-span-1">
            <span class="text-2xl font-bold tracking-tight text-gray-900">
              INFINITY<span class="text-rose-600">SALON</span>
            </span>
            <p class="mt-4 text-sm leading-relaxed text-gray-500">
              The premier beauty and hair salon in Islamabad's Super Market. We provide exceptional services with a focus on client satisfaction and high-end results.
            </p>
          </div>
          <div>
            <h4 class="mb-6 text-sm font-bold uppercase tracking-widest text-gray-900">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.name">
                <button @click="scrollTo(link.href)" class="text-sm text-gray-500 hover:text-rose-600">{{ link.name }}</button>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="mb-6 text-sm font-bold uppercase tracking-widest text-gray-900">Our Services</h4>
            <ul class="space-y-4">
              <li v-for="service in business.services.slice(0, 5)" :key="service.title">
                <span class="text-sm text-gray-500">{{ service.title }}</span>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="mb-6 text-sm font-bold uppercase tracking-widest text-gray-900">Contact Details</h4>
            <p class="text-sm text-gray-500 mb-4">{{ business.address }}</p>
            <p class="text-sm font-bold text-gray-900">{{ business.phone }}</p>
          </div>
        </div>
        <div class="mt-20 border-t border-gray-100 pt-10 text-center">
          <p class="text-sm text-gray-400">&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: fade-in-up 0.8s ease-out forwards;
}

html {
  scroll-behavior: smooth;
}
</style>
