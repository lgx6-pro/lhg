<template>
  <div class="category-wrapper">
    <div class="buttons">
      <button v-for="c in categories" :key="c" @click="select(c)">{{ c }}</button>
    </div>
    <component :is="currentComponent" />
  </div>
</template>

<script>
import CategoryA from './CategoryA.vue'
import CategoryB from './CategoryB.vue'

export default {
  name: 'CategoryWrapper',
  props: { current: { type: String, default: 'all' } },
  data() { return { categories: ['all', 'cat1', 'cat2'] } },
  computed: {
    currentComponent() {
      if (this.current === 'cat1') return 'CategoryA'
      if (this.current === 'cat2') return 'CategoryB'
      return { template: '<div style="padding:8px">全部商品</div>' }
    }
  },
  components: { CategoryA, CategoryB },
  methods: {
    select(c) { this.$emit('change-category', c) }
  }
}
</script>

<style scoped>
.buttons { margin-bottom:8px }
button { margin-right:6px }
</style>
