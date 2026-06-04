<template>
  <div class="product-detail">
    <h2>商品详情 - ID: {{ id }}</h2>
    <p>这里显示商品的详细信息（示例）。</p>
    <router-link to="/products">返回列表</router-link>
  </div>
</template>

<script>
export default {
  name: 'ProductDetail',
  props: ['id']
}
</script>

<style scoped>
</style>
