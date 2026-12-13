<script setup lang="ts">
import { ref, computed } from 'vue'

interface FirmwareProfile {
  id: string
  brandSlug: string
  name: string
  years: string
  chip: string
  latestOs: string
  carplaySupport: string
  simNeeded: string
  method: string
  duration: string
  basePrice: string
  notes: string
}

const PROFILES: FirmwareProfile[] = [
  {
    id: 'zeekr-001-rest',
    brandSlug: 'zeekr',
    name: 'Zeekr 001 (Рестайлинг)',
    years: '2024–2026',
    chip: 'Qualcomm Snapdragon 8295',
    latestOs: 'Zeekr OS 6.5 – 7.2.5d (если стоит 6.1.2a — можно обновить)',
    carplaySupport: 'Да (программно / адаптер под текущую версию OS)',
    simNeeded: 'Нужна пайка местной SIM в T-Box для удалёнки и пробок',
    method: 'Кабельное подключение + настройка инженерного меню',
    duration: '1,5–2,5 часа',
    basePrice: 'от 120 000 ₸',
    notes: 'Для полноценной работы штатного видеорегистратора и Master Account требуется стабильный интернет и флешка exFAT/FAT32.'
  },
  {
    id: 'zeekr-001-pre',
    brandSlug: 'zeekr',
    name: 'Zeekr 001 (Дорестайлинг) / X',
    years: '2021–2024',
    chip: 'Qualcomm Snapdragon 8155',
    latestOs: 'Zeekr OS 5.2 – 5.6d / 5.6b',
    carplaySupport: 'Да (через приложение/адаптер в зависимости от версии OS)',
    simNeeded: 'Впайка физического слота SIM-карты в блок T-Box',
    method: 'Кабель + установка пакета 2GIS/Яндекс + перевод HUD',
    duration: '1,5–2 часа',
    basePrice: 'от 120 000 ₸',
    notes: 'Часовой пояс настраивается на Алматы (UTC+5), голосовое управление и треки на приборке сохраняются.'
  },
  {
    id: 'zeekr-007-7x',
    brandSlug: 'zeekr',
    name: 'Zeekr 007 / 7X',
    years: '2024–2026',
    chip: 'Qualcomm Snapdragon 8295',
    latestOs: 'Zeekr OS 6.3 – 7.x',
    carplaySupport: 'Да (софтовая адаптация или CarPlay-модуль)',
    simNeeded: 'Рекомендуется впайка SIM 4G для онлайн-карт и телематики',
    method: 'Сервисная прошивка экранов, приборки и заднего дисплея',
    duration: '2 часа',
    basePrice: 'от 130 000 ₸',
    notes: 'Переводятся центральный дисплей, приборная панель, проекция HUD и меню ассистентов.'
  },
  {
    id: 'lixiang-all',
    brandSlug: 'lixiang',
    name: 'Li Auto (Lixiang) L6 / L7 / L8 / L9',
    years: '2023–2026',
    chip: 'Qualcomm Snapdragon 8155 / 8295 (Dual)',
    latestOs: 'Li OS 5.x – 7.x',
    carplaySupport: 'Устанавливаются напрямую 2GIS, Яндекс, YouTube, RuStore',
    simNeeded: 'Пайка 4G SIM + региональная разблокировка при необходимости',
    method: 'Прошивка всех экранов (водитель, центральный, пассажир, потолок)',
    duration: '2–2,5 часа',
    basePrice: 'от 140 000 ₸',
    notes: 'Возможна перепривязка или восстановление Master Account и настройка Bluetooth-ключей.'
  },
  {
    id: 'geely-monjaro',
    brandSlug: 'geely-monjaro',
    name: 'Geely Monjaro (Китай / ОД)',
    years: '2023–2026',
    chip: 'Snapdragon 8155 / Dragon Eagle-1 (Flyme Auto)',
    latestOs: 'Geely OS / Flyme Auto 2.3.x',
    carplaySupport: 'Да (беспроводной CarPlay / Android Auto)',
    simNeeded: 'Для удалённого запуска из приложения нужна впайка SIM + номер +86',
    method: 'Перевод экранов + установка 2GIS, Яндекс Навигатора, YouTube',
    duration: '1–1,5 часа',
    basePrice: 'от 80 000 ₸',
    notes: 'На китайских версиях 2026 года с Flyme Auto регистрация Master Account требует виртуального номера +86 (eSender).'
  },
  {
    id: 'byd-all',
    brandSlug: 'byd',
    name: 'BYD Song Plus / Destroyer 05 / Han / Seal',
    years: '2022–2026',
    chip: 'DiLink 4.0 / 5.0 (Qualcomm Snapdragon)',
    latestOs: 'DiLink (Android) актуальные сборки',
    carplaySupport: 'Да (или нативная установка всех Android-приложений напрямую)',
    simNeeded: 'На многих моделях есть слот SIM или доработка модема',
    method: 'Полный перевод DiLink, 2GIS, Яндекс, YouTube, голосовой помощник',
    duration: '1–1,5 часа',
    basePrice: 'от 45 000 ₸',
    notes: 'Переводятся настройки климата, батареи, рекуперации и ассистентов ADAS.'
  },
  {
    id: 'changan-deepal',
    brandSlug: 'changan',
    name: 'Changan UNI-K / UNI-Z / Q05 / Deepal S07',
    years: '2023–2026',
    chip: 'Qualcomm Snapdragon 8155 / MTK',
    latestOs: 'Deepal OS / Changan OS',
    carplaySupport: 'Да (CarPlay / Android Auto или нативные APK)',
    simNeeded: 'Опционально для самостоятельного 4G без раздачи Wi-Fi',
    method: 'Установка русского интерфейса, навигации и магазина приложений',
    duration: '1–1,5 часа',
    basePrice: 'от 55 000 ₸',
    notes: 'Работает вывод навигационных подсказок на приборную панель и штатные кнопки.'
  }
]

