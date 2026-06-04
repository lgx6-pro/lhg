<template>
  <header class="header">
    <div class="logo"><router-link to="/">LHg 商城</router-link></div>
    <nav class="nav">
      <router-link to="/products">商品</router-link>
      <router-link to="/login">登录</router-link>
    </nav>
    <div class="search">
      <input v-model="keyword" placeholder="搜索..." @keyup.enter="onSearch" />
    </div>
  </header>
</template>

<script>
export default {
  name: 'HeaderBar',
  data() {
    return { keyword: '' }
  },
  methods: {
    onSearch() {
      this.$router.push({ name: 'ProductList', query: { q: this.keyword } })
    }
  }
}
</script>

<style scoped>
.header { display:flex; justify-content:space-between; align-items:center; padding:12px; background:#f5f5f5 }
.logo { font-weight:bold }
.nav a { margin:0 8px }
.search input { padding:4px 8px }
</style>
