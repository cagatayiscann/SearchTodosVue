<template>
    <div class="todoList">
        <div>
            <h3>{{ id }}</h3>
        </div>
        <div>
            <h3>{{ title }}</h3>
        </div>
        <div>
            <h3>{{ completed }}</h3>
        </div>
    </div>
</template>

<script setup lang='ts'>
    const props = defineProps(['todo'])
    const {userId, id, title, completed} = props.todo

</script>

<style scoped>
    .todoList {
        display: grid;
        grid-template-columns: 1fr 10fr 1fr;
        padding: 12px;
    }
</style>