<template>
  <section class="features-section">
    <!-- الگوی نقطه‌های تزئینی -->
    <div class="dots-pattern top-left"></div>
    <div class="dots-pattern bottom-right"></div>
    <div class="container">
      <!-- هدر بخش -->
      <div class="section-header">
        <div class="badge">
          <svg viewBox="0 0 24 24" fill="none" class="sparkle-icon">
            <path
              d="M12 2L14.5 9.5L22 12L14.5 14.5L12 22L9.5 14.5L2 12L9.5 9.5L12 2Z"
              fill="currentColor"
            />
          </svg>
          امکانات قدرتمند
        </div>
        <h2 class="section-title">
          تمام قدرت هوش مصنوعی،<br />
          <span class="highlight-text">در یک فضای یکپارچه</span>
        </h2>
        <p class="section-description">
          به مدل‌های مختلف هوش مصنوعی دسترسی داشته باش تا متناسب با نیازت از
          آن‌ها برای گفتگو، تحلیل اطلاعات، خلق تصویر و جست‌وجو استفاده کن.
        </p>
      </div>

      <!-- گرید اصلی کارت‌ها -->
      <div class="features-grid">
        <!-- ستون سمت راست (سه کارت کوچک) -->
        <div class="small-cards-column">
          <!-- کارت ۱: تحلیل فایل -->
          <div class="feature-card small-card">
            <div class="card-visual">
              <div class="icon-wrapper">
                <svg
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                >
                  <path
                    d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                  <polyline
                    points="14 2 14 8 20 8"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
              </div>
            </div>
            <div class="card-content">
              <h3>تحلیل فایل</h3>
              <div class="divider"></div>
              <p>فایل‌هایت را بارگذاری کن و درباره محتوایشان سؤال بپرس.</p>
            </div>

            <div class="file-icons">
              <img
                src="~/assets/images/3d_ui_icon_illustrat.png"
                alt=""
                style="width: 150px"
              />
            </div>
          </div>
          <!-- کارت ۲: ابزارهای تصویر -->
          <div class="feature-card small-card">
            <div class="card-visual">
              <div class="icon-wrapper">
                <svg
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                >
                  <rect
                    x="3"
                    y="3"
                    width="18"
                    height="18"
                    rx="2"
                    ry="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                  <circle
                    cx="8.5"
                    cy="8.5"
                    r="1.5"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                  <polyline
                    points="21 15 16 10 5 21"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
              </div>
            </div>
            <div class="card-content">
              <h3>ابزارهای تصویر</h3>
              <div class="divider"></div>
              <p>با کمک هوش مصنوعی تصویر خلق کن یا تصاویر را تحلیل کن.</p>
            </div>
            <div class="image-placeholder"></div>
          </div>
          
          <!-- کارت ۳: جست‌وجوی هوشمند وب -->
          <div class="feature-card small-card">
            <div class="card-visual">
              <div class="icon-wrapper">
                <svg
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                >
                  <circle
                    cx="12"
                    cy="12"
                    r="10"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                  <line
                    x1="2"
                    y1="12"
                    x2="22"
                    y2="12"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                  <path
                    d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
              </div>
            </div>
            <div class="card-content">
              <h3>جست‌وجوی هوشمند وب</h3>
              <div class="divider"></div>
              <p>
                برای پیدا کردن اطلاعات به‌روز از وب جست‌وجو کن و نتایج را بررسی
                کن.
              </p>
            </div>
            <div class="card-visual">
              <!-- ماکت سرچ بار -->
              <div class="search-mockup">
                <div class="search-bar">
                  <svg
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="#7c3aed"
                    stroke-width="2"
                  >
                    <circle
                      cx="11"
                      cy="11"
                      r="8"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    />
                    <line
                      x1="21"
                      y1="21"
                      x2="16.65"
                      y2="16.65"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    />
                  </svg>
                  <div class="search-lines"></div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- ستون سمت چپ (کارت بزرگ) -->
        <div class="large-card-column">
          <div class="feature-card large-card">
            <div class="large-card-header">
              <div>
                <h3>دسترسی به مدل‌های هوش مصنوعی</h3>
                <p>مدل‌های مختلف را در یک محیط انتخاب کن و با آن‌ها گفتگو کن.</p>
              </div>
              <div class="icon-wrapper">
                <svg
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                >
                  <path
                    d="M12 2a3 3 0 0 0-3 3v2a3 3 0 0 0-3 3v2a3 3 0 0 0 3 3v2a3 3 0 0 0 3 3 3 3 0 0 0 3-3v-2a3 3 0 0 0 3-3v-2a3 3 0 0 0-3-3V5a3 3 0 0 0-3-3z"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                  <path
                    d="M12 2v20M8 8h8M8 16h8"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
              </div>
            </div>

            <!-- ماکت محیط چت -->
            <HomeModelShowcase />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.features-section {
  padding: 6rem 5%;
  /* رنگ پس‌زمینه پایه: سفید متمایل به بنفش بسیار روشن */
  background-color: #faf8fd;
  position: relative;
  overflow: hidden;
  z-index: 1; /* برای اینکه پس‌زمینه‌ها زیر کارت‌ها قرار بگیرند */
}

