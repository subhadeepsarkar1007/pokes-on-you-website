<template>
  <div class="page-container" :class="{ 'page-container--embedded': props.embedded }">
    <div v-if="!props.embedded" class="secondary-bg-abs" aria-hidden="true"></div>

    <div v-if="!props.embedded" class="logo-wrapper">
      <img src="../assets/logo.jpg" alt="Logo" class="scrollable-logo" />
    </div>

    <v-container
      fluid
      class="gallery-container"
      :class="{ 'gallery-container--embedded': props.embedded }"
    >
      <v-row class="filter-wrapper d-flex flex-wrap justify-center mb-6">
        <v-chip
          :class="['ma-1 filter-chip', !selectedFilter ? 'active-chip' : 'glass-chip']"
          elevation="0"
          @click="selectedFilter = null"
        >
          #all
        </v-chip>

        <v-chip
          v-for="tag in filterTags"
          :key="tag"
          :class="['ma-1 filter-chip', selectedFilter === tag ? 'active-chip' : 'glass-chip']"
          elevation="0"
          @click="toggleFilter(tag)"
        >
          #{{ tag }}
        </v-chip>
      </v-row>

      <v-row dense>
        <v-col
          v-for="(image, index) in filteredImagesList"
          :key="image.url"
          cols="4"
          sm="4"
          md="4"
        >
          <v-card class="ma-1 gallery-card" flat color="transparent">
            <v-img
              :src="image.url"
              aspect-ratio="1"
              cover
              class="gallery-thumb loading-blur"
              loading="lazy"
              @click="open(index)"
              @load="($event) => onImgLoad($event)"
            >
              <template v-slot:placeholder>
                <div class="placeholder-skeleton"></div>
              </template>
            </v-img>
            <v-btn
              v-if="props.embedded"
              :color="isSelectedUrl(image.url) ? '#6d5a82' : '#8b76a2'"
              size="x-small"
              variant="flat"
              class="gallery-select-button"
              :disabled="
                !isSelectedUrl(image.url) &&
                props.selectedJewelryUrls.length >= props.maxSelections
              "
              :aria-label="
                isSelectedUrl(image.url)
                  ? `Remove ${image.name} from selection`
                  : `Add ${image.name} to selection`
              "
              @click.stop="toggleImageSelection(image)"
            >
              {{ isSelectedUrl(image.url) ? '✓' : '+' }}
            </v-btn>
            <v-chip
              v-if="props.embedded && isSelectedUrl(image.url)"
              size="x-small"
              color="primary"
              class="gallery-selected-badge"
            >
              Selected
            </v-chip>
          </v-card>
        </v-col>
      </v-row>

      <v-row v-if="filteredImages.length === 0" justify="center" class="mt-10 animate-in">
        <v-col cols="12" class="text-center">
          <p class="text-subtitle-1 mt-2" style="color: #444; font-weight: 500">
            No images found for #{{ selectedFilter }}
          </p>
        </v-col>
      </v-row>

      <v-dialog v-if="!props.embedded" v-model="shippingDialog" persistent max-width="500">
        <v-card class="glass-card pa-6">
          <h3 class="text-center mb-4 menu-title">Shipping Charges</h3>
          <v-divider class="mb-4"></v-divider>

          <div class="terms-content">
            <ul class="policy-list">
              <li>₹50 within West Bengal</li>
              <li>₹100 for other parts of India</li>
            </ul>
            <p class="shipping-offer text-center">Enjoy discounts on upfront purchase.</p>
          </div>
        </v-card>
      </v-dialog>

      <v-dialog v-model="dialog" max-width="90vw" @click:outside="dialog = false">
        <v-card class="dialog-card glass-morphism-dialog" flat @click="dialog = false">
          <v-card-text class="pa-0 d-flex align-center justify-center">
            <div class="image-wrapper">
              <v-img
                :src="filteredImages[selectedIndex]"
                class="dialog-image"
                content-class="custom-img-fit"
                transition="fade-transition"
              >
                <template v-slot:placeholder>
                  <v-row class="fill-height ma-0" align="center" justify="center">
                    <v-progress-circular indeterminate color="#7b62a3" />
                  </v-row>
                </template>
              </v-img>
            </div>
          </v-card-text>
          <v-card-text
            v-if="
              selectedPrice !== null ||
              (props.scheduleMode && selectedImage?.name.toLowerCase().includes('basic'))
            "
            style="text-align: center"
          >
            <div
              :class="{ 'schedule-free-price': props.scheduleMode && isBasicImage(selectedImage) }"
            >
              {{
                props.scheduleMode && isBasicImage(selectedImage)
                  ? 'Free'
                  : `₹${selectedPrice}`
              }}
            </div>
          </v-card-text>
        </v-card>
      </v-dialog>
    </v-container>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, computed, onBeforeUnmount } from 'vue'

