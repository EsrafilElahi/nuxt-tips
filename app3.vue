1. فایل app.vue (تنظیمات اصلی)
<script setup>
// 1. useAppConfig - تنظیمات برنامه
const appConfig = useAppConfig()

// 2. useHead - مدیریت تگ‌های head
useHead({
  titleTemplate: '%s - وبلاگ من',
  meta: [
    { name: 'description', content: 'وبلاگ شخصی با Nuxt.js' }
  ],
  bodyAttrs: {
    class: 'min-h-screen bg-gray-50'
  }
})

// 3. useSeoMeta - سئو پیشرفته
useSeoMeta({
  ogTitle: 'وبلاگ من',
  ogDescription: 'مقالات و مطالب آموزشی'
})

// 4. useNuxtApp - دسترسی به context
const { $hello } = useNuxtApp()
$hello() // "سلام از پلاگین من!"

// 5. useLoadingIndicator - نشانگر بارگذاری
const { start, finish } = useLoadingIndicator()
start()
setTimeout(finish, 1000)
</script>

<template>
  <NuxtLayout>
    <NuxtLoadingIndicator color="#00dc82" />
    <NuxtErrorBoundary>
      <NuxtPage />
      <template #error="{ error }">
        <CustomError :error="error" />
      </template>
</NuxtErrorBoundary>
<NuxtRouteAnnouncer />
</NuxtLayout>
</template>


2. کامپوننت AppHeader.vue
<script setup>
// 6. useRouter و useRoute
const router = useRouter()
const route = useRoute()

// 7. useState - مدیریت حالت تاریک/روشن
const darkMode = useState('darkMode', () => false)
const toggleDarkMode = () => darkMode.value = !darkMode.value
</script>

<template>
  <header class="bg-white dark:bg-gray-800 shadow">
    <div class="container mx-auto px-4 py-3 flex justify-between items-center">
      <NuxtLink to="/" class="text-xl font-bold">
        وبلاگ من
      </NuxtLink>
      
      <nav class="flex items-center space-x-4">
        <NuxtLink 
          v-for="link in [{to: '/', text: 'خانه'}, {to: '/posts', text: 'مقالات'}]"
          :key="link.to"
          :to="link.to"
          :class="{ 'text-blue-500': route.path === link.to }"
          class="hover:text-blue-400 transition"
        >
          {{ link.text }}
        </NuxtLink>
        
        <button @click="toggleDarkMode">
          <ClientOnly>
            {{ darkMode ? 'روشن' : 'تاریک' }}
          </ClientOnly>
        </button>
      </nav>
    </div>
  </header>
</template>

3. صفحه اصلی (pages/index.vue)
<script setup>
// 8. useFetch با تمام گزینه‌های کش
const { 
  data: featuredPosts,
  pending,
  error,
  refresh,
  clear
} = useFetch('/api/posts/featured', {
  key: 'featured-posts',
  lazy: true,
  server: false,
  default: () => [],
  transform: (data) => data.slice(0, 3),
  getCachedData: (key) => {
    console.log('دریافت داده‌های کش شده برای:', key)
    return null // برای غیرفعال کردن کش داخلی
  },
  onResponse({ response }) {
    console.log('پاسخ دریافت شد:', response._data)
  }
})

// 9. useAsyncData با مدیریت کش
const { 
  data: latestPosts,
  execute,
  clear: clearLatest
} = useAsyncData('latest-posts', async () => {
  return await $fetch('/api/posts/latest', {
    headers: { 'Cache-Control': 'max-age=60' }
  })
}, {
  lazy: true,
  server: true,
  deep: false
})

// 10. useNuxtData - دسترسی به داده‌های کش شده
const { data: cachedPosts } = useNuxtData('latest-posts')

