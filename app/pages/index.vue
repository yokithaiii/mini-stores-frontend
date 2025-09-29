<script setup lang="ts">
import type { Store } from '~/types'

const { isAuthenticated } = useAuth()
const stores = ref<Store[]>([])
const loading = ref(true)

const api = useApi()

onMounted(async () => {
	try {
		if (isAuthenticated.value) {
			stores.value = await api<Store[]>('/stores')
		}

		console.log(stores);
		
	} catch (error) {
		console.error('Error loading stores:', error)
	} finally {
		loading.value = false
	}
})
</script>

<template>
	<div class="max-w-7xl mx-auto py-6 sm:px-6 lg:px-8">
		<div class="px-4 py-6 sm:px-0">

			<h1 class="text-3xl font-bold text-gray-900 mb-8 dark:text-white">Магазины и товары</h1>
		
		</div>
	</div>
</template>