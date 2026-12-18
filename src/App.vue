<template>
  <div class="app">
    <AppHeader />

    <main class="container">
      <TodoInput @add="handleAdd" />

      <section class="todo-card">
        <TodoFilter :total="todos.length" :active="activeCount" :done="completedCount" />

        <ul class="todo-list">
          <TodoItem v-for="todo in todos" :key="todo.id" :text="todo.text" :completed="todo.completed"
            :tag-type="todo.tagType" :tag-label="todo.tagLabel" />
        </ul>

        <div class="card-footer">
          <span class="summary">共 {{ todos.length }} 项，!!!!!!!!!已完成 {{ completedCount }} !!!!!!项</span>
          <div class="progress-bar">
            <div class="progress-fill" :style="{ width: progressPercent + '%' }"></div>
          </div>
        </div>
      </section>

      <TodoStats :total="todos.length" :active="activeCount" :done="completedCount" :percent="progressPercent" />
    </main>

    <AppFooter />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import AppHeader from './components/AppHeader.vue'
import AppFooter from './components/AppFooter.vue'
import TodoInput from './components/TodoInput.vue'
import TodoFilter from './components/TodoFilter.vue'
import TodoItem from './components/TodoItem.vue'
import TodoStats from './components/TodoStats.vue'

const defaultTag = { tagType: 'work', tagLabel: '工作' }

const todos = ref([
  { id: 1, text: '完成项目需求文档的编写', completed: true, ...defaultTag },
  { id: 2, text: '复习 Vue 3 Composition API', completed: false, tagType: 'study', tagLabel: '学习' },
  { id: 3, text: '购买周末聚会的食材', completed: false, tagType: 'life', tagLabel: '生活' },
  { id: 4, text: '回复客户邮件并安排会议', completed: false, ...defaultTag },
  { id: 5, text: '晨跑 5 公里', completed: false, tagType: 'health', tagLabel: '健康' }
])

let nextId = 6

const completedCount = computed(() => todos.value.filter(t => t.completed).length)
const activeCount = computed(() => todos.value.length - completedCount.value)
const progressPercent = computed(() =>
  todos.value.length === 0 ? 0 : Math.round((completedCount.value / todos.value.length) * 100)
)

function handleAdd(text) {
  todos.value.push({
    id: nextId++,
    text,
    completed: false,
    ...defaultTag
  })
}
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