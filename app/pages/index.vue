<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: "Opal Medi & Dental Clinic",
  category: "Dental clinic",
  categories: ["Dental clinic", "Medical Center"],
  address: "9c Khayaban-e-Badar, Badar Commercial Area Defence V Defence Housing Authority, Karachi, 75500, Pakistan",
  phone: "+92 345 4910918",
  review_count: 8,
  review_rating: 5,
  latitude: 24.7984315,
  longitude: 67.04757889999999,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeM-yeOvSR_-9OiKpV0E8VB2XLJ_8znOEHXRRTw_DC6Fll968njp9vG0wIAYcjS_07VyDRILC7M9jKE3kCUZaR4i9z8LwdfNgOOsldJdzVrIUDrQ28k5mbjuxAIDoM4OWlz3Mg=w408-h306-k-no",
  complete_address: {
    borough: "Badar Commercial Area Defence V Defence Housing Authority",
    street: "9c Khayaban-e-Badar",
    city: "Karachi",
    postal_code: "75500",
    state: "",
    country: "PK"
  },
  open_hours: {
    Friday: ["1–9 PM"],
    Monday: ["1–9 PM"],
    Saturday: ["1–9 PM"],
    Sunday: ["Closed"],
    Thursday: ["1–9 PM"],
    Tuesday: ["1–9 PM"],
    Wednesday: ["1–9 PM"]
  },
  user_reviews: [
    {
      Name: "maazur rahman",
      Rating: 5,
      Description: "Have been coming to Dr. Jazib clinic right from when it started. Have always been impressed by cleanliness and the newest equipment. My left side teeth was badly damaged after my previous dentist had done wrong root canal. This guy saved the teeth. From then onwards have always had a satisfying experience whenever i visit him. I would strongly recommend anyone to at least get a consultancy from this guy before they plan on doing any work on their teeth",
      published_at: "2025-02-14T09:49:43.730064Z"
    },
    {
      Name: "Naeem Khan",
      Rating: 5,
      Description: "Excellent experience . . Just had my whitening procedure and Scaling done by Jazib .. had sensivity for a day or two but After that Impressed by the results .. Really great work .. keep it up ..",
      published_at: "2024-05-22T11:50:35.807204Z"
    },
    {
      Name: "Yahya Hansia",
      Rating: 5,
      Description: "Had a very pleasant experience at the clinic, they take extra care of hygiene.\nDr Jazib, is highly recommended for all your dental needs.",
      published_at: "2023-09-03T18:47:21.08089Z"
    }
  ]
})

useSeoMeta({
  title: 'Opal Medi & Dental Clinic | Dental clinic in Karachi',
  description: 'Top-rated dental clinic and medical center in Defence V, Karachi. Offering expert dental care, modern equipment, whitening, scaling, and restorations with a 5-star rating.',
  ogTitle: 'Opal Medi & Dental Clinic | Dental clinic in Karachi',
  ogDescription: 'Top-rated dental clinic and medical center in Defence V, Karachi. Offering expert dental care, modern equipment, whitening, scaling, and restorations.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Opal Medi & Dental Clinic | Dental clinic in Karachi',
  twitterDescription: 'Top-rated dental clinic and medical center in Defence V, Karachi. Offering expert dental care, modern equipment, whitening, scaling, and restorations.'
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
    name: 'Opal Medi & Dental Clinic Homepage'
  }),
  defineWebSite({
    name: 'Opal Medi & Dental Clinic'
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: 'Opal Medi & Dental Clinic',
    image: 'https://lh3.googleusercontent.com/grass-cs/AABkmLeM-yeOvSR_-9OiKpV0E8VB2XLJ_8znOEHXRRTw_DC6Fll968njp9vG0wIAYcjS_07VyDRILC7M9jKE3kCUZaR4i9z8LwdfNgOOsldJdzVrIUDrQ28k5mbjuxAIDoM4OWlz3Mg=w408-h306-k-no',
    telephone: '+92 345 4910918',
    address: {
      '@type': 'PostalAddress',
      streetAddress: '9c Khayaban-e-Badar',
      addressLocality: 'Karachi',
      postalCode: '75500',
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: 24.7984315,
      longitude: 67.0475789
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '13:00',
        closes: '21:00'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: '5',
      reviewCount: '8'
    }
  })
])

