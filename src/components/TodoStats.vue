<template>
    <section class="stats">
        <div class="stat-card">
            <div class="stat-icon">✅</div>
            <div class="stat-value">{{ done }}</div>
            <div class="stat-label">已完成</div>
        </div>
        <div class="stat-card">
            <div class="stat-icon">⏳</div>
            <div class="stat-value">{{ active }}</div>
            <div class="stat-label">进行中</div>
        </div>
        <div class="stat-card">
            <div class="stat-icon">📊</div>
            <div class="stat-value">{{ percent }}%</div>
            <div class="stat-label">完成率</div>
        </div>
    </section>
</template>

<script setup>
defineProps({
    total: { type: Number, default: 0 },
    active: { type: Number, default: 0 },
    done: { type: Number, default: 0 },
    percent: { type: Number, default: 0 }
})
</script>

<style scoped>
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
</style>