// 11. invalidate cache - باطل کردن کش
const invalidateCache = async () => {
  await clear() // پاک کردن کش featured
  await clearLatest() // پاک کردن کش latest

  // هر دو یکسان هستند  و فقط برای یک instance هست
  await refresh();
  await execute();

  // global (all instance can refetch with key)
  await refreshNuxtData(['latest-posts', 'featured-posts']) // بارگیری مجدد
}

// 12. useHydration - کنترل hydration
useHydration('posts-data', () => {
  if (process.client) {
    console.log('Hydration completed for posts')
  }
})
</script>

<template>
  <div>
    <AppHeader />
    
    <main class="container mx-auto px-4 py-8">
      <h1 class="text-3xl font-bold mb-8">آخرین مطالب</h1>
      
      <ClientOnly>
        <div v-if="pending" class="text-center py-8">
          در حال بارگذاری...
        </div>
        
        <div v-else-if="error" class="bg-red-100 p-4 rounded">
          خطا: {{ error.message }}
        </div>
        
        <div v-else>
          <section class="mb-12">
            <h2 class="text-2xl font-semibold mb-4">مطالب ویژه</h2>
            <div class="grid md:grid-cols-3 gap-6">
              <article 
                v-for="post in featuredPosts" 
                :key="post.id"
                class="bg-white rounded-lg shadow overflow-hidden"
              >
                <NuxtLink :to="`/posts/${post.id}`">
                  <NuxtImg 
                    :src="post.image" 
                    :alt="post.title"
                    width="400"
                    height="225"
                    class="w-full h-56 object-cover"
                    loading="lazy"
                  />
                  <div class="p-4">
                    <h3 class="text-xl font-bold mb-2">{{ post.title }}</h3>
                    <p class="text-gray-600">{{ post.excerpt }}</p>
                  </div>
                </NuxtLink>
              </article>
            </div>
          </section>
          
          <section>
            <h2 class="text-2xl font-semibold mb-4">آخرین نوشته‌ها</h2>
            <ul class="space-y-4">
              <li 
                v-for="post in latestPosts" 
                :key="post.id"
                class="bg-white p-4 rounded shadow"
              >
                <NuxtLink :to="`/posts/${post.id}`" class="hover:text-blue-500">
                  {{ post.title }}
                </NuxtLink>
              </li>
            </ul>
          </section>
        </div>
      </ClientOnly>
      
      <div class="mt-8 flex justify-center space-x-4">
        <button 
          @click="refresh"
          class="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600"
        >
          بارگیری مجدد
        </button>
        
        <button 
          @click="invalidateCache"
          class="bg-red-500 text-white px-4 py-2 rounded hover:bg-red-600"
        >
          باطل کردن کش
        </button>
      </div>
    </main>
    
    <AppFooter />
  </div>
</template>

4. صفحه مدیریت کش (pages/admin/cache.vue)
<script setup>
// 13. useNuxtApp - دسترسی به helperها
const { $nuxt } = useNuxtApp()

// 14. useAsyncData با کنترل کامل کش
const { 
  data: cacheStats,
  execute: fetchCacheStats,
  clear: clearCacheStats
} = useAsyncData('cache-stats', async () => {
  const keys = Object.keys($nuxt.payload.data)
  return {
    count: keys.length,
    keys,
    size: JSON.stringify($nuxt.payload.data).length
  }
}, {
  server: false
})

// 15. clearNuxtData - پاک کردن تمام کش‌ها
const clearAllCache = async () => {
  await clearNuxtData()
  await fetchCacheStats()
}

// 16. refreshNuxtData - بارگیری مجدد داده‌ها
const refreshAllData = async () => {
  await refreshNuxtData()
  await fetchCacheStats()
}
</script>

