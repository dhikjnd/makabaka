<template>
    <li class="todo-item" :class="{ completed: completed }">
        <span class="checkbox" :class="{ done: completed }">{{ completed ? '✓' : '' }}</span>
        <span class="todo-text" :title="isTruncated ? text : ''" :data-tip="isTruncated ? text : ''">{{ displayText
            }}</span>
        <span class="tag" :class="`tag-${tagType}`">{{ tagLabel }}</span>
    </li>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
    text: { type: String, default: '' },
    completed: { type: Boolean, default: false },
    tagType: { type: String, default: 'work' },
    tagLabel: { type: String, default: '工作' }
})

const MAX_LEN = 10

const isTruncated = computed(() => props.text.length > MAX_LEN)
const displayText = computed(() =>
    isTruncated.value ? props.text.slice(0, MAX_LEN) + '…' : props.text
)
</script>

<style scoped>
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
    position: relative;
    cursor: default;
}

.todo-text[data-tip]:hover::after {
    content: attr(data-tip);
    position: absolute;
    left: 0;
    top: calc(100% + 8px);
    z-index: 10;
    max-width: 240px;
    padding: 8px 12px;
    background: #333;
    color: #fff;
    font-size: 0.8rem;
    line-height: 1.4;
    border-radius: 6px;
    white-space: normal;
    word-break: break-all;
    box-shadow: 0 4px 16px rgba(0, 0, 0, 0.25);
    pointer-events: none;
}

.todo-text[data-tip]:hover::before {
    content: '';
    position: absolute;
    left: 12px;
    top: calc(100% + 2px);
    z-index: 11;
    border: 6px solid transparent;
    border-bottom-color: #333;
    pointer-events: none;
}

.tag {
    font-size: 0.75rem;
    padding: 3px 10px;
    border-radius: 20px;
    font-weight: 500;
}

.tag-work {
    background: #e7f5ff;
    color: #1c7ed6;
}

.tag-study {
    background: #fff3bf;
    color: #f08c00;
}

.tag-life {
    background: #f3f0ff;
    color: #7048e8;
}

.tag-health {
    background: #ebfbee;
    color: #2f9e44;
}
</style>