<template>
  <div class="grid">
    <CourseCard
      v-for="course in courses"
      :key="course.id"
      :course="course"
      :saved="wishlist.some(item => item.id === course.id)"
      @toggleWishlist="$emit('toggleWishlist', $event)"
    />
  </div>
</template>

<script setup>
import CourseCard from './CourseCard.vue'

defineProps({
  courses: Array,
  wishlist: Array
})
</script>

<style scoped>
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}
</style>