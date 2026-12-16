<template>
  <div class="app">
    <header class="app-header">
      <h1>📝 待办清单</h1>
      <p class="subtitle">高效管理你的每一天</p>
    </header>

    <main class="container">
      <div class="input-bar">
        <input type="text" placeholder="添加一个新的待办事项..." class="todo-input" />
        <button class="add-btn">添加</button>
      </div>

      <section class="todo-card">
        <div class="card-header">
          <span class="filter active">全部 (5)</span>
          <span class="filter">进行中 (3)</span>
          <span class="filter">已完成 (2)</span>
        </div>

        <ul class="todo-list">
          <li class="todo-item completed">
            <span class="checkbox done">✓</span>
            <span class="todo-text">完成项目需求文档的编写</span>
            <span class="tag work">工作</span>
          </li>
          <li class="todo-item">
            <span class="checkbox"></span>
            <span class="todo-text">复习 Vue 3 Composition API</span>
            <span class="tag study">学习</span>
          </li>
          <li class="todo-item">
            <span class="checkbox"></span>
            <span class="todo-text">购买周末聚会的食材</span>
            <span class="tag life">生活</span>
          </li>
          <li class="todo-item">
            <span class="checkbox"></span>
            <span class="todo-text">回复客户邮件并安排会议</span>
            <span class="tag work">工作</span>
          </li>
          <li class="todo-item completed">
            <span class="checkbox done">✓</span>
            <span class="todo-text">晨跑 5 公里</span>
            <span class="tag health">健康</span>
          </li>
        </ul>

        <div class="card-footer">
          <span class="summary">共 5 项，已完成 2 项</span>
          <div class="progress-bar">
            <div class="progress-fill" style="width: 40%"></div>
          </div>
        </div>
      </section>

      <section class="stats">
        <div class="stat-card">
          <div class="stat-icon">✅</div>
          <div class="stat-value">2</div>
          <div class="stat-label">已完成</div>
        </div>
        <div class="stat-card">
          <div class="stat-icon">⏳</div>
          <div class="stat-value">3</div>
          <div class="stat-label">进行中</div>
        </div>
        <div class="stat-card">
          <div class="stat-icon">📊</div>
          <div class="stat-value">40%</div>
          <div class="stat-label">完成率</div>
        </div>
      </section>
    </main>

    <footer class="app-footer">
      <p>© 2026 TodoList · 让生活更有条理</p>
    </footer>
  </div>
</template>

<script setup>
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

.app-header {
  text-align: center;
  padding: 60px 20px 40px;
  color: #fff;
}

.app-header h1 {
  font-size: 2.5rem;
  margin: 0 0 10px;
  letter-spacing: 2px;
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}

.subtitle {
  font-size: 1rem;
  opacity: 0.85;
  margin: 0;
}

.container {
  width: 100%;
  max-width: 560px;
  margin: 0 auto;
  padding: 0 20px;
  flex: 1;
}

.input-bar {
  display: flex;
  gap: 10px;
  margin-bottom: 24px;
}

.todo-input {
  flex: 1;
  padding: 14px 18px;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  outline: none;
}

.add-btn {
  padding: 0 28px;
  background: #ff6b6b;
  color: #fff;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 4px 15px rgba(255, 107, 107, 0.4);
}

.todo-card {
  background: #fff;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15);
}

.card-header {
  display: flex;
  gap: 20px;
  border-bottom: 1px solid #eee;
  padding-bottom: 14px;
  margin-bottom: 16px;
}

.filter {
  font-size: 0.9rem;
  color: #888;
  cursor: pointer;
  padding-bottom: 4px;
}

.filter.active {
  color: #667eea;
  font-weight: 600;
  border-bottom: 2px solid #667eea;
}

.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 12px;
  border-radius: 10px;
  transition: background 0.2s;
}

.todo-item:hover {
  background: #f8f8ff;
}

.todo-item.completed .todo-text {
  text-decoration: line-through;
  color: #aaa;
}

.checkbox {
  width: 22px;
  height: 22px;
  border: 2px solid #ccc;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.8rem;
  flex-shrink: 0;
  color: transparent;
}

.checkbox.done {
  background: #51cf66;
  border-color: #51cf66;
  color: #fff;
}

.todo-text {
  flex: 1;
  font-size: 0.95rem;
  color: #333;
}

.tag {
  font-size: 0.75rem;
  padding: 3px 10px;
  border-radius: 20px;
  font-weight: 500;
}

.tag.work {
  background: #e7f5ff;
  color: #1c7ed6;
}

.tag.study {
  background: #fff3bf;
  color: #f08c00;
}

.tag.life {
  background: #f3f0ff;
  color: #7048e8;
}

.tag.health {
  background: #ebfbee;
  color: #2f9e44;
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

.stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 14px;
  margin-top: 24px;
}

.stat-card {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 14px;
  padding: 18px 10px;
  text-align: center;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.1);
}

.stat-icon {
  font-size: 1.5rem;
  margin-bottom: 6px;
}

.stat-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #333;
}

.stat-label {
  font-size: 0.8rem;
  color: #999;
  margin-top: 2px;
}

.app-footer {
  text-align: center;
  padding: 24px;
  color: rgba(255, 255, 255, 0.7);
  font-size: 0.85rem;
}
</style>