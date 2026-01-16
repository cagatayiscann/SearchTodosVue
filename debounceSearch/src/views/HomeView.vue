<template>
    <SearchBox @update:query="updateQueryHandler"/>
    <TodoItem v-for="todo in filteredTodos" :key="todo.id" :todo></TodoItem>
</template>


<script setup lang="ts">
import SearchBox from '@/components/SearchBox.vue';
import TodoItem from '@/components/TodoItem.vue';
import type { todo } from '@/types/types.todo';
import { computed, onMounted, ref, watch } from 'vue';

const query = ref<string>('')
const debouncedQuery = ref<string>('')
const todos = ref<todo[]>([])

onMounted(async () => {
    const res = await fetch(`https://jsonplaceholder.typicode.com/todos?_page=1&_limit=20`)
    if(!res.ok) return
    todos.value = await res.json()
})

const updateQueryHandler = ((newQuery:string) => {
    query.value = newQuery
})

let debounceTimeout: number;

watch(query, (newVal) => {
    clearTimeout(debounceTimeout)
    debounceTimeout = setTimeout(() => {
        debouncedQuery.value = newVal
    }, 500)
})

const filteredTodos = computed(() => {
    return todos.value.filter(t => t.title.toLowerCase().includes(debouncedQuery.value.toLowerCase()))
})

</script>

