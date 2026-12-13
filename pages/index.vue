<script setup lang="ts">
import { ref, computed } from 'vue'
import { CAR_MODELS, FAQS, type CarModel } from '~/data/autoData'
import { MODEL_PAGES } from '~/data/modelPages'

// Filter tabs for Model range
const activeBrandFilter = ref('all')
const brandTabs = [
  { id: 'all', label: 'Все модели' },
  { id: 'Zeekr', label: 'Zeekr' },
  { id: 'Geely', label: 'Geely' },
  { id: 'Changan', label: 'Changan' },
  { id: 'Toyota', label: 'Toyota (Китай)' },
  { id: 'Deepal', label: 'Deepal' },
  { id: 'Tank', label: 'Tank' },
  { id: 'Hongqi', label: 'Hongqi' },
  { id: 'Chevrolet', label: 'Chevrolet (КНР)' },
  { id: 'Hyundai', label: 'Hyundai & Kia' },
  { id: 'BYD', label: 'BYD' },
  { id: 'LiXiang', label: 'LiXiang' }
]

const filteredCars = computed(() => {
  if (activeBrandFilter.value === 'all') return CAR_MODELS
  return CAR_MODELS.filter(c => c.brand.toLowerCase().includes(activeBrandFilter.value.toLowerCase()))
})

// Configurator State - ONLY RUSSIFICATION
const selectedCarId = ref('zeekr-001')
const activeCar = computed(() => CAR_MODELS.find(c => c.id === selectedCarId.value) || CAR_MODELS[0]!)

const whatsappBookingUrl = computed(() => {
  const message = [
    `Здравствуйте! Заявка на русификацию с сайта justnice.me:`,
    `• Автомобиль: ${activeCar.value.name}`,
    `• Услуга: Профессиональная русификация под ключ (экраны, HUD, 2GIS, Яндекс)`,
    `• Чипсет: ${activeCar.value.chipset}`,
    `• Стоимость: ${activeCar.value.price.toLocaleString('ru-RU')} тг.`,
    `Подскажите, когда ближайшее свободное окно для записи?`
  ].join('\n')

  return `https://wa.me/77772389939?text=${encodeURIComponent(message)}`
})

const selectCarAndScroll = (carId: string) => {
  selectedCarId.value = carId
  const el = document.getElementById('calculator')
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}

// FAQ Accordion State
const openFaqIndex = ref<number | null>(0)
const toggleFaq = (index: number) => {
  openFaqIndex.value = openFaqIndex.value === index ? null : index
}

// Comprehensive Schema.org JSON-LD for Google Rich Results
const schemaLocalBusiness = {
  '@context': 'https://schema.org',
  '@type': 'AutoRepair',
  name: 'JUSTNICE AutoTech — Русификация китайских авто в Алматы',
  image: 'https://www.justnice.me/images/hero-car.jpg',
  logo: 'https://www.justnice.me/images/logo-flow.jpg',
  url: 'https://www.justnice.me/',
  telephone: '+77772389939',
  priceRange: '40000 KZT - 140000 KZT',
  address: {
    '@type': 'PostalAddress',
    addressLocality: 'Алматы',
    addressCountry: 'KZ'
  },
  openingHoursSpecification: [
    {
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
      opens: '09:00',
      closes: '21:00'
    }
  ],
  areaServed: {
    '@type': 'City',
    name: 'Алматы'
  },
  description: 'Профессиональная русификация и программная адаптация китайских электромобилей и гибридов (Zeekr, LiXiang, BYD, Geely, Changan, Toyota) в Алматы.',
  hasOfferCatalog: {
    '@type': 'OfferCatalog',
    name: 'Пакеты русификации',
    itemListElement: CAR_MODELS.map(car => ({
      '@type': 'Offer',
      itemOffered: {
        '@type': 'Service',
        name: `Русификация ${car.name}`
      },
      price: car.price,
      priceCurrency: 'KZT'
    }))
  }
}

const schemaFaq = {
  '@context': 'https://schema.org',
  '@type': 'FAQPage',
  mainEntity: FAQS.map(faq => ({
    '@type': 'Question',
    name: faq.q,
    acceptedAnswer: {
      '@type': 'Answer',
      text: faq.a
    }
  }))
}

