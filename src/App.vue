<template>
  <div id="app">
    <HeaderBar />
    <main>
      <router-view />
    </main>
    <FooterBar />
  </div>
</template>

<script>
import HeaderBar from './components/HeaderBar.vue'
import FooterBar from './components/FooterBar.vue'

export default {
  name: 'App',
  components: { HeaderBar, FooterBar }
}
</script>

<style>
#app { font-family: Avenir, Helvetica, Arial, sans-serif; color: #2c3e50; }
main { padding: 16px; }
</style>
