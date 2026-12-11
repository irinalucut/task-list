<script setup>
import { ref } from "vue"
import Ceas from "./Ceas.vue"
import TaskList from "./TaskList.vue"
const title = "Task List"

const CREDENTIALS = {
    email: "irina@gmail.com",
    password: "123456"
}
const isAuthentificated = ref(false)
const email = ref("")
const password = ref("")
const showPassword = ref(false)

const error = ref("")
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

function login() {
    if (!emailRegex.test(email.value.trim())) {
        error.value = "E-mail invalid."
    } else if (password.value.length < 6) {
        error.value = "Parola are cel puțin 6 caractere."
    } else if (email.value === CREDENTIALS.email && password.value === CREDENTIALS.password) {
        error.value = ""
        isAuthentificated.value = true
    } else {
        error.value = "E-mail sau parolă incorectă."
        isAuthentificated.value = false
    }
    password.value = ""
}
</script>
<template>
    <main class="flex min-h-screen items-center justify-center bg-slate-100 p-4">
        <form v-if="!isAuthentificated" novalidate @submit.prevent="login"
            class="w-full max-w-sm space-y-4 rounded-2xl bg-white p-8 shadow">
            <h1 class="text-2xl font-bold text-brand">
                <i class="bi bi-check2-square"></i> {{ title }}<br />
                <!-- <span class="text-sm font-normal text-slate-500">{{ message }}</span> -->
            </h1>
            <label class="block">
                E-mail
                <input type="email" v-model="email" class="mt-1 w-full rounded-lg border px-3 py-2" />

            </label>
            <label class="block">
                Parolă
                <div class="relative mt-1">
                    <input :type="showPassword ? 'text' : 'password'" v-model="password"
                        class="w-full rounded-lg border px-3 py-2 pr-10" />
                    <button type="button" @click="showPassword = !showPassword"
                        class="absolute inset-y-0 right-0 flex items-center px-3 text-slate-500 hover:text-slate-700">
                        <i class="bi" :class="showPassword ? 'bi-eye-slash' : 'bi-eye'"></i>
                    </button>
                </div>
            </label>
            <p v-if="error" class="text-sm text-red-600">{{ error }}</p>
            <button type="submit" :disabled="email === '' || password === ''"
                :class="{ 'opacity-50 cursor-not-allowed': email === '' || password === '' }"
                class="w-full rounded-lg bg-brand py-2 font-semibold text-white">
                Intră
            </button>
        </form>

        <div v-else>
            <Ceas />
            <TaskList />
            <br />
            <button @click="isAuthentificated = false"
                class="w-full rounded-lg bg-brand py-2 font-semibold text-white mt-4">
                Logout
            </button>
        </div>


    </main>
</template>
<style scoped></style>