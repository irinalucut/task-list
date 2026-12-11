<script setup>

const props = defineProps({
    task: {
        type: Object,
        required: true
    },
    index: {
        type: Number,
        required: true
    }
})
const emit = defineEmits(["remove"])
function deleteTask(id) {
    emit("remove", id)
} </script>
<template>
    {{ index + 1 }}.
    <label class="ml-2 inline-flex cursor-pointer items-center align-middle">
        <input type="checkbox" v-model="task.done" class="peer sr-only" />
        <span
            class="flex h-5 w-5 items-center justify-center rounded-md border-2 border-slate-300 bg-white text-transparent transition-colors duration-150 hover:border-brand peer-checked:border-brand peer-checked:bg-brand peer-checked:text-white peer-focus-visible:ring-2 peer-focus-visible:ring-brand/40">
            <i class="bi bi-check-lg text-sm leading-none"></i>
        </span>
    </label>
    {{ task.title }} - {{ task.id }} 

    <button @click="deleteTask(task.id)" class="ml-2 rounded-lg bg-red-400 py-1 px-2 text-white hover:bg-red-600">
        <span class="bi bi-trash"></span>
        Șterge task
    </button>
</template>
<style scoped> </style>