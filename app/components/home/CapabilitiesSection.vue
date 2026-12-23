<script setup lang="ts">
import { ref } from 'vue'

// تعریف نوع برای کارت‌ها
interface UseCase {
  index: string
  eyebrow: string
  title: string
  description: string
  variant: 'white' | 'lavender' | 'mist' | 'pearl'
  visualType: 'learning' | 'file' | 'creative' | 'search'
}

// آرایه کارت‌ها دقیقاً مطابق کد React
const useCases: UseCase[] = [
  {
    index: '۰۱',
    eyebrow: 'دانش و یادگیری',
    title: 'یادگیری و تحقیق',
    description: 'مفاهیم پیچیده را ساده‌تر یاد بگیر، سؤال بپرس و عمیق‌تر تحقیق کن.',
    variant: 'lavender',
    visualType: 'learning',
  },
  {
    index: '۰۲',
    eyebrow: 'اسناد و داده',
    title: 'تحلیل و بررسی فایل‌ها',
    description: 'فایل‌هایت را بارگذاری کن و درباره محتوای آن‌ها سؤال بپرس.',
    variant: 'white',
    visualType: 'file',
  },
  {
    index: '۰۳',
    eyebrow: 'خلاقیت',
    title: 'ایده‌پردازی و تولید محتوا',
    description: 'برای نوشتن، خلق ایده و تولید تصویر از هوش مصنوعی کمک بگیر.',
    variant: 'pearl',
    visualType: 'creative',
  },
  {
    index: '۰۴',
    eyebrow: 'جست‌وجو و کشف',
    title: 'جست‌وجوی هوشمند وب',
    description: 'اطلاعات موردنیازت را در وب جست‌وجو و موضوعات را بررسی کن.',
    variant: 'mist',
    visualType: 'search',
  },
]

// مدیریت وضعیت توقف/پخش هر کارت
const pausedCards = ref<Record<string, boolean>>({})

const togglePause = (index: string) => {
  pausedCards.value[index] = !pausedCards.value[index]
}
</script>