<template>
  <div class="min-h-screen bg-gray-100">
    <AppHeader />
    
    <main class="container mx-auto px-4 py-8">
      <h1 class="text-3xl font-bold mb-8">مدیریت کش</h1>
      
      <DevOnly>
        <div class="bg-white rounded-lg shadow p-6 mb-8">
          <h2 class="text-xl font-semibold mb-4">آمار کش</h2>
          <div v-if="cacheStats" class="space-y-2">
            <p>تعداد آیتم‌های کش شده: {{ cacheStats.count }}</p>
            <p>حجم کش: {{ (cacheStats.size / 1024).toFixed(2) }} KB</p>
            
            <details class="mt-4">
              <summary class="cursor-pointer font-medium">مشاهده کلیدها</summary>
              <ul class="mt-2 space-y-1">
                <li v-for="key in cacheStats.keys" :key="key" class="font-mono text-sm">
                  {{ key }}
                </li>
              </ul>
            </details>
          </div>
        </div>
        
        <div class="flex flex-wrap gap-4">
          <button 
            @click="fetchCacheStats"
            class="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600"
          >
            بروزرسانی آمار
          </button>
          
          <button 
            @click="clearCacheStats"
            class="bg-yellow-500 text-white px-4 py-2 rounded hover:bg-yellow-600"
          >
            پاک کردن آمار کش
          </button>
          
          <button 
            @click="clearAllCache"
            class="bg-red-500 text-white px-4 py-2 rounded hover:bg-red-600"
          >
            پاک کردن تمام کش‌ها
          </button>
          
          <button 
            @click="refreshAllData"
            class="bg-green-500 text-white px-4 py-2 rounded hover:bg-green-600"
          >
            بارگیری مجدد تمام داده‌ها
          </button>
        </div>
      </DevOnly>
      
      <ClientOnly fallback-tag="div" fallback="در حال بارگذاری بخش مدیریت...">
        <Teleport to="body">
          <div class="fixed bottom-4 right-4 bg-white p-4 rounded shadow-lg">
            <p class="font-bold">کنترل‌های سریع</p>
            <button 
              @click="clearAllCache"
              class="mt-2 bg-red-500 text-white px-3 py-1 rounded text-sm"
            >
              پاک کردن کش
            </button>
          </div>
        </Teleport>
      </ClientOnly>
    </main>
    
    <AppFooter />
  </div>
</template>

5. صفحه پست (pages/posts/[id].vue)
<script setup>
const route = useRoute()
const { id } = route.params

// 17. useFetch با استراتژی‌های مختلف کش
const { data: post, error } = useFetch(`/api/posts/${id}`, {
  key: `post-${id}`,
  lazy: true,
  server: true,
  default: () => ({ title: '', content: '' }),
  getCachedData: (key) => {
    // استفاده از کش فقط اگر کمتر از 5 دقیقه از ایجاد آن گذشته باشد
    const cached = useState(key).value
    if (cached && Date.now() - cached.timestamp < 300000) {
      return cached.data
    }
    return null
  },
  onResponse({ response }) {
    // ذخیره در کش با timestamp
    useState(`post-${id}`).value = {
      data: response._data,
      timestamp: Date.now()
    }
  }
})

// 18. useHead داینامیک
useHead({
  title: post.value?.title || 'بارگذاری...',
  meta: [
    { 
      name: 'description', 
      content: post.value?.excerpt || 'مقاله وبلاگ' 
    }
  ]
})

// 📌 کاربرد اصلی
// بهینه‌سازی عملکرد: فقط بخش‌های ضروری صفحه را hydration کنید.

// کاهش حجم JavaScript: کاهش bundle size با عدم hydration کل صفحه.

// افزایش سرعت بارگذاری: بهبود معیارهای Core Web Vitals مانند LCP و TTI.
// اون بخش که از این استفاده میکند . هایدریشن میشود و جاوااسکریپت دارد و در نتیحه باندل سایزش کمتر میشه ولی میشه تعاملی شود ولی اینترکتیو هم هست
// 19. useNuxtIsland - برای جزایر تعاملی
// کلا کامپوننت هایی که تعاملی و اینترکتیو هستند باید جزیره شوند نه کامپوننت های استاتیک
const island = process.client ? useNuxtIsland(`comments-${id}`) : null
</script>

