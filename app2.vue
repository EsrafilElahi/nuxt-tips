<!-- =========== app 2 =========== -->
1. فایل app.vue (تنظیمات اصلی)
<script setup>
// 1. useAppConfig - تنظیمات برنامه
const appConfig = useAppConfig()

// 2. useHead - مدیریت تگ‌های head
useHead({
  titleTemplate: '%s - برنامه مدیریت وظایف',
  meta: [
    { name: 'description', content: 'برنامه مدیریت وظایف با Nuxt.js' },
    { name: 'theme-color', content: '#ffffff' }
  ],
  link: [
    { rel: 'icon', type: 'image/x-icon', href: '/favicon.ico' }
  ],
  script: [
    { src: '/analytics.js', defer: true }
  ],
  bodyAttrs: {
    class: 'dark-mode'
  }
})

// 3. useSeoMeta - سئو پیشرفته
useSeoMeta({
  title: 'صفحه اصلی',
  ogTitle: 'برنامه Todo',
  description: 'مدیریت وظایف روزانه',
  ogDescription: 'برنامه مدیریت وظایف با Nuxt.js',
  ogImage: '/og-image.jpg',
  twitterCard: 'summary_large_image'
})

// 4. useServerSeoMeta - سئو سمت سرور
useServerSeoMeta({
  keywords: 'todo, tasks, nuxt'
})

// 5. useNuxtApp - دسترسی به context
const { $hello, $toast } = useNuxtApp()
$hello() // "سلام از پلاگین من!"
$toast.success('برنامه آماده است!')

// 6. useLoadingIndicator - نشانگر بارگذاری
const { start, finish } = useLoadingIndicator()
start()
setTimeout(finish, 1000)
</script>

<template>
  <div>
    <NuxtPage />
  </div>
</template>

2. صفحه اصلی (index.vue)
<script setup>
// 7. useFetch - دریافت داده با تمام گزینه‌ها
const { data: tasks, pending, error, refresh } = useFetch('/api/tasks', {
  // گزینه‌های اصلی
  method: 'GET',
  query: { limit: 10 },
  headers: { 'Authorization': 'Bearer token' },
  baseURL: 'https://api.example.com',
  
  // گزینه‌های پیشرفته
  lazy: false,
  server: true,
  pick: ['id', 'title', 'completed'],
  transform: (data) => data.filter(task => !task.completed),
  deep: true,
  default: () => [],
  immediate: true,
  watch: false,
  
  // رویدادها
  onRequest({ request, options }) {
    console.log('درخواست ارسال شد:', request)
  },
  onRequestError({ error }) {
    console.error('خطا در درخواست:', error)
  },
  onResponse({ response }) {
    console.log('پاسخ دریافت شد:', response._data)
  },
  onResponseError({ error }) {
    console.error('خطا در پاسخ:', error)
  }
})

// 8. useAsyncData - با تمام گزینه‌ها
const { data: stats } = useAsyncData('stats', async () => {
  return await $fetch('/api/stats')
}, {
  lazy: false,
  server: true,
  default: () => ({ total: 0, completed: 0 }),
  transform: (data) => ({
    total: data.total,
    completed: data.completed
  }),
  watch: [tasks]
})

// 9. useLazyFetch و useLazyAsyncData
const { data: user } = useLazyFetch('/api/user')
const { data: settings } = useLazyAsyncData('settings', () => $fetch('/api/settings'))

// 10. useState - مدیریت state
const darkMode = useState('darkMode', () => false)
const toggleDarkMode = () => darkMode.value = !darkMode.value

// 11. useCookie - مدیریت کوکی‌ها
const authToken = useCookie('auth_token', {
  maxAge: 60 * 60 * 24 * 7, // 1 هفته
  secure: true,
  sameSite: 'lax',
  httpOnly: true,
  path: '/',
  domain: 'example.com'
})

// 12. useRoute و useRouter
const route = useRoute()
const router = useRouter()
const goToTask = (id) => router.push(`/task/${id}`)

// 13. useRuntimeConfig - دسترسی به متغیرهای محیطی
// access to env
const config = useRuntimeConfig()
console.log(config.public.apiBase)

// 14. useHydration - کنترل hydration
useHydration('tasks', () => {
  if (process.client) {
    console.log('Hydration completed')
  }
})

