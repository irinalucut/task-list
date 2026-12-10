<script setup>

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

    <ul>
        <li v-for="task of tasks" :key="task.id">
            {{ task.title }}
        </li>
    </ul>
</template>
<style scoped></style>