<template>
  <main class="page-shell" dir="rtl">
    <section class="capabilities" aria-labelledby="capabilities-title">
      <!-- افکت‌های نور پس‌زمینه -->
      <div class="section-glow section-glow--top" aria-hidden="true" />
      <div class="section-glow section-glow--bottom" aria-hidden="true" />

      <div class="section-container">
        <!-- هدر بخش -->
        <header class="section-header">
          <div class="eyebrow">
            <span class="eyebrow-mark">
              <svg class="sparkle" viewBox="0 0 24 24" aria-hidden="true">
                <path d="M12 1.8c.42 5.94 4.26 9.78 10.2 10.2-5.94.42-9.78 4.26-10.2 10.2C11.58 16.26 7.74 12.42 1.8 12 7.74 11.58 11.58 7.74 12 1.8Z" />
              </svg>
            </span>
            یک دستیار، بی‌نهایت امکان
          </div>
          <h1 id="capabilities-title">
            با هوش مصنوعی، <span>کارهای بیشتری</span> انجام بده
          </h1>
          <p>
            از یادگیری و تحقیق تا تولید محتوا و تحلیل فایل، ابزارهای هوشمند همیشه در دسترس تو
            هستند.
          </p>
        </header>

        <!-- گرید کارت‌ها -->
        <div class="bento-grid">
          <article
            v-for="item in useCases"
            :key="item.index"
            class="use-card"
            :class="`use-card--${item.variant}`"
          >
            <div class="card-copy">
              <div class="card-meta">
                <span class="card-number" aria-hidden="true">{{ item.index }}</span>
                <span>{{ item.eyebrow }}</span>
              </div>
              <h3>{{ item.title }}</h3>
              <p>{{ item.description }}</p>
            </div>

            <div class="showcase" :class="{ 'is-paused': pausedCards[item.index] }">
              <div class="showcase-status" aria-hidden="true">
                <span />
                نمایش زنده
              </div>

              <!-- رندر ویژوال بر اساس نوع کارت -->
              <div v-if="item.visualType === 'learning'" class="learning-scene" aria-hidden="true">
                <div class="orbit orbit--one" />
                <div class="orbit orbit--two" />
                <div class="note note--one"><span /><span /></div>
                <div class="note note--two"><b>?</b><span /></div>
                <svg class="sparkle sparkle--learning" viewBox="0 0 24 24">
                  <path d="M12 1.8c.42 5.94 4.26 9.78 10.2 10.2-5.94.42-9.78 4.26-10.2 10.2C11.58 16.26 7.74 12.42 1.8 12 7.74 11.58 11.58 7.74 12 1.8Z" />
                </svg>
                <div class="book">
                  <div class="book-cover" />
                  <div class="book-page book-page--right"><i /><i /><i /><em /></div>
                  <div class="book-page book-page--left">
                    <i /><i /><i />
                    <span class="book-diagram"><b /><b /><b /></span>
                  </div>
                  <div class="book-fold" />
                </div>
                <div class="scene-shadow" />
              </div>

              <div v-else-if="item.visualType === 'file'" class="files-scene" aria-hidden="true">
                <div class="file-card file-card--word">
                  <div class="file-icon">W</div>
                  <div class="file-lines"><i /><i /><i /></div>
                  <span>Document</span>
                </div>
                <div class="file-card file-card--pdf">
                  <div class="file-icon">PDF</div>
                  <div class="file-lines"><i /><i /><i /></div>
                  <span>Report</span>
                </div>
                <div class="file-card file-card--sheet">
                  <div class="file-icon">X</div>
                  <div class="sheet-grid">
                    <i v-for="n in 12" :key="n" />
                  </div>
                  <span>Data</span>
                </div>
                <div class="analysis-chip">
                  <svg class="sparkle" viewBox="0 0 24 24">
                    <path d="M12 1.8c.42 5.94 4.26 9.78 10.2 10.2-5.94.42-9.78 4.26-10.2 10.2C11.58 16.26 7.74 12.42 1.8 12 7.74 11.58 11.58 7.74 12 1.8Z" />
                  </svg>
                  <span>در حال تحلیل</span>
                  <i />
                </div>
                <div class="scene-shadow" />
              </div>

              <div v-else-if="item.visualType === 'creative'" class="creative-scene" aria-hidden="true">
                <div class="creative-toolbar"><i /><i /><i /></div>
                <div class="canvas-window">
                  <div class="window-top"><span /><span /><span /></div>
                  <div class="canvas-art">
                    <div class="canvas-sun" />
                    <div class="canvas-hill canvas-hill--back" />
                    <div class="canvas-hill canvas-hill--front" />
                    <svg class="sparkle" viewBox="0 0 24 24">
                      <path d="M12 1.8c.42 5.94 4.26 9.78 10.2 10.2-5.94.42-9.78 4.26-10.2 10.2C11.58 16.26 7.74 12.42 1.8 12 7.74 11.58 11.58 7.74 12 1.8Z" />
                    </svg>
                  </div>
                  <div class="generation-line"><span /></div>
                </div>
                <div class="idea-chip">
                  <span>ایده تازه</span>
                  <svg class="sparkle" viewBox="0 0 24 24">
                    <path d="M12 1.8c.42 5.94 4.26 9.78 10.2 10.2-5.94.42-9.78 4.26-10.2 10.2C11.58 16.26 7.74 12.42 1.8 12 7.74 11.58 11.58 7.74 12 1.8Z" />
                  </svg>
                </div>
                <div class="color-palette"><i /><i /><i /></div>
                <div class="scene-shadow" />
              </div>

              <div v-else-if="item.visualType === 'search'" class="search-scene" aria-hidden="true">
                <div class="browser-window">
                  <div class="browser-top">
                    <span /><span /><span />
                    <div class="browser-address">ai search</div>
                  </div>
                  <div class="browser-content">
                    <div class="globe">
                      <i class="globe-line globe-line--v1" />
                      <i class="globe-line globe-line--v2" />
                      <i class="globe-line globe-line--h1" />
                      <i class="globe-line globe-line--h2" />
                      <b class="globe-dot globe-dot--one" />
                      <b class="globe-dot globe-dot--two" />
                      <b class="globe-dot globe-dot--three" />
                    </div>
                    <div class="result-lines"><i /><i /><i /></div>
                  </div>
                </div>
                <div class="magnifier"><div /><i /></div>
                <div class="search-answer">
                  <svg class="sparkle" viewBox="0 0 24 24">
                    <path d="M12 1.8c.42 5.94 4.26 9.78 10.2 10.2-5.94.42-9.78 4.26-10.2 10.2C11.58 16.26 7.74 12.42 1.8 12 7.74 11.58 11.58 7.74 12 1.8Z" />
                  </svg>
                  <div><i /><i /></div>
                </div>
                <div class="scene-shadow" />
              </div>

              <!-- دکمه پخش/توقف -->
              <button
                class="motion-toggle"
                type="button"
                @click="togglePause(item.index)"
                :aria-label="pausedCards[item.index] ? `پخش نمایش ${item.title}` : `توقف نمایش ${item.title}`"
                :aria-pressed="!!pausedCards[item.index]"
              >
                <!-- آیکون Play/Pause بر اساس وضعیت -->
                <svg v-if="pausedCards[item.index]" viewBox="0 0 20 20" aria-hidden="true">
                  <path d="M6.9 5.35a.8.8 0 0 1 1.2-.69l8 4.65a.8.8 0 0 1 0 1.38l-8 4.65a.8.8 0 0 1-1.2-.69v-9.3Z" />
                </svg>
                <svg v-else viewBox="0 0 20 20" aria-hidden="true">
                  <rect x="5.3" y="4.5" width="3.2" height="11" rx="1" />
                  <rect x="11.5" y="4.5" width="3.2" height="11" rx="1" />
                </svg>
              </button>
            </div>
          </article>
        </div>
      </div>
    </section>
  </main>
