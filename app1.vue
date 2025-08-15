
<!-- =========== app 1 =========== -->
1. تنظیمات اولیه (app.vue)

app.vue
<script setup>
// 1. useAppConfig - تنظیمات کلی برنامه
const appConfig = useAppConfig()

// 2. useHead - مدیریت متا تگ‌ها
useHead({
  titleTemplate: '%s - فروشگاه آنلاین',
  meta: [
    { name: 'description', content: 'بهترین فروشگاه اینترنتی' }
  ]
})

// 3. useSeoMeta - بهینه‌سازی سئو
useSeoMeta({
  ogTitle: 'فروشگاه من',
  ogDescription: 'خرید آنلاین با بهترین قیمت‌ها'
})

// 4. useNuxtApp - دسترسی به context
const { $hello } = useNuxtApp()
console.log($hello()) // خروجی: "سلام از پلاگین من!"

// 5. useLoadingIndicator - نشانگر بارگذاری
const { start, finish } = useLoadingIndicator()
start() // شروع بارگذاری
setTimeout(finish, 2000) // پایان بارگذاری پس از ۲ ثانیه
</script>

<template>
  <div>
    <NuxtPage />
  </div>
</template>

2. صفحه اصلی (index.vue)
<script setup>
// 6. useFetch - دریافت داده با SSR
const { data: products, pending, error, refresh } = useFetch('/api/products', {
  lazy: true, // بارگیری تنبل (Lazy Loading)
  server: true, // فعال در SSR
  pick: ['id', 'name', 'price'], // فقط فیلدهای مورد نیاز را بگیر
  transform: (data) => data.slice(0, 10), // فقط 10 محصول اول
  onRequest({ request, options }) {
    console.log('درخواست ارسال شد:', request)
  },
  onResponse({ response }) {
    console.log('پاسخ دریافت شد:', response._data)
  }
})

// 7. useLazyFetch - نسخه lazy از useFetch
const { data: featured } = useLazyFetch('/api/featured')

// 8. useAsyncData - دریافت داده با کنترل بیشتر
const { data: categories } = useAsyncData('categories', async () => {
  return await $fetch('/api/categories', {
    headers: { 'Authorization': 'Bearer ...' }
  })
}, {
  watch: [products], // اگر products تغییر کرد، دوباره fetch شود
  default: () => ([]) // مقدار پیش‌فرض
})

// 9. useLazyAsyncData - نسخه lazy از useAsyncData
const { data: reviews } = useLazyAsyncData('reviews', () => $fetch('/api/reviews'))

// 10. useState - مدیریت state جهانی
const cart = useState('cart', () => [])

// 11. useCookie - مدیریت کوکی‌ها
const token = useCookie('auth-token', {
  maxAge: 3600, // 1 ساعت
  secure: true, // فقط HTTPS
  sameSite: 'strict' // جلوگیری از CSRF
})

// 12. useRoute - دسترسی به پارامترهای مسیر
const route = useRoute()
console.log(route.path) // "/"

// 13. useRouter - تغییر مسیر برنامه‌نویسی
const router = useRouter()
const goToCart = () => router.push('/cart')

// 14. useRuntimeConfig - دسترسی به env variables
const config = useRuntimeConfig()
console.log(config.public.apiBase) // "http://localhost:3000/api"

// 15. useHydration - کنترل hydration
useHydration('cart', () => {
  if (process.client) {
    cart.value = JSON.parse(localStorage.getItem('cart')) || []
  }
})
</script>

<template>
  <div>
    <h1>محصولات</h1>
    <div v-if="pending">در حال بارگذاری...</div>
    <div v-else-if="error">خطا: {{ error.message }}</div>
    <div v-else>
      <div v-for="product in products" :key="product.id">
        {{ product.name }} - {{ product.price }}
      </div>
    </div>
    <button @click="refresh">بارگیری مجدد</button>
    <button @click="goToCart">سبد خرید</button>
  </div>
</template>

3. صفحه سبد خرید (cart.vue)
<script setup>
// 16. useNuxtData - دسترسی به داده‌های کش شده
const { data: cart } = useNuxtData('cart')

// 17. useRequestHeaders - ارسال هدرها به سرور
const headers = useRequestHeaders(['cookie'])

// 18. useRequestFetch - fetch با context درخواست فعلی
// مثلا کوکی ها و هدرها را حفظ میکند و انهارا ارسال میکند
const fetch = useRequestFetch()
const checkout = async () => {
  await fetch('/api/checkout', { method: 'POST', body: cart.value })
}

// 19. useResponseHeader - تنظیم هدر پاسخ
useResponseHeader('Cache-Control', 'no-store')

// 20. useError - مدیریت خطاهای جهانی
const error = useError();

if (cart.value.length === 0) {
  throw createError({
    statusCode: 400,
    message: 'سبد خرید خالی است!'
  })
}
</script>

<template>
  <div>
    <h1>سبد خرید</h1>
    <div v-if="error">{{ error.message }}</div>
    <div v-else>
      <div v-for="item in cart" :key="item.id">
        {{ item.name }} - {{ item.price }}
      </div>
      <button @click="checkout">تسویه حساب</button>
    </div>
  </div>
</template>

4. حالت پیش‌نمایش (preview.vue)
<script setup>
  // 21. usePreviewMode - فعال کردن حالت پیش‌نمایش
  const { enabled, enter, exit } = usePreviewMode()

// 22. useRequestEvent - دسترسی به event در سرور
const event = useRequestEvent()
if (process.server) {
  console.log('IP کاربر:', event.node.req.socket.remoteAddress)
}

// 23. useRequestURL - دریافت URL درخواست
const url = useRequestURL()
console.log(url.pathname) // "/preview"
</script>

<template>
  <div>
    <h1>حالت پیش‌نمایش</h1>
    <button @click="enter('secret-token')">ورود به پیش‌نمایش</button>
    <button @click="exit">خروج</button>
  </div>
</template>

5. مدیریت خطا (error.vue)
<script setup>
  // 24. useError - نمایش خطا
  const error = useError()
  
  // 25. useRouteAnnouncer - اعلام تغییر مسیر برای خوانندگان صفحه
  useRouteAnnouncer({
    message: 'خطا در بارگذاری صفحه'
  })
</script>

<template>
  <div>
    <h1>خطا: {{ error.statusCode }}</h1>
    <p>{{ error.message }}</p>
    <button @click="clearError">بازگشت به صفحه اصلی</button>
  </div>
</template>
