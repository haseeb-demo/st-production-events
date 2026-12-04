<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth',
  },
})

useSeoMeta({
  title: 'ST Production & Events | Photography service in Islamabad',
  description: 'Professional photography and event production services in G-7/3, Islamabad. Highly rated by clients for wedding coverage, event management, and video production.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'ST Production & Events | Photography service in Islamabad',
  twitterDescription: 'Professional photography and event production services in G-7/3, Islamabad. Highly rated by clients for wedding coverage, event management, and video production.',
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

const business = {
  title: 'ST Production & Events',
  category: 'Photography service',
  categories: ['Photography service'],
  address: 'Street 53, G-7/3 G 7/3 G-7, Islamabad, 44000, Pakistan',
  complete_address: {
    street: 'Street 53',
    borough: 'G-7/3',
    city: 'Islamabad',
    postal_code: '44000',
    country: 'PK',
  },
  phone: '+92 300 5278890',
  latitude: 33.7103529,
  longitude: 73.0689841,
  review_count: 80,
  review_rating: 5,
  reviews_per_rating: { '1': 0, '2': 0, '3': 0, '4': 1, '5': 79 },
  thumbnail:
    'https://lh3.googleusercontent.com/grass-cs/AABkmLd8UVz-b4M3CfBa7VD3_3G17MmCWHaxxYDZ5GAEVqz1BLd0Jn8HatBYWPQyuoP0j2E8tPJsTx-lj0jQKH8Ch5oZKTgdFuhzoOw1YDfeAY541arN6pH7W4Z1OFaY6_hRAkkQxSwO7w=w408-h544-k-no',
  timezone: 'Asia/Karachi',
  open_hours: {
    Monday: ['10 AM–12:30 AM'],
    Tuesday: ['10 AM–12:30 AM'],
    Wednesday: ['10 AM–12:30 AM'],
    Thursday: ['10 AM–12:30 AM'],
    Friday: ['10 AM–12:30 AM'],
    Saturday: ['10 AM–12:30 AM'],
    Sunday: ['10 AM–12:30 AM'],
  },
  user_reviews: [
    {
      Name: 'Uzair Badar',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a-/ALV-UjUj_5NwEUbhShfGykVLKhk3uvAZuaUXoBciubElAUnqG7ZuRGk=s120-c-rp-mo-br100',
      Rating: 5,
      Description:
        'ST Production is the best team I have ever met. They are technically strong, highly cooperative, and equipped with the latest gear. At our event, they felt just like family and went above and beyond their job to support us',
      published_at: '2025-09-26T13:06:36.081008Z',
      Images: null,
    },
    {
      Name: 'Aftab',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a/ACg8ocIRQS8TOmlJEIHnfK1hvDIy4oibKqVeAAU7YzhLQpbgOzB3RQ=s120-c-rp-mo-br100',
      Rating: 5,
      Description:
        'Hi all we called this team for mehndi setup at our home and they decor the entire place really good and food was delicious we highly recommend others to call st production for their events this team is best to managing events as well as in covering events',
      published_at: '2025-09-28T17:36:42.361296Z',
      Images: null,
    },
    {
      Name: 'Ali Abdullah',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a-/ALV-UjVkaQnU98p-jOOi9MmZU_YxomNMdDBcbH06dPKEUk9xclAHlhI=s120-c-rp-mo-br100',
      Rating: 5,
      Description:
        '" we were amazed by the team\'s excellent photos and videos! They were professional, friendly, and helpful from the start to the end. They perfectly captured our special day, and we\'re so grateful. The photos were beautiful, and the video felt like reliving the day again. We highly recommend them to any couple looking for a great team to capture their wedding memories."',
      published_at: '2024-08-19T12:59:44.513156Z',
      Images: null,
    },
    {
      Name: 'Saad Shaikh',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a/ACg8ocL39KFXOCrd41At9Pqc0eY6hDLcj2F_K0hPjZjv6R40d73jtQ=s120-c-rp-mo-br100',
      Rating: 5,
      Description:
        'Team St doing great in field of media industry and we know them for the last four years and our all event photography has done by team st recommended',
      published_at: '2025-12-01T12:16:16.085432Z',
      Images: null,
    },
    {
      Name: 'sohail rafi',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a/ACg8ocIvQQVTu4WPao1J0ubSnX9Zs00gHWW7GGybrYX8w81D5wnI7g=s120-c-rp-mo-br100',
      Rating: 5,
      Description:
        'Best work hm ne first time krwaya in se Kam or hm fully satisfied hain ap log b in se contact kren',
      published_at: '2025-12-18T16:24:12.330633Z',
      Images: null,
    },
  ],
}

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: `${business.complete_address.street}, ${business.complete_address.borough}`,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    },
  }),
])