</template>
<style scoped>
.page-shell {
  min-height: 100vh;
  overflow: hidden;
  background: var(--color-background);
}

.capabilities {
  position: relative;
  isolation: isolate;
  width: min(100%, var(--frame-width));
  margin-inline: auto;
  padding: 112px 24px 128px;
  background:
    linear-gradient(
      180deg,
      rgba(249, 248, 255, 0) 0%,
      rgba(249, 248, 255, 0.65) 50%,
      rgba(255, 255, 255, 0) 100%
    ),
    var(--color-background);
}

.section-container {
  position: relative;
  z-index: 1;
  width: min(var(--content-width), 100%);
  margin-inline: auto;
}

.section-glow {
  position: absolute;
  z-index: -1;
  border-radius: 999px;
  filter: blur(2px);
  pointer-events: none;
}

.section-glow--top {
  top: 30px;
  left: -120px;
  width: 520px;
  height: 420px;
  background: radial-gradient(circle, rgba(225, 219, 255, 0.34), transparent 70%);
}

.section-glow--bottom {
  right: -130px;
  bottom: 30px;
  width: 560px;
  height: 440px;
  background: radial-gradient(circle, rgba(235, 230, 255, 0.34), transparent 70%);
}

.section-header {
  max-width: 780px;
  margin: 0 auto 58px;
  text-align: center;
}

.eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  margin-bottom: 20px;
  padding: 6px 12px 6px 14px;
  border: 1px solid #e5e0fa;
  border-radius: 999px;
  color: #695f8e;
  background: rgba(250, 249, 255, 0.86);
  box-shadow: 0 6px 20px rgba(65, 42, 130, 0.04);
  font-size: 13px;
  font-weight: 600;
}

.eyebrow-mark {
  display: grid;
  width: 24px;
  height: 24px;
  place-items: center;
  border-radius: 50%;
  background: var(--color-lavender);
  color: var(--color-purple);
}

.eyebrow-mark svg {
  width: 13px;
  height: 13px;
}

.section-header h1 {
  margin: 0;
  color: var(--color-ink);
  font-size: clamp(38px, 4vw, 58px);
  font-weight: 800;
  line-height: 1.35;
  letter-spacing: -1.7px;
}

.section-header h1 span {
  position: relative;
  color: var(--color-purple);
  white-space: nowrap;
}

.section-header h1 span::after {
  position: absolute;
  right: 4%;
  bottom: 3px;
  width: 92%;
  height: 8px;
  border-radius: 50%;
  background: var(--color-lavender);
  content: "";
  opacity: 0.75;
  transform: skewX(-16deg);
  z-index: -1;
}

.section-header > p {
  max-width: 690px;
  margin: 18px auto 0;
  color: #746e89;
  font-size: 17px;
  line-height: 2;
}

.bento-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: var(--card-gap);
}

.use-card {
  position: relative;
  display: flex;
  min-height: 506px;
  flex-direction: column;
  overflow: hidden;
  border: 1px solid #e9e6f2;
  border-radius: var(--card-radius);
  box-shadow:
    0 20px 50px rgba(48, 36, 89, 0.055),
    0 2px 5px rgba(48, 36, 89, 0.025);
  transition:
    border-color 250ms ease,
    box-shadow 250ms ease,
    transform 250ms ease;
}

.use-card:hover {
  border-color: #dcd4f5;
  box-shadow:
    0 26px 65px rgba(48, 36, 89, 0.085),
    0 2px 5px rgba(48, 36, 89, 0.025);
  transform: translateY(-3px);
}

.use-card--white {
  background: var(--color-background);
}

.use-card--lavender {
  background: var(--color-lavender);
}

.use-card--mist {
  background: #f8f8fc;
}

.use-card--pearl {
  background: #fcfaff;
}

.card-copy {
  position: relative;
  z-index: 2;
  padding: var(--card-padding) var(--card-padding) 16px;
}

