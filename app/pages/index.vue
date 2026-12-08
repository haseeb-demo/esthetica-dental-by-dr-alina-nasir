<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
const title = computed(() => `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`)
const description = computed(() => `Visit ${b.value?.title || 'our dental clinic'} in Karachi. Professional dental care with a gentle approach. Rated ${b.value?.review_rating || 4.9}/5 by our patients.`)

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

definePageMeta({ colorMode: 'light' })

// Styling Variables
const style = {
  '--brand': '#0f766e',
  '--brand-dark': '#0d9488',
  '--brand-soft': '#f0fdfa',
  '--brand-ink': '#115e59'
}

// Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

// State
const isMobileMenuOpen = ref(false)
const todayHours = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const today = days[new Date().getDay()]
  const hours = b.value?.open_hours?.[today]
  todayHours.value = Array.isArray(hours) ? hours[0] : 'Closed'
})

const reviews = computed(() => (b.value?.user_reviews || []).slice(0, 6))

// Contact Form State
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'success'>('idle')

function handleSubmit() {
  if (form.value.website) return // Honeypot
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name)}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900" :style="style">
    <header class="sticky top-0 z-50 border-b border-slate-100 bg-white/95 backdrop-blur-sm">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <a href="#skip" class="sr-only">Skip to content</a>
        <div class="text-lg font-bold text-(--brand-ink)">{{ b?.title }}</div>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about">About</a>
          <a href="#services">Services</a>
          <a href="#reviews">Reviews</a>
          <a href="#contact" class="bg-(--brand) text-white px-4 py-2 rounded-md hover:bg-(--brand-dark)">Contact</a>
        </div>
        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMobileMenuOpen" class="md:hidden p-4 border-t bg-white">
        <div class="flex flex-col gap-4">
          <a href="#about" @click="isMobileMenuOpen = false">About</a>
          <a href="#services" @click="isMobileMenuOpen = false">Services</a>
          <a href="#reviews" @click="isMobileMenuOpen = false">Reviews</a>
          <a href="#contact" @click="isMobileMenuOpen = false">Contact</a>
        </div>
      </div>
    </header>

    <main id="skip">
      <section class="mx-auto max-w-7xl px-4 py-20 text-center">
        <h1 class="text-5xl font-extrabold mb-6 tracking-tight text-slate-950">{{ b?.title }}</h1>
        <p class="text-xl text-slate-600 mb-8 max-w-2xl mx-auto">Providing exceptional dental care with a gentle, patient-focused approach in Karachi.</p>
        <div class="flex justify-center gap-4">
          <a href="#contact" class="bg-(--brand) text-white px-8 py-3 rounded-md font-semibold hover:bg-(--brand-dark)">Book Appointment</a>
          <a :href="`tel:${b?.phone}`" class="border border-slate-300 px-8 py-3 rounded-md font-semibold hover:bg-slate-50">Call Now</a>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-20">
        <div class="mx-auto max-w-7xl px-4 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Experience Gentle Dental Care</h2>
            <p class="text-lg leading-relaxed text-slate-700">Dr. Alina Nasir and her dedicated team are committed to providing stress-free, high-quality dental treatments. From routine cleanings to complex procedures, we prioritize your comfort and long-term oral health.</p>
          </div>
          <div class="rounded-2xl overflow-hidden shadow-xl">
            <img :src="b?.thumbnail" alt="Dental Clinic" class="w-full h-auto" referrerpolicy="no-referrer" />
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12 text-center">Patient Experiences</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="r in reviews" :key="r.review_id" class="p-6 bg-white border border-slate-100 rounded-xl shadow-sm">
            <div class="flex items-center gap-2 mb-4">
              <UAvatar :src="r.ProfilePicture" :alt="r.Name" />
              <div class="font-semibold">{{ r.Name }}</div>
            </div>
            <p class="text-slate-600 line-clamp-4">{{ r.text_original || r.Description }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 bg-white">
        <div class="mx-auto max-w-7xl px-4 grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="mb-8">Have a question or ready to schedule your visit? We're here to help.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-clock" /> Today: {{ todayHours }}</p>
            </div>
          </div>
          <form @submit.prevent="handleSubmit" class="p-8 bg-slate-50 rounded-xl">
            <div class="space-y-4">
              <input type="text" v-model="form.name" placeholder="Name" required class="w-full p-3 border rounded-md" />
              <input type="email" v-model="form.email" placeholder="Email" required class="w-full p-3 border rounded-md" />
              <textarea v-model="form.message" placeholder="Your Message" required class="w-full p-3 border rounded-md h-32"></textarea>
              <input type="text" v-model="form.website" class="hidden" tabindex="-1" aria-hidden="true" />
              <button type="submit" class="w-full bg-(--brand) text-white p-3 rounded-md font-semibold hover:bg-(--brand-dark)">Send Enquiry</button>
            </div>
            <p v-if="status === 'success'" class="mt-4 text-sm text-(--brand-ink)">Your email app should have opened. If not, contact us at {{ b?.emails?.[0] || 'dr.alina@example.com' }}.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 border-t bg-slate-50 text-center text-sm text-slate-500">
      &copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 bg-(--brand) text-white text-center py-3 rounded-md font-semibold">Call</a>
      <a :href="b?.link" target="_blank" class="flex-1 border text-center py-3 rounded-md font-semibold">Directions</a>
    </div>
  </div>
</template>
