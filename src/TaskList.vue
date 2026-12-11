<script setup>
import { ref } from "vue"
const newTask = ref("")
function addTaskToList() {
    tasks.value.push({
        id: tasks.value[tasks.value.length - 1].id + 1,
        title: newTask.value,
        done: false
    })
}
function deleteTask(id) {
    tasks.value = tasks.value.filter(task => task.id !== id)
}

const tasks = ref([
    { id: 1, title: "Instalează Docker", done: true },
    { id: 2, title: "Fă Task List în Vue", done: false },
    { id: 3, title: "Pregătește Status 1", done: false },
])

</script>
<template>
    <div class="text center">
        <h2 class> Task List </h2>
    </div>

    <input 
    type="text" 
    v-model="newTask" 
    placeholder="Adaugă un"
    class="mt-1 w-full rounded-lg border px-3 py-2" />

    <button @click="addTaskToList" 
    class="mt-2 w-full rounded-lg bg-brand py-2 font-semibold text-white">
    > 
    Adaugă task
    </button>
        <ul>
            <li v-for="task of tasks" :key="task.id">
                {{ task.title }} - {{ task.id }} - {{ task.done ? "Done" : "Not done" }}
            
            <button
            @click="deleteTask(task.id)"
            class="ml-2 rounded-lg bg-red-400 py-1 px-2 text-white hover:bg-red-600">
            <span class="bi bi-trash"></span>
            Șterge task
            </button>
            </li> 
            </ul>
        
</template>
<style scoped></style>