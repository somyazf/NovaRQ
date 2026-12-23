<script setup lang="ts">
import { ref } from 'vue'

type Notice = { title: string; body: string }

// --- داده‌ها ---
const iconPaths = {
  seed: 'M12 22v-9m0 3C5 16 3 12 3 7c5 0 9 2 9 9Zm0-3c0-6 3-9 9-10 0 6-3 10-9 10Z',
  spark: 'M12 2c.4 6 4 9.6 10 10-6 .4-9.6 4-10 10C11.6 16 8 12.4 2 12c6-.4 9.6-4 10-10Z',
  team: 'M3 21h18M5 21V7l8-4v18m0-12 6 3v9M8 10h2m-2 4h2m-2 4h2m6-2h1',
  check: 'm5 12 4 4L19 6',
  arrow: 'M19 12H5m7-7-7 7 7 7',
  send: 'm3 4 18 8-18 8 3-8-3-8Zm3 8h9',
} as const

type IconName = keyof typeof iconPaths

const plans = [
  {
    id: 'free',
    icon: 'seed' as IconName,
    title: 'رایگان',
    description: 'برای شروع و آشنایی با امکانات',
    price: 'رایگان',
    action: 'شروع رایگان',
    features: ['دسترسی به امکانات پایه', 'امکان گفت‌وگو با هوش مصنوعی', 'محدودیت مصرف'],
  },
  {
    id: 'pro',
    icon: 'spark' as IconName,
    title: 'حرفه‌ای',
    description: 'برای استفاده بیشتر و تجربه امکانات پیشرفته',
    price: 'قیمت پلن',
    action: 'انتخاب پلن',
    features: ['دسترسی گسترده‌تر به امکانات', 'میزان مصرف بالاتر', 'دسترسی به قابلیت‌های پیشرفته', 'پشتیبانی'],
  },
  {
    id: 'team',
    icon: 'team' as IconName,
    title: 'سازمانی',
    description: 'برای تیم‌ها و کسب‌وکارها',
    price: 'تماس بگیرید',
    action: 'تماس با ما',
    features: ['راهکارهای متناسب با سازمان', 'امکانات اختصاصی', 'پشتیبانی سازمانی'],
  },
] as const

// --- کلاس‌های مشترک ---
const focusStyle = 'focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[var(--color-purple)]'
const shellStyle = 'mx-auto w-full max-w-[var(--frame-width)] px-5 sm:px-8'
const contentStyle = 'mx-auto w-full max-w-[1200px]'
</script>

<template>
  <!-- ============ بخش تعرفه‌ها ============ -->
  <section id="pricing" :class="[shellStyle, 'bg-gradient-to-b from-white via-[#fcfaff] to-white pt-18 pb-20 sm:pt-24 sm:pb-28']" aria-labelledby="pricing-title">
    <div :class="contentStyle">
      <header class="mx-auto mb-12 max-w-2xl text-center md:mb-16">
        <span class="inline-flex items-center gap-2 rounded-full border border-[#e6dcfb] bg-[#faf7ff] px-3.5 py-1.5 text-sm font-bold text-[#6029bc]">
          <svg class="size-4" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2c.4 6 4 9.6 10 10-6 .4-9.6 4-10 10C11.6 16 8 12.4 2 12c6-.4 9.6-4 10-10Z" /></svg>
          تعرفه‌ها
        </span>
        <h2 id="pricing-title" class="mt-4 text-[clamp(2rem,4vw,3rem)] leading-[1.35] font-extrabold">
          پلن مناسب برای <span class="text-[var(--color-purple)]">نیازهای شما</span>
        </h2>
        <p class="mt-3 text-base leading-8 text-[#625778]">با توجه به نیازتان، تجربه استفاده از دستیار هوشمند را شروع کنید.</p>
      </header>

      <div class="grid gap-8 md:grid-cols-3 md:gap-[var(--card-gap)]">
        <article
          v-for="plan in plans"
          :key="plan.id"
          class="relative flex min-w-0 flex-col rounded-[var(--card-radius)] border p-7"
          :class="plan.id === 'pro'
            ? 'border-[var(--color-purple)] bg-gradient-to-b from-[#f3edff] via-[#fbf9ff] to-white shadow-[0_16px_54px_#7136df20] md:-my-3 md:py-10'
            : 'border-[#e9e3f3] bg-white shadow-[0_10px_36px_#28174608]'"
        >
          <span v-if="plan.id === 'pro'" class="absolute start-6 top-0 inline-flex -translate-y-1/2 items-center gap-1.5 rounded-full bg-[var(--color-purple)] px-3 py-1.5 text-xs font-bold text-white">
            <svg class="size-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path :d="iconPaths.spark" /></svg>
            پیشنهاد ویژه
          </span>

          <div
            class="mb-4 grid size-12 place-items-center rounded-[15px] border shadow-[inset_0_-3px_0_#28174612]"
            :class="plan.id === 'pro'
              ? 'border-[#8b5ee4] bg-gradient-to-br from-[#8b59eb] to-[#632acc] text-white'
              : 'border-[#e7dbfd] bg-gradient-to-br from-white to-[#eee3ff] text-[#682ecf]'"
          >
            <svg class="size-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path :d="iconPaths[plan.icon]" /></svg>
          </div>

          <h3 class="text-2xl font-extrabold">{{ plan.title }}</h3>
          <p class="mt-1 text-sm leading-7 text-[#625778] md:min-h-14">{{ plan.description }}</p>
          <p class="mt-5 border-b border-[#e9e2f1] pb-5 text-[clamp(1.6rem,3vw,2.25rem)] leading-tight font-extrabold">{{ plan.price }}</p>

          <ul class="mt-5 mb-7 flex flex-1 flex-col gap-3">
            <li v-for="feature in plan.features" :key="feature" class="flex items-center gap-2.5 text-sm leading-6 text-[#514765]">
              <span class="grid size-5 shrink-0 place-items-center rounded-full bg-[#f0e8ff] text-[#682ecf]">
                <svg class="size-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path :d="iconPaths.check" /></svg>
              </span>
              {{ feature }}
            </li>
          </ul>

          <button
            type="button"
            class="inline-flex min-h-12 w-full cursor-pointer items-center justify-center gap-3 rounded-xl border px-5 text-sm font-bold transition-colors motion-reduce:transition-none"
            :class="[
              focusStyle,
              plan.id === 'pro'
                ? 'border-transparent bg-[var(--color-purple)] text-white hover:bg-[#5c24c0]'
                : 'border-[#dfd2f8] bg-white text-[#6023ca] hover:bg-[#f3edff]',
            ]"
          >
            {{ plan.action }}
            <svg class="size-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path :d="iconPaths.arrow" /></svg>
          </button>
        </article>
      </div>
    </div>
  </section>

  <!-- ============ بخش CTA / پایانی ============ -->
  <section id="get-started" :class="[shellStyle, 'pb-14 sm:pb-18']" aria-labelledby="cta-title">
    <div :class="[contentStyle, 'relative isolate grid items-center gap-12 overflow-hidden rounded-[32px] bg-[radial-gradient(ellipse_at_12%_60%,#6534b5,transparent_65%),linear-gradient(120deg,#39206e,#19132f_72%)] px-5 py-12 text-white sm:px-12 sm:py-16 lg:grid-cols-[1fr_1.08fr] lg:gap-14 lg:px-16 lg:py-18']">
      <div aria-hidden="true" class="pointer-events-none absolute -bottom-40 -left-20 -z-10 size-[480px] rounded-full border border-[#d5bcff]/20 shadow-[0_0_0_35px_#c2a3fb12,0_0_0_70px_#c2a3fb0e,0_0_0_105px_#c2a3fb08]" />

      <div>
        <span class="inline-flex items-center gap-2 rounded-full border border-[#bfa0fb]/55 bg-[#422874] px-3.5 py-1.5 text-sm font-semibold text-[#f2e8ff]">
          <svg class="size-4" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2c.4 6 4 9.6 10 10-6 .4-9.6 4-10 10C11.6 16 8 12.4 2 12c6-.4 9.6-4 10-10Z" /></svg>
          آماده‌ای شروع کنی؟
        </span>
        <h2 id="cta-title" class="mt-5 max-w-lg text-[clamp(2.05rem,4.2vw,3.5rem)] leading-[1.25] font-extrabold">
          قدرت هوش مصنوعی را <span class="text-[#d7bdff]">تجربه کن</span>
        </h2>
        <p class="mt-4 max-w-md text-base leading-8 text-[#eee5fb]">
          برای انجام کارهای بیشتر، از دستیار هوشمندت کمک بگیر. گفت‌وگو کن، یاد بگیر، جست‌وجو کن و ایده‌هایت را توسعه بده.
        </p>
        <div class="mt-6 flex flex-wrap items-center gap-x-5 gap-y-2">
          <button
            type="button"
            class="inline-flex min-h-12 cursor-pointer items-center justify-center gap-3 rounded-xl border border-transparent bg-white px-5 text-sm font-bold text-[#5221aa] transition-colors hover:bg-[#f3edff]"
          >
            شروع رایگان
            <svg class="size-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path :d="iconPaths.arrow" /></svg>
          </button>
          <a href="#capabilities" class="inline-flex min-h-11 items-center rounded-md px-1 text-sm font-bold text-[#f0e5ff] hover:underline">
            آشنایی با امکانات
          </a>
        </div>
      </div>

      <!-- Chat Preview -->
      <figure id="chat-preview" class="relative isolate mx-auto w-full max-w-[450px] scroll-mt-8" aria-label="نمونه گفت‌وگو با دستیار هوشمند">
        <div aria-hidden="true" class="pointer-events-none absolute -inset-x-5 inset-y-1 -z-10 -rotate-6 rounded-[30px] border border-[#ad89ff]/35 bg-[#9064e9]/15 sm:-inset-x-6" />
        <div aria-hidden="true" class="pointer-events-none absolute -inset-x-8 inset-y-10 -z-10 rotate-9 rounded-[50%] border border-[#c9aaff]/35" />

        <div class="relative rounded-[22px] border border-[#e9ddff] bg-[#faf7ff] text-[var(--color-ink)] shadow-[0_22px_60px_#0f061d80,0_6px_0_#9d78e0]">
          <div class="flex items-center gap-2.5 rounded-t-[21px] border-b border-[#eee6fb] bg-white px-3.5 py-3 sm:px-5">
            <span class="grid size-9 shrink-0 place-items-center rounded-xl bg-[var(--color-purple)] text-white">
              <svg class="size-4" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2c.4 6 4 9.6 10 10-6 .4-9.6 4-10 10C11.6 16 8 12.4 2 12c6-.4 9.6-4 10-10Z" /></svg>
            </span>
            <div class="grow">
              <p class="text-sm font-extrabold">دستیار هوشمند</p>
              <p class="text-sm text-[#675a81]">نمونه گفت‌وگو</p>
            </div>
            <div aria-hidden="true" class="flex gap-1">
              <i v-for="dot in 3" :key="dot" class="size-1.5 rounded-full bg-[#c7b4e9]" />
            </div>
          </div>

          <div class="space-y-3 p-3.5 sm:p-5">
            <p class="ms-auto w-fit max-w-[94%] rounded-2xl rounded-ee-sm bg-[#ede1ff] px-3.5 py-2.5 text-sm leading-7 text-[#462779]">
              برای شروع یک پروژه جدید، از کجا شروع کنم؟
            </p>
            <div class="flex items-start gap-2">
              <span class="mt-1 grid size-7 shrink-0 place-items-center rounded-lg bg-[#e9dcff] text-[#6a33c7]">
                <svg class="size-3.5" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2c.4 6 4 9.6 10 10-6 .4-9.6 4-10 10C11.6 16 8 12.4 2 12c6-.4 9.6-4 10-10Z" /></svg>
              </span>
              <p class="rounded-2xl rounded-ss-sm border border-[#ece4f7] bg-white px-3 py-2 text-sm leading-7">
                <strong class="block">بیایید قدم‌به‌قدم جلو برویم.</strong>
                اول هدفت را در یک جمله بنویس، بعد آن را به چند گام کوچک تقسیم کن.
              </p>
            </div>
            <div class="flex min-h-11 items-center justify-between gap-2 rounded-xl border border-[#e4d8f5] bg-white px-2.5 py-1.5 text-sm text-[#675a81]">
              پیام خود را بنویسید…
              <span class="grid size-8 shrink-0 place-items-center rounded-lg bg-[var(--color-purple)] text-white">
                <svg class="size-4 -scale-x-100" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path :d="iconPaths.send" /></svg>
              </span>
            </div>
          </div>
        </div>

        <span aria-hidden="true" class="absolute -end-3 -top-4 grid size-11 -rotate-12 place-items-center rounded-xl border border-[#dac1ff] bg-gradient-to-br from-[#e8d8ff] to-[#ac82fa] text-[#431b89] shadow-lg sm:-end-5">
          <svg class="size-5" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2c.4 6 4 9.6 10 10-6 .4-9.6 4-10 10C11.6 16 8 12.4 2 12c6-.4 9.6-4 10-10Z" /></svg>
        </span>
        <svg class="absolute -bottom-5 start-5 size-5 text-[#cdaeff]" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2c.4 6 4 9.6 10 10-6 .4-9.6 4-10 10C11.6 16 8 12.4 2 12c6-.4 9.6-4 10-10Z" /></svg>
      </figure>
    </div>
  </section>
</template>