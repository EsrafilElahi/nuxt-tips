1. فایل app.vue (ریشه‌ای)
<template>
  <div>
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </div>
</template>

<script setup>
onNuxtReady(() => {
  console.log('اپلیکیشن آماده است!');
});
</script>

2. صفحه اصلی (index.vue)
استفاده از useFetch, clearNuxtData, refreshNuxtData
<template>
  <div>
    <h1>آخرین پست‌ها</h1>
    <button @click="refresh">رفرش داده‌ها</button>
    <button @click="clearCache">پاک‌کردن کش</button>
    <div v-for="post in posts" :key="post.id">
      {{ post.title }}
    </div>
  </div>
</template>

<script setup>
const { data: posts, refresh } = await useFetch('/api/posts', {
  key: 'posts',
  lazy: true,
  getCachedData(key) {
    return nuxtApp.payload.data[key] || nuxtApp.static.data[key];
  }
});

const clearCache = () => {
  clearNuxtData('posts');
  refresh();
};
</script>

3. پنل مدیریت (/admin/index.vue)
استفاده از definePageMeta, navigateTo, abortNavigation
<template>
  <div>
    <h1>پنل مدیریت</h1>
    <button @click="logout">خروج</button>
  </div>
</template>

<script setup>
definePageMeta({
  middleware: ['auth']
});

const logout = () => {
  useAuthStore().logout();
  navigateTo('/login');
};
</script>

4. Route Middleware (auth.global.ts)
استفاده از defineNuxtRouteMiddleware, abortNavigation
export default defineNuxtRouteMiddleware((to) => {
  const isAuth = useAuthStore().isAuthenticated;
  if (to.path.startsWith('/admin') && !isAuth) {
    return abortNavigation('دسترسی ممنوع!');
  }
});

5. خطای سفارشی (error.vue)
استفاده از createError, clearError
<template>
  <div>
    <h1>{{ error.statusCode }}</h1>
    <p>{{ error.message }}</p>
    <button @click="handleError">بازگشت به خانه</button>
  </div>
</template>

<script setup>
const error = useError();
const handleError = () => {
  clearError({ redirect: '/' });
};
</script>

6. API Endpoint (server/api/posts.get.ts)
استفاده از setResponseStatus, refreshCookie
export default defineEventHandler(async (event) => {
  try {
    const posts = await getPostsFromDB();
    refreshCookie(event); // رفرش کوکی‌ها
    return { posts };
  } catch (e) {
    setResponseStatus(event, 500, 'خطای سرور');
    return { error: 'خطا در دریافت داده‌ها' };
  }
});

7. کامپوننت lazy-loaded (LazyPost.vue)
استفاده از defineLazyHydrationComponent
export default defineLazyHydrationComponent({
  async setup() {
    const { data } = await useFetch('/api/posts');
    return { data };
  }
});
<script setup lang="ts">
const LazyHydrationMyComponent = defineLazyHydrationComponent(
  'visible',
  () => import('./components/MyComponent.vue')
)
</script>

<template>
  <div>
    <!-- 
      Hydration will be triggered when
      the element(s) is 100px away from entering the viewport.
    -->
    <LazyHydrationMyComponent :hydrate-on-visible="{ rootMargin: '100px' }" />
  </div>
</template>

<script setup lang="ts">
const LazyHydrationMyComponent = defineLazyHydrationComponent(
  'idle',
  () => import('./components/MyComponent.vue')
)
</script>

<template>
  <div>
    <!-- Hydration will be triggered when the browser is idle or after 2000ms. -->
    <LazyHydrationMyComponent :hydrate-on-idle="2000" />
  </div>
</template>

<script setup lang="ts">
const LazyHydrationMyComponent = defineLazyHydrationComponent(
  'interaction',
  () => import('./components/MyComponent.vue')
)
</script>

<template>
  <div>
    <!--
      Hydration will be triggered when
      the element(s) is hovered over by the pointer.
    -->
    <LazyHydrationMyComponent hydrate-on-interaction="mouseover" />
  </div>
</template>


<script setup lang="ts">
const LazyHydrationMyComponent = defineLazyHydrationComponent(
  'time', 
  () => import('./components/MyComponent.vue')
)
</script>

<template>
  <div>
    <!-- Hydration is triggered after 1000ms. -->
    <LazyHydrationMyComponent :hydrate-after="1000" />
  </div>
</template>


<script setup lang="ts">
const LazyHydrationMyComponent = defineLazyHydrationComponent(
  'if',
  () => import('./components/MyComponent.vue')
)

const isReady = ref(false)

function myFunction() {
  // Trigger custom hydration strategy...
  isReady.value = true
}
</script>

<template>
  <div>
    <!-- Hydration is triggered when isReady becomes true. -->
    <LazyHydrationMyComponent :hydrate-when="isReady" />
  </div>
</template>


<script setup lang="ts">
const LazyHydrationMyComponent = defineLazyHydrationComponent(
  'never',
  () => import('./components/MyComponent.vue')
)
</script>

<template>
  <div>
    <!-- This component will never be hydrated by Vue. -->
    <LazyHydrationMyComponent />
  </div>
</template>


<script setup lang="ts">
const LazyHydrationMyComponent = defineLazyHydrationComponent(
  'visible',
  () => import('./components/MyComponent.vue')
)

function onHydrate() {
  console.log("Component has been hydrated!")
}
</script>

<template>
  <div>
    <LazyHydrationMyComponent
      :hydrate-on-visible="{ rootMargin: '100px' }"
      @hydrated="onHydrated"
    />
  </div>
</template>


9. بهینه‌سازی با پیش‌بارگذاری (app.config.ts)
استفاده از prefetchComponents, preloadRouteComponents
export default defineNuxtConfig({
  app: {
    head: {
      script: [
        {
          onLoad: () => {
            if (process.client) {
              prefetchComponents('/dashboard');
              preloadRouteComponents('/profile');
            }
          }
        }
      ]
    }
  }
});



10. آپدیت داینامیک تنظیمات (updateConfig.ts)
استفاده از updateAppConfig
const toggleDarkMode = () => {
  updateAppConfig({ theme: isDark.value ? 'light' : 'dark' });
};

Utility	                کاربرد                       	مثال

useFetch	       دریافت داده با کش‌کردن         	دریافت پست‌های وبلاگ
abortNavigation	  توقف نویگیشن     	جلوگیری از دسترسی غیرمجاز
defineNuxtPlugin	hello تعریف پلاگین‌های سفارشی	            تزریق تابع 
createError	          خطاهای سفارشی               	صفحه ۴۰۴
prefetchComponents	بهینه‌سازی لودینگ    	  پیش‌بارگذاری پنل مدیریت
refreshNuxtData	  رفرش داده‌های کش‌ شده 	      بروزرسانی لیست پست‌ها
setPageLayout	  تغییر layout داینامیک       	 light/dark سوئیچ بین حالت  
navigateTo	    هدایت برنامه‌ای	          پس از لاگاوت به صفحه اصلی
