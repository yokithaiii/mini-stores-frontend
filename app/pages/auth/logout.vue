<script setup lang="ts">

const auth = useAuth()

onMounted(() => {
  auth.logout()
})
</script>

<template>
	
</template>