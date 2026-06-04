<template>
  <div class="product-card">
    <img :src="product.img" alt="" />
    <h3>{{ product.name }}</h3>
    <p>¥{{ product.price }}</p>
    <div class="actions">
      <button @click="$emit('favorite', product)">{{ product.fav ? '取消收藏' : '加入收藏' }}</button>
      <button @click="$emit('view', product)">查看详情</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProductCard',
  props: { product: { type: Object, required: true } }
}
</script>

<style scoped>
.product-card { width:200px; border:1px solid #eee; padding:8px; border-radius:4px }
.product-card img { width:100%; height:120px; object-fit:cover; background:#ddd }
.actions { display:flex; gap:8px; margin-top:8px }
button { padding:6px 8px }
</style>
