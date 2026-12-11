<script setup>
import { ref } from "vue"
import TaskItem from "../components/TaskItem.vue"
const newTask = ref("")
function addTaskToList() {
    tasks.value.push({
        id: tasks.value[tasks.value.length - 1].id + 1,
        title: newTask.value,
        done: false
    })
    newTask.value = ""
}

function removeTaskFromList(id) {
    tasks.value = tasks.value.filter(task => task.id !== id)
}
function checkkey(event) {
    if (event.key === "Escape") {
        addTaskToList()
    }
    if (event.key === "Enter") {
        addTaskToList()

    }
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
    

    <input 
    type="text" 
    v-model="newTask" 
    @keyup="checkkey($event)"
    placeholder="Adaugă un"
    class="mt-1 w-full rounded-lg border px-3 py-2" />

    <button @click="addTaskToList" 
    class="mt-2 w-full rounded-lg bg-brand py-2 font-semibold text-white">
    > 
    Adaugă task
    </button>
    <ul>
        <li v-for="(task,index) in tasks" :key="task.id">
            <TaskItem :task="task" :index="index" @remove="removeTaskFromList"/>

        </li>
    </ul>

    <button @click="isAuthentificated = false"
                class="w-full rounded-lg bg-brand py-2 font-semibold text-white mt-4">
                Logout
            </button>
</div>
        
</template>
<style scoped></style>