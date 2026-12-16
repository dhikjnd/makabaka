<template>
    <div class="card-header">
        <span class="filter active">全部 (5)</span>
        <span class="filter">进行中 (3)</span>
        <span class="filter">已完成 (2)</span>
    </div>
</template>

<script setup>
</script>

<style scoped>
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
</style>