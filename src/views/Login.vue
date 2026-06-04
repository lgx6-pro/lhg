<template>
  <div class="login-page">
    <h2>用户登录</h2>
    <form @submit.prevent="handleSubmit">
      <div>
        <label>账号</label>
        <input v-model.trim="form.username" placeholder="请输入账号" />
      </div>
      <div>
        <label>密码</label>
        <input v-model.trim="form.password" type="password" placeholder="请输入密码" />
      </div>
      <div>
        <label>验证码</label>
        <input v-model.trim="form.captcha" placeholder="请输入验证码" />
      </div>
      <div v-if="error" class="error">{{ error }}</div>
      <button type="submit">登录</button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'Login',
  data() {
    return {
      form: {
        username: '',
        password: '',
        captcha: ''
      },
      error: ''
    }
  },
  methods: {
    handleSubmit() {
      this.error = ''
      if (!this.form.username) {
        this.error = '账号不能为空'
        return
      }
      if (!this.form.password) {
        this.error = '密码不能为空'
        return
      }
      console.log('提交表单', this.form)
      this.$router.push('/')
    }
  }
}
</script>

<style scoped>
.error { color: red; margin-top: 8px; }
form { display:flex; flex-direction:column; gap:8px; max-width:320px; }
input { padding:6px 8px; }
button { width:100px; padding:6px; }
</style>