const brandStyles = {
  '--brand': '#0f766e',
  '--brand-dark': '#115e59',
  '--brand-soft': '#f0fdfa',
  '--brand-ink': '#134e4a',
}

const mobileMenuOpen = ref(false)
const todayStatus = ref('')
const activeReviewTab = ref(0)
const imageLoaded = ref(true)

const cleanAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
  ].filter(Boolean)
  return parts.join(', ')
})

const telLink = computed(() => {
  const digits = business.phone.replace(/[^\+\d]/g, '')
  return `tel:${digits}`
})

const directionsLink = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
})

const mapEmbedUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

const highResThumbnail = computed(() => {
  return business.thumbnail.replace(/=w\d+-[^&]+/, '=w1200-k-no')
})

const sortedReviews = computed(() => {
  return business.user_reviews.filter((r) => r.Description?.trim())
})

const ratingPercentages = computed(() => {
  const total = business.review_count || 1
  const per = business.reviews_per_rating
  return {
    5: Math.round(((per['5'] || 0) / total) * 100),
    4: Math.round(((per['4'] || 0) / total) * 100),
    3: Math.round(((per['3'] || 0) / total) * 100),
    2: Math.round(((per['2'] || 0) / total) * 100),
    1: Math.round(((per['1'] || 0) / total) * 100),
  }
})

function formatReviewDate(dateStr: string) {
  if (!dateStr) return ''
  const d = new Date(dateStr)
  if (isNaN(d.getTime())) return ''
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(d)
}

