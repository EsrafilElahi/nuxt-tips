<!-- components/Comments.island.vue -->
<!-- حتما باید .island داشته باشد پسوند -->
<script setup>
const props = defineProps({
  postId: String
})

const comments = ref([])

// دریافت نظرات از API
onMounted(async () => {
  comments.value = await $fetch(`/api/comments?postId=${props.postId}`)
})
</script>

<template>
  <div class="comments-section">
    <h3>نظرات ({{ comments.length }})</h3>
    <div v-for="comment in comments" :key="comment.id">
      {{ comment.text }}
    </div>
  </div>
</template>