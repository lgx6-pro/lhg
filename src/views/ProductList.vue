<template>
  <div class="product-list">
    <div class="controls">
      <input v-model="search" placeholder="搜索商品名" />
      <select v-model="sortBy">
        <option value="">默认</option>
        <option value="price-asc">价格升序</option>
        <option value="price-desc">价格降序</option>
      </select>
    </div>

    <CategoryWrapper :current="currentCategory" @change-category="onChangeCategory" />

    <div class="products">
      <ProductCard
        v-for="p in filteredAndSorted"
        :key="p.id"
        :product="p"
        @favorite="toggleFavorite"
        @view="viewDetail"
      />
    </div>
  </div>
</template>

<script>
import ProductCard from '../components/ProductCard.vue'
import CategoryWrapper from '../components/CategoryWrapper.vue'

export default {
  name: 'ProductList',
  components: { ProductCard, CategoryWrapper },
  data() {
    return {
      products: [],
      search: '',
      sortBy: '',
      currentCategory: 'all'
    }
  },
  computed: {
    filteredAndSorted() {
      let list = this.products.filter(p =>
        p.name.toLowerCase().includes(this.search.toLowerCase()) &&
        (this.currentCategory === 'all' || p.category === this.currentCategory)
      )
      if (this.sortBy === 'price-asc') {
        return [...list].sort((a, b) => a.price - b.price)
      } else if (this.sortBy === 'price-desc') {
        return [...list].sort((a, b) => b.price - a.price)
      }
      return list
    }
  },
  watch: {
    search(newVal) {
      console.log('搜索关键词变化：', newVal)
    }
  },
  mounted() {
    this.products = [
      { id: 1, name: '商品A', price: 99, img: '/placeholder.png', category: 'cat1', fav: false },
      { id: 2, name: '商品B', price: 199, img: '/placeholder.png', category: 'cat2', fav: true },
      { id: 3, name: '商品C', price: 59, img: '/placeholder.png', category: 'cat1', fav: false }
    ]
  },
  methods: {
    toggleFavorite(product) {
      product.fav = !product.fav
    },
    viewDetail(product) {
      this.$router.push({ name: 'ProductDetail', params: { id: product.id } })
    },
    onChangeCategory(cat) {
      this.currentCategory = cat
    }
  }
}
</script>

<style scoped>
.products { display:flex; flex-wrap:wrap; gap:16px; }
.controls { margin-bottom: 12px; display:flex; gap:8px; align-items:center }
.controls input { padding:6px; }
</style>
