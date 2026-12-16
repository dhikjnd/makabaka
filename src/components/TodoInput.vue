<template>
    <div class="input-bar">
        <input type="text" v-model="inputText" placeholder="添加一个新的待办事项..." class="todo-input"
            @keyup.enter="handleAdd" />
        <button class="add-btn" @click="handleAdd">添加</button>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add'])

const inputText = ref('')

function handleAdd() {
    const text = inputText.value.trim()
    if (!text) return
    emit('add', text)
    inputText.value = ''
}
</script>

<style scoped>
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
</style>