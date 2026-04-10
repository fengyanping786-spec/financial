<template>
  <div class="login-frame">
    <div class="login-name login-input">
      <input type="text" name="mobile" v-model="reg.mobile" autocomplete="off"/>
      <span class="placeholder" :class="{fixed: reg.mobile !== '' && reg.mobile != null}">输入手机号</span>
    </div>
    <div class="login-name login-input">
      <input type="text" name="password" v-model="reg.password" autocomplete="off"/>
      <span class="placeholder" :class="{fixed: reg.password !== '' && reg.password != null}">输入密码</span>
    </div>
    <div class="buttonDiv">
      <Button :loading="loading" block color="primary" size="l" @click="regSubmit">注册</Button>
    </div>
    <div class="margin" style="margin-bottom: 0 !important;">
      <span class="text-hover" @click="$emit('input','LoginForm')">返回登录</span>
    </div>
  </div>
</template>
<script>
export default {
  name: 'Registered',
  data() {
    return {
      reg: {
        mobile: "",
        password: "",
      },
      loading: false
    };
  },
  methods: {
    regSubmit() {
      if (this.reg.mobile && this.reg.password) {
        this.loading = true;
        this.$api.common.register(this.reg).then(() => {
          window.location.replace('/');
        }).finally(() => {
          this.loading = false
        });
      }
    }
  }
}
</script>