.card-meta {
  display: flex;
  align-items: center;
  gap: 9px;
  margin-bottom: 16px;
  color: #756b96;
  font-size: 12px;
  font-weight: 600;
}

.card-number {
  display: grid;
  width: 32px;
  height: 24px;
  place-items: center;
  border: 1px solid rgba(110, 75, 198, 0.13);
  border-radius: 8px;
  color: var(--color-purple);
  background: rgba(255, 255, 255, 0.78);
  font-size: 11px;
}

.card-copy h3 {
  margin: 0 0 9px;
  color: var(--color-ink);
  font-size: 24px;
  font-weight: 700;
  line-height: 1.5;
  letter-spacing: -0.3px;
}

.card-copy p {
  max-width: 450px;
  margin: 0;
  color: #79738d;
  font-size: 15px;
  line-height: 1.9;
}

.showcase {
  position: relative;
  min-height: 300px;
  flex: 1;
  margin: 2px var(--card-padding) var(--card-padding);
  overflow: hidden;
  border: 1px solid rgba(135, 112, 194, 0.1);
  border-radius: 20px;
  background:
    linear-gradient(rgba(111, 83, 181, 0.035) 1px, transparent 1px),
    linear-gradient(90deg, rgba(111, 83, 181, 0.035) 1px, transparent 1px), rgba(255, 255, 255, 0.6);
  background-size: 28px 28px;
}

.showcase::before {
  position: absolute;
  inset: auto 9% -36% 9%;
  height: 78%;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(165, 140, 233, 0.18), transparent 68%);
  content: "";
}

.showcase-status {
  position: absolute;
  z-index: 10;
  top: 16px;
  right: 16px;
  display: flex;
  align-items: center;
  gap: 7px;
  padding: 5px 9px;
  border: 1px solid rgba(210, 203, 229, 0.75);
  border-radius: 999px;
  color: #79708e;
  background: rgba(255, 255, 255, 0.78);
  backdrop-filter: blur(8px);
  font-size: 10px;
  font-weight: 600;
}

.showcase-status span {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #7b55df;
  box-shadow: 0 0 0 4px rgba(123, 85, 223, 0.1);
  animation: pulse 1.8s ease-in-out infinite;
}

.motion-toggle {
  position: absolute;
  z-index: 20;
  right: 16px;
  bottom: 16px;
  display: grid;
  width: 36px;
  height: 36px;
  place-items: center;
  border: 1px solid rgba(91, 66, 151, 0.12);
  border-radius: 50%;
  color: #6545bd;
  background: rgba(255, 255, 255, 0.88);
  box-shadow: 0 7px 20px rgba(52, 36, 90, 0.09);
  backdrop-filter: blur(8px);
  cursor: pointer;
  transition:
    transform 180ms ease,
    background 180ms ease;
}

.motion-toggle:hover {
  background: #fff;
  transform: scale(1.06);
}

.motion-toggle:focus-visible {
  outline: 3px solid rgba(113, 74, 215, 0.25);
  outline-offset: 2px;
}

.motion-toggle svg {
  width: 17px;
  height: 17px;
  fill: currentColor;
}

.is-paused *,
.is-paused *::before,
.is-paused *::after {
  animation-play-state: paused !important;
}

.scene-shadow {
  position: absolute;
  right: 18%;
  bottom: 16px;
  left: 18%;
  height: 26px;
  border-radius: 50%;
  background: rgba(50, 38, 85, 0.13);
  filter: blur(15px);
}

.sparkle {
  fill: currentColor;
}

/* Learning scene */
.learning-scene,
.files-scene,
.creative-scene,
.search-scene {
  position: absolute;
  inset: 0;
  direction: ltr;
}

.book {
  position: absolute;
  z-index: 3;
  top: 84px;
  left: 50%;
  width: 322px;
  height: 180px;
  transform: translateX(-50%) perspective(700px) rotateX(57deg) rotateZ(-2deg);
  animation: book-float 4.8s ease-in-out infinite;
}

.book-cover {
  position: absolute;
  inset: 9px -8px -10px;
  border-radius: 12px;
  background: #6042bb;
  box-shadow: 0 18px 30px rgba(62, 43, 116, 0.2);
}

.book-page {
  position: absolute;
  top: 0;
  width: 50%;
  height: 100%;
  padding: 31px 25px;
  background: #fff;
  box-shadow: inset 0 0 16px rgba(71, 54, 116, 0.07);
}

.book-page--left {
  left: 0;
  border-radius: 11px 3px 3px 11px;
}

.book-page--right {
  right: 0;
  border-radius: 3px 11px 11px 3px;
}

.book-page i {
  display: block;
  width: 80%;
  height: 5px;
  margin-bottom: 13px;
  border-radius: 8px;
  background: #ded8eb;
}

