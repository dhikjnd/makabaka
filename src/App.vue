<template>
  <div class="app">
    <AppHeader />

    <main class="container">
      <TodoInput />

      <section class="todo-card">
        <TodoFilter />

        <ul class="todo-list">
          <TodoItem text="完成项目需求文档的编写" :completed="true" tag-type="work" tag-label="工作" />
          <TodoItem text="复习 Vue 3 Composition API" :completed="false" tag-type="study" tag-label="学习" />
          <TodoItem text="购买周末聚会的食材" :completed="false" tag-type="life" tag-label="生活" />
          <TodoItem text="回复客户邮件并安排会议" :completed="false" tag-type="work" tag-label="工作" />
          <TodoItem text="晨跑 5 公里" :completed="true" tag-type="health" tag-label="健康" />
        </ul>

        <div class="card-footer">
          <span class="summary">共 5 项，已完成 2 项</span>
          <div class="progress-bar">
            <div class="progress-fill" style="width: 40%"></div>
          </div>
        </div>
      </section>

      <TodoStats />
    </main>

    <AppFooter />
  </div>
</template>

<script setup>
import AppHeader from './components/AppHeader.vue'
import AppFooter from './components/AppFooter.vue'
import TodoInput from './components/TodoInput.vue'
import TodoFilter from './components/TodoFilter.vue'
import TodoItem from './components/TodoItem.vue'
import TodoStats from './components/TodoStats.vue'
</script>

<style scoped>
.app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  flex-direction: column;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC',
    'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;
}

.container {
  width: 100%;
  max-width: 560px;
  margin: 0 auto;
  padding: 0 20px;
  flex: 1;
}

.todo-card {
  background: #fff;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15);
}

.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.card-footer {
  margin-top: 20px;
  padding-top: 16px;
  border-top: 1px solid #eee;
}

.summary {
  font-size: 0.85rem;
  color: #888;
  display: block;
  margin-bottom: 10px;
}

.progress-bar {
  width: 100%;
  height: 8px;
  background: #eee;
  border-radius: 4px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #667eea, #764ba2);
  border-radius: 4px;
}
</style>