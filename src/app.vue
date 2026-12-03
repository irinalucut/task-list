<script setup>
import { ref } from "vue"
import Ceas from "./Ceas.vue"
const title = "Task List"

const CREDENTIALS = {
    email: "irina@gmail.com",
    password: "123456"
}
const isAuthentificated = ref(false)
const email = ref("")
const password = ref("")


function login(event){
    event.preventDefault()
    if(email.value === CREDENTIALS.email && password.value === CREDENTIALS.password){
        isAuthentificated.value = true
    } else {
        isAuthentificated.value = false
    }
}
</script>
<template>
   <main class="flex min-h-screen items-center justify-center bg-slate-100 p-4">
        <form v-if = '!isAuthentificated' class="w-full max-w-sm space-y-4 rounded-2xl bg-white p-8 shadow">
            <h1 class="text-2xl font-bold text-brand">
                <i class="bi bi-check2-square"></i> {{title}}<br />
                <!-- <span class="text-sm font-normal text-slate-500">{{ message }}</span> -->
            </h1>
            <label class="block">
                E-mail
                <input type="email" v-model = "email" class="mt-1 w-full rounded-lg border px-3 py-2" /> 
            
            </label>
            <label class="block">
                Parolă
                <input type="password" v-model = "password" class="mt-1 w-full rounded-lg border px-3 py-2" />
            </label>
            <button @click="login" class="w-full rounded-lg bg-brand py-2 font-semibold text-white">
                Intră
            </button>
        </form>
       
        <div v-else>
            <Ceas />
        <br />
        <button @click="isAuthenticated = false" class="w-full rounded-lg bg-brand py-2 font-semibold text-white mt-4">
                Logout
            </button>
        </div>


    </main>
</template>
<style scoped></style>