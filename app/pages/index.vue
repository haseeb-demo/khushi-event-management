<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Khushi Event Management",
  category: "Event planner",
  address: "Block F New Katarian Satellite Town, Islamabad, 46000, Pakistan",
  phone: "+92 321 5838093",
  order_online: [{ link: "https://www.instagram.com/khushieventsmanagement/", source: "instagram.com" }],
  latitude: 33.647253,
  longitude: 73.0602901,
  place_id: "ChIJdY3Pe9iV3zgRAyovWZ4knS4",
  timezone: "Asia/Karachi"
}

const isMenuOpen = ref(false)
const todayHighlight = ref<string | null>(null)

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `${business.title} is an event planning service located in Block F, Satellite Town, Islamabad. Contact us for your event management needs.`
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: business.address,
    telephone: business.phone,
    geo: { latitude: business.latitude, longitude: business.longitude }
  })
])

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'Contact', href: '#contact' }
]

onMounted(() => {
  const weekday = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  todayHighlight.value = weekday
})

const brand = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900" :style="brand">
    <header class="sticky top-0 z-50 border-b border-zinc-200 bg-white/80 backdrop-blur-sm">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <div class="font-bold text-xl">{{ business.title }}</div>
        
        <div class="hidden md:flex gap-6 items-center">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm hover:text-(--brand-ink)">{{ link.name }}</a>
          <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="rounded-full bg-(--brand) px-4 py-2 text-sm text-white hover:bg-(--brand-dark) motion-safe:transition">Call Now</a>
        </div>

        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen" aria-label="Menu" aria-controls="mobile-menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden border-t p-4 flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMenuOpen = false">{{ link.name }}</a>
        <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="text-(--brand-ink) font-semibold">{{ business.phone }}</a>
      </div>
    </header>

    <main>
      <section id="home" class="mx-auto max-w-7xl px-4 py-16 md:py-24 text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight mb-6">{{ business.title }}</h1>
        <p class="text-xl text-zinc-600 mb-8 max-w-2xl mx-auto">Professional event management services in Islamabad. Let us bring your vision to life.</p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <a :href="business.order_online[0].link" target="_blank" rel="noopener noreferrer" class="rounded-full bg-(--brand) px-8 py-3 text-white font-semibold hover:bg-(--brand-dark) motion-safe:transition">Visit Instagram</a>
          <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="rounded-full border border-zinc-300 px-8 py-3 font-semibold hover:bg-zinc-50 motion-safe:transition">Call {{ business.phone }}</a>
        </div>
      </section>

      <section id="contact" class="mx-auto max-w-7xl px-4 py-16 border-t border-zinc-100">
        <h2 class="text-3xl font-bold mb-10 text-center">Get in touch</h2>
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div class="space-y-6">
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) mt-1" />
              <div>
                <h3 class="font-semibold">Address</h3>
                <p class="text-zinc-600 whitespace-pre-line">{{ business.address }}</p>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink) mt-1" />
              <div>
                <h3 class="font-semibold">Phone</h3>
                <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="text-(--brand-ink) hover:underline">{{ business.phone }}</a>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-globe" class="size-6 text-(--brand-ink) mt-1" />
              <div>
                <h3 class="font-semibold">Instagram</h3>
                <a :href="business.order_online[0].link" target="_blank" rel="noopener noreferrer" class="text-(--brand-ink) hover:underline">Khushi Event Management</a>
              </div>
            </div>
          </div>
          
          <div class="h-64 rounded-xl overflow-hidden shadow-sm border border-zinc-200">
            <iframe 
              :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`" 
              class="w-full h-full"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              :title="`Map showing ${business.title}`"
            ></iframe>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-t border-zinc-100 mt-16">
      <div class="mx-auto max-w-7xl px-4 py-8 text-center text-sm text-zinc-500">
        <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