const props = withDefaults(
  defineProps<{
    embedded?: boolean
    selectedJewelryUrls?: string[]
    maxSelections?: number
    scheduleMode?: boolean
    selectedPiercingKeyword?: string
  }>(),
  {
    embedded: false,
    selectedJewelryUrls: () => [],
    maxSelections: 3,
    scheduleMode: false,
    selectedPiercingKeyword: '',
  },
)
const emit = defineEmits<{
  'toggle-selection': [image: GalleryImage]
}>()

const modules = import.meta.glob('/src/assets/*.{png,jpg,jpeg,svg,gif,webp}', {
  eager: false,
}) as Record<string, () => Promise<{ default: string }>>

const exclude = ['background.jpg', 'logo.jpg', 'icon.jpg', 'payment-qr.jpg']
const filterTags = [
  'basic',
  'hiddenhelix',
  'hanginghelix',
  'flat',
  'traditionalnavel',
  'floatingnavel',
  'conch',
  'daith',
  'rook',
  'septum',
  'tragus',
  'lobe',
  'upperlobe',
  'traditionalhelix',
  'verticalhelix',
  'forwardhelix',
  'labret',
  'nose',
  'eyebrow',
  'bridge',
  'tongue',
  'nipple',
  'clicker',
  'ring',
]

interface GalleryImage {
  url: string
  name: string
  price: number | null
}

const allImages = ref<GalleryImage[]>([])
const selectedFilter = ref<string | null>(null)
const dialog = ref(false)
const shippingDialog = ref(false)
const selectedIndex = ref(0)
let shippingNoticeTimer: ReturnType<typeof setTimeout> | null = null

function parsePriceFromName(name: string) {
  const match = name.match(/^(\d{3})/)
  return match ? Number(match[1]) : null
}

function showShippingNoticeOnce() {
  if (typeof window === 'undefined') return

  const hasSeenShippingNotice = sessionStorage.getItem('galleryShippingNoticeShown') === 'true'
  if (hasSeenShippingNotice) return

  shippingDialog.value = true
  sessionStorage.setItem('galleryShippingNoticeShown', 'true')

  shippingNoticeTimer = setTimeout(() => {
    shippingDialog.value = false
  }, 3000)
}

onMounted(async () => {
  if (!props.embedded) showShippingNoticeOnce()

  const validPaths = Object.keys(modules).filter((path) => {
    const name = path.split('/').pop() || ''
    return !exclude.includes(name)
  })

  const resolvedImages = await Promise.all(
    validPaths.map(async (path) => {
      // 1. Get the loader function
      const loader = modules[path]

      // 2. Guard: Check if it exists and is a function
      if (typeof loader === 'function') {
        try {
          const mod = (await loader()) as { default: string }
          const filename = path.split('/').pop()?.toLowerCase() || ''
          return {
            url: mod.default,
            name: filename,
            price: parsePriceFromName(filename),
          }
        } catch (err) {
          console.error(`Error loading image at ${path}:`, err)
        }
      }
      return null // Return null for failed loads
    })
  )

  // 3. Filter out any null values from failed loads
  allImages.value = resolvedImages.filter(
    (img): img is GalleryImage => img !== null
  )
})

// Add 'undefined' to the type and a null-check guard
const onImgLoad = (e: Event | string | undefined) => {
  // 1. Guard: If e is undefined or null, exit early
  if (!e) return

  // 2. Check if it's a string (Vuetify sometimes passes the src URL)
  if (typeof e === 'string') return

  // 3. Handle the DOM manipulation safely
  const target = e.target as HTMLElement | null
  if (target) {
    const el = target.closest('.v-img')
    if (el) {
      el.classList.remove('loading-blur')
    }
  }
}

const filteredImagesList = computed(() => {
  const scheduleImages = allImages.value.filter((img) => {
    if (!props.scheduleMode) return true

    const name = img.name.toLowerCase()
    const piercing = props.selectedPiercingKeyword

    if (piercing === 'rook' || piercing === 'eyebrow') {
      return [
        '150basicrookeyebrow.png',
        '180basicrookeyebrow.png',
      ].includes(name)
    }

    if (piercing === 'vertical helix') {
      return [
        '150basicverticalhelix.png',
        '180basictonguenipplebridge.png',
      ].includes(name)
    }

    if (piercing === 'septum' || piercing === 'daith') {
      return [
        '150basicseptumdaith.png',
        '180basicseptumdaith.png',
      ].includes(name)
    }

    if (
      ['navel', 'nipple', 'bridge', 'surface'].includes(piercing)
    ) {
      return false
    }

    return !['ring', 'septum', 'daith'].some((keyword) => name.includes(keyword))
  })

  if (!selectedFilter.value) return scheduleImages
  return scheduleImages.filter((img) =>
    img.name.includes(selectedFilter.value!.toLowerCase()),
  )
})

const filteredImages = computed(() => filteredImagesList.value.map((img) => img.url))
const selectedPrice = computed(() => filteredImagesList.value[selectedIndex.value]?.price ?? null)
const selectedImage = computed(() => filteredImagesList.value[selectedIndex.value])