const mobileMenuOpen = ref(false)
const activeDay = ref('')

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (form.value.website) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    formMessage.value = 'Your message has been processed.'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const phone = form.value.phone.trim()
  const message = form.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please complete all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please provide a valid email address.'
    return
  }

  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const bodyText = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:info@opalclinic.example?subject=${subject}&body=${bodyText}`

  formStatus.value = 'success'
  formMessage.value = 'Your email app should have opened. If it did not, please contact us directly via phone or visit the clinic.'

  window.location.href = mailtoUrl
}

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const todayIndex = new Date().getDay()
    activeDay.value = days[todayIndex]
  } catch {
    activeDay.value = ''
  }
})
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-zinc-900 selection:bg-teal-100 selection:text-teal-900 font-sans antialiased"
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdf4; --brand-ink: #134e4a;"
  >
    <!-- Skip to content -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-teal-900 focus:shadow-md focus:rounded-md"
    >
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-xl font-semibold tracking-tight text-zinc-900">
          <span class="flex items-center justify-center w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand)">
            <UIcon name="i-lucide-activity" class="size-6" />
          </span>
          <span>{{ b?.title || 'Opal Medi & Dental' }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a
            v-if="b?.phone"
            :href="`tel:${b.phone}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-medium bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Now</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          aria-label="Toggle navigation menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-nav"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-nav"
        class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a 
          href="#services" 
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a 
          href="#reviews" 
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a 
          href="#hours" 
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a 
          href="#location" 
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Location
        </a>
        <a 
          href="#faq" 
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          FAQ
        </a>
        <div class="pt-2">
          <a
            v-if="b?.phone"
            :href="`tel:${b.phone}`"
            class="flex items-center justify-center gap-2 w-full px-4 py-3 rounded-lg text-base font-medium bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call Now</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-16 md:py-24 bg-gradient-to-b from-teal-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>{{ b?.category || 'Professional Healthcare' }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ b?.title || 'Opal Medi & Dental Clinic' }}
              </h1>

              <p class="text-lg md:text-xl text-zinc-600 text-pretty max-w-2xl">
                Dedicated patient-centered dental care and clinical excellence in Defence V, Karachi. Experience advanced treatments with a strong focus on hygiene and gentle care.
              </p>

              <!-- Ratings Badge -->
              <div v-if="b?.review_rating" class="flex items-center gap-3 pt-2">
                <div class="flex items-center text-amber-500">
                  <template v-for="i in 5" :key="i">
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                  </template>
                </div>
                <span class="text-sm font-semibold text-zinc-900">
                  {{ b.review_rating }}.0 Rating
                </span>
                <span class="text-zinc-300">•</span>
                <span class="text-sm text-zinc-600">
                  Based on {{ b?.review_count || 8 }} Google reviews
                </span>
              </div>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a
                  v-if="b?.phone"
                  :href="`tel:${b.phone}`"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call {{ b.phone }}</span>
                </a>
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-zinc-700 bg-zinc-100 hover:bg-zinc-200 transition-colors"
                >
                  <UIcon name="i-lucide-mail" class="size-5" />
                  <span>Send Enquiry</span>
                </a>
              </div>

              <!-- Location Quick Note -->
              <div v-if="b?.complete_address?.city" class="flex items-center gap-2 text-sm text-zinc-500 pt-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                <span>{{ b.complete_address.street }}, {{ b.complete_address.borough }}, {{ b.complete_address.city }}</span>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl bg-zinc-100 border border-zinc-200 aspect-4/3">
                <img
                  v-if="b?.thumbnail"
                  :src="b.thumbnail"
                  :alt="b?.title || 'Clinic interior'"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="flex flex-col items-center justify-center h-full text-zinc-400 p-8 text-center">
                  <UIcon name="i-lucide-stethoscope" class="size-16 mb-2 text-(--brand)" />
                  <p class="text-sm font-medium">Professional Clinical Care</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-xs font-semibold tracking-wider uppercase text-zinc-400">Location</p>
              <p class="text-sm font-medium text-zinc-900">{{ b?.complete_address?.borough || 'Karachi' }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-semibold tracking-wider uppercase text-zinc-400">Patient Satisfaction</p>
              <p class="text-sm font-medium text-zinc-900">100% 5-Star Reviews</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-semibold tracking-wider uppercase text-zinc-400">Hygiene Standard</p>
              <p class="text-sm font-medium text-zinc-900">Strict Sterilization</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-semibold tracking-wider uppercase text-zinc-400">Equipment</p>
              <p class="text-sm font-medium text-zinc-900">Modern Technology</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand) uppercase">About Our Practice</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Committed to Exceptional Dental Health & Hygiene
            </p>
            <p class="text-base sm:text-lg text-zinc-600 text-pretty">
              Located in the heart of Defence V, Karachi, Opal Medi & Dental Clinic provides advanced dental procedures and general healthcare services. Reviewers consistently highlight our dedication to rigorous hygiene protocols, state-of-the-art equipment, and patient comfort.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900">Advanced Equipment</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Equipped with modern dental technology to ensure precise diagnostics, comfortable treatments, and superior clinical results.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-shield-alert" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900">Strict Hygiene</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Patient safety is our highest priority. We maintain rigorous sterilization standards across all instruments and treatment areas.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-user-check" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900">Patient-Centric Care</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                From routine scaling and polishing to complex root canal restorations, our team ensures a reassuring and painless experience.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-28 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand) uppercase">Clinical Services</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Professional Treatments Tailored For Your Smile
            </p>
            <p class="text-base sm:text-lg text-zinc-600">
              Specialized dental procedures and medical consultations delivered with expert precision.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-3">
              <div class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Restorative</div>
              <h3 class="text-xl font-bold text-zinc-900">Root Canal Treatments</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Advanced endodontic care designed to save damaged teeth and relieve pain with precision and care.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-3">
              <div class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Aesthetic</div>
              <h3 class="text-xl font-bold text-zinc-900">Teeth Whitening</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Professional whitening procedures to brighten your smile safely and effectively.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-3">
              <div class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Preventive</div>
              <h3 class="text-xl font-bold text-zinc-900">Scaling & Polishing</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Thorough plaque and tartar removal to maintain optimal gum health and long-term oral hygiene.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-3">
              <div class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Consultation</div>
              <h3 class="text-xl font-bold text-zinc-900">Expert Dental Consultancy</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Comprehensive assessments and treatment planning before committing to any major dental procedure.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-3">
              <div class="text-(--brand) font-semibold text-sm uppercase tracking-wider">General</div>
              <h3 class="text-xl font-bold text-zinc-900">Medical Center Services</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                General medical care and clinical support delivered in a clean, professional environment.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-3">
              <div class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Hygiene</div>
              <h3 class="text-xl font-bold text-zinc-900">Preventive Checkups</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Regular examinations to catch early signs of dental issues and preserve natural tooth structure.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">
            Ready for a Healthier, Brighter Smile?
          </h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-base sm:text-lg">
            Schedule a professional consultation with our expert team in Defence V, Karachi today.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a
              v-if="b?.phone"
              :href="`tel:${b.phone}`"
              class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-(--brand) bg-white hover:bg-teal-50 transition-colors shadow-sm"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ b.phone }}</span>
            </a>
            <a
              href="#contact"
              class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-white bg-teal-800 hover:bg-teal-900 transition-colors border border-teal-600"
            >
              <UIcon name="i-lucide-mail" class="size-5" />
              <span>Send Enquiry</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand) uppercase">Selected Reviews</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              What Our Patients Say
            </p>
            <p class="text-base sm:text-lg text-zinc-600">
              Genuine feedback from patients who trust us with their dental health.
            </p>
          </div>

          <div v-if="Array.isArray(b?.user_reviews) && b.user_reviews.length > 0" class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div 
              v-for="(review, index) in b.user_reviews.slice(0, 6)" 
              :key="review.review_id || index"
              class="p-8 rounded-2xl bg-zinc-50 border border-zinc-200 flex flex-col justify-between space-y-4"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <template v-for="i in (review.Rating || 5)" :key="i">
                      <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                    </template>
                  </div>
                  <span class="text-xs text-zinc-400 font-medium">{{ review.When || 'Verified patient' }}</span>
                </div>
                <p class="text-zinc-700 text-sm leading-relaxed italic">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>

              <div class="pt-4 border-t border-zinc-200 flex items-center gap-3">
                <div class="w-10 h-10 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center font-bold text-sm">
                  {{ (review.Name || 'P').charAt(0).toUpperCase() }}
                </div>
                <div>
                  <p class="text-sm font-semibold text-zinc-900">{{ review.Name || 'Patient' }}</p>
                  <p class="text-xs text-zinc-500">Google Reviewer</p>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-zinc-500 py-12">
            <p>No reviews available at the moment.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand) uppercase">Clinic Schedule</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Opening Hours
            </p>
            <p class="text-base sm:text-lg text-zinc-600">
              Visit us during our operational hours.
            </p>
          </div>

          <div class="max-w-xl mx-auto bg-white rounded-2xl border border-zinc-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-zinc-100">
              <div 
                v-for="(times, day) in b?.open_hours || {}" 
                :key="day"
                class="flex items-center justify-between px-6 py-4 text-sm"
                :class="{ 'bg-teal-50/50 font-semibold text-(--brand-ink)': activeDay === day }"
              >
                <span class="text-zinc-700">{{ day }}</span>
                <span :class="times[0] === 'Closed' ? 'text-rose-600 font-medium' : 'text-zinc-900 font-medium'">
                  {{ Array.isArray(times) ? times.join(', ') : times }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand) uppercase">Find Us</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Our Location in Karachi
            </p>
            <p class="text-base sm:text-lg text-zinc-600">
              Conveniently located in Defence V, easily accessible from across the city.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 p-8 rounded-2xl bg-zinc-50 border border-zinc-200">
              <div class="space-y-2">
                <h3 class="text-xl font-bold text-zinc-900">{{ b?.title }}</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  {{ b?.address }}
                </p>
              </div>

              <div class="space-y-4 pt-2 border-t border-zinc-200">
                <div v-if="b?.phone" class="flex items-center gap-3 text-sm text-zinc-700">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <a :href="`tel:${b.phone}`" class="hover:text-(--brand) font-medium">{{ b.phone }}</a>
                </div>
                <div v-if="b?.plus_code" class="flex items-center gap-3 text-sm text-zinc-700">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                  <span>Plus Code: {{ b.plus_code }}</span>
                </div>
              </div>

              <div class="pt-4">
                <a
                  v-if="b?.latitude && b?.longitude"
                  :href="`https://www.google.com/maps/search/?api=1&query=${b.latitude},${b.longitude}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 w-full px-4 py-3 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-5" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe / Visual -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-md border border-zinc-200 h-96 bg-zinc-100">
                <iframe
                  v-if="b?.latitude && b?.longitude"
                  class="w-full h-full border-0"
                  loading="lazy"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="flex items-center justify-center h-full text-zinc-400">
                  <p>Map location coordinates not available.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand) uppercase">Got Questions?</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </p>
            <p class="text-base text-zinc-600">
              Everything you need to know about visiting Opal Medi & Dental Clinic.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 list-none">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We are open Monday through Saturday from 1:00 PM to 9:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We are located at 9c Khayaban-e-Badar, Badar Commercial Area Defence V, Defence Housing Authority, Karachi, 75500, Pakistan.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 list-none">
                <span>How can I book an appointment or consultation?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                You can easily contact us by calling {{ b?.phone || '+92 345 4910918' }} or by using our online enquiry form below.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 list-none">
                <span>What dental procedures do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We offer root canal treatments, teeth whitening, scaling and polishing, comprehensive dental consultancy, and general clinical medical care.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand) uppercase">Get In Touch</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Contact Our Team
            </p>
            <p class="text-base sm:text-lg text-zinc-600">
              Have questions or want to schedule a visit? Reach out to us directly.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8 p-8 rounded-2xl bg-zinc-50 border border-zinc-200">
              <div class="space-y-2">
                <h3 class="text-xl font-bold text-zinc-900">Clinic Information</h3>
                <p class="text-zinc-600 text-sm">
                  We are ready to assist you with your healthcare and dental requirements.
                </p>
              </div>

              <div class="space-y-6">
                <div v-if="b?.phone" class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Phone</p>
                    <a :href="`tel:${b.phone}`" class="text-base font-medium text-zinc-900 hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Address</p>
                    <p class="text-sm font-medium text-zinc-900">{{ b?.address }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Hours</p>
                    <p class="text-sm font-medium text-zinc-900">Mon - Sat: 1:00 PM – 9:00 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs">
              <form class="space-y-6" @submit.prevent="handleContactSubmit">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-medium text-zinc-700">Full Name <span class="text-rose-500">*</span></label>
                    <input
                      type="text"
                      id="name"
                      v-model="form.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500 text-sm"
                      placeholder="John Doe"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-medium text-zinc-700">Email Address <span class="text-rose-500">*</span></label>
                    <input
                      type="email"
                      id="email"
                      v-model="form.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500 text-sm"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-medium text-zinc-700">Phone Number (Optional)</label>
                  <input
                    type="tel"
                    id="phone"
                    v-model="form.phone"
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500 text-sm"
                    placeholder="+92 300 1234567"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-medium text-zinc-700">Message <span class="text-rose-500">*</span></label>
                  <textarea
                    id="message"
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500 text-sm resize-y"
                    placeholder="Tell us about your dental needs or questions..."
                  ></textarea>
                </div>

                <div>
                  <button
                    type="submit"
                    class="w-full py-3.5 px-6 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:ring-offset-2"
                  >
                    Send Enquiry
                  </button>
                </div>

                <p class="text-xs text-zinc-500 text-center">
                  This form opens your email app with your message ready to send.
                </p>

                <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm" :class="formStatus === 'error' ? 'bg-rose-50 text-rose-700 border border-rose-200' : 'bg-teal-50 text-teal-800 border border-teal-200'">
                  {{ formMessage }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 pb-12 border-b border-zinc-800">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-2 text-xl font-semibold text-white">
              <span class="flex items-center justify-center w-8 h-8 rounded-lg bg-teal-900 text-teal-400">
                <UIcon name="i-lucide-activity" class="size-5" />
              </span>
              <span>{{ b?.title || 'Opal Medi & Dental Clinic' }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-md leading-relaxed">
              Professional dental clinic and medical center dedicated to top-tier patient care, hygiene standards, and advanced clinical treatments in Defence V, Karachi.
            </p>
          </div>

          <div class="space-y-4">
            <p class="text-xs font-semibold uppercase tracking-wider text-zinc-200">Quick Links</p>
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
            <p class="text-xs font-semibold uppercase tracking-wider text-zinc-200">Contact</p>
            <ul class="space-y-2 text-sm">
              <li v-if="b?.phone"><a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a></li>
              <li class="text-zinc-400 text-xs leading-relaxed">{{ b?.address }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ b?.title || 'Opal Medi & Dental Clinic' }}. All rights reserved.</p>
          <p>Professional healthcare services in Karachi, Pakistan.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a
        v-if="b?.phone"
        :href="`tel:${b.phone}`"
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a
        href="#contact"
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl font-semibold text-zinc-700 bg-zinc-100 hover:bg-zinc-200 transition-colors text-sm"
      >
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