.book-page i:nth-child(2) {
  width: 62%;
}

.book-page i:nth-child(3) {
  width: 72%;
}

.book-page em {
  display: block;
  width: 48px;
  height: 33px;
  margin-top: 22px;
  border-radius: 8px;
  background: linear-gradient(140deg, #d9d0fa, #eeeaff);
}

.book-fold {
  position: absolute;
  z-index: 3;
  top: 2px;
  bottom: 1px;
  left: 50%;
  width: 5px;
  background: linear-gradient(90deg, rgba(65, 47, 110, 0.11), #fff, rgba(65, 47, 110, 0.08));
  transform: translateX(-50%);
}

.book-diagram {
  display: flex;
  width: 72px;
  align-items: center;
  justify-content: space-between;
  margin-top: 22px;
}

.book-diagram b {
  width: 13px;
  height: 13px;
  border-radius: 50%;
  background: #9b83df;
  box-shadow: 25px 0 0 -6px #d3c8f1;
}

.note {
  position: absolute;
  z-index: 5;
  display: flex;
  flex-direction: column;
  gap: 6px;
  width: 76px;
  height: 63px;
  padding: 16px;
  border: 1px solid rgba(111, 79, 194, 0.12);
  border-radius: 13px;
  background: rgba(255, 255, 255, 0.91);
  box-shadow: 0 15px 30px rgba(62, 42, 113, 0.11);
}

.note span {
  display: block;
  width: 100%;
  height: 4px;
  border-radius: 4px;
  background: #d8d0eb;
}

.note span:last-child {
  width: 60%;
}

.note--one {
  top: 68px;
  left: 12%;
  transform: rotate(-8deg);
  animation: note-one 4.3s ease-in-out infinite;
}

.note--two {
  top: 56px;
  right: 13%;
  align-items: center;
  padding: 10px;
  transform: rotate(7deg);
  animation: note-two 4.7s ease-in-out infinite;
}

.note--two b {
  color: #7652d2;
  font-size: 19px;
}

.note--two span {
  width: 60%;
}

.sparkle--learning {
  position: absolute;
  z-index: 6;
  top: 123px;
  right: 25%;
  width: 28px;
  color: #936ee9;
  filter: drop-shadow(0 5px 8px rgba(100, 67, 181, 0.22));
  animation: sparkle-turn 3.7s ease-in-out infinite;
}

.orbit {
  position: absolute;
  border: 1px solid rgba(123, 91, 206, 0.12);
  border-radius: 50%;
}

.orbit--one {
  top: 47px;
  left: 20%;
  width: 60%;
  height: 210px;
  transform: rotate(-9deg);
}

.orbit--two {
  top: 74px;
  left: 29%;
  width: 42%;
  height: 170px;
  transform: rotate(12deg);
}

/* File scene */
.file-card {
  position: absolute;
  z-index: 3;
  width: 136px;
  height: 170px;
  padding: 18px;
  border: 1px solid rgba(107, 87, 157, 0.12);
  border-radius: 17px;
  background: rgba(255, 255, 255, 0.95);
  box-shadow: 0 20px 38px rgba(48, 36, 83, 0.12);
}

.file-card--word {
  top: 74px;
  left: 10%;
  transform: rotate(-7deg);
  animation: file-left 5s ease-in-out infinite;
}

.file-card--pdf {
  z-index: 4;
  top: 53px;
  left: 50%;
  transform: translateX(-50%);
  animation: file-center 4.6s ease-in-out infinite;
}

.file-card--sheet {
  top: 78px;
  right: 9%;
  transform: rotate(7deg);
  animation: file-right 5.2s ease-in-out infinite;
}

.file-icon {
  display: grid;
  width: 37px;
  height: 37px;
  margin-bottom: 18px;
  place-items: center;
  border-radius: 9px;
  color: #fff;
  background: #7054cf;
  font-size: 15px;
  font-weight: 700;
}

.file-card--pdf .file-icon {
  background: #9a55b9;
  font-size: 9px;
}

.file-card--sheet .file-icon {
  background: #567f72;
}

.file-lines {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.file-lines i {
  height: 5px;
  border-radius: 5px;
  background: #ddd8e8;
}

.file-lines i:nth-child(2) {
  width: 72%;
}

.file-lines i:nth-child(3) {
  width: 87%;
}

.file-card > span {
  position: absolute;
  bottom: 16px;
  left: 18px;
  color: #8a8498;
  font:
    600 9px/1 system-ui,
    sans-serif;
}

.sheet-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 3px;
}

.sheet-grid i {
  height: 13px;
  border-radius: 2px;
  background: #e3e9e6;
}

.sheet-grid i:nth-child(3n + 1) {
  background: #cadbd5;
}

.analysis-chip {
  position: absolute;
  z-index: 8;
  bottom: 30px;
  left: 50%;
  display: flex;
  width: 166px;
  height: 46px;
  align-items: center;
  gap: 9px;
  padding: 0 13px;
  border: 1px solid #e1daef;
  border-radius: 14px;
  color: #605775;
  background: rgba(255, 255, 255, 0.92);
  box-shadow: 0 13px 30px rgba(51, 36, 91, 0.13);
  font-size: 10px;
  font-weight: 600;
  transform: translateX(-50%);
}

.analysis-chip svg {
  width: 16px;
  color: #714ed1;
}

.analysis-chip i {
  width: 22px;
  height: 4px;
  margin-left: auto;
  overflow: hidden;
  border-radius: 4px;
  background: #e4def1;
}

.analysis-chip i::after {
  display: block;
  width: 50%;
  height: 100%;
  border-radius: inherit;
  background: #7854d3;
  content: "";
  animation: loading 1.8s ease-in-out infinite;
}

/* Creative scene */
.canvas-window {
  position: absolute;
  z-index: 3;
  top: 53px;
  left: 50%;
  width: 300px;
  height: 216px;
  overflow: hidden;
  border: 1px solid rgba(103, 76, 169, 0.13);
  border-radius: 17px;
  background: #fff;
  box-shadow: 0 23px 45px rgba(55, 39, 95, 0.13);
  transform: translateX(-50%);
  animation: canvas-float 5s ease-in-out infinite;
}

.window-top {
  display: flex;
  height: 34px;
  align-items: center;
  gap: 5px;
  padding: 0 13px;
  border-bottom: 1px solid #eeebf3;
  direction: ltr;
}

.window-top span,
.browser-top > span {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #d7d1e4;
}

.canvas-art {
  position: relative;
  height: 133px;
  margin: 11px 12px 0;
  overflow: hidden;
  border-radius: 10px;
  background: linear-gradient(145deg, #eee9ff 5%, #dad0f8 75%);
}

.canvas-art .sparkle {
  position: absolute;
  top: 21px;
  right: 28px;
  width: 20px;
  color: #fff;
  animation: sparkle-turn 3s ease-in-out infinite;
}

.canvas-sun {
  position: absolute;
  top: 25px;
  left: 39px;
  width: 27px;
  height: 27px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.84);
  box-shadow: 0 0 0 8px rgba(255, 255, 255, 0.14);
}

.canvas-hill {
  position: absolute;
  border-radius: 52% 48% 0 0;
}

.canvas-hill--back {
  right: -30px;
  bottom: -30px;
  width: 210px;
  height: 106px;
  background: #ad97eb;
  transform: rotate(-8deg);
}

.canvas-hill--front {
  bottom: -44px;
  left: -30px;
  width: 220px;
  height: 110px;
  background: #7960c4;
  transform: rotate(8deg);
}

.generation-line {
  height: 4px;
  margin: 14px 13px;
  overflow: hidden;
  border-radius: 5px;
  background: #ece8f4;
}

.generation-line span {
  display: block;
  width: 40%;
  height: 100%;
  border-radius: inherit;
  background: #8060db;
  animation: loading 2.5s ease-in-out infinite;
}

.creative-toolbar {
  position: absolute;
  z-index: 7;
  top: 89px;
  left: 8%;
  display: flex;
  width: 46px;
  flex-direction: column;
  align-items: center;
  gap: 9px;
  padding: 12px 0;
  border: 1px solid #e4deef;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.93);
  box-shadow: 0 14px 28px rgba(57, 41, 95, 0.1);
  animation: toolbar-float 4.1s ease-in-out infinite;
}

.creative-toolbar i {
  width: 18px;
  height: 18px;
  border-radius: 5px;
  background: #ebe6f7;
}

.creative-toolbar i:nth-child(2) {
  background: #7b5bd2;
}

.idea-chip {
  position: absolute;
  z-index: 7;
  right: 7%;
  bottom: 43px;
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 12px;
  border: 1px solid #e3dcef;
  border-radius: 12px;
  color: #675d7d;
  background: rgba(255, 255, 255, 0.93);
  box-shadow: 0 12px 25px rgba(57, 41, 95, 0.1);
  font-size: 10px;
  font-weight: 600;
  animation: idea-float 4.6s ease-in-out infinite;
}

.idea-chip svg {
  width: 15px;
  color: #7957d1;
}

.color-palette {
  position: absolute;
  z-index: 8;
  bottom: 36px;
  left: 15%;
  display: flex;
  gap: 5px;
  padding: 8px;
  border-radius: 999px;
  background: #fff;
  box-shadow: 0 11px 25px rgba(57, 41, 95, 0.1);
}

.color-palette i {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #7654cf;
}

.color-palette i:nth-child(2) {
  background: #b799e7;
}

.color-palette i:nth-child(3) {
  background: #e0d4f6;
}

/* Search scene */
.browser-window {
  position: absolute;
  z-index: 3;
  top: 50px;
  left: 50%;
  width: 330px;
  height: 214px;
  overflow: hidden;
  border: 1px solid rgba(102, 79, 158, 0.13);
  border-radius: 17px;
  background: rgba(255, 255, 255, 0.96);
  box-shadow: 0 22px 45px rgba(51, 39, 86, 0.13);
  transform: translateX(-50%);
  animation: browser-float 5.3s ease-in-out infinite;
}

.browser-top {
  display: flex;
  height: 38px;
  align-items: center;
  gap: 5px;
  padding: 0 13px;
  border-bottom: 1px solid #eeebf3;
  direction: ltr;
}

.browser-address {
  width: 126px;
  height: 19px;
  margin-left: 13px;
  padding: 4px 10px;
  border-radius: 8px;
  color: #a19aaa;
  background: #f4f2f8;
  font:
    500 8px/1.4 system-ui,
    sans-serif;
}

.browser-content {
  display: flex;
  align-items: center;
  gap: 29px;
  padding: 22px 28px;
}

.globe {
  position: relative;
  width: 118px;
  height: 118px;
  overflow: hidden;
  flex: none;
  border: 2px solid #8063c8;
  border-radius: 50%;
  background: linear-gradient(145deg, #f0ecfb, #ded5f6);
  box-shadow: inset -14px -10px 25px rgba(100, 71, 172, 0.13);
}

.globe-line {
  position: absolute;
  border: 1px solid rgba(112, 81, 188, 0.35);
  border-radius: 50%;
}

.globe-line--v1 {
  inset: -2px 30px;
}

.globe-line--v2 {
  inset: -2px 48px;
}

.globe-line--h1 {
  top: 29px;
  right: -2px;
  left: -2px;
  height: 25px;
}

.globe-line--h2 {
  right: -2px;
  bottom: 23px;
  left: -2px;
  height: 31px;
}

.globe-dot {
  position: absolute;
  width: 8px;
  height: 8px;
  border: 2px solid #fff;
  border-radius: 50%;
  background: #6f4dc5;
  box-shadow: 0 3px 8px rgba(75, 49, 140, 0.3);
  animation: dot-pulse 2.2s ease-in-out infinite;
}

.globe-dot--one {
  top: 27px;
  left: 31px;
}

.globe-dot--two {
  top: 58px;
  right: 22px;
  animation-delay: -0.7s;
}

.globe-dot--three {
  bottom: 21px;
  left: 46px;
  animation-delay: -1.3s;
}

.result-lines {
  display: flex;
  width: 113px;
  flex-direction: column;
  gap: 14px;
}

.result-lines i {
  height: 8px;
  border-radius: 7px;
  background: #e3deeb;
}

.result-lines i:nth-child(2) {
  width: 75%;
}

.result-lines i:nth-child(3) {
  width: 88%;
}

.magnifier {
  position: absolute;
  z-index: 8;
  right: 7%;
  bottom: 22px;
  width: 74px;
  height: 82px;
  transform: rotate(-13deg);
  animation: magnify 4.6s ease-in-out infinite;
}

.magnifier div {
  width: 53px;
  height: 53px;
  border: 8px solid rgba(255, 255, 255, 0.94);
  border-radius: 50%;
  background: rgba(201, 189, 235, 0.3);
  box-shadow:
    inset 0 0 0 2px #7656c4,
    0 10px 25px rgba(55, 40, 94, 0.16);
  backdrop-filter: blur(2px);
}

.magnifier i {
  position: absolute;
  right: 2px;
  bottom: 8px;
  width: 12px;
  height: 35px;
  border-radius: 9px;
  background: #6546b2;
  transform: rotate(-42deg);
}

.search-answer {
  position: absolute;
  z-index: 7;
  bottom: 29px;
  left: 7%;
  display: flex;
  width: 138px;
  align-items: center;
  gap: 10px;
  padding: 11px 13px;
  border: 1px solid #e3ddef;
  border-radius: 13px;
  background: rgba(255, 255, 255, 0.94);
  box-shadow: 0 13px 28px rgba(55, 41, 93, 0.11);
  animation: answer-float 4s ease-in-out infinite;
}

.search-answer svg {
  width: 19px;
  color: #704dca;
}

.search-answer div {
  display: flex;
  flex: 1;
  flex-direction: column;
  gap: 6px;
}

.search-answer i {
  width: 100%;
  height: 5px;
  border-radius: 6px;
  background: #ded8e9;
}

.search-answer i:last-child {
  width: 66%;
}

@keyframes pulse {
  50% {
    opacity: 0.35;
  }
}

@keyframes book-float {
  0%,
  100% {
    translate: 0 0;
  }
  50% {
    translate: 0 -8px;
  }
}

@keyframes note-one {
  0%,
  100% {
    transform: rotate(-8deg) translateY(0);
  }
  50% {
    transform: rotate(-4deg) translateY(-9px);
  }
}

@keyframes note-two {
  0%,
  100% {
    transform: rotate(7deg) translateY(0);
  }
  50% {
    transform: rotate(3deg) translateY(7px);
  }
}

@keyframes sparkle-turn {
  0%,
  100% {
    transform: rotate(0) scale(0.9);
    opacity: 0.75;
  }
  50% {
    transform: rotate(90deg) scale(1.13);
    opacity: 1;
  }
}

@keyframes file-left {
  0%,
  100% {
    transform: rotate(-7deg) translateY(0);
  }
  50% {
    transform: rotate(-3deg) translateY(-9px);
  }
}

@keyframes file-center {
  0%,
  100% {
    transform: translateX(-50%) translateY(0);
  }
  50% {
    transform: translateX(-50%) translateY(-11px);
  }
}

@keyframes file-right {
  0%,
  100% {
    transform: rotate(7deg) translateY(0);
  }
  50% {
    transform: rotate(3deg) translateY(-7px);
  }
}

@keyframes loading {
  0%,
  100% {
    transform: translateX(-15%);
  }
  50% {
    transform: translateX(130%);
  }
}

@keyframes canvas-float {
  0%,
  100% {
    transform: translateX(-50%) translateY(0);
  }
  50% {
    transform: translateX(-50%) translateY(-7px);
  }
}

@keyframes toolbar-float {
  0%,
  100% {
    transform: translateY(0) rotate(-2deg);
  }
  50% {
    transform: translateY(8px) rotate(2deg);
  }
}

@keyframes idea-float {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-9px);
  }
}

@keyframes browser-float {
  0%,
  100% {
    transform: translateX(-50%) translateY(0);
  }
  50% {
    transform: translateX(-50%) translateY(-7px);
  }
}

@keyframes magnify {
  0%,
  100% {
    transform: rotate(-13deg) translate(0);
  }
  50% {
    transform: rotate(-7deg) translate(-8px, -7px);
  }
}

@keyframes answer-float {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-7px);
  }
}

