<!-- pages/post/[id].vue -->
<script setup>
const { id } = useRoute().params
const island = useNuxtIsland(`comments-${id}`)
</script>

<!--  :client-only="true" ===> clientOnly	عدم رندر در سرور (CSR-only) -->

<template>
  <article>
    <!-- محتوای پست -->
    <NuxtIsland
      name="Comments"
      :props="{ postId: id }"
      :lazy="true"
      :client-only="true"
    />
  </article>
</template>