<template>
    <div>
        <input v-model="query" placeholder="search..." />
        <button @click="query=''" >Clear</button> 
    </div>
</template>

<script setup lang="ts">
import { ref, watch } from 'vue'
const query = ref<string>('');

const emit = defineEmits<{
    (e: 'update:query', search: string): void
}>()

watch(query, () => {
    emit('update:query', query.value)
})
</script>