// SEO Head Meta
useHead({
  title: 'Русификация и прошивка китайских авто в Алматы — Zeekr, Monjaro, Camry 80, BYD | JUSTNICE',
  meta: [
    { name: 'google-site-verification', content: '8SC6DHDD0rc0_IKD_7cy8muEYWuTrMav6TxsogKTkW8' },
    { name: 'yandex-verification', content: '72bce816922a2b27' },
    {
      name: 'description',
      content: 'Профессиональная русификация и прошивка мультимедиа китайских авто в Алматы. Перевод приборки, центральных дисплеев и HUD, 2GIS и Яндекс Навигатор с предупреждением о дорожных камерах «Сергек». 100% сохранение дилерской гарантии.'
    },
    {
      name: 'keywords',
      content: 'русификация китайских авто алматы, прошивка китайских авто алматы, русификация zeekr алматы, русификация monjaro алматы, русификация lixiang алматы, русификация byd алматы, прошивка авто алматы, русификация changan алматы, русификация deepal алматы, русификация tank алматы'
    },
    { property: 'og:title', content: 'Русификация и прошивка китайских авто в Алматы — Zeekr, Monjaro, Camry 80, BYD' },
    { property: 'og:description', content: 'Официальная русификация и прошивка мультимедиа китайских авто в Алматы. 2GIS, Яндекс Навигатор, гарантия 12 месяцев. Онлайн-расчет стоимости.' },
    { property: 'og:url', content: 'https://www.justnice.me/' },
    { property: 'og:image', content: 'https://www.justnice.me/images/hero-car.jpg' },
    { name: 'twitter:title', content: 'Русификация и прошивка китайских авто в Алматы — JUSTNICE' },
    { name: 'twitter:description', content: 'Профессиональная русификация и прошивка приборных панелей и экранов Zeekr, Monjaro, Camry 80, BYD в Алматы.' }
  ],
  link: [
    { rel: 'canonical', href: 'https://www.justnice.me/' }
  ],
  script: [
    { type: 'application/ld+json', children: JSON.stringify(schemaLocalBusiness) },
    { type: 'application/ld+json', children: JSON.stringify(schemaFaq) }
  ]
})
</script>

