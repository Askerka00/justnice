<script setup lang="ts">
import { ref, computed } from 'vue'
import { CAR_MODELS } from '~/data/autoData'

const selectedCarId = ref('zeekr-001')
const activeCar = computed(() => CAR_MODELS.find(c => c.id === selectedCarId.value) || CAR_MODELS[0]!)

const extraOptions = [
  { id: 'rus', label: 'Перевод меню, приборки и HUD' },
  { id: 'nav', label: '2GIS (Сергек) + Яндекс Навигатор + YouTube' },
  { id: 'carplay', label: 'Apple CarPlay / Android Auto' },
  { id: 'sim', label: 'Впайка SIM-карты 4G/LTE' },
  { id: 'ma', label: 'Активация / передача Master Account' }
]
const selectedTasks = ref<string[]>(['rus', 'nav'])

const toggleTask = (id: string) => {
  if (selectedTasks.value.includes(id)) {
    selectedTasks.value = selectedTasks.value.filter(t => t !== id)
  } else {
    selectedTasks.value = [...selectedTasks.value, id]
  }
}

const whatsappBookingUrl = computed(() => {
  const chosenLabels = extraOptions
    .filter(opt => selectedTasks.value.includes(opt.id))
    .map(opt => opt.label)
  const tasksLine = chosenLabels.length ? chosenLabels.join(', ') : 'Русификация под ключ'

  const parts = [
    `Здравствуйте! Рассчитал стоимость на сайте justnice.me:`,
    `• Автомобиль: ${activeCar.value.name}`,
    `• Задачи: ${tasksLine}`,
    `• Базовая цена на сайте: от ${activeCar.value.price.toLocaleString('ru-RU')} тг`,
    `Фото экрана с текущей версией системы прикреплю ниже. Подскажите точную цену и время?`
  ].join('\n')

  return `https://wa.me/77772389939?text=${encodeURIComponent(parts)}`
})

useHead({
  title: 'Калькулятор стоимости русификации авто в Алматы 2026 — JUSTNICE AutoTech',
  meta: [
    {
      name: 'description',
      content: 'Точный онлайн-расчет стоимости русификации для Zeekr, LiXiang, BYD, Geely, Changan в Алматы с фиксацией цены в WhatsApp.'
    },
    { property: 'og:title', content: 'Калькулятор стоимости русификации авто в Алматы — JUSTNICE' },
    { property: 'og:description', content: 'Онлайн-расчет стоимости программной адаптации китайских автомобилей под ключ.' },
    { property: 'og:url', content: 'https://www.justnice.me/calculator' },
    { property: 'og:image', content: 'https://www.justnice.me/images/hero-car.jpg' },
    { name: 'twitter:title', content: 'Калькулятор стоимости русификации авто в Алматы' }
  ],
  link: [
    { rel: 'canonical', href: 'https://www.justnice.me/calculator' }
  ]
})
</script>

<template>
  <div class="py-20 bg-white">
    <div class="container-audi">
      <div class="flex items-center gap-2 text-xs color-gray mb-10">
        <NuxtLink to="/" class="hover:text-black transition-colors">Главная</NuxtLink>
        <span>/</span>
        <span class="text-black font-medium">Калькулятор русификации</span>
      </div>

      <div class="max-w-3xl mx-auto mb-14 text-center">
        <span class="text-xs font-semibold tracking-widest text-[#f50537] uppercase">Прямой расчет</span>
        <h1 class="title-md text-black mt-2">Калькулятор стоимости русификации</h1>
        <p class="text-sm color-gray fw-300 mt-3">
          Выберите автомобиль. Стоимость фиксируется и не меняется во время выполнения работ.
        </p>
      </div>

      <div class="bg-white border border-black p-8 md:p-12 max-w-4xl mx-auto shadow-sm">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-10">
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

          <div class="flex flex-col justify-between border-t md:border-t-0 md:border-l border-[#e5e5e5] pt-8 md:pt-0 md:pl-10">
            <div>
              <div class="text-xs font-bold uppercase tracking-wider text-black mb-4">
                2. Отметьте нужные работы
              </div>

              <div class="space-y-2 mb-6">
                <label
                  v-for="opt in extraOptions"
                  :key="opt.id"
                  class="flex items-center gap-3 p-3 border cursor-pointer transition-colors text-xs"
                  :class="selectedTasks.includes(opt.id) ? 'border-black bg-[#fafafa] font-semibold text-black' : 'border-[#e5e5e5] bg-white text-[#555555]'"
                >
                  <input
                    type="checkbox"
                    :checked="selectedTasks.includes(opt.id)"
                    @change="toggleTask(opt.id)"
                    class="accent-black h-4 w-4 shrink-0"
                  />
                  <span>{{ opt.label }}</span>
                </label>
              </div>
            </div>

            <div class="p-6 bg-[#f7f7f7] border border-[#e5e5e5]">
              <div class="text-xs uppercase font-medium text-[#777777]">Базовая русификация (софт)</div>
              <div class="text-3xl font-extrabold text-black tracking-tight my-1">
                от {{ activeCar.price.toLocaleString('ru-RU') }} тг
              </div>
              <p class="text-xs text-[#777777] font-light mb-4">
                {{ activeCar.name }} · {{ activeCar.timeHours }}. Доп. опции (CarPlay, SIM, MA) уточняются по фото версии ПО.
              </p>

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
  </div>
</template>