// 15. useNuxtData - دسترسی به داده‌های کش شده
const { data: cachedTasks } = useNuxtData('tasks')

// 16. useRequestHeaders - ارسال هدرها
const headers = useRequestHeaders(['cookie', 'user-agent'])

// 17. useRequestEvent - دسترسی به event در سرور
const event = process.server ? useRequestEvent() : null
if (event) {
  console.log('IP کاربر:', event.node.req.socket.remoteAddress)
}

// 18. useRequestURL - دریافت URL درخواست
const url = useRequestURL()
console.log('URL فعلی:', url.href)

// 19. useResponseHeader - تنظیم هدر پاسخ
useResponseHeader('X-Custom-Header', 'Nuxt-App')

// 20. useError - مدیریت خطا
const errorState = useError()
if (error.value) {
  throw createError({
    statusCode: 500,
    message: 'خطا در دریافت وظایف'
  })
}
</script>

<template>
  <div :class="{ 'dark': darkMode }">
    <h1>وظایف من</h1>
    <button @click="toggleDarkMode">تغییر حالت تاریک</button>
    
    <div v-if="pending">در حال بارگذاری...</div>
    <div v-else-if="errorState">خطا: {{ errorState.message }}</div>
    <div v-else>
      <ul>
        <li v-for="task in tasks" :key="task.id" @click="goToTask(task.id)">
          {{ task.title }}
        </li>
      </ul>
    </div>
    
    <button @click="refresh">بارگیری مجدد</button>
  </div>
</template>

3. صفحه جزئیات وظیفه (task/[id].vue)
<script setup>
// 21. useRouteParams - دریافت پارامترهای مسیر
const { id } = useRoute().params

// 22. useFetch با پارامترهای داینامیک
const { data: task } = useFetch(`/api/tasks/${id}`, {
  key: `task-${id}`,
  transform: (data) => ({
    ...data,
    createdAt: new Date(data.createdAt).toLocaleDateString()
  })
})

// 23. usePreviewMode - حالت پیش‌نمایش
const { enabled, enter, exit } = usePreviewMode()
if (route.query.preview) {
  enter('secret-token')
}

// 24. useRouteAnnouncer - اعلام تغییر مسیر
useRouteAnnouncer({
  message: `جزئیات وظیفه ${id}`
});

// nuxt.config.ts
export default defineNuxtConfig({
  routeAnnouncer: {
    // تنظیمات پیشفرض
    skipTo: 'Skip to content',
    routeChange: 'Route changed to'
  }
})

// 25. useHeadSafe - مدیریت ایمن head
useHeadSafe({
  title: task.value?.title || 'وظیفه',
  meta: [
    { name: 'description', content: task.value?.description || 'جزئیات وظیفه' }
  ]
})
</script>

<template>
  <div>
    <h1>{{ task?.title }}</h1>
    <p>{{ task?.description }}</p>
    <p>تاریخ ایجاد: {{ task?.createdAt }}</p>
    
    <div v-if="enabled">
      <p>حالت پیش‌نمایش فعال است</p>
      <button @click="exit">خروج از پیش‌نمایش</button>
    </div>
  </div>
</template>

4. صفحه خطا (error.vue)
<script setup>
// 26. useError - نمایش خطا
const error = useError()

// 27. clearError - پاک کردن خطا
const handleRetry = () => clearError({ redirect: '/' })
</script>

<template>
  <div>
    <h1>خطا: {{ error.statusCode }}</h1>
    <p>{{ error.message }}</p>
    <button @click="handleRetry">تلاش مجدد</button>
  </div>
</template>

5. کامپوننت TodoForm.vue
<script setup>
// 28. useRequestFetch - fetch با context درخواست
const fetch = useRequestFetch()

// 29. useRuntimeHook - اجرای کد در runtime
useRuntimeHook('app:mounted', () => {
  console.log('کامپوننت mount شد')
})

const newTask = ref('')
const addTask = async () => {
  await fetch('/api/tasks', {
    method: 'POST',
    body: { title: newTask.value }
  })
  newTask.value = ''
}
</script>

<template>
  <form @submit.prevent="addTask">
    <input v-model="newTask" placeholder="وظیفه جدید">
    <button type="submit">افزودن</button>
  </form>
</template>