onBeforeUnmount(() => {
  if (shippingNoticeTimer) {
    clearTimeout(shippingNoticeTimer)
  }
})

function toggleFilter(tag: string) {
  selectedFilter.value = selectedFilter.value === tag ? null : tag
}

function open(index: number) {
  selectedIndex.value = index
  dialog.value = true
}

function isSelectedUrl(url: string) {
  return props.selectedJewelryUrls.includes(url)
}

function toggleImageSelection(image: GalleryImage) {
  emit('toggle-selection', image)
}

function isBasicImage(image: GalleryImage | undefined) {
  return image?.name.toLowerCase().includes('basic') ?? false
}
</script>

<style scoped>
/* Base Layout */
.page-container {
  width: 100%;
  min-height: 100vh;
  position: relative;
  background-image: url('../assets/background.jpg');
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
}

.page-container--embedded {
  min-height: 0;
  background: transparent !important;
}

.secondary-bg-abs {
  background-color: #d8d9f7;
  width: 100vw;
  height: 100vh;
  position: fixed;
  top: 0;
  left: 0;
  z-index: 0;
}

.logo-wrapper {
  display: flex;
  justify-content: center;
  position: relative;
  z-index: 1;
  top: -60px;
  margin-bottom: -70px;
}

.scrollable-logo {
  height: 180px;
  width: auto;
  object-fit: contain;
}

.gallery-container {
  position: relative;
  z-index: 1;
  padding-bottom: 80px;
}

.gallery-container--embedded {
  padding: 0 16px !important;
  background: transparent !important;
}

.schedule-free-price {
  color: #1976d2;
  font-weight: 600;
}

/* Filter Section */
.filter-wrapper {
  position: relative;
  height: auto;
  width: auto;
  object-fit: contain;
  top: 0;
  z-index: 10;
  padding: 10px 0;
}

/* NEW Glass Morphism for Chips */
.filter-chip {
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  border-radius: 15px !important;
}

/* Default State: Glass Morphism with Black Text */
.glass-chip {
  background: rgba(255, 255, 255, 0.45);
  backdrop-filter: blur(15px);
  -webkit-backdrop-filter: blur(15px);
  border-radius: 24px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.03);
}

/* Active State: Lavender Shade */
.active-chip {
  background: #7b62a3 !important;
  color: #ffffff !important;
  box-shadow: 0 4px 15px rgba(123, 98, 163, 0.3) !important;
}

/* Gallery Grid Styles */
.gallery-thumb {
  cursor: pointer;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.2);
  transition: transform 0.2s ease;
  overflow: hidden;
}

.gallery-card {
  position: relative;
  overflow: visible !important;
}

.gallery-select-button {
  position: absolute;
  right: -5px;
  bottom: -6px;
  z-index: 20;
  width: 24px;
  min-width: 24px !important;
  height: 24px;
  padding: 0 !important;
  border-radius: 50%;
  font-size: 18px;
  line-height: 1;
}

.gallery-thumb:hover {
  transform: scale(1.02);
}

.gallery-selected-badge {
  position: absolute;
  top: 8px;
  left: 8px;
  z-index: 1;
}

/* Hazy Loading */
.loading-blur :deep(.v-img__img) {
  filter: blur(15px) grayscale(20%);
  transform: scale(1.1);
}

.gallery-thumb :deep(.v-img__img) {
  filter: blur(0px) grayscale(0%);
  transform: scale(1);
  transition: filter 0.6s ease-out, transform 0.6s ease-out;
}

.placeholder-skeleton {
  width: 100%;
  height: 100%;
  background: rgba(255, 255, 255, 0.2);
}

/* Dialog Glass Morphism */
.glass-morphism-dialog {
  background: rgba(255, 255, 255, 0.45);
  backdrop-filter: blur(15px);
  -webkit-backdrop-filter: blur(15px);
  border-radius: 24px;
  border: 1px solid rgba(255, 255, 255, 0.5);
}

.shipping-offer {
  margin-top: 40px;
  font-weight: 600;
  color: #b00020;
}

.menu-title {
  color: #4a4a4a;
  font-family: inherit;
  font-weight: 700;
}

.policy-list {
  padding-left: 20px;
  color: #4a4a4a;
  font-size: 0.95rem;
  line-height: 1.6;
}

.policy-list li {
  margin-bottom: 8px;
}

.glass-card {
  background: rgba(255, 255, 255, 0.9) !important;
  border-radius: 30px !important;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15) !important;
  z-index: 2;
  backdrop-filter: none !important;
  -webkit-backdrop-filter: none !important;
}

.image-wrapper {
  width: 100%;
  max-height: 85vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 15px;
}

.dialog-image {
  border-radius: 12px;
  max-height: 80vh;
}

:deep(.custom-img-fit) {
  object-fit: contain !important;
}

.animate-in {
  animation: fadeIn 0.5s ease-out both;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}
</style>
