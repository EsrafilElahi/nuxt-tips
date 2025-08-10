<!-- 📌 کاربرد اصلی
نمایش محتوای جایگزین در حین بارگذاری کامپوننت‌های کلاینت-اُنلی.

جلوگیری از خطاهای هیدراسیون (Hydration Mismatch) در SSR.

بهبود تجربه کاربری (UX) با نمایش اسکلتون یا پیام در حال بارگذاری. -->

1. حالت ساده
<NuxtClientFallback fallback="در حال بارگذاری...">
  <ClientOnlyComponent />
</NuxtClientFallback>

2. با اسکلتون (Skeleton Loading)
<NuxtClientFallback>
  <template #fallback>
    <div class="skeleton-loading">Loading...</div>
  </template>
  
  <ClientOnlyComponent />
</NuxtClientFallback>

3. با کامپوننت اختصاصی
<NuxtClientFallback>
  <template #fallback>
    <LoadingSpinner />
  </template>
  
  <ChartComponent />
</NuxtClientFallback>


<template>
  <div>
    <h2>نظرات کاربران</h2>
    <NuxtClientFallback fallback-tag="section" fallback="در حال بارگذاری نظرات...">
      <Comments />
    </NuxtClientFallback>
  </div>
</template>


🎯 مثال نهایی: ترکیب با ClientOnly

<ClientOnly>
  <NuxtClientFallback fallback="در حال بارگذاری چارت...">
    <ChartComponent />
  </NuxtClientFallback>
</ClientOnly>