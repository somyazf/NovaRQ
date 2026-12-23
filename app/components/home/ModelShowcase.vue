<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const models = [
  {
    id: 'gpt',
    name: 'GPT-4o',
    short: 'GPT',
    color: '#222222',
    background: '#F1EAFE',
    userMessage: 'یک برنامه مطالعاتی برای یادگیری طراحی سایت پیشنهاد بده.',
    answer: [
      'با توجه به سطح شما، پیشنهاد می‌کنم به ترتیب زیر عمل کنید:',
      '۱. مبانی HTML و CSS',
      '۲. تمرین پروژه‌های ساده',
      '۳. یادگیری فریم‌ورک React'
    ]
  },
  {
    id: 'claude',
    name: 'Claude 3.5',
    short: 'C',
    color: '#D97745',
    background: '#FFF0E8',
    userMessage: 'چطور می‌توانم یک متن حرفه‌ای برای معرفی محصول بنویسم؟',
    answer: [
      'برای نوشتن یک معرفی حرفه‌ای، بهتر است از این ساختار استفاده کنید:',
      '۱. معرفی مسئله مخاطب',
      '۲. توضیح راه‌حل و مزایا',
      '۳. دعوت به اقدام'
    ]
  },
  {
    id: 'gemini',
    name: 'Gemini 1.5',
    short: 'G',
    color: '#4285F4',
    background: '#EAF2FF',
    userMessage: 'برای طراحی یک سایت مدرن چه رنگ‌هایی مناسب هستند؟',
    answer: [
      'برای یک طراحی مدرن و حرفه‌ای می‌توانید از این ترکیب استفاده کنید:',
      '۱. سفید برای پس‌زمینه',
      '۲. سرمه‌ای برای متن‌ها',
      '۳. بنفش برای عناصر تأکیدی'
    ]
  },
  {
    id: 'llama',
    name: 'Llama 3',
    short: 'L',
    color: '#1686E8',
    background: '#EAF5FF',
    userMessage: 'چند ایده برای بهبود تجربه کاربری سایت پیشنهاد بده.',
    answer: [
      'برای بهبود تجربه کاربری، این موارد را در نظر بگیرید:',
      '۱. ساده‌سازی مسیرهای دسترسی',
      '۲. افزایش خوانایی محتوا',
      '۳. بهبود نمایش در موبایل'
    ]
  }
]

const activeIndex = ref(0)
const isPaused = ref(false)

const activeModel = computed(() => models[activeIndex.value])

let animationTimer = null

function selectModel(index) {
  activeIndex.value = index
}

function nextModel() {
  if (isPaused.value) return

  activeIndex.value = (activeIndex.value + 1) % models.length
}

function pauseAnimation() {
  isPaused.value = true
}

function resumeAnimation() {
  isPaused.value = false
}

onMounted(() => {
  animationTimer = setInterval(nextModel, 3000)
})

onUnmounted(() => {
  if (animationTimer) clearInterval(animationTimer)
})
</script>

<template>
  <section class="model-showcase">
    <div
      class="chat-preview"
      @mouseenter="pauseAnimation"
      @mouseleave="resumeAnimation"
    >
      <!-- ستون گفتگو -->
      <div class="conversation-panel">
        <div class="conversation-content">
          <div class="user-message">
            <p>{{ activeModel.userMessage }}</p>
          </div>

          <Transition name="answer" mode="out-in">
            <div class="ai-message" :key="activeModel.id">
              <div class="ai-avatar">
                <span
                  class="model-symbol"
                  :style="{
                    color: activeModel.color,
                    background: activeModel.background
                  }"
                >
                  {{ activeModel.short }}
                </span>
              </div>

              <div class="answer-content">
                <p class="answer-intro">
                  با توجه به درخواست شما، پیشنهاد می‌کنم:
                </p>

                <ul>
                  <li
                    v-for="(item, index) in activeModel.answer"
                    :key="index"
                  >
                    {{ item }}
                  </li>
                </ul>
              </div>
            </div>
          </Transition>
        </div>

        <div class="message-input">
          <span>پیام خود را بنویسید...</span>
          <div class="send-icon">➤</div>
        </div>
      </div>

      <!-- ستون انتخاب مدل -->
      <aside class="model-panel">
        <div class="model-panel-title">
          <span>مدل‌های هوش مصنوعی</span>
          <span class="sparkle">✦</span>
        </div>

        <div class="model-list">
          <button
            v-for="(model, index) in models"
            :key="model.id"
            class="model-item"
            :class="{ active: activeIndex === index }"
            :style="{
              '--model-color': model.color,
              '--model-bg': model.background
            }"
            @click="selectModel(index)"
            :aria-pressed="activeIndex === index"
          >
            <span class="model-logo">
              {{ model.short }}
            </span>

            <span class="model-name">
              {{ model.name }}
            </span>

            <span class="active-indicator">
              <span v-if="activeIndex === index">✦</span>
            </span>
          </button>
        </div>

        <div class="model-panel-footer">
          <span class="online-dot"></span>
          <span>انتخاب مدل هوش مصنوعی</span>
        </div>
      </aside>
    </div>
  </section>
</template>

<style scoped>
.model-showcase {
  max-width: 760px;
  margin-inline: auto;
  padding: 22px;
  border: 1px solid rgba(112, 78, 190, 0.08);
  border-radius: 22px;
  background: #fff;
  box-shadow: 0 16px 55px rgba(89, 55, 155, 0.08);
  color: #25213f;
}

/* Heading */

.showcase-heading {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 26px;
}

.company-mark {
  width: 54px;
  height: 54px;
  flex: 0 0 54px;
  display: grid;
  place-items: center;
  border-radius: 16px;
  background: #f0e8ff;
  color: #7136df;
  font-size: 30px;
}

