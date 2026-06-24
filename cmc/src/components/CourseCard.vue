<template>
  <div class="card">
    <img :src="course.image" :alt="course.title">

    <div class="content">
      <h3>{{ course.title }}</h3>

      <p>
        <strong>Chef:</strong>
        {{ course.chef }}
      </p>

      <p>
        <strong>Level:</strong>
        {{ course.level }}
      </p>

      <p class="price">
        R{{ course.price }}
      </p>

      <p class="availabiliity">
        {{ course.availability }}
      </p>

      <button @click="$emit('toggleWishlist', course)">
        {{ saved ? 'Remove from Wishlist' : 'Save to Wishlist' }}
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  course: Object,
  saved: Boolean
})
</script>

<style scoped>
.card {
  background: white;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0,0,0,.15);
}

img {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.content {
  padding: 15px;
}

p, h3{
  color: rgba(0, 0, 0, 0.784);
}

.price {
  font-size: 20px;
  font-weight: bold;
  color: rgb(115, 153, 49);
  padding: 5px;
}

button {
  width: 100%;
  padding: 10px;
  border: none;
  background: cornflowerblue;
  color: white;
  cursor: pointer;
}
</style>