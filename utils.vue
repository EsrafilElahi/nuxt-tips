2. abortNavigation
توضیح: متوقف کردن نویگیشن در route middleware.
defineNuxtRouteMiddleware((to) => {
  if (!isAuthenticated()) {
    return abortNavigation('دسترسی ممنوع!');
  }
});

3. addRouteMiddleware
توضیح: افزودن route middleware به صورت داینامیک.
addRouteMiddleware('auth', (to) => {
  if (!isLoggedIn()) return navigateTo('/login');
}, { global: true });

middleware/example.ts
export default defineNuxtRouteMiddleware(to => {
  // skip middleware on server
  if (import.meta.server) return
  // skip middleware on client side entirely
  if (import.meta.client) return
  // or only skip middleware on initial client load
  const nuxtApp = useNuxtApp()
  if (import.meta.client && nuxtApp.isHydrating && nuxtApp.payload.serverRendered) return
})

export default defineNuxtPlugin(() => {
  addRouteMiddleware('global-test', () => {
    console.log('this global middleware was added in a plugin and will be run on every route change')
  }, { global: true })

  addRouteMiddleware('named-test', () => {
    console.log('this named middleware was added in a plugin and would override any existing middleware of the same name')
  })
})


4. callOnce
توضیح: اجرای یک تابع فقط یک بار در طول lifetime اپلیکیشن.
const initData = callOnce(() => {
  return fetchInitialData(); // فقط یک بار فراخوانی می‌شود
});

5. clearError
توضیح: پاک کردن خطای فعلی.
<template>
  <button @click="clearError">پاک کردن خطا</button>
</template>
<script setup>
  const { clearError } = useError();
</script>

6. clearNuxtData
توضیح: پاک کردن داده‌های کش‌شده Nuxt.
clearNuxtData('posts'); // پاک کردن داده‌های کش‌شده با کلید 'posts'

7. clearNuxtState
توضیح: پاک کردن state در useState.
const counter = useState('counter');
clearNuxtState('counter'); // پاک کردن state

8. createError
توضیح: ایجاد یک خطای سفارشی.
throw createError({
  statusCode: 404,
  message: 'صفحه مورد نظر یافت نشد!'
});

11. defineNuxtPlugin
توضیح: تعریف یک پلاگین Nuxt.
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.provide('hello', (name) => `سلام ${name}!`);
});

12. defineNuxtRouteMiddleware
توضیح: تعریف route middleware.
export default defineNuxtRouteMiddleware((to) => {
  if (!isAdmin()) return navigateTo('/login');
});

13. definePageMeta
توضیح: تعریف متادیتا برای صفحات.
definePageMeta({
  layout: 'admin',
  middleware: ['auth']
});

14. defineRouteRules
توضیح: تعیین قوانین روت به صورت استاتیک (برای SSR/SSG).
export default defineNuxtConfig({
  routeRules: {
    '/admin/**': { ssr: false }
  }
});

15. navigateTo
توضیح: هدایت به یک مسیر دیگر.
navigateTo('/dashboard', { redirectCode: 301 });

16. onBeforeRouteLeave
توضیح: اجرای کد قبل از ترک صفحه.
onBeforeRouteLeave((to, from) => {
  if (hasUnsavedChanges) {
    return confirm('تغییرات ذخیره نشده‌اند. می‌خواهید صفحه را ترک کنید؟');
  }
});

17. onBeforeRouteUpdate
توضیح: اجرای کد هنگام آپدیت روت (مثلاً تغییر پارامترها).
onBeforeRouteUpdate((to, from) => {
  if (to.params.id !== from.params.id) {
    refreshData();
  }
});

18. onNuxtReady
توضیح: اجرای کد پس از آماده‌شدن Nuxt.
onNuxtReady(() => {
  console.log('Nuxt آماده است!');
});

19. prefetchComponents
توضیح: پیش‌بارگذاری کامپوننت‌های یک مسیر.
await prefetchComponents('/dashboard');

20. preloadComponents
توضیح: مشابه prefetchComponents اما با اولویت بالاتر.
preloadComponents(['/dashboard', '/profile']);

21. preloadRouteComponents
توضیح: پیش‌بارگذاری کامپوننت‌های یک روت.
await preloadRouteComponents('/posts/1');

22. prerenderRoutes
توضیح: تولید صفحات استاتیک در زمان build. (SSG)
export default defineNuxtConfig({
  nitro: {
    prerender: {
      routes: ['/about', '/contact']
    }
  }
});

23. refreshCookie
توضیح: رفرش کوکی‌های درخواست.
refreshCookie(); // در `server/api` یا middleware سرور

24. refreshNuxtData
توضیح: رفرش داده‌های کش‌شده توسط useFetch یا useAsyncData.
const { refresh } = await useFetch('/api/data');
refresh(); // رفرش داده‌ها

25. reloadNuxtApp
توضیح: ریلود کامل اپلیکیشن Nuxt.
reloadNuxtApp({ persistState: true }); // ریلود با حفظ state

26. setPageLayout
توضیح: تغییر لایه‌بندی صفحه به صورت داینامیک.
setPageLayout('admin'); // تغییر به لایه‌بندی `admin.vue`

27. setResponseStatus
توضیح: تنظیم وضعیت HTTP پاسخ در سرور.
export default defineEventHandler((event) => {
  setResponseStatus(event, 404, 'صفحه پیدا نشد!');
});

28. showError
توضیح: نمایش صفحه خطا.
showError({ statusCode: 500, message: 'خطای سرور!' });

29. updateAppConfig
توضیح: آپدیت تنظیمات اپلیکیشن به صورت داینامیک.
updateAppConfig({ theme: 'dark' });




You can directly override the default layout for all pages using the name property of <NuxtLayout>:
<script setup lang="ts">
// You might choose this based on an API call or logged-in status
const layout = "custom";
</script>

<template>
  <NuxtLayout :name="layout">
    <NuxtPage />
  </NuxtLayout>
</template>


You can also use the setPageLayout helper to change the layout dynamically:
<script setup lang="ts">
function enableCustomLayout () {
  setPageLayout('custom')
}
definePageMeta({
  layout: false,
});
</script>

<template>
  <div>
    <button @click="enableCustomLayout">Update layout</button>
  </div>
</template>