const selectedId = ref('zeekr-001-rest')
const currentProfile = computed(() => PROFILES.find(p => p.id === selectedId.value) || PROFILES[0]!)

const whatsappCheckUrl = computed(() => {
  const msg = [
    `Здравствуйте! Проверил модель на сайте justnice.me/check:`,
    `• Модель: ${currentProfile.value.name} (${currentProfile.value.years})`,
    `• Чипсет: ${currentProfile.value.chip}`,
    `Прикреплю фото экрана с текущей версией прошивки. Подскажите по стоимости и ближайшему времени?`
  ].join('\n')
  return `https://wa.me/77772389939?text=${encodeURIComponent(msg)}`
})

useHead({
  title: 'Проверка прошивки, чипсета и CarPlay на китайские авто 2026 | JUSTNICE',
  meta: [
    {
      name: 'description',
      content: 'Онлайн-проверка чипсета (Snapdragon 8155 / 8295), актуальной версии ПО, поддержки Apple CarPlay и необходимости пайки SIM для Zeekr, Li Auto, Geely Monjaro, BYD и Changan в Алматы.'
    },
    { property: 'og:title', content: 'Проверка прошивки и чипсета китайских авто — JUSTNICE' },
    { property: 'og:url', content: 'https://www.justnice.me/check' },
    { property: 'og:image', content: 'https://www.justnice.me/images/hero-car.jpg' }
  ],
  link: [
    { rel: 'canonical', href: 'https://www.justnice.me/check' }
  ]
})
</script>

