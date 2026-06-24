<template>
  <Navbar :count="wishlist.length" />

  <div class="container">
    <CourseList
      :courses="courses"
      :wishlist="wishlist"
      @toggleWishlist="toggleWishlist"
    />

    <Wishlist
      :wishlist="wishlist"
      @removeCourse="toggleWishlist"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'

import courses from './data/courses'

import Navbar from './components/Navbar.vue'
import CourseList from './components/CourseList.vue'
import Wishlist from './components/Wishlist.vue'

const wishlist = ref([])

const toggleWishlist = (course) => {
  const index = wishlist.value.findIndex(
    item => item.id === course.id
  )

  if (index === -1) {
    wishlist.value.push(course)
  } else {
    wishlist.value.splice(index, 1)
  }
}
</script>

<style>
body {
  margin: 0;
  background: #fafafa;
  font-family: Arial, sans-serif;
}

.container {
  padding: 30px;
}
</style>