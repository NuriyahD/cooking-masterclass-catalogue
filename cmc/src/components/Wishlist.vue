<template>
  <div class="wishlist-box">
    <h2>Saved Courses</h2>

    <p v-if="wishlist.length === 0">
      No courses saved yet.
    </p>

    <ul v-else>
      <li
        v-for="course in wishlist"
        :key="course.id"
      >
        {{ course.title }}

        <button
          @click="$emit('removeCourse', course)"
        >
          Remove
        </button>
      </li>
    </ul>
  </div>
</template>

<script setup>
defineProps({
  wishlist: Array
})
</script>

<style scoped>
.wishlist-box {
  margin-top: 30px;
  padding: 20px;
  background: #f4f4f4;
  border-radius: 10px;
}

li {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
}

button {
  background: crimson;
  color: white;
  border: none;
  padding: 5px 10px;
}
</style>