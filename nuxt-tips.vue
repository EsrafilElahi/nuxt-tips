useFetch ---> block navigation
useFetch {lazy:true} ---> not block navigation but handle pending ui inside of [id].vue page
useLazyFetch === useFetch {lazy:true}

<!-- ====================== -->
useAsyncData ---> block navigation
useAsyncData {lazy:true} ---> not block navigation but handle pending ui inside of [id].vue page
useLazyAsyncData === useAsyncData {lazy:true}

<!-- ====================== -->
 <!-- watch : specific reactive state changes -->
const route = useRoute()
const userId = computed(() => `user-${route.params.id}`)

// When the route changes and userId updates, the data will be automatically refetched
const { data: user } = useAsyncData(
  userId,
  () => fetchUserById(route.params.id)
  )
  
<!-- ====================== -->
<!-- watch : specific reactive state changes -->
  const email = ref(1)
  const name = ref('name')
  const family = ref('family')

  const { data: posts } = await useAsyncData(
    'posts',
    () => $fetch('https://fakeApi.com/posts', {
      params: {
        email: email.value
      }
  }), {
    watch: [email] // just email
  }
  )
  
<!-- ====================== -->
const { data, status, error, refresh } = await useFetch('/api/modules', {
  query: {
    param1: 'value1',
    param2: 'value2'
  }
});

<!-- ====================== -->
const { data } = await useFetch('/api/products', {
  transform: (products) => {
    // Example: Transform product prices to be in a specific currency format
    return products.map(product => ({
      ...product,
      price: `$${product.price.toFixed(2)}`
    }));
  }
});


<!-- ====================== -->
<div class="group hover:bg-gray-100 p-4 rounded-md">
  <h3 class="group-hover:text-blue-600 text-lg font-semibold">Card Title</h3>
  <p class="group-hover:text-gray-700 text-gray-500">Some descriptive text for the card.</p>
  <button class="group-hover:bg-blue-500 group-hover:text-white mt-2 px-4 py-2 rounded-md bg-gray-200 text-gray-800">
    Click Me
  </button>
</div>

<!-- ====================== -->
<div class="flex items-center space-x-2">
  <input type="checkbox" id="myCheckbox" class="peer hidden">
  <label for="myCheckbox" class="peer-checked:signal peer-checked:bg-blue-500 peer-checked:text-white px-3 py-1 rounded-md cursor-pointer bg-gray-200 text-gray-800">
    Enable Feature
  </label>
  <span class="peer-checked:block hidden text-sm text-green-600">Feature Enabled!</span>

  <div>
    <button class="signal:bg-green-700">click me</button>
  </div>
</div>

<!-- ====================== -->
npx nuxt dev --tunnel

<!-- ====================== -->
use default value in props
destruct values in v-for

<!-- ====================== -->
use these :
ClientOnly
DevOnly
NuxtClientFallback
NuxtPicture
NuxtImg
NuxtIsland
NuxtErrorBoundary
NuxtLoadingIndicator
NuxtRouteAnnouncer
Teleport

<!-- ====================== -->
const { data } = await useFetch('/api/posts', { key: 'posts' })

// Access to the cached value of useFetch in posts.vue (parent route)
const { data: posts } = useNuxtData('posts')

const route = useRoute()

const { data } = useLazyFetch(`/api/posts/${route.params.id}`, {
  key: `post-${route.params.id}`,
  default() {
    // Find the individual post from the cache and set it as the default value.
    return posts.value.find(post => post.id === route.params.id)
  }
})

// optimistic updates
const newTodo = ref('')
let previousTodos = []

// Access to the cached value of useAsyncData in todos.vue
const { data: todos } = useNuxtData('todos')

// interceptors:
async function addTodo () {
  return $fetch('/api/addTodo', {
    method: 'post',
    body: {
      todo: newTodo.value
    },
    onRequest () {
      options.headers.set('Authorization', 'token')

      // Store the previously cached value to restore if fetch fails.
      previousTodos = todos.value

      // Optimistically update the todos.
      todos.value = [...todos.value, newTodo.value]
    },
    onResponseError () {
      // Rollback the data if the request failed.
      todos.value = previousTodos
    },
    async onResponse () {
      // Invalidate todos in the background if the request succeeded.
      await refreshNuxtData('todos')
    }
  })
}

<!-- ====================== -->
/* This call is performed before hydration */
const articles = await useFetch('/api/article')

/* This call will only be performed on the client */
const { status, data: comments } = useFetch('/api/comments', {
  lazy: true,
  server: false
})

const { data: mountains } = await useFetch('/api/mountains', {
  transform: (mountains) => {
    return mountains.map(mountain => ({ title: mountain.title, description: mountain.description }))
  }
})

// استفاده با immediate: false
const { data, execute } = useFetch('/api/products', {
  immediate: false // درخواست بلافاصله اجرا نمی‌شود
})

// اجرای دستی درخواست با کلیک دکمه
<button @click="execute()">بارگیری محصولات</button>

// استفاده با useAsyncData
const { data, execute } = useAsyncData('products', () => $fetch('/api/products'), {
  immediate: false
})

const { data, execute } = useFetch('/api/products', {
  immediate: false, // اجرای خودکار غیرفعال
  deep: false // بهینه‌سازی برای داده‌های بزرگ
})

// اجرای دستی با تنظیمات سفارشی
const loadProducts = async () => {
  await execute()
  // پس از بارگیری، تغییرات دستی را track کنید
  watch(data, (newVal) => {
    console.log('داده تغییر کرد', newVal)
  }, { deep: true })
}

<!-- ====================== -->
onBeforeRouteLeave
کاربرد اصلی: اجرای کد قبل از ترک مسیر فعلی (route change)
ویژگی‌ها:

مخصوص تغییر مسیرها (navigation) است

به روتر (router) وابسته است

می‌تواند تغییر مسیر را متوقف کند

مناسب برای اعتبارسنجی فرم‌ها یا ذخیره وضعیت

onBeforeRouteLeave((to, from, next) => {
  if (formIsDirty.value) {
    const confirm = window.confirm('تغییرات ذخیره نشده! مطمئنید؟')
    if (!confirm) return next(false) // لغو تغییر مسیر
  }
  next() // اجازه تغییر مسیر
})


onUnmounted
کاربرد اصلی: اجرای کد هنگام حذف کامپوننت از DOM


ویژگی‌ها:

چرخه حیات عمومی کامپوننت‌ها

مستقل از روتر

برای پاکسازی منابع (interval, event listeners)

هنگام بسته شدن تب/بروزر هم اجرا می‌شود

// پاکسازی منابع
onMounted(() => {
  timer.value = setInterval(() => {
    updateData()
  }, 5000)
})

onUnmounted(() => {
  clearInterval(timer.value)
})