@keyframes dot-pulse {
  0%,
  100% {
    box-shadow: 0 0 0 0 rgba(111, 77, 197, 0.2);
  }
  50% {
    box-shadow: 0 0 0 7px rgba(111, 77, 197, 0);
  }
}

@media (max-width: 900px) {
  .capabilities {
    padding: 88px 20px 100px;
  }

  .section-header {
    margin-bottom: 44px;
  }

  .bento-grid {
    gap: 16px;
  }

  .use-card {
    min-height: 480px;
  }

  .card-copy {
    padding: 29px 27px 13px;
  }

  .card-copy h3 {
    font-size: 21px;
  }

  .card-copy p {
    font-size: 14px;
  }

  .book,
  .browser-window {
    scale: 0.84;
  }

  .canvas-window {
    scale: 0.88;
  }

  .file-card {
    scale: 0.86;
  }
}

@media (max-width: 680px) {
  .capabilities {
    padding: 68px 16px 76px;
  }

  .section-header {
    margin-bottom: 35px;
    text-align: right;
  }

  .eyebrow {
    margin-bottom: 16px;
  }

  .section-header h1 {
    font-size: clamp(32px, 10vw, 42px);
    letter-spacing: -1px;
  }

  .section-header > p {
    margin-top: 14px;
    font-size: 15px;
    line-height: 1.9;
  }

  .bento-grid {
    grid-template-columns: 1fr;
  }

  .use-card {
    min-height: 478px;
    border-radius: 23px;
  }

  .use-card:hover {
    transform: none;
  }

  .card-copy {
    padding: 27px 25px 12px;
  }

  .showcase {
    margin: 2px 12px 12px;
  }
}

@media (max-width: 400px) {
  .book,
  .browser-window {
    scale: 0.76;
  }

  .canvas-window {
    scale: 0.78;
  }

  .file-card {
    scale: 0.74;
  }

  .file-card--word {
    left: 5%;
  }

  .file-card--sheet {
    right: 4%;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
  }
}
</style>