<template>
  <div>
    <AppHeader />
    
    <main class="container mx-auto px-4 py-8">
      <NuxtClientFallback fallback-tag="div" fallback="در حال بارگذاری پست...">
        <article v-if="post" class="max-w-3xl mx-auto">
          <header class="mb-8">
            <h1 class="text-3xl font-bold mb-2">{{ post.title }}</h1>
            <NuxtTime 
              :date="post.createdAt" 
              class="text-gray-500"
              month="long"
              day="numeric"
              year="numeric"
            />
          </header>
          
          <div class="prose max-w-none" v-html="post.content"></div>
          
          <ClientOnly>
            <NuxtPicture
              v-if="post.image"
              :src="post.image"
              :alt="post.title"
              width="800"
              height="450"
              class="my-8 rounded-lg shadow"
              sizes="sm:100vw md:800px"
              loading="lazy"
            />
          </ClientOnly>
          
          <DevOnly>
            <div class="mt-8 p-4 bg-yellow-50 rounded-lg">
              <h3 class="font-bold mb-2">اطلاعات دیباگ:</h3>
              <pre class="text-xs">{{ { id, post } }}</pre>
            </div>
          </DevOnly>
          
          <NuxtIsland 
            v-if="island"
            name="Comments"
            :props="{ postId: id }"
            class="mt-12"
          />
        </article>
        
        <div v-else-if="error" class="bg-red-100 p-4 rounded">
          خطا در بارگذاری پست: {{ error.message }}
        </div>
      </NuxtClientFallback>
    </main>
    
    <AppFooter />
  </div>
</template>

6. کامپوننت CustomError.vue
<script setup>
const props = defineProps({
  error: Object
})

// 20. useError - مدیریت خطا
const error = useError()

// 21. clearError - پاک کردن خطا
const handleRetry = () => clearError({ redirect: '/' })
</script>

<template>
  <div class="min-h-screen flex flex-col items-center justify-center p-4">
    <div class="bg-white rounded-lg shadow-lg p-8 max-w-2xl w-full text-center">
      <h1 class="text-4xl font-bold text-red-500 mb-4">خطا!</h1>
      <h2 class="text-2xl font-semibold mb-2">{{ error.statusCode }}</h2>
      <p class="text-lg mb-6">{{ error.message }}</p>
      
      <NuxtLink 
        to="/"
        class="inline-block bg-blue-500 text-white px-6 py-3 rounded-lg hover:bg-blue-600 transition"
      >
        بازگشت به صفحه اصلی
      </NuxtLink>
      
      <button 
        @click="handleRetry"
        class="mt-4 inline-block bg-gray-200 px-6 py-3 rounded-lg hover:bg-gray-300 transition"
      >
        تلاش مجدد
      </button>
    </div>
  </div>
</template>

7. فایل layouts/default.vue
<script setup>
// 22. useRoute - برای تغییر کلاس‌های layout بر اساس مسیر
const route = useRoute()
const isHome = computed(() => route.path === '/')
</script>

<template>
  <div :class="{ 'home-layout': isHome }">
    <slot />
  </div>
</template>

<style>
.home-layout {
  background: linear-gradient(to bottom, #f8fafc, #e2e8f0);
}
</style>

8. فایل layouts/admin.vue
<template>
  <div class="admin-layout bg-gray-100 min-h-screen">
    <nav class="bg-gray-800 text-white p-4">
      <div class="container mx-auto flex justify-between">
        <NuxtLink to="/admin" class="font-bold">پنل مدیریت</NuxtLink>
        <div class="space-x-4">
          <NuxtLink to="/admin/cache">مدیریت کش</NuxtLink>
        </div>
      </div>
    </nav>

    <main class="container mx-auto p-4">
      <slot />
    </main>
  </div>
</template>