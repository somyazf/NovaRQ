<template>
  <section class="hero-section">
    <div class="container">
      
      <!-- ستون سمت راست: متن‌ها و دکمه‌ها -->
      <div class="hero-content">
        
        <!-- برچسب بالا -->
        <div class="badge">
          <svg viewBox="0 0 24 24" fill="none" class="sparkle-icon">
            <path d="M12 2L14.5 9.5L22 12L14.5 14.5L12 22L9.5 14.5L2 12L9.5 9.5L12 2Z" fill="currentColor" />
          </svg>
          دستیار هوشمند همیار
        </div>

        <!-- تیتر اصلی -->
        <h1 class="hero-title">
          قدرت چندین مدل هوش مصنوعی،<br />
          <span class="highlight-text">در یک فضای واحد</span>
        </h1>

        <!-- متن توضیحات -->
        <p class="hero-description">
          با مدل‌های مختلف هوش مصنوعی گفتگو کن، فایل تحلیل کن، تصویر بساز و در وب جست‌وجو کن؛ همه در یک محیط یکپارچه و فارسی.
        </p>

        <!-- تگ‌های امکانات -->
        <div class="features-tags">
          <div class="tag">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z" stroke-linecap="round" stroke-linejoin="round"/></svg>
            گفت‌وگوی هوشمند
          </div>
          <div class="tag">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z" stroke-linecap="round" stroke-linejoin="round"/><polyline points="14 2 14 8 20 8" stroke-linecap="round" stroke-linejoin="round"/></svg>
            تحلیل فایل
          </div>
          <div class="tag">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="2" ry="2" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8.5" cy="8.5" r="1.5" stroke-linecap="round" stroke-linejoin="round"/><polyline points="21 15 16 10 5 21" stroke-linecap="round" stroke-linejoin="round"/></svg>
            ابزار تصویر
          </div>
          <div class="tag">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10" stroke-linecap="round" stroke-linejoin="round"/><line x1="2" y1="12" x2="22" y2="12" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z" stroke-linecap="round" stroke-linejoin="round"/></svg>
            جست‌وجوی وب
          </div>
        </div>

        <!-- دکمه‌های اقدام (CTA) -->
        <div class="cta-buttons">
          <NuxtLink to="/register" class="btn-primary">
            شروع رایگان
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M15 18L9 12L15 6" stroke-linecap="round" stroke-linejoin="round"/></svg>
          </NuxtLink>
          <NuxtLink to="/features" class="btn-secondary">
            مشاهده امکانات
          </NuxtLink>
        </div>

      </div>

      <!-- ستون سمت چپ: تصویر و وکتور بک‌گراند -->
      <div class="hero-visual">
        <!-- وکتور بک‌گراند بنفش (مسیر عکس خود را اینجا بگذارید) -->
        <img src="~/assets/images/hero-bg.png" alt="Background Vector" class="bg-vector" />
        
        <!-- محل قرارگیری تصویر چت -->
        <div class="chat-image-wrapper">
          <!-- 
            وقتی عکس چت را آماده کردید، کد زیر را از حالت کامنت خارج کنید 
            و دیو placeholder را پاک کنید.
            
            <img src="~/assets/images/chat-ui.png" alt="Chat UI" class="chat-ui-img" /> 
          -->
          
          <!-- پلیس‌هولدر موقت (تا زمانی که عکس ندارید) -->
          <div class="placeholder-chat">
            <div class="placeholder-header">
              <div class="dot red"></div>
              <div class="dot yellow"></div>
              <div class="dot green"></div>
            </div>
            <div class="placeholder-body">
              <div class="msg user"></div>
              <div class="msg bot"></div>
              <div class="msg user short"></div>
            </div>
            <div class="placeholder-footer">
              <div class="input-fake"></div>
            </div>
          </div>
          
        </div>
      </div>

    </div>
  </section>
</template>

<style scoped>
.hero-section {
  padding: 4rem 5%;
  overflow: hidden; /* جلوگیری از اسکرول افقی به خاطر بک‌گراند */
  padding-top: 130px;
  margin-top: -100px;
  padding-bottom: 120px;
}

.container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  max-width: 1400px;
  margin: 0 auto;
}

/* --- بخش متون (سمت راست) --- */
.hero-content {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  background-color: #f3e8ff; /* بنفش بسیار روشن */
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

.hero-title {
  font-size: 2.5rem;
  font-weight: 800;
  color: #1a1a2e; /* سرمه‌ای تیره */
  line-height: 1.4;
  margin-bottom: 1.5rem;
}

.highlight-text {
  color: #7c3aed; /* بنفش روشن */
}

.hero-description {
  font-size: 1.1rem;
  color: #4a4a68;
  line-height: 1.8;
  margin-bottom: 2rem;
  max-width: 90%;
}

/* تگ‌های امکانات */
.features-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin-bottom: 3rem;
}

.tag {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background-color: #f8fafc;
  border: 1px solid #e2e8f0;
  padding: 0.6rem 1rem;
  border-radius: 12px;
  color: #334155;
  font-size: 0.95rem;
  font-weight: 500;
}

.tag svg {
  width: 20px;
  height: 20px;
  color: #6d28d9;
}

/* دکمه‌ها */
.cta-buttons {
  display: flex;
  gap: 1rem;
}

.btn-primary {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background-color: #6d28d9;
  color: white;
  padding: 0.8rem 2rem;
  border-radius: 50px;
  text-decoration: none;
  font-weight: 600;
  font-size: 1.1rem;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(109, 40, 217, 0.3);
}

.btn-primary:hover {
  background-color: #5b21b6;
  transform: translateY(-2px);
}

.btn-primary svg {
  width: 20px;
  height: 20px;
}

.btn-secondary {
  display: flex;
  align-items: center;
  background-color: white;
  color: #1a1a2e;
  padding: 0.8rem 2rem;
  border-radius: 50px;
  text-decoration: none;
  font-weight: 600;
  font-size: 1.1rem;
  border: 1px solid #cbd5e1;
  transition: all 0.3s ease;
}

.btn-secondary:hover {
  border-color: #6d28d9;
  color: #6d28d9;
}

/* --- بخش تصویر (سمت چپ) --- */
.hero-visual {
  position: relative;
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}

/* وکتور پس‌زمینه */
.bg-vector {
  position: absolute;
  top: -10%;
  right: 2%;
  /* width: 120%; */
  height: 122%;
  z-index: 1;
    -o-object-fit: cover;
    object-fit: cover;
  /* اگر وکتور شما پس‌زمینه شفاف دارد این گزینه‌ها خوب است */
}

/* باکس تصویر چت */
.chat-image-wrapper {
  position: relative;
  z-index: 2; /* بالاتر از وکتور */
  width: 100%;
  max-width: 600px;
  /* یک سایه ملایم برای برجسته شدن */
  filter: drop-shadow(0 20px 30px rgba(0,0,0,0.15));
}

/* استایل عکس اصلی چت (وقتی اضافه شد) */
.chat-ui-img {
  width: 100%;
  height: auto;
  border-radius: 20px;
}

/* --- پلیس‌هولدر موقت (تا زمانی که عکس ندارید) --- */
.placeholder-chat {
  background: white;
  border-radius: 20px;
  overflow: hidden;
  border: 1px solid #e2e8f0;
  height: 400px;
  display: flex;
  flex-direction: column;
}

.placeholder-header {
  height: 40px;
  background: #f8fafc;
  border-bottom: 1px solid #e2e8f0;
  display: flex;
  align-items: center;
  padding: 0 1rem;
  gap: 6px;
}

.dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
}
.dot.red { background: #ef4444; }
.dot.yellow { background: #f59e0b; }
.dot.green { background: #10b981; }

.placeholder-body {
  flex: 1;
  padding: 1.5rem;
  background: #ffffff;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.msg {
  height: 40px;
  border-radius: 12px;
  max-width: 70%;
}
.msg.user {
  background: #f3e8ff;
  align-self: flex-end;
  border-bottom-left-radius: 4px;
}
.msg.bot {
  background: #f1f5f9;
  align-self: flex-start;
  border-bottom-right-radius: 4px;
  width: 80%;
}
.msg.short {
  width: 40%;
}

.placeholder-footer {
  height: 60px;
  background: #f8fafc;
  border-top: 1px solid #e2e8f0;
  padding: 1rem;
}

.input-fake {
  width: 100%;
  height: 100%;
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
}

/* --- واکنش‌گرایی (Responsive) --- */
@media (max-width: 992px) {
  .container {
    grid-template-columns: 1fr;
    gap: 3rem;
  }
  
  .hero-title {
    font-size: 2.5rem;
  }
  
  .hero-visual {
    order: -1; /* در موبایل تصویر بالاتر از متن می‌آید */
  }
  
  .bg-vector {
    top: -5%;
    right: -20%;
    width: 140%;
  }
}
</style>