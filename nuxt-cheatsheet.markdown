# چیت‌شیت جامع Nuxt.js (نسخه‌های 3.18 و 4.0.2)

این سند یک چیت‌شیت جامع برای فریم‌ورک **Nuxt.js** ارائه می‌دهد که شامل توضیحات، مثال‌ها و کاربردهای فانکشن‌ها، composable‌ها، کامپوننت‌ها و قابلیت‌های پیشرفته است. تمرکز بر نسخه‌های 3.18 و 4.0.2 است که ویژگی‌هایی مثل Lazy Hydration، ادغام با Chrome DevTools و معماری جزایر (Islands Architecture) را معرفی کرده‌اند. همچنین، معادل `<NuxtIsland>` در **Next.js** نیز بررسی شده است.

---

## 1. ساختار پروژه Nuxt

Nuxt از یک ساختار پوشه‌ای مشخص برای سازمان‌دهی پروژه استفاده می‌کند:

- **pages/**: تعریف خودکار مسیرها (routes).
- **components/**: کامپوننت‌های Vue قابل استفاده مجدد.
- **composables/**: توابع منطقی قابل استفاده مجدد.
- **layouts/**: قالب‌های صفحه.
- **server/**: برای APIها و منطق سمت سرور.
- **plugins/**: برای افزودن پلاگین‌های Vue یا قابلیت‌های سفارشی.
- **nuxt.config.ts**: فایل تنظیمات اصلی.

**مثال ساختار پروژه**:
```
project/
├── pages/
│   └── index.vue
├── components/
│   └── MyComponent.vue
├── composables/
│   └── useMyComposable.ts
├── layouts/
│   └── default.vue
├── server/
│   └── api/
│       └── hello.ts
├── plugins/
│   └── myPlugin.ts
├── nuxt.config.ts
```

---

## 2. فانکشن‌ها (Lifecycle Hooks و Utility Functions)

### 2.1. asyncData
**توضیح**: برای دریافت داده‌های غیرهمزمان قبل از رندر صفحه (مناسب برای SSR). داده‌ها به کامپوننت منتقل می‌شوند.

**مثال**:
```vue
<!-- pages/index.vue -->
<script>
export default {
  async asyncData({ params }) {
    const response = await fetch(`https://api.example.com/data/${params.id}`);
    const data = await response.json();
    return { data };
  }
}
</script>

<template>
  <div>
    <h1>{{ data.title }}</h1>
  </div>
</template>
```
**توضیح**: داده‌ها از API دریافت شده و در متغیر `data` برای استفاده در قالب در دسترس قرار می‌گیرند.

### 2.2. useFetch
**توضیح**: جایگزین مدرن `asyncData` برای دریافت داده‌ها با پشتیبانی از Lazy Loading، مدیریت خطاها و کش کردن.

**مثال**:
```vue
<!-- pages/index.vue -->
<script setup>
const { data, error, pending } = await useFetch('https://api.example.com/data', {
  key: 'my-data',
  method: 'GET'
});
</script>

<template>
  <div>
    <div v-if="pending">در حال بارگذاری...</div>
    <div v-else-if="error">{{ error.message }}</div>
    <div v-else>{{ data.title }}</div>
  </div>
</template>
```
**توضیح**: `useFetch` داده‌ها را دریافت کرده و متغیرهای `data`، `error` و `pending` وضعیت را مدیریت می‌کنند.

### 2.3. useState
**توضیح**: برای مدیریت حالت جهانی بین صفحات و کامپوننت‌ها بدون نیاز به Vuex.

**مثال**:
```ts
// composables/useCounter.ts
import { useState } from '#app';

export const useCounter = () => {
  const count = useState('counter', () => 0);
  const increment = () => count.value++;
  return { count, increment };
};
```

```vue
<!-- pages/index.vue -->
<script setup>
const { count, increment } = useCounter();
</script>

<template>
  <div>
    <p>شمارنده: {{ count }}</p>
    <button @click="increment">افزایش</button>
  </div>
</template>
```
**توضیح**: `useState` یک متغیر جهانی `count` ایجاد می‌کند که در کل برنامه قابل دسترسی است.

### 2.4. useRoute و useRouter
**توضیح**: برای دسترسی به اطلاعات مسیر (`useRoute`) و مدیریت ناوبری (`useRouter`).

**مثال**:
```vue
<!-- pages/index.vue -->
<script setup>
const route = useRoute();
const router = useRouter();

const goToPost = () => {
  router.push(`/post/${route.params.id}`);
};
</script>

<template>
  <div>
    <p>آیدی مسیر: {{ route.params.id }}</p>
    <button @click="goToPost">رفتن به پست</button>
  </div>
</template>
```
**توضیح**: `useRoute` پارامترهای URL را دریافت کرده و `useRouter` برای تغییر مسیر استفاده می‌شود.

---

## 3. Composable‌ها

### 3.1. useAsyncData
**توضیح**: مشابه `useFetch` اما انعطاف‌پذیرتر برای سناریوهای سفارشی.

**مثال**:
```vue
<!-- pages/index.vue -->
<script setup>
const { data, pending, error } = useAsyncData('unique-key', async () => {
  const response = await fetch('https://api.example.com/data');
  return response.json();
});
</script>

<template>
  <div>
    <div v-if="pending">در حال بارگذاری...</div>
    <div v-else-if="error">{{ error.message }}</div>
    <div v-else>{{ data.title }}</div>
  </div>
</template>
```
**توضیح**: امکان تعریف تابع دریافت داده سفارشی را فراهم می‌کند.

### 3.2. useNuxtApp
**توضیح**: دسترسی به نمونه Nuxt و ابزارهای آن (مثل `$fetch`).

**مثال**:
```vue
<!-- pages/index.vue -->
<script setup>
const nuxtApp = useNuxtApp();
const data = await nuxtApp.$fetch('https://api.example.com/data');
</script>

<template>
  <div>{{ data.title }}</div>
</template>
```
**توضیح**: امکان استفاده از ابزارهای داخلی Nuxt مثل `$fetch` را می‌دهد.

### 3.3. useHead
**توضیح**: مدیریت متادیتا (عنوان صفحه، تگ‌های meta) برای SEO.

**مثال**:
```vue
<!-- pages/index.vue -->
<script setup>
useHead({
  title: 'صفحه اصلی',
  meta: [
    { name: 'description', content: 'این صفحه اصلی سایت است' }
  ]
});
</script>

<template>
  <div>خوش آمدید!</div>
</template>
```
**توضیح**: متادیتا را برای SEO و رندر سمت سرور تنظیم می‌کند.

---

## 4. کامپوننت‌های اصلی Nuxt

### 4.1. NuxtPage
**توضیح**: برای رندر صفحات تعریف‌شده در پوشه `pages/`.

**مثال**:
```vue
<!-- app.vue -->
<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
```
**توضیح**: محتوای صفحه فعلی را در قالب پیش‌فرض رندر می‌کند.

### 4.2. NuxtLayout
**توضیح**: برای استفاده از قالب‌های تعریف‌شده در پوشه `layouts/`.

**مثال**:
```vue
<!-- layouts/default.vue -->
<template>
  <div>
    <header>هدر سایت</header>
    <slot />
    <footer>فوتر سایت</footer>
  </div>
</template>
```

```vue
<!-- pages/index.vue -->
<script setup>
definePageMeta({
  layout: 'default'
});
</script>

<template>
  <div>محتوای صفحه اصلی</div>
</template>
```
**توضیح**: قالب پیش‌فرض را بارگذاری کرده و محتوای صفحه در `<slot />` قرار می‌گیرد.

### 4.3. NuxtLink
**توضیح**: جایگزین `router-link` برای ناوبری بهینه.

**مثال**:
```vue
<!-- components/MyNav.vue -->
<template>
  <nav>
    <NuxtLink to="/">صفحه اصلی</NuxtLink>
    <NuxtLink to="/about">درباره ما</NuxtLink>
  </nav>
</template>
```
**توضیح**: ناوبری سمت کلاینت را بدون بارگذاری کامل صفحه انجام می‌دهد.

### 4.4. ClientOnly
**توضیح**: برای رندر محتوا فقط در سمت کلاینت.

**مثال**:
```vue
<!-- pages/index.vue -->
<template>
  <ClientOnly>
    <div>این محتوا فقط در مرورگر رندر می‌شود</div>
  </ClientOnly>
</template>
```
**توضیح**: برای کامپوننت‌های وابسته به `window` مناسب است.

### 4.5. DevOnly
**توضیح**: برای رندر محتوا فقط در محیط توسعه.

**مثال**:
```vue
<!-- pages/index.vue -->
<template>
  <div>
    <h1>صفحه اصلی</h1>
    <DevOnly>
      <p>این پیام فقط در محیط توسعه نمایش داده می‌شود!</p>
    </DevOnly>
  </div>
</template>
```
**توضیح**: محتوا در محیط تولید حذف می‌شود.

### 4.6. NuxtClientFallback
**توضیح**: مدیریت خطاهای SSR با ارائه محتوای جایگزین در سمت کلاینت.

**مثال**:
```vue
<!-- pages/index.vue -->
<template>
  <NuxtClientFallback>
    <MyComponent />
    <template #fallback>
      <p>خطایی در رندر سمت سرور رخ داد.</p>
    </template>
  </NuxtClientFallback>
</template>
```

**تنظیمات**:
```ts
// nuxt.config.ts
export default defineNuxtConfig({
  experimental: {
    clientFallback: true
  }
});
```
**توضیح**: در صورت خطا در SSR، محتوای اسلات `#fallback` در کلاینت رندر می‌شود.

### 4.7. NuxtPicture
**توضیح**: برای بهینه‌سازی تصاویر با پشتیبانی از فرمت‌های مدرن (مثل WebP). نیاز به `@nuxt/image`.

**مثال**:
```vue
<!-- pages/index.vue -->
<template>
  <div>
    <NuxtPicture
      src="/images/sample.jpg"
      format="webp"
      width="300"
      height="200"
      :alt="'تصویر نمونه'"
      loading="lazy"
    />
  </div>
</template>
```

**تنظیمات**:
```ts
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@nuxt/image']
});
```
**توضیح**: تصویر را با فرمت WebP و بارگذاری تنبل رندر می‌کند.

### 4.8. NuxtTime
**توضیح**: نمایش زمان به صورت سازگار بین سرور و کلاینت.

**مثال**:
```vue
<!-- pages/index.vue -->
<template>
  <div>
    <NuxtTime
      :datetime="new Date()"
      format="YYYY-MM-DD HH:mm:ss"
    />
  </div>
</template>
```
**توضیح**: از ناسازگاری‌های هیدراسیون جلوگیری می‌کند.

### 4.9. Teleport
**توضیح**: انتقال محتوا به بخش دیگری از DOM (مثل مودال‌ها).

**مثال**:
```vue
<!-- components/MyModal.vue -->
<template>
  <div>
    <button @click="showModal = true">نمایش مودال</button>
    <Teleport to="body">
      <div v-if="showModal" class="modal">
        <p>این یک مودال است!</p>
        <button @click="showModal = false">بستن</button>
      </div>
    </Teleport>
  </div>
</template>

<script setup>
const showModal = ref(false);
</script>

<style>
.modal {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: white;
  padding: 20px;
  border: 1px solid black;
}
</style>
```
**توضیح**: محتوای مودال به `<body>` منتقل می‌شود.

### 4.10. NuxtRouteAnnouncer
**توضیح**: بهبود دسترسی‌پذیری با اعلام تغییرات مسیر برای صفحه‌خوان‌ها.

**مثال**:
```vue
<!-- app.vue -->
<template>
  <div>
    <NuxtRouteAnnouncer />
    <NuxtPage />
  </div>
</template>
```
**توضیح**: به طور خودکار تغییرات مسیر را اعلام می‌کند.

### 4.11. NuxtLoadingIndicator
**توضیح**: نمایش نوار پیشرفت بین تغییرات مسیر.

**مثال**:
```vue
<!-- app.vue -->
<template>
  <div>
    <NuxtLoadingIndicator color="#00DC82" />
    <NuxtPage />
  </div>
</template>
```
**توضیح**: نوار پیشرفت با رنگ سبز در هنگام تغییر مسیر نمایش داده می‌شود.

### 4.12. NuxtErrorBoundary
**توضیح**: مدیریت خطاهای سمت کلاینت.

**مثال**:
```vue
<!-- pages/index.vue -->
<template>
  <div>
    <NuxtErrorBoundary>
      <MyComponent />
      <template #error="{ error, clearError }">
        <p>خطا: {{ error.message }}</p>
        <button @click="clearError">پاک کردن خطا</button>
      </template>
    </NuxtErrorBoundary>
  </div>
</template>

<script setup>
const MyComponent = defineComponent({
  setup() {
    throw new Error('خطای آزمایشی');
  }
});
</script>
```
**توضیح**: خطاها را مدیریت کرده و محتوای جایگزین نمایش می‌دهد.

### 4.13. NuxtWelcome
**توضیح**: صفحه خوش‌آمدگویی در پروژه‌های جدید.

**مثال**:
```vue
<!-- app.vue -->
<template>
  <div>
    <NuxtWelcome />
  </div>
</template>
```
**توضیح**: در پروژه‌های جدید به طور پیش‌فرض نمایش داده می‌شود.

### 4.14. NuxtIsland
**توضیح**: رندر کامپوننت‌های غیرتعاملی بدون جاوااسکریپت سمت کلاینت.

**مثال**:
```vue
<!-- pages/index.vue -->
<template>
  <div>
    <NuxtIsland name="BlogPost" :postId="123" />
    <CommentsSection />
  </div>
</template>
```

```vue
<!-- components/BlogPost.island.vue -->
<template>
  <div>
    <h1>{{ post.title }}</h1>
    <p>{{ post.content }}</p>
  </div>
</template>

<script setup>
const props = defineProps(['postId']);
const { data: post } = await useFetch(`/api/post/${props.postId}`);
</script>
```

```vue
<!-- components/CommentsSection.vue -->
<template>
  <div>
    <h2>نظرات</h2>
    <input v-model="newComment" placeholder="نظر خود را بنویسید" />
    <button @click="submitComment">ارسال</button>
  </div>
</template>

<script setup>
const newComment = ref('');
const submitComment = () => {
  // منطق ارسال نظر
};
</script>
```
**توضیح**: بخش غیرتعاملی (پست) بدون جاوااسکریپت رندر شده و بخش نظرات تعاملی است.

**مزایای NuxtIsland**:
- کاهش جاوااسکریپت سمت کلاینت.
- بهبود عملکرد در دستگاه‌های کم‌قدرت.
- سازگاری با SEO.
- حذف مشکلات هیدراسیون.

**محدودیت‌ها**:
- محدود به محتوای غیرتعاملی.
- نیاز به تعریف با پسوند `.island.vue`.

### 4.15. NuxtImg
**توضیح**: بهینه‌سازی تصاویر با پشتیبانی از فرمت‌های مدرن. نیاز به `@nuxt/image`.

**مثال**:
```vue
<!-- pages/index.vue -->
<template>
  <div>
    <NuxtImg
      src="/images/sample.jpg"
      format="webp"
      width="300"
      height="200"
      alt="تصویر نمونه"
      loading="lazy"
    />
  </div>
</template>
```
**توضیح**: تصویر را با فرمت WebP و بارگذاری تنبل رندر می‌کند.

---

## 5. ویژگی‌های پیشرفته

### 5.1. Lazy Hydration
**توضیح**: بهینه‌سازی رندر با تاخیر در هیدراسیون.

**مثال**:
```vue
<!-- pages/index.vue -->
<script setup>
definePageMeta({
  lazy: true
});
</script>
```

### 5.2. Route Announcer
**توضیح**: به طور پیش‌فرض در Nuxt 3.18 فعال است و مسیرها را برای دسترسی‌پذیری اعلام می‌کند.

### 5.3. ادغام با Chrome DevTools
**توضیح**: بهبود دیباگ در Nuxt 3.18.

---

## 6. معادل NuxtIsland در Next.js

**توضیح**: معادل `<NuxtIsland>` در Next.js، **React Server Components** در App Router است که محتوای غیرتعاملی را در سمت سرور رندر می‌کند.

**مثال**:
```jsx
// app/blog/[id]/page.js (Server Component)
import CommentsSection from './CommentsSection';

export default async function BlogPost({ params }) {
  const post = await fetch(`https://api.example.com/post/${params.id}`).then(res => res.json());

  return (
    <div>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
      <CommentsSection />
    </div>
  );
}
```

```jsx
// app/blog/[id]/CommentsSection.js (Client Component)
'use client';

import { useState } from 'react';

export default function CommentsSection() {
  const [newComment, setNewComment] = useState('');

  const submitComment = () => {
    console.log('نظر:', newComment);
  };

  return (
    <div>
      <h2>نظرات</h2>
      <input
        value={newComment}
        onChange={(e) => setNewComment(e.target.value)}
        placeholder="نظر خود را بنویسید"
      />
      <button onClick={submitComment}>ارسال</button>
    </div>
  );
}
```

**مزایای Server Components**:
- انعطاف‌پذیری بیشتر بدون نیاز به تعریف خاص.
- پشتیبانی از Streaming.
- یکپارچگی با React.

**محدودیت‌ها**:
- نیاز به App Router.
- وابستگی به اکوسیستم React.

---

## 7. نکات و بهترین روش‌ها
- **مدیریت API**: درخواست‌ها را در `server/api/` یا با `useFetch` متمرکز کنید.
- **پلاگین‌ها**: در `plugins/` تعریف و در `nuxt.config.ts` ثبت شوند.
- **SEO**: از `useHead` برای متادیتا استفاده کنید.
- **پیش‌نیازها**: دانش Vue.js و JavaScript مدرن ضروری است.

---

## 8. منابع
- مستندات رسمی: [nuxt.com](https://nuxt.com)
- دوره‌های آموزشی: وب‌سایت‌هایی مثل webprog.io و topdemy.ir
- جامعه X: برای اطلاعات به‌روز درباره Nuxt

---

## 9. محدودیت‌ها
- برخی کامپوننت‌ها (مثل Google Maps) نیاز به پلاگین دارند.
- مدیریت حالت در پروژه‌های بزرگ نیاز به برنامه‌ریزی دارد.