<template>
  <div class="py-20 bg-white">
    <div class="container-audi">
      <div class="flex items-center gap-2 text-xs color-gray mb-10">
        <NuxtLink to="/" class="hover:text-black transition-colors">Главная</NuxtLink>
        <span>/</span>
        <span class="text-black font-medium">Проверка прошивки и чипсета</span>
      </div>

      <div class="max-w-3xl mb-12">
        <span class="text-xs font-semibold tracking-widest text-[#f50537] uppercase">Справочник 2026</span>
        <h1 class="title-md text-black mt-2">Проверка прошивки, чипсета и CarPlay</h1>
        <p class="text-sm color-gray fw-300 mt-3 leading-relaxed">
          Выберите автомобиль, чтобы узнать установленный процессор (8155 / 8295), актуальные ветки ПО, поддержку CarPlay и нужна ли впайка SIM-карты для работы в Казахстане.
        </p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
        <div class="lg:col-span-4 space-y-2">
          <button
            v-for="item in PROFILES"
            :key="item.id"
            type="button"
            @click="selectedId = item.id"
            :class="[
              'w-full text-left p-4 border transition-colors flex items-center justify-between',
              selectedId === item.id ? 'bg-black text-white border-black' : 'bg-white text-black border-[#e5e5e5] hover:border-black'
            ]"
          >
            <div>
              <div class="font-bold text-sm">{{ item.name }}</div>
              <div :class="['text-xs mt-0.5', selectedId === item.id ? 'text-[#cccccc]' : 'text-[#777777]']">{{ item.years }}</div>
            </div>
            <span class="text-sm">→</span>
          </button>
        </div>

        <div class="lg:col-span-8 border border-black bg-white p-8 md:p-10">
          <div class="flex flex-wrap items-center justify-between gap-4 border-b border-[#e5e5e5] pb-5 mb-6">
            <div>
              <span class="text-xs font-semibold uppercase tracking-wider text-[#f50537]">{{ currentProfile.years }}</span>
              <h2 class="text-2xl font-bold text-black mt-1">{{ currentProfile.name }}</h2>
            </div>
            <div class="text-right">
              <div class="text-xs text-[#777777]">Базовая русификация</div>
              <div class="text-xl font-extrabold text-black">{{ currentProfile.basePrice }}</div>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-6 text-xs">
            <div class="bg-[#fafafa] border border-[#e5e5e5] p-4">
              <div class="text-[#777777] uppercase font-medium mb-1">Процессор (чипсет)</div>
              <div class="font-bold text-black text-sm">{{ currentProfile.chip }}</div>
            </div>
            <div class="bg-[#fafafa] border border-[#e5e5e5] p-4">
              <div class="text-[#777777] uppercase font-medium mb-1">Актуальная версия ПО</div>
              <div class="font-bold text-black text-sm">{{ currentProfile.latestOs }}</div>
            </div>
            <div class="bg-[#fafafa] border border-[#e5e5e5] p-4">
              <div class="text-[#777777] uppercase font-medium mb-1">Apple CarPlay / Android Auto</div>
              <div class="font-bold text-black text-sm">{{ currentProfile.carplaySupport }}</div>
            </div>
            <div class="bg-[#fafafa] border border-[#e5e5e5] p-4">
              <div class="text-[#777777] uppercase font-medium mb-1">SIM-карта 4G / T-Box</div>
              <div class="font-bold text-black text-sm">{{ currentProfile.simNeeded }}</div>
            </div>
          </div>

          <div class="bg-[#f7f7f7] border-l-2 border-[#f50537] p-4 mb-8 text-xs text-[#333333] leading-relaxed">
            <strong>Способ работы ({{ currentProfile.duration }}):</strong> {{ currentProfile.method }}.<br>
            <span class="text-[#666666] mt-1 block">{{ currentProfile.notes }}</span>
          </div>

          <div class="flex flex-wrap gap-3">
            <a
              :href="whatsappCheckUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="btn btn-black-primary text-xs"
            >
              <span>Отправить фото версии ПО в WhatsApp</span>
              <span class="ml-2">→</span>
            </a>
            <NuxtLink
              :to="`/brands/${currentProfile.brandSlug}`"
              class="btn btn-black-default text-xs"
            >
              <span>Подробнее о модели</span>
            </NuxtLink>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