<template>
  <div class="bg-white text-black">

    <!-- 1. AUDI-STYLE HERO BANNER WITH REAL CAR IMAGE (FROM GOOGLE FLOW) -->
    <section class="relative bg-[#050608] text-white overflow-hidden border-b border-[#222222]">
      <div class="absolute inset-0 z-0">
        <img
          src="/images/hero-car.webp"
          alt="Luxury Electric Vehicle"
          class="w-full h-full object-cover object-center opacity-45 md:opacity-60"
        />
        <div class="absolute inset-0 bg-gradient-to-r from-[#050608] via-[#050608]/75 to-transparent"></div>
        <div class="absolute inset-0 bg-gradient-to-t from-[#050608] via-transparent to-[#050608]/50"></div>
      </div>

      <div class="container-audi relative z-10 pt-32 pb-24 md:pt-44 md:pb-36">
        <div class="max-w-2xl text-left">
          <div class="flex items-center gap-2 mb-4">
            <span class="inline-block h-1.5 w-1.5 bg-[#f50537]"></span>
            <span class="text-xs font-semibold tracking-widest text-[#f50537] uppercase">
              Инженерная лаборатория • Алматы
            </span>
          </div>

          <h1 class="title-lg text-white mb-5">
            Профессиональная русификация китайских авто в Алматы
          </h1>

          <p class="text-lg text-[#cccccc] font-light leading-relaxed mb-10 max-w-xl">
            Официальная программная адаптация <strong class="text-white font-medium">Zeekr, LiXiang, BYD, Geely, Changan и Toyota</strong>. Полный перевод экранов и проекции HUD, лицензионный 2GIS и Яндекс с предупреждением о камерах контроля скорости без потери дилерской гарантии.
          </p>

          <div class="btn-group">
            <a href="#calculator" class="btn btn-primary">
              <span>Рассчитать стоимость</span>
              <span class="ml-2">→</span>
            </a>
            <a
              href="https://wa.me/77772389939?text=%D0%97%D0%B4%D1%80%D0%B0%D0%B2%D1%81%D1%82%D0%B2%D1%83%D0%B9%D1%82%D0%B5!%20%D0%A5%D0%BE%D1%87%D1%83%20%D1%83%D0%B7%D0%BD%D0%B0%D1%82%D1%8C%20%D1%81%D1%82%D0%BE%D0%B8%D0%BC%D0%BE%D1%81%D1%82%D1%8C%20%D1%80%D1%83%D1%81%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D0%B8."
              target="_blank"
              rel="noopener noreferrer"
              class="btn btn-default"
            >
              <span>Записаться в WhatsApp</span>
            </a>
          </div>
        </div>

        <!-- 3 Pillars Row -->
        <div class="mt-20 pt-8 border-t border-white/10 grid grid-cols-1 sm:grid-cols-3 gap-8">
          <div>
            <span class="text-xs font-semibold text-[#f50537] uppercase tracking-wider">01 / Безопасность</span>
            <h4 class="text-sm font-medium text-white mt-1">100% Сохранение гарантии</h4>
            <p class="text-xs text-[#999999] font-light mt-1">Работаем только с блоком мультимедиа IVI. Силовая батарея и блоки двигателя не затрагиваются.</p>
          </div>
          <div>
            <span class="text-xs font-semibold text-[#f50537] uppercase tracking-wider">02 / Навигация</span>
            <h4 class="text-sm font-medium text-white mt-1">2GIS и Яндекс Навигатор</h4>
            <p class="text-xs text-[#999999] font-light mt-1">Официальные навигационные сервисы с онлайн-предупреждением о дорожных камерах контроля скорости («Сергек») и полосах Bus Lane.</p>
          </div>
          <div>
            <span class="text-xs font-semibold text-[#f50537] uppercase tracking-wider">03 / Надежность</span>
            <h4 class="text-sm font-medium text-white mt-1">Официальная гарантия 12 мес.</h4>
            <p class="text-xs text-[#999999] font-light mt-1">Полный бэкап заводской прошивки и бесплатная поддержка при OTA-обновлениях.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. AUDI MODEL RANGE SECTION WITH FLOW IMAGES -->
    <section id="models" class="scroll-mt-24 py-24 bg-white border-b border-[#f0f0f0]">
      <div class="container-audi">
        <div class="flex flex-col md:flex-row md:items-end justify-between mb-12">
          <div>
            <span class="text-xs font-semibold tracking-widest text-[#f50537] uppercase">Каталог решений</span>
            <h2 class="title-md text-black mt-2">Модельный ряд</h2>
          </div>
          <p class="text-sm color-gray fw-300 mt-2 md:mt-0 max-w-md">
            Выберите ваш автомобиль для просмотра деталей русификации и фиксации стоимости.
          </p>
        </div>

        <!-- Filter Tabs -->
        <div class="flex flex-wrap gap-2 md:gap-4 mb-12 border-b border-[#e5e5e5] pb-4">
          <button
            v-for="tab in brandTabs"
            :key="tab.id"
            @click="activeBrandFilter = tab.id"
            type="button"
            :class="[
              'text-sm font-medium py-2 px-3 transition-colors border-b-2 -mb-[18px]',
              activeBrandFilter === tab.id
                ? 'border-black text-black font-semibold'
                : 'border-transparent text-[#777777] hover:text-black'
            ]"
          >
            {{ tab.label }}
          </button>
        </div>

        <!-- Car Cards Grid -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div
            v-for="car in filteredCars"
            :key="car.id"
            class="group border border-[#e5e5e5] bg-[#fafafa] p-6 flex flex-col justify-between transition-all duration-300 hover:border-black hover:bg-white hover:shadow-lg"
          >
            <div>
              <!-- Car Photo from Flow -->
              <div class="h-44 overflow-hidden bg-black mb-6 border border-[#e5e5e5] relative">
                <img
                  :src="car.image"
                  :alt="car.name"
                  class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-500"
                />
                <span v-if="car.popular" class="absolute top-3 right-3 text-[10px] uppercase font-bold tracking-wider px-2 py-0.5 bg-[#f50537] text-white">
                  Топ выбор
                </span>
              </div>

              <div class="text-xs font-bold uppercase tracking-wider text-[#777777] mb-1">{{ car.brand }}</div>
              <h3 class="text-xl font-bold text-black mb-1">{{ car.name }}</h3>

              <div class="text-[#777777] font-light text-xs mb-4">
                {{ car.timeHours }} • {{ car.chipset }}
              </div>

              <!-- Price -->
              <div class="text-2xl font-bold text-black mb-6">
                {{ car.price.toLocaleString('ru-RU') }} тг
                <span class="text-xs font-light text-[#777777] block mt-0.5">русификация под ключ</span>
              </div>

              <div class="h-[1px] bg-[#e5e5e5] mb-6"></div>

              <!-- Feature Bullets -->
              <ul class="space-y-2 text-xs text-[#444444] mb-8 font-light">
                <li v-for="feat in car.features" :key="feat" class="flex items-start gap-2.5">
                  <span class="text-[#f50537] font-bold">✓</span>
                  <span>{{ feat }}</span>
                </li>
              </ul>
            </div>

            <div class="pt-4 border-t border-[#e5e5e5] space-y-2">
              <button
                @click="selectCarAndScroll(car.id)"
                type="button"
                class="btn btn-black-primary w-full text-xs"
              >
                <span>Выбрать для русификации</span>
                <span class="ml-2">→</span>
              </button>
              <NuxtLink
                :to="'/brands/' + car.brandSlug"
                class="text-[11px] text-[#666666] hover:text-black underline block text-center transition-colors py-1"
              >
                Подробнее о прошивке {{ car.brand }} →
              </NuxtLink>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 2.5 SPECIALIZED SERVICES & CHECKER -->
    <section id="popular-models" class="scroll-mt-24 py-14 bg-[#fafafa] border-b border-[#f0f0f0]">
      <div class="container-audi">
        <div class="flex flex-col md:flex-row md:items-end justify-between mb-8 gap-4">
          <div>
            <span class="text-xs font-semibold tracking-widest text-[#f50537] uppercase">Отдельные услуги</span>
            <h2 class="title-sm text-black mt-1">Дооснащение и прошивка в Алматы</h2>
          </div>
          <NuxtLink
            to="/check"
            class="text-xs font-bold uppercase tracking-wider text-black border border-black px-4 py-2.5 hover:bg-black hover:text-white transition-colors self-start md:self-auto"
          >
            Проверить прошивку и чип авто →
          </NuxtLink>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <NuxtLink
            v-for="model in MODEL_PAGES"
            :key="model.slug"
            :to="`/models/${model.slug}`"
            class="group bg-white border border-[#e5e5e5] p-5 flex items-center justify-between gap-4 hover:border-black transition-colors"
          >
            <div>
              <div class="text-xs font-semibold uppercase tracking-wider text-[#777777]">{{ model.brand }}</div>
              <div class="text-base font-bold text-black mt-0.5 group-hover:text-[#f50537] transition-colors">
                {{ model.modelsLabel }}
              </div>
              <div class="text-xs text-[#555555] mt-1">
                от {{ model.priceFrom.toLocaleString('ru-RU') }} ₸
              </div>
            </div>
            <span class="text-lg text-[#777777] group-hover:text-black group-hover:translate-x-1 transition-all shrink-0">→</span>
          </NuxtLink>
        </div>
      </div>
    </section>

    <!-- 3. CONFIGURATOR (FOCUSED 100% ON RUSSIFICATION ONLY) -->
    <section id="calculator" class="scroll-mt-24 py-24 bg-[#f8f8f8] border-b border-[#f0f0f0]">
      <div class="container-audi">
        <div class="max-w-3xl mx-auto mb-14 text-center">
          <span class="text-xs font-semibold tracking-widest text-[#f50537] uppercase">Прямой расчет</span>
          <h2 class="title-md text-black mt-2">Калькулятор русификации</h2>
          <p class="text-sm color-gray fw-300 mt-3">
            Выберите модель автомобиля. Стоимость фиксируется и подтверждается при записи.
          </p>
        </div>

        <div class="bg-white border border-black p-8 md:p-12 max-w-4xl mx-auto shadow-sm">
          <div class="grid grid-cols-1 md:grid-cols-2 gap-10">
            <!-- Left: Select car -->
            <div>
              <div class="text-xs font-bold uppercase tracking-wider text-black mb-4">
                1. Выберите модель автомобиля
              </div>
              <div class="space-y-2 max-h-[420px] overflow-y-auto pr-1">
                <button
                  v-for="car in CAR_MODELS"
                  :key="car.id"
                  @click="selectedCarId = car.id"
                  type="button"
                  :class="[
                    'w-full text-left p-4 border transition-all flex items-center justify-between',
                    selectedCarId === car.id
                      ? 'bg-black text-white border-black'
                      : 'bg-white text-black border-[#e5e5e5] hover:border-black'
                  ]"
                >
                  <div>
                    <p class="font-bold text-sm">{{ car.name }}</p>
                    <p :class="['text-xs font-light mt-0.5', selectedCarId === car.id ? 'text-[#cccccc]' : 'text-[#777777]']">
                      {{ car.timeHours }}
                    </p>
                  </div>
                  <span :class="['text-xs font-semibold', selectedCarId === car.id ? 'text-white' : 'text-[#f50537]']">
                    {{ car.price.toLocaleString('ru-RU') }} тг
                  </span>
                </button>
              </div>
            </div>

            <!-- Right: What is included & Booking -->
            <div class="flex flex-col justify-between border-t md:border-t-0 md:border-l border-[#e5e5e5] pt-8 md:pt-0 md:pl-10">
              <div>
                <div class="text-xs font-bold uppercase tracking-wider text-black mb-4">
                  2. В комплекс русификации входит
                </div>

                <div class="flex items-center gap-4 mb-4 p-3 bg-[#fafafa] border border-[#e5e5e5]">
                  <img :src="activeCar.image" :alt="activeCar.name" class="w-20 h-14 object-cover border border-[#e5e5e5]" />
                  <div>
                    <h4 class="font-bold text-sm text-black">{{ activeCar.name }}</h4>
                    <p class="text-xs text-[#777777]">{{ activeCar.chipset }} • {{ activeCar.timeHours }}</p>
                  </div>
                </div>

                <div class="space-y-3 bg-[#fafafa] border border-[#e5e5e5] p-4 mb-6 text-xs text-[#333333]">
                  <div class="flex items-start gap-2.5">
                    <span class="text-[#f50537] font-bold">✓</span>
                    <span><strong>Полный перевод интерфейса:</strong> приборная панель, центральный экран, пассажирский дисплей и HUD.</span>
                  </div>
                  <div class="flex items-start gap-2.5">
                    <span class="text-[#f50537] font-bold">✓</span>
                    <span><strong>Лицензионная навигация:</strong> 2GIS Алматы и Яндекс Навигатор с голосовой Алисой.</span>
                  </div>
                  <div class="flex items-start gap-2.5">
                    <span class="text-[#f50537] font-bold">✓</span>
                    <span><strong>База дорожных камер:</strong> онлайн-предупреждения о скоростных камерах «Сергек» и полосах Bus Lane.</span>
                  </div>
                  <div class="flex items-start gap-2.5">
                    <span class="text-[#f50537] font-bold">✓</span>
                    <span><strong>Сохранение гарантии:</strong> снятие полного бэкапа оригинальной прошивки. Гарантия 12 месяцев.</span>
                  </div>
                </div>
              </div>

              <!-- Total Card -->
              <div class="p-6 bg-[#f7f7f7] border border-[#e5e5e5]">
                <div class="text-xs uppercase font-medium text-[#777777]">Итоговая стоимость под ключ</div>
                <div class="text-3xl font-extrabold text-black tracking-tight my-1">
                  {{ activeCar.price.toLocaleString('ru-RU') }} тг
                </div>
                <p class="text-xs text-[#777777] font-light mb-4">Автомобиль: {{ activeCar.name }}</p>

                <a
                  :href="whatsappBookingUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="btn btn-black-primary w-full"
                >
                  <span>Записаться в WhatsApp</span>
                  <span class="ml-2">→</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. AUDI 3-COLUMN STANDARDS (#for__clients 100% Match) -->
    <section id="technologies" class="scroll-mt-24 py-24 bg-white border-b border-[#f0f0f0]">
      <div class="container-audi">
        <div class="mb-14">
          <span class="text-xs font-semibold tracking-widest text-[#f50537] uppercase">Стандарты качества</span>
          <h2 class="title-md text-black mt-2">Почему выбирают JUSTNICE</h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="border border-[#e5e5e5] p-8 flex flex-col justify-between hover:border-black transition-colors">
            <div>
              <span class="text-xs font-bold text-[#f50537] tracking-widest uppercase">01 / Безопасность</span>
              <h3 class="text-xl font-bold text-black mt-3 mb-3">Сохранение дилерской гарантии</h3>
              <p class="text-sm text-[#666666] font-light leading-relaxed mb-6">
                Мы модифицируем исключительно софт мультимедийного блока IVI. Блоки управления тяговой батареей (BMS), двигателями и ходовой частью остаются нетронутыми.
              </p>
            </div>
            <div class="pt-6 border-t border-[#f0f0f0] text-xs font-medium text-black">
              Оригинальный заводской бэкап системы
            </div>
          </div>

          <div class="border border-[#e5e5e5] p-8 flex flex-col justify-between hover:border-black transition-colors">
            <div>
              <span class="text-xs font-bold text-[#f50537] tracking-widest uppercase">02 / Навигация</span>
              <h3 class="text-xl font-bold text-black mt-3 mb-3">2GIS и камеры «Сергек»</h3>
              <p class="text-sm text-[#666666] font-light leading-relaxed mb-6">
                Устанавливаем официальный навигационный комплекс с онлайн-пробками и актуальной базой скоростных камер «Сергек» и автобусных полос по всему Казахстану.
              </p>
            </div>
            <div class="pt-6 border-t border-[#f0f0f0] text-xs font-medium text-black">
              Голосовые подсказки и маршруты без задержек
            </div>
          </div>

          <div class="border border-[#e5e5e5] p-8 flex flex-col justify-between hover:border-black transition-colors">
            <div>
              <span class="text-xs font-bold text-[#f50537] tracking-widest uppercase">03 / Сопровождение</span>
              <h3 class="text-xl font-bold text-black mt-3 mb-3">Гарантия 12 месяцев</h3>
              <p class="text-sm text-[#666666] font-light leading-relaxed mb-6">
                Предоставляем официальный гарантийный талон на программное обеспечение. В случае выхода OTA-обновлений помогаем сохранить или накатить локализацию.
              </p>
            </div>
            <div class="pt-6 border-t border-[#f0f0f0] text-xs font-medium text-black">
              Прямая инженерная поддержка клиентов
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 5. 4-STEP QUALITY PROCESS -->
    <section id="process" class="scroll-mt-24 py-24 bg-[#f8f8f8] border-b border-[#f0f0f0]">
      <div class="container-audi">
        <div class="mb-14">
          <span class="text-xs font-semibold tracking-widest text-[#f50537] uppercase">Регламент</span>
          <h2 class="title-md text-black mt-2">Порядок русификации</h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
          <div class="bg-white border border-[#e5e5e5] p-8">
            <span class="text-2xl font-black text-black">01</span>
            <h4 class="text-base font-bold text-black mt-4 mb-2">Диагностика</h4>
            <p class="text-xs text-[#666666] font-light leading-relaxed">
              Проверка ревизии чипсета (Qualcomm 8155/8295) и создание полного резервного образа оригинальной прошивки.
            </p>
          </div>

          <div class="bg-white border border-[#e5e5e5] p-8">
            <span class="text-2xl font-black text-black">02</span>
            <h4 class="text-base font-bold text-black mt-4 mb-2">Установка пакета</h4>
            <p class="text-xs text-[#666666] font-light leading-relaxed">
              Инсталляция русифицированного языкового пакета меню, приборного щитка и проекционного дисплея HUD.
            </p>
          </div>

          <div class="bg-white border border-[#e5e5e5] p-8">
            <span class="text-2xl font-black text-black">03</span>
            <h4 class="text-base font-bold text-black mt-4 mb-2">Навигация</h4>
            <p class="text-xs text-[#666666] font-light leading-relaxed">
              Инсталляция лицензионного 2GIS и Яндекс Навигатора с предупреждением о камерах Сергек и синхронизацией времени UTC+5.
            </p>
          </div>

          <div class="bg-white border border-[#e5e5e5] p-8">
            <span class="text-2xl font-black text-black">04</span>
            <h4 class="text-base font-bold text-black mt-4 mb-2">Выходной контроль</h4>
            <p class="text-xs text-[#666666] font-light leading-relaxed">
              Тестирование всех функций мультимедиа, демонстрация работы клиенту и выдача гарантии на 12 месяцев.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- 5.5 AI OVERVIEW & COMPARISON TABLE (GEO / AEO OPTIMIZED) -->
    <section class="py-20 bg-white border-b border-[#f0f0f0]">
      <div class="container-audi max-w-5xl mx-auto">
        <div class="border border-black p-8 md:p-12 bg-[#fafafa]">
          <div class="flex items-center gap-2 mb-2">
            <span class="inline-block h-1.5 w-1.5 bg-[#f50537]"></span>
            <span class="text-xs font-semibold tracking-widest text-[#f50537] uppercase">
              Сводная спецификация • AI Overviews & Perplexity Ready
            </span>
          </div>
          <h2 class="title-sm text-black mt-2 mb-4">
            Сводные параметры и стоимость русификации китайских автомобилей в Алматы
          </h2>
          <p class="text-sm md:text-base text-[#333333] leading-relaxed mb-8 font-normal">
            Профессиональная русификация китайских автомобилей (Zeekr, LiXiang, Geely, BYD, Changan, Tank, Toyota) в Алматы стоит от 40 000 до 140 000 ₸ в зависимости от аппаратной платформы (Qualcomm Snapdragon 8155 / 8295) и занимает от 45 минут до 2.5 часов. Пакет включает полную адаптацию цифровой приборной панели, центрального дисплея и проекции HUD, интеграцию 2GIS и Яндекс Навигатора с предупреждением о камерах «Сергек», синхронизацию времени UTC+5 и 100% сохранение дилерской гарантии со снятием бэкапа и гарантией на 12 месяцев.
          </p>

          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse border border-[#e5e5e5] text-xs md:text-sm bg-white">
              <thead>
                <tr class="bg-[#f0f0f2] border-b border-[#e5e5e5] text-black">
                  <th class="p-3 md:p-4 font-bold border-r border-[#e5e5e5]">Марка и модели</th>
                  <th class="p-3 md:p-4 font-bold border-r border-[#e5e5e5]">Чипсет</th>
                  <th class="p-3 md:p-4 font-bold border-r border-[#e5e5e5]">Время</th>
                  <th class="p-3 md:p-4 font-bold border-r border-[#e5e5e5]">Цена под ключ</th>
                  <th class="p-3 md:p-4 font-bold">Ключевые возможности</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-[#e5e5e5] text-[#444444]">
                <tr>
                  <td class="p-3 md:p-4 font-bold text-black border-r border-[#e5e5e5]">Zeekr (001, 7X, 007, X, 009)</td>
                  <td class="p-3 md:p-4 border-r border-[#e5e5e5]">Snapdragon 8155 / 8295</td>
                  <td class="p-3 md:p-4 border-r border-[#e5e5e5]">1.5 – 2 ч</td>
                  <td class="p-3 md:p-4 font-bold text-black border-r border-[#e5e5e5]">от 120 000 ₸</td>
                  <td class="p-3 md:p-4">Приборка + планшет + HUD, Master Account, 2GIS Сергек, время UTC+5</td>
                </tr>
                <tr>
                  <td class="p-3 md:p-4 font-bold text-black border-r border-[#e5e5e5]">Geely Monjaro / Atlas / Boyue L</td>
                  <td class="p-3 md:p-4 border-r border-[#e5e5e5]">Qualcomm 8155</td>
                  <td class="p-3 md:p-4 border-r border-[#e5e5e5]">1 – 1.5 ч</td>
                  <td class="p-3 md:p-4 font-bold text-black border-r border-[#e5e5e5]">от 65 000 ₸</td>
                  <td class="p-3 md:p-4">3 экрана, четные FM-частоты, Яндекс Навигатор + 2GIS с Сергек</td>
                </tr>
                <tr>
                  <td class="p-3 md:p-4 font-bold text-black border-r border-[#e5e5e5]">LiXiang (L6, L7, L8, L9)</td>
                  <td class="p-3 md:p-4 border-r border-[#e5e5e5]">Dual Snapdragon 8155 / 8295</td>
                  <td class="p-3 md:p-4 border-r border-[#e5e5e5]">2 – 2.5 ч</td>
                  <td class="p-3 md:p-4 font-bold text-black border-r border-[#e5e5e5]">от 140 000 ₸</td>
                  <td class="p-3 md:p-4">Слот под SIM-карту РК, рулевой экран, потолочный монитор, 4G сеть</td>
                </tr>
                <tr>
                  <td class="p-3 md:p-4 font-bold text-black border-r border-[#e5e5e5]">BYD (Song Plus, Han, Yuan Up, Seal)</td>
                  <td class="p-3 md:p-4 border-r border-[#e5e5e5]">Snapdragon 665 / 690 DiLink</td>
                  <td class="p-3 md:p-4 border-r border-[#e5e5e5]">45 – 60 мин</td>
                  <td class="p-3 md:p-4 font-bold text-black border-r border-[#e5e5e5]">от 45 000 ₸</td>
                  <td class="p-3 md:p-4">Поворотный экран, свободная установка APK, CarPlay, 2GIS Сергек</td>
                </tr>
                <tr>
                  <td class="p-3 md:p-4 font-bold text-black border-r border-[#e5e5e5]">Changan (Uni-K, Uni-V, CS55 Plus)</td>
                  <td class="p-3 md:p-4 border-r border-[#e5e5e5]">Qualcomm / MediaTek</td>
                  <td class="p-3 md:p-4 border-r border-[#e5e5e5]">1 – 1.5 ч</td>
                  <td class="p-3 md:p-4 font-bold text-black border-r border-[#e5e5e5]">от 45 000 ₸</td>
                  <td class="p-3 md:p-4">3 экрана приборки, русский голосовой помощник, Яндекс Навигатор</td>
                </tr>
                <tr>
                  <td class="p-3 md:p-4 font-bold text-black border-r border-[#e5e5e5]">Tank (300, 500, 400, 700)</td>
                  <td class="p-3 md:p-4 border-r border-[#e5e5e5]">Snapdragon 8155 Coffee OS</td>
                  <td class="p-3 md:p-4 border-r border-[#e5e5e5]">1.5 ч</td>
                  <td class="p-3 md:p-4 font-bold text-black border-r border-[#e5e5e5]">от 70 000 ₸</td>
                  <td class="p-3 md:p-4">Перевод щитка, сохранение оффроуд-режимов 4x4, европейские радиоволны</td>
                </tr>
                <tr>
                  <td class="p-3 md:p-4 font-bold text-black border-r border-[#e5e5e5]">Toyota Китай (Camry 80, RAV4)</td>
                  <td class="p-3 md:p-4 border-r border-[#e5e5e5]">Qualcomm 8155 / TSS 3.0</td>
                  <td class="p-3 md:p-4 border-r border-[#e5e5e5]">1 – 1.5 ч</td>
                  <td class="p-3 md:p-4 font-bold text-black border-r border-[#e5e5e5]">от 65 000 ₸</td>
                  <td class="p-3 md:p-4">Метрическая адаптация (км/ч, °C, л/100км), беспроводной CarPlay</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- 6. AUDI FAQ ACCORDION -->
    <section id="faq" class="scroll-mt-24 py-24 bg-white border-b border-[#f0f0f0]">
      <div class="container-audi max-w-4xl mx-auto">
        <div class="text-center mb-14">
          <span class="text-xs font-semibold tracking-widest text-[#f50537] uppercase">Ответы на вопросы</span>
          <h2 class="title-md text-black mt-2">Часто задаваемые вопросы</h2>
        </div>

        <div class="border-t border-[#e5e5e5]">
          <div
            v-for="(faq, idx) in FAQS"
            :key="idx"
            class="border-b border-[#e5e5e5]"
          >
            <button
              @click="toggleFaq(idx)"
              type="button"
              class="w-full py-6 flex items-center justify-between text-left text-base md:text-lg font-medium text-black hover:text-[#f50537] transition-colors"
            >
              <span class="pr-6">{{ faq.q }}</span>
              <span class="text-2xl font-light text-[#888888] shrink-0">
                {{ openFaqIndex === idx ? '−' : '+' }}
              </span>
            </button>
            <div
              v-show="openFaqIndex === idx"
              class="pb-6 text-sm text-[#666666] font-light leading-relaxed pr-8"
            >
              {{ faq.a }}
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 7. AUDI CTA CONTACT SECTION -->
    <section class="py-20 bg-[#050608] text-white">
      <div class="container-audi flex flex-col md:flex-row items-start md:items-center justify-between gap-8">
        <div>
          <span class="text-xs font-semibold tracking-widest text-[#f50537] uppercase">
            Лаборатория в Алматы
          </span>
          <h2 class="title-md text-white mt-2">
            Записаться на русификацию
          </h2>
          <p class="text-sm text-[#aaaaaa] font-light mt-2 max-w-xl">
            г. Алматы. Прием автомобилей и выезд инженера ежедневно с 09:00 до 21:00 по предварительной записи.
          </p>
        </div>

        <div class="btn-group shrink-0">
          <a
            href="https://wa.me/77772389939?text=%D0%97%D0%B4%D1%80%D0%B0%D0%B2%D1%81%D1%82%D0%B2%D1%83%D0%B9%D1%82%D0%B5!%20%D0%A5%D0%BE%D1%87%D1%83%20%D0%B7%D0%B0%D0%BF%D0%B8%D1%81%D0%B0%D1%82%D1%8C%D1%81%D1%8F%20%D0%BD%D0%B0%20%D1%80%D1%83%D1%81%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8E%20%D0%B2%20%D0%90%D0%BB%D0%BC%D0%B0%D1%82%D1%8B."
            target="_blank"
            rel="noopener noreferrer"
            class="btn btn-primary"
          >
            <span>Написать в WhatsApp</span>
            <span class="ml-2">→</span>
          </a>
          <a href="tel:+77772389939" class="btn btn-default">
            <span>+7 (777) 238-99-39</span>
          </a>
        </div>
      </div>
    </section>

  </div>
</template>