.heading-content {
  flex: 1;
  text-align: right;
}

.heading-content h2 {
  margin: 0 0 8px;
  font-size: 20px;
  font-weight: 750;
  color: #24203c;
}

.heading-content p {
  margin: 0;
  color: #858195;
  font-size: 13px;
  line-height: 1.9;
}

/* Main chat card */

.chat-preview {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 170px;
  direction: ltr;
  min-height: 360px;
  overflow: hidden;
  border: 1px solid #e8e5ee;
  border-radius: 16px;
  background: #fbfbfd;
}

/* Conversation - left side */

.conversation-panel {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-width: 0;
  padding: 20px;
  direction: rtl;
  border-right: 1px solid #e8e5ee;
}

.conversation-content {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.user-message {
  align-self: flex-start;
  max-width: 88%;
  padding: 12px 15px;
  border-radius: 12px 12px 3px 12px;
  background: #f0e6fc;
  color: #51416f;
  font-size: 12px;
  line-height: 1.9;
}

.user-message p {
  margin: 0;
}

.ai-message {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  padding: 13px;
  border: 1px solid #ece9f1;
  border-radius: 12px;
  background: #fff;
  box-shadow: 0 3px 12px rgba(30, 20, 50, 0.025);
}

.ai-avatar {
  flex: 0 0 30px;
}

.model-symbol {
  width: 29px;
  height: 29px;
  display: grid;
  place-items: center;
  border-radius: 9px;
  font-size: 12px;
  font-weight: 800;
}

.answer-content {
  min-width: 0;
  color: #514d60;
  font-size: 12px;
  line-height: 2;
}

.answer-intro {
  margin: 0 0 7px;
}

.answer-content ul {
  margin: 0;
  padding-right: 17px;
}

.answer-content li {
  padding-right: 2px;
}

/* Input */

.message-input {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  min-height: 43px;
  padding: 5px 8px 5px 12px;
  border: 1px solid #e8e5ee;
  border-radius: 30px;
  background: #fff;
  color: #aaa5b7;
  font-size: 11px;
  margin-top: 16px;
}

.send-icon {
  width: 30px;
  height: 30px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: #7136df;
  color: #fff;
  font-size: 14px;
}

/* Model list - right side */

.model-panel {
  display: flex;
  flex-direction: column;
  padding: 17px 10px 12px;
  direction: rtl;
  background: #fff;
}

.model-panel-title {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 7px 12px;
  color: #373149;
  font-size: 12px;
  font-weight: 750;
}

.sparkle {
  color: #753ce2;
  font-size: 20px;
}

.model-list {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.model-item {
  display: grid;
  grid-template-columns: 28px minmax(0, 1fr) 17px;
  align-items: center;
  gap: 6px;
  width: 100%;
  min-height: 43px;
  padding: 6px 8px;
  border: 1px solid transparent;
  border-radius: 9px;
  background: transparent;
  color: #777284;
  font-family: inherit;
  text-align: right;
  cursor: pointer;
  transition:
    background 0.3s ease,
    border-color 0.3s ease,
    color 0.3s ease,
    transform 0.3s ease;
}

.model-item:hover {
  background: #faf7ff;
  color: #6031b5;
}

.model-item.active {
  border-color: #e9dcff;
  background: var(--model-bg);
  color: #6230bd;
  transform: translateX(-2px);
}

.model-logo {
  width: 25px;
  height: 25px;
  display: grid;
  place-items: center;
  border-radius: 8px;
  background: #f5f3f8;
  color: var(--model-color);
  font-size: 12px;
  font-weight: 800;
  transition: background 0.3s ease;
}

.model-item.active .model-logo {
  background: #fff;
}

.model-name {
  overflow: hidden;
  font-size: 11px;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.active-indicator {
  color: #783fe1;
  font-size: 15px;
  text-align: center;
}

.model-panel-footer {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-top: auto;
  padding: 10px 5px 0;
  border-top: 1px solid #f0edf4;
  color: #a19baa;
  font-size: 9px;
}

.online-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #8d5be8;
}

/* Smooth answer transition */

.answer-enter-active,
.answer-leave-active {
  transition:
    opacity 0.3s ease,
    transform 0.3s ease;
}

.answer-enter-from {
  opacity: 0;
  transform: translateY(8px);
}

.answer-leave-to {
  opacity: 0;
  transform: translateY(-5px);
}

/* Responsive */

@media (max-width: 600px) {
  .model-showcase {
    padding: 15px;
    border-radius: 17px;
  }

  .showcase-heading {
    gap: 11px;
    margin-bottom: 18px;
  }

  .company-mark {
    width: 44px;
    height: 44px;
    flex-basis: 44px;
    font-size: 25px;
  }

  .heading-content h2 {
    font-size: 16px;
  }

  .heading-content p {
    font-size: 11px;
  }

  .chat-preview {
    grid-template-columns: minmax(0, 1fr) 112px;
    min-height: 340px;
  }

  .conversation-panel {
    padding: 12px 9px;
  }

  .model-panel {
    padding: 13px 6px 10px;
  }

  .model-item {
    grid-template-columns: 23px minmax(0, 1fr) 10px;
    gap: 3px;
    padding: 5px 4px;
  }

  .model-logo {
    width: 21px;
    height: 21px;
    font-size: 10px;
  }

  .model-name {
    font-size: 9px;
  }

  .model-panel-title {
    font-size: 10px;
    padding-inline: 3px;
  }

  .answer-content,
  .user-message {
    font-size: 10px;
  }

  .ai-message {
    gap: 6px;
    padding: 8px;
  }

  .ai-avatar {
    flex-basis: 25px;
  }

  .model-symbol {
    width: 24px;
    height: 24px;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    transition-duration: 0.01ms !important;
  }
}
</style>
