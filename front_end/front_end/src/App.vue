<script setup>

import { ref, onMounted } from 'vue'

const msg = ref('Loading...')

onMounted(async () => {

try {

const res = await fetch('/api/hello')

if (!res.ok) throw new Error(`HTTP ${res.status}`)

const data = await res.json()

msg.value = data.message ?? JSON.stringify(data)

} catch (err) {

msg.value = `Failed to load: ${err}`

}

})

</script>

<template>

<h1>{{ msg }}</h1>

</template>