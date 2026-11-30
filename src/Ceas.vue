<script setup> 
import { onMounted, onUnmounted } from "vue"
let timerId = null
onMounted(() => {
timerId = setInterval(() => console.log("tic"), 1000)
})
onUnmounted(() => clearInterval(timerId))
</script> 
<template> 
    <div class = "text center">
        <h2 class> text align </h2>
    </div>
    
</template>
<style scoped> </style>