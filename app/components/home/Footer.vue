<script setup lang="ts">
const footerLinks = [
  { label: 'محصولات', href: '#pricing' },
  { label: 'امکانات', href: '#capabilities' },
  { label: 'درباره ما', href: '#about' },
  { label: 'تماس با ما', href: '#contactus' },
] as const

// --- داده‌ها ---
const iconPaths = {
  instagram: 'M7 3h10a4 4 0 0 1 4 4v10a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4V7a4 4 0 0 1 4-4Zm5 5a4 4 0 1 0 0 8 4 4 0 0 0 0-8Zm5-1h.01',
  linkedin: 'M5 9v10m0-14h.01M10 19V9m0 4a4 4 0 0 1 8 0v6',
} as const

function currentYear() {
  return new Date().toLocaleDateString('fa-IR', { year: 'numeric' })
}

const focusStyle = 'focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[var(--color-purple)]'
const shellStyle = 'mx-auto w-full max-w-[var(--frame-width)] px-5 sm:px-8'
const contentStyle = 'mx-auto w-full max-w-[1200px]'
</script>
<template>
  <!-- ============ فوتر ============ -->
  <footer class="border-t border-[#ede7f7] bg-[#faf8ff]">
    <div>
      <div>
        <div class="grid items-start gap-5 py-9 lg:grid-cols-[auto_1fr_auto] lg:items-center lg:gap-8">
          <div id="about" class="scroll-mt-8">
            <a href="#get-started" class="inline-flex min-h-11 items-center gap-2.5 rounded-lg font-extrabold">
              <span class="grid size-10 place-items-center rounded-[13px] bg-[var(--color-purple)] text-white">
                <svg class="size-5" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2c.4 6 4 9.6 10 10-6 .4-9.6 4-10 10C11.6 16 8 12.4 2 12c6-.4 9.6-4 10-10Z" /></svg>
              </span>
              دستیار هوشمند
            </a>
            <p class="mt-2 text-sm leading-7 text-[#625778]">دستیار هوشمند شما برای انجام کارهای بیشتر.</p>
          </div>

          <nav aria-label="پیوندهای پابرگ" class="flex flex-wrap gap-x-2 gap-y-1 lg:justify-center xl:gap-x-4">
            <template v-for="item in footerLinks" :key="item.label">
              <a
                :href="'href' in item ? item.href : '#'"
                class="inline-flex min-h-11 items-center rounded-md px-1.5 text-sm font-semibold text-[#514765] hover:text-[var(--color-purple)] hover:underline"
              >
                {{ item.label }}
              </a>
            </template>
          </nav>

          <div class="flex gap-2" aria-label="شبکه‌های اجتماعی">
            <button
              type="button"
              aria-label="اینستاگرام"
              class="grid size-11 cursor-pointer place-items-center rounded-xl border border-[#e6dcef] bg-white text-[#66449f] hover:bg-[#f3edff]"
            >
              <svg class="size-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path :d="iconPaths.instagram" /></svg>
            </button>
            <button
              type="button"
              aria-label="لینکدین"
              class="grid size-11 cursor-pointer place-items-center rounded-xl border border-[#e6dcef] bg-white text-[#66449f] hover:bg-[#f3edff]"
            >
              <svg class="size-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path :d="iconPaths.linkedin" /></svg>
            </button>
          </div>
        </div>

        <p class="border-t border-[#ebe4f4] py-5 text-center text-sm text-[#625778]">
          © {{ currentYear() }} دستیار هوشمند. تمام حقوق محفوظ است.
        </p>
      </div>
    </div>
  </footer>
</template>