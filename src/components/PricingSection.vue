<script setup>
import { ref } from 'vue'

const currency = ref('MDL')

const webServices = [
  {
    title: 'Сайт-визитка / Портфолио',
    subtitle: 'До 3–4 секций для специалистов и мастеров',
    priceMDL: '1 800 – 2 500 MDL',
    priceEUR: '90 – 125 €',
    features: [
      'Современный дизайн и быстрая загрузка',
      'Адаптация под телефоны, планшеты и ПК (бесплатно)',
      'Базовая SEO-настройка и SSL-сертификат'
    ],
    highlight: false
  },
  {
    title: 'Одностраничный лендинг «под ключ»',
    subtitle: 'Продающий сайт для товаров, бизнеса и услуг',
    priceMDL: '2 500 – 3 500 MDL',
    priceEUR: '125 – 175 €',
    features: [
      'Индивидуальная структура под вашу нишу',
      'Адаптивная вёрстка (включено в стоимость)',
      'Подключение формы заявки на Email / Telegram',
      'Помощь с публикацией в интернете'
    ],
    highlight: true
  },
  {
    title: 'Дополнительные опции и правки',
    subtitle: 'Доработка существующих страниц или подключение модулей',
    priceMDL: 'от 300 MDL',
    priceEUR: 'от 15 €',
    features: [
      'Форма обратной связи с уведомлениями: +400 MDL (+20 €)',
      'Публикация сайта на хостинге + SSL: +300 MDL (+15 €)',
      'Правки вёрстки и ускорение сайта: договорная'
    ],
    highlight: false
  }
]

const videoServices = [
  {
    name: 'Базовый динамичный монтаж Reels / Shorts / TikTok (до 60 сек)',
    priceMDL: '200 – 250 MDL',
    priceEUR: '10 – 12 €'
  },
  {
    name: 'Пакет из 5 вертикальных роликов (выгодно для бизнеса)',
    priceMDL: '900 – 1 000 MDL',
    priceEUR: '45 – 50 €'
  },
  {
    name: 'Анимированные субтитры, акценты и инфографика',
    priceMDL: '+100 MDL / ролик',
    priceEUR: '+5 € / ролик'
  },
  {
    name: 'Горизонтальный рекламный ролик для YouTube (до 3–5 мин)',
    priceMDL: '600 – 800 MDL',
    priceEUR: '30 – 40 €'
  }
]
</script>

<template>
  <section id="pricing" class="py-16 px-4 max-w-6xl mx-auto">
    <div class="text-center mb-10">
      <h2 class="text-3xl md:text-4xl font-bold mb-3">Стоимость услуг</h2>
      <p class="opacity-80 max-w-2xl mx-auto mb-6">
        Прозрачные расценки без скрытых наценок агентств. Прямая связь и работа на результат.
      </p>

      <!-- Переключатель валюты MDL / EUR -->
      <div class="inline-flex rounded-xl p-1 border border-gray-300 dark:border-gray-700">
        <button
          @click="currency = 'MDL'"
          :class="currency === 'MDL' ? 'bg-blue-600 text-white' : 'opacity-75 hover:opacity-100'"
          class="px-5 py-2 rounded-lg text-sm font-semibold transition"
        >
          В леях (MDL)
        </button>
        <button
          @click="currency = 'EUR'"
          :class="currency === 'EUR' ? 'bg-blue-600 text-white' : 'opacity-75 hover:opacity-100'"
          class="px-5 py-2 rounded-lg text-sm font-semibold transition"
        >
          В евро (EUR)
        </button>
      </div>
    </div>

    <!-- Карточки по созданию сайтов -->
    <div class="grid md:grid-cols-3 gap-6 mb-12">
      <div
        v-for="(item, index) in webServices"
        :key="index"
        :class="item.highlight ? 'border-blue-500 ring-2 ring-blue-500/30' : 'border-gray-200 dark:border-gray-800'"
        class="rounded-2xl border p-6 flex flex-col justify-between transition hover:shadow-lg"
      >
        <div>
          <span
            v-if="item.highlight"
            class="inline-block text-xs font-semibold uppercase tracking-wider bg-blue-600 text-white px-3 py-1 rounded-full mb-3"
          >
            Популярный выбор
          </span>
          <h3 class="text-xl font-bold mb-1">{{ item.title }}</h3>
          <p class="text-sm opacity-75 mb-4">{{ item.subtitle }}</p>

          <div class="text-2xl font-extrabold text-blue-600 dark:text-blue-400 mb-5">
            {{ currency === 'MDL' ? item.priceMDL : item.priceEUR }}
          </div>

          <ul class="space-y-2.5 text-sm mb-6">
            <li v-for="(feat, i) in item.features" :key="i" class="flex items-start gap-2">
              <span class="text-green-500 font-bold">✓</span>
              <span>{{ feat }}</span>
            </li>
          </ul>
        </div>

        <a
          href="#contacts"
          class="block text-center w-full py-2.5 px-4 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-medium transition"
        >
          Обсудить проект
        </a>
      </div>
    </div>

    <!-- Компактный блок по видеомонтажу -->
    <div class="rounded-2xl border border-gray-200 dark:border-gray-800 p-6 md:p-8">
      <h3 class="text-xl font-bold mb-4">Дополнительно: Видеомонтаж (Reels, Shorts, TikTok, YouTube)</h3>
      <div class="divide-y divide-gray-200 dark:divide-gray-800">
        <div
          v-for="(video, idx) in videoServices"
          :key="idx"
          class="py-3 flex flex-col sm:flex-row sm:items-center justify-between gap-2"
        >
          <span class="text-sm md:text-base">{{ video.name }}</span>
          <span class="font-bold text-blue-600 dark:text-blue-400 whitespace-nowrap">
            {{ currency === 'MDL' ? video.priceMDL : video.priceEUR }}
          </span>
        </div>
      </div>
    </div>
  </section>
</template>