/* موج بزرگ بنفش در بالا سمت چپ */
.features-section::before {
  content: "";
  position: absolute;
  top: -15%;
  left: -10%;
  width: 60vw;
  height: 60vw;
  /* گرادیانت ملایم بنفش */
  background: linear-gradient(
    135deg,
    rgba(167, 139, 250, 0.25) 0%,
    rgba(139, 92, 246, 0.05) 100%
  );
  /* شکل دادن به آن با border-radius نامتقارن */
  border-radius: 40% 60% 70% 30% / 40% 50% 60% 50%;
  /* افکت بلور (محو شدن لبه‌ها) */
  filter: blur(80px);
  z-index: -1;
  pointer-events: none; /* جلوگیری از مسدود شدن کلیک کاربر */
}

/* موج بزرگ بنفش در پایین سمت راست */
.features-section::after {
  content: "";
  position: absolute;
  bottom: -20%;
  right: -10%;
  width: 50vw;
  height: 50vw;
  background: linear-gradient(
    135deg,
    rgba(139, 92, 246, 0.15) 0%,
    rgba(167, 139, 250, 0.3) 100%
  );
  border-radius: 60% 40% 30% 70% / 50% 60% 40% 50%;
  filter: blur(90px);
  z-index: -1;
  pointer-events: none;
}

/* الگوی نقطه‌های تزئینی */
.dots-pattern {
  position: absolute;
  width: 150px;
  height: 150px;
  /* ساخت نقطه‌ها با radial-gradient */
  background-image: radial-gradient(#c4b5fd 2px, transparent 2px);
  background-size: 20px 20px;
  z-index: 0;
  opacity: 0.6;
}

.dots-pattern.top-left {
  top: 10%;
  left: 5%;
}

.dots-pattern.bottom-right {
  bottom: 10%;
  right: 5%;
}

/* مطمئن شو که کانتینر محتوا بالای پس‌زمینه‌ها قرار می‌گیرد */
.container {
  max-width: 1300px;
  margin: 0 auto;
  position: relative;
  z-index: 2; /* بالاتر از موج‌ها و نقطه‌ها */
}

/* --- هدر بخش --- */
.section-header {
  text-align: center;
  margin-bottom: 4rem;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  background-color: #f3e8ff;
  color: #6d28d9;
  padding: 0.5rem 1rem;
  border-radius: 50px;
  font-size: 0.9rem;
  font-weight: 600;
  margin-bottom: 1.5rem;
}

.sparkle-icon {
  width: 18px;
  height: 18px;
}

.section-title {
  font-size: 2.8rem;
  font-weight: 800;
  color: #1a1a2e;
  line-height: 1.4;
  margin-bottom: 1rem;
}

.highlight-text {
  color: #7c3aed;
}

.section-description {
  font-size: 1.1rem;
  color: #4a4a68;
  max-width: 600px;
  line-height: 1.8;
}

/* --- گرید و کارت‌ها --- */
.features-grid {
  display: grid;
  grid-template-columns: 1fr 1fr; /* دو ستون مساوی */
  gap: 2rem;
  align-items: stretch; /* کشیده شدن کارت‌ها به یک اندازه */
}

/* ستون‌ها */
.small-cards-column {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.large-card-column {
  display: flex;
}

/* استایل پایه کارت‌ها */
.feature-card {
  background: #ffffff;
  border-radius: 24px;
  padding: 1.5rem;
  box-shadow: 0 10px 40px -10px rgba(124, 58, 237, 0.08);
  border: 1px solid #f3f4f6;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  display: flex;
  overflow: hidden;
  position: relative;
}

.feature-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 20px 40px -10px rgba(124, 58, 237, 0.15);
}

/* کارت‌های کوچک (ستون راست) */
.small-card {
  flex-direction: row;
  align-items: center;
  justify-content: space-between;
  min-height: 160px;
}

.card-content {
  flex: 1;
  padding-left: 1rem;
}

.icon-wrapper {
  width: 50px;
  height: 50px;
  background: #f3e8ff;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #7c3aed;
  margin-bottom: 1rem;
}

.icon-wrapper svg {
  width: 26px;
  height: 26px;
}

.feature-card h3 {
  font-size: 1.3rem;
  font-weight: 700;
  color: #1a1a2e;
  margin-bottom: 0.5rem;
}

.divider {
  width: 30px;
  height: 3px;
  background: #7c3aed;
  border-radius: 2px;
  margin-bottom: 0.8rem;
}

.feature-card p {
  color: #64748b;
  font-size: 0.95rem;
  line-height: 1.6;
}

/* بخش تصویری کارت‌های کوچک */
.card-visual {
  width: 120px;
  display: flex;
  justify-content: center;
  align-items: center;
}

/* ماکت فایل‌ها */
.file-icons {
  display: flex;
  position: relative;
}

.file-icon {
  width: 40px;
  height: 50px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  color: white;
  font-size: 0.8rem;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
  position: absolute;
}
.file-icon.word {
  background: #2b579a;
  left: 40px;
  top: 10px;
  transform: rotate(-15deg);
}
.file-icon.pdf {
  background: #f40f02;
  left: 20px;
  top: 0;
  z-index: 2;
  transform: rotate(-5deg);
}
.file-icon.excel {
  background: #217346;
  left: 0;
  top: 15px;
  transform: rotate(10deg);
}

.upload-icon {
  width: 30px;
  height: 30px;
  background: #7c3aed;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  position: absolute;
  bottom: -15px;
  right: -15px;
  z-index: 3;
  box-shadow: 0 4px 10px rgba(124, 58, 237, 0.4);
}
.upload-icon svg {
  width: 14px;
  height: 14px;
}

/* ماکت تصویر */
.image-mockup {
  position: relative;
}
.image-placeholder {
  width: 90px;
  height: 60px;
  background: linear-gradient(135deg, #fbcfe8 0%, #a78bfa 100%);
  border-radius: 10px;
  border: 2px solid white;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}
.magic-icon {
  position: absolute;
  top: -10px;
  right: -10px;
  width: 28px;
  height: 28px;
  background: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #7c3aed;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}
.magic-icon svg {
  width: 14px;
  height: 14px;
}

/* ماکت جستجو */
.search-mockup {
  width: 100%;
}
.search-bar {
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 50px;
  padding: 0.5rem 1rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
}
.search-bar svg {
  width: 16px;
  height: 16px;
}
.search-lines {
  height: 6px;
  width: 50px;
  background: #e2e8f0;
  border-radius: 10px;
}

/* --- کارت بزرگ (ستون چپ) --- */
.large-card {
  flex-direction: column;
  width: 100%;
  padding: 2.5rem;
}

.large-card-header {
  display: flex;
  margin-bottom: 2rem;
  justify-content: space-between;
  align-items: center;
}

/* ماکت چت */
.chat-mockup {
  display: flex;
  background: #f8fafc;
  border-radius: 16px;
  border: 1px solid #e2e8f0;
  overflow: hidden;
  flex: 1;
}

/* سایدبار مدل‌ها */
.chat-sidebar {
  width: 160px;
  background: white;
  border-left: 1px solid #e2e8f0;
  padding: 1rem 0.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.model-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.6rem 0.8rem;
  border-radius: 10px;
  font-size: 0.85rem;
  color: #64748b;
  cursor: pointer;
  transition: background 0.2s;
}

.model-item.active {
  background: #f3e8ff;
  color: #6d28d9;
  font-weight: 600;
}

.model-icon {
  width: 18px;
  height: 18px;
  border-radius: 4px;
}
.model-icon.claude {
  background: #d97706;
  border-radius: 50%;
}
.model-icon.gemini {
  background: #4285f4;
  border-radius: 50%;
}
.model-icon.llama {
  background: #3b82f6;
  border-radius: 4px;
}

/* محیط چت */
.chat-area {
  flex: 1;
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  background: #f8fafc;
}

.chat-message {
  padding: 0.8rem 1rem;
  border-radius: 12px;
  font-size: 0.85rem;
  line-height: 1.6;
  max-width: 85%;
}

.user-msg {
  background: #f3e8ff;
  color: #1a1a2e;
  align-self: flex-end;
  border-bottom-right-radius: 4px;
}

.bot-msg {
  background: white;
  border: 1px solid #e2e8f0;
  color: #334155;
  align-self: flex-start;
  border-bottom-left-radius: 4px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.02);
}

.chat-input {
  margin-top: auto;
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 50px;
  padding: 0.8rem 1.2rem;
  color: #94a3b8;
  font-size: 0.85rem;
}

/* --- واکنش‌گرایی (Responsive) --- */
@media (max-width: 992px) {
  .features-grid {
    grid-template-columns: 1fr; /* تبدیل به یک ستون */
  }

  .large-card-column {
    order: -1; /* کارت بزرگ در موبایل اول نمایش داده شود */
  }

  .section-title {
    font-size: 2rem;
  }

  .small-card {
    flex-direction: column;
    align-items: flex-start;
  }

  .card-visual {
    width: 100%;
    margin-top: 1.5rem;
    justify-content: flex-start;
  }

  .chat-sidebar {
    display: none; /* در موبایل سایدبار چت مخفی شود */
  }
}
</style>
