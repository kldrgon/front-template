<template>
  <main class="home">
    <el-card class="panel" shadow="hover">
      <template #header>
        <div class="panel-header">
          <span>Vue 3 + Vite + Element Plus</span>
          <el-tag type="success">Bun</el-tag>
        </div>
      </template>

      <div class="panel-body">
        <p>项目已经初始化完成，可以直接开始开发。</p>
        <div class="actions">
          <el-button type="primary">主要按钮</el-button>
          <el-button plain>次要按钮</el-button>
        </div>
      </div>
    </el-card>
  </main>
</template>

<style scoped>
.home {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  box-sizing: border-box;
}

.panel {
  width: min(560px, 100%);
}

.panel-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  font-weight: 600;
}

.panel-body {
  display: flex;
  flex-direction: column;
  gap: 20px;
  color: #606266;
}

.actions {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}
</style>