function getInitials(name: string) {
  if (!name) return 'U'
  return name
    .split(' ')
    .map((n) => n[0])
    .join('')
    .substring(0, 2)
    .toUpperCase()
}

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone,
    })
    const currentDay = formatter.format(new Date())
    const hoursToday = business.open_hours[currentDay as keyof typeof business.open_hours]
    if (hoursToday && hoursToday.length > 0) {
      todayStatus.value = `Today (${currentDay}): ${hoursToday.join(', ')}`
    }
  } catch (e) {
    todayStatus.value = ''
  }
})

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape') {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white text-zinc-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand) focus:shadow-md"
    >
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-xl sm:text-2xl font-bold tracking-tight text-zinc-900">
          {{ business.title }}
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#why-choose-us" class="hover:text-(--brand) transition-colors">Why Us</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center space-x-4">
          <a
            :href="telLink"
            class="inline-flex items-center justify-center px-4 py-2.5 text-sm font-semibold rounded-lg bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a
          href="#why-choose-us"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Why Us
        </a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Hours
        </a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Contact
        </a>
        <div class="pt-2">
          <a
            :href="telLink"
            class="w-full flex items-center justify-center px-4 py-3 text-sm font-semibold rounded-lg bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden py-16 sm:py-24 lg:py-32 bg-zinc-50 border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center space-x-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
                <span>{{ business.review_rating }}.0 Rating · {{ business.review_count }} Verified Google Reviews</span>
              </div>
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ business.title }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Premier photography and event production services based in {{ business.complete_address.borough }}, {{ business.complete_address.city }}. Equipped with the latest gear to capture your weddings and special events perfectly.
              </p>
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center space-y-3 sm:space-y-0 sm:space-x-4 pt-4">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold rounded-xl bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call {{ business.phone }}
                </a>
                <a
                  :href="directionsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold rounded-xl bg-white text-zinc-800 border border-zinc-300 hover:bg-zinc-50 transition-colors shadow-2xs"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl overflow-hidden shadow-xl bg-white border border-zinc-200">
                <img
                  v-if="imageLoaded"
                  :src="highResThumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  width="1200"
                  height="900"
                  decoding="async"
                  fetchpriority="high"
                  class="w-full h-auto aspect-4/3 object-cover"
                  @error="imageLoaded = false"
                />
                <div v-else class="w-full aspect-4/3 bg-zinc-100 flex items-center justify-center text-zinc-400">
                  <UIcon name="i-lucide-camera" class="w-12 h-12" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-white border-b border-zinc-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-zinc-100">
            <div class="space-y-1 pt-4 md:pt-0">
              <div class="text-2xl font-bold text-zinc-900">{{ business.review_rating }}.0 / 5.0</div>
              <div class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Google Rating</div>
            </div>
            <div class="space-y-1 pt-4 md:pt-0">
              <div class="text-2xl font-bold text-zinc-900">{{ business.review_count }}+</div>
              <div class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Happy Clients</div>
            </div>
            <div class="space-y-1 pt-4 md:pt-0">
              <div class="text-2xl font-bold text-zinc-900">{{ business.category }}</div>
              <div class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Primary Service</div>
            </div>
            <div class="space-y-1 pt-4 md:pt-0">
              <div class="text-2xl font-bold text-zinc-900">{{ business.complete_address.city }}</div>
              <div class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Location</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">About Us</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">
              Capturing Your Most Treasured Moments in Islamabad
            </h3>
            <p class="text-lg text-zinc-600 leading-relaxed pt-2">
              {{ business.title }} provides expert photography and event production services centered around {{ business.complete_address.borough }}, {{ business.complete_address.city }}. Praised by clients for technical strength, modern professional equipment, and a warm family-like approach to event management and media coverage.
            </p>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Our Offerings</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">Specialized Media & Event Services</h3>
            <p class="text-zinc-600">Built on years of trusted client satisfaction across weddings, private celebrations, and milestone gatherings.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-2xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-camera" class="w-6 h-6" />
              </div>
              <h4 class="text-xl font-bold text-zinc-900 font-serif">Event Photography</h4>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Comprehensive photo coverage for weddings, mehndi functions, family gatherings, and corporate events with high-end modern gear.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-2xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-video" class="w-6 h-6" />
              </div>
              <h4 class="text-xl font-bold text-zinc-900 font-serif">Cinematic Videography</h4>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Professional video coverage that lets you relive your special days with beautiful cinematic storytelling and expert editing.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-2xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-party-popper" class="w-6 h-6" />
              </div>
              <h4 class="text-xl font-bold text-zinc-900 font-serif">Event Management & Setup</h4>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Complete event coordination and stunning venue setups, including traditional mehndi and party decors managed by a dedicated team.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section id="why-choose-us" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Client Trust</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">Why Clients Recommend Us</h3>
            <p class="text-zinc-600">Direct feedback from those who trusted us with their unforgettable moments.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-4">
              <div class="flex items-center space-x-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
              </div>
              <p class="text-zinc-700 italic">"They felt just like family and went above and beyond their job to support us. Technically strong and equipped with the latest gear."</p>
              <div class="text-sm font-semibold text-zinc-900">— Uzair Badar</div>
            </div>

            <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-4">
              <div class="flex items-center space-x-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
              </div>
              <p class="text-zinc-700 italic">"We were amazed by the team's excellent photos and videos! Professional, friendly, and helpful from start to end."</p>
              <div class="text-sm font-semibold text-zinc-900">— Ali Abdullah</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-4 space-y-6">
              <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Ratings & Reviews</h2>
              <h3 class="font-serif text-3xl font-bold text-zinc-900">Client Feedback</h3>
              <div class="flex items-baseline space-x-3">
                <span class="text-5xl font-bold text-zinc-900">{{ business.review_rating }}.0</span>
                <div>
                  <div class="flex items-center space-x-1 text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="text-sm text-zinc-500">Based on {{ business.review_count }} Google reviews</span>
                </div>
              </div>

              <!-- Distribution Bars -->
              <div class="space-y-2 pt-2">
                <div v-for="(pct, stars) in ratingPercentages" :key="stars" class="flex items-center text-sm text-zinc-600 space-x-3">
                  <span class="w-3">{{ stars }}</span>
                  <UIcon name="i-lucide-star" class="w-3.5 h-3.5 text-amber-500 fill-current" />
                  <div class="flex-1 h-2 bg-zinc-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-500 rounded-full" :style="{ width: `${pct}%` }"></div>
                  </div>
                  <span class="w-9 text-right text-xs text-zinc-500">{{ pct }}%</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-8 space-y-6">
              <div class="space-y-4">
                <div
                  v-for="(review, index) in sortedReviews"
                  :key="index"
                  class="bg-white p-6 rounded-2xl border border-zinc-200 space-y-4 shadow-2xs"
                >
                  <div class="flex items-center justify-between">
                    <div class="flex items-center space-x-3">
                      <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm overflow-hidden">
                        <img v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.Name" class="w-full h-full object-cover" />
                        <span v-else>{{ getInitials(review.Name) }}</span>
                      </div>
                      <div>
                        <div class="font-semibold text-zinc-900">{{ review.Name }}</div>
                        <div class="text-xs text-zinc-500">{{ formatReviewDate(review.published_at) }}</div>
                      </div>
                    </div>
                    <div class="flex items-center space-x-1 text-amber-500">
                      <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
                    </div>
                  </div>
                  <p class="text-zinc-700 text-sm leading-relaxed whitespace-pre-line">{{ review.Description }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours -->
      <section id="hours" class="py-20 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-xl mx-auto space-y-4 mb-12">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Schedule</h2>
            <h3 class="font-serif text-3xl font-bold text-zinc-900">Opening Hours</h3>
            <p v-if="todayStatus" class="text-sm font-medium text-(--brand-ink)">{{ todayStatus }}</p>
          </div>

          <div class="bg-zinc-50 border border-zinc-200 rounded-2xl overflow-hidden shadow-2xs">
            <div class="divide-y divide-zinc-200">
              <div v-for="(times, day) in business.open_hours" :key="day" class="flex items-center justify-between px-6 py-4 text-sm">
                <span class="font-medium text-zinc-900">{{ day }}</span>
                <span class="text-zinc-600">{{ times.join(', ') }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location -->
      <section id="contact" class="py-20 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Location</h2>
              <h3 class="font-serif text-3xl font-bold text-zinc-900">Visit Our Studio</h3>
              <p class="text-zinc-600 leading-relaxed">
                Drop by our studio or get in touch directly to book your next session or discuss event coverage.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start space-x-3 text-zinc-700">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                  <span>{{ cleanAddress }}</span>
                </div>
                <div class="flex items-center space-x-3 text-zinc-700">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand) shrink-0" />
                  <a :href="telLink" class="hover:underline font-medium">{{ business.phone }}</a>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="directionsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold rounded-xl bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-xl border border-zinc-200 bg-white h-96">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen="false"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing ${business.title}`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-4 md:col-span-2">
            <span class="font-serif text-2xl font-bold text-white">{{ business.title }}</span>
            <p class="text-sm text-zinc-400 max-w-md leading-relaxed">
              Professional photography service and event production in Islamabad. Equipped with top-tier gear to preserve your most cherished celebrations.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li><a :href="telLink" class="hover:text-white transition-colors">{{ business.phone }}</a></li>
              <li><span>{{ cleanAddress }}</span></li>
            </ul>
          </div>
        </div>

        <div class="border-t border-zinc-800 pt-8 flex flex-col sm:flex-row items-center justify-between text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <a
            :href="business.link"
            target="_blank"
            rel="noopener noreferrer"
            class="mt-4 sm:mt-0 hover:text-white transition-colors"
          >
            View on Google Maps
          </a>
        </div>
      </div>
    </footer>
  </div>
</template>
