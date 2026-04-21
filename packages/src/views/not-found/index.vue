<template>
  <div class="not-found">
    <a-result status="404" title="页面不存在" sub-title="请返回工作台继续操作。">
      <template #extra>
        <a-button type="primary" @click="$router.push('/dashboard')">返回工作台</a-button>
      </template>
    </a-result>
  </div>
</template>

<style scoped lang="less">
.not-found {
  min-height: 100vh;
  display: grid;
  place-items: center;
  background: var(--app-bg);
}
</style>
