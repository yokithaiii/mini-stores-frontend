<template>
	<div class="max-w-2xl mx-auto py-6 sm:px-6 lg:px-8">
		<div class="px-4 py-6 sm:px-0">
			<h1 class="text-2xl font-bold text-gray-900 mb-6">Создать магазин</h1>

			<form @submit.prevent="createStore" class="space-y-6 bg-white p-6 rounded-lg shadow-md">
				<UIInput v-model="form.name" label="Название магазина" placeholder="Введите название" required />

				<UITextarea v-model="form.description" label="Описание" placeholder="Введите описание магазина"
					rows="3" />

				<UIInput v-model="form.address" label="Адрес" placeholder="Введите адрес" />

				<UIButton type="submit" :loading="loading">
					Создать магазин
				</UIButton>
			</form>
		</div>
	</div>
</template>

<script setup lang="ts">
definePageMeta({
	middleware: 'auth'
})

const form = reactive({
	name: '',
	description: '',
	address: ''
})

const loading = ref(false)
const router = useRouter()
const api = useApi()

const createStore = async () => {
	loading.value = true

	try {
		await api('/stores', {
			method: 'POST',
			body: form
		})

		await router.push('/')
	} catch (error) {
		console.error('Error creating store:', error)
	} finally {
		loading.value = false
	}
}
</script>