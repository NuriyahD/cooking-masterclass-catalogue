<template>
  <nav class="navbar">
    <h2>Cooking Masterclass</h2>

    <div class="wishlist">
      ⭐ Wishlist ({{ count }})
    </div>
  </nav>
</template>

<script setup>
defineProps({
  count: Number
})
</script>

<style scoped>
.navbar {
  background: cornflowerblue;
  color: white;
  padding: 15px 30px;

  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>