<template>
  <header class="site-header">
    <!-- ستون راست: لوگو -->
    <div class="header-right">
      <NuxtLink to="/" class="logo">
        <img src="~/assets/images/logo-braind.png" alt="">
      </NuxtLink>
    </div>

    <!-- ستون وسط: منو -->
    <nav class="header-center">
      <ul class="menu">
        <li>
          <NuxtLink to="/features" class="menu-link">
            امکانات
            <!-- آیکون فلش پایین -->
            <svg class="dropdown-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M6 9L12 15L18 9" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </NuxtLink>
        </li>
        <li><NuxtLink to="/users" class="menu-link">کاربران</NuxtLink></li>
        <li><NuxtLink to="/faq" class="menu-link">سوالات متداول</NuxtLink></li>
        <li><NuxtLink to="/about" class="menu-link">درباره ما</NuxtLink></li>
      </ul>
    </nav>

    <!-- ستون چپ: دکمه‌های ورود و ثبت‌نام -->
    <div class="header-left">
      <NuxtLink to="/login" class="login-link">
        <svg class="user-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M20 21V19C20 17.9391 19.5786 16.9217 18.8284 16.1716C18.0783 15.4214 17.0609 15 16 15H8C6.93913 15 5.92172 15.4214 5.17157 16.1716C4.42143 16.9217 4 17.9391 4 19V21" stroke-linecap="round" stroke-linejoin="round"/>
          <circle cx="12" cy="7" r="4" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
        ورود
      </NuxtLink>
      <NuxtLink to="/register" class="register-btn">
        <svg class="arrow-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M15 18L9 12L15 6" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
        شروع رایگان
      </NuxtLink>
    </div>
  </header>
</template>

<style scoped>
.site-header {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  padding: 1.5rem 5%;
  background-color: transparent; /* یا #fff بسته به پس‌زمینه کل صفحه */
}

/* --- بخش راست: لوگو --- */
.header-right {
  display: flex;
  justify-content: flex-start;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  text-decoration: none;
  color: #1a1a2e; /* سرمه‌ای تیره */
}

/* --- بخش وسط: منو --- */
.header-center {
  display: flex;
  justify-content: center;
}

.menu {
  display: flex;
  gap: 2rem;
  list-style: none;
  margin: 0;
  padding: 0;
}

.menu-link {
  display: flex;
  align-items: center;
  gap: 0.25rem;
  text-decoration: none;
  color: #4a4a68;
  font-size: 1rem;
  font-weight: 500;
  transition: color 0.2s ease;
}

.menu-link:hover {
  color: #5b21b6; /* بنفش */
}

.dropdown-icon {
  width: 16px;
  height: 16px;
}

/* --- بخش چپ: دکمه‌ها --- */
.header-left {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 1.5rem;
}

.login-link {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  text-decoration: none;
  color: #4a4a68;
  font-weight: 600;
  transition: color 0.2s ease;
}

.login-link:hover {
  color: #5b21b6;
}

.user-icon {
  width: 20px;
  height: 20px;
}

.register-btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.6rem 1.5rem;
  background-color: #5b21b6; /* رنگ بنفش اصلی */
  color: #fff;
  text-decoration: none;
  border-radius: 50px; /* کاملاً گرد */
  font-weight: 600;
  transition: background-color 0.3s ease, transform 0.2s ease;
  box-shadow: 0 4px 12px rgba(91, 33, 182, 0.3);
}

.register-btn:hover {
  background-color: #4c1d95;
  transform: translateY(-2px);
}

.arrow-icon {
  width: 18px;
  height: 18px;
}

/* --- واکنش‌گرا برای موبایل --- */
@media (max-width: 992px) {
  .site-header {
    grid-template-columns: 1fr auto;
  }
  .header-center {
    display: none; /* منو در موبایل مخفی می‌شود (نیاز به منوی همبرگری دارد) */
  }
}
</style>