<template>
	<div class="max-w-2xl mx-auto py-6 sm:px-6 lg:px-8">
		<div class="px-4 py-6 sm:px-0">
			<h1 class="text-2xl font-bold text-gray-900 mb-6">Создать категорию</h1>

			<form @submit.prevent="createCategory" class="space-y-6 bg-white p-6 rounded-lg shadow-md">
				<UISelect v-model="form.store_id" label="Магазин" :options="storeOptions" placeholder="Выберите магазин"
					required />

				<UISelect v-model="form.parent_id" label="Родительская категория" :options="categoryOptions"
					placeholder="Выберите родительскую категорию (необязательно)" />

				<UIInput v-model="form.name" label="Название категории" placeholder="Введите название" required />

				<UITextarea v-model="form.description" label="Описание" placeholder="Введите описание категории"
					rows="3" />

				<UIButton type="submit" :loading="loading">
					Создать категорию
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
	store_id: null as number | null,
	parent_id: null as number | null,
	name: '',
	description: ''
})

const stores = ref<Store[]>([])
const categories = ref<Category[]>([])
const loading = ref(false)
const router = useRouter()
const api = useApi()

const storeOptions = computed(() =>
	stores.value.map(store => ({
		value: store.id,
		label: store.name
	}))
)

const categoryOptions = computed(() =>
	categories.value.map(category => ({
		value: category.id,
		label: category.name
	}))
)

onMounted(async () => {
	try {
		stores.value = await api<Store[]>('/stores')
		categories.value = await api<Category[]>('/categories')
	} catch (error) {
		console.error('Error loading data:', error)
	}
})

const createCategory = async () => {
	loading.value = true

	try {
		await api('/categories', {
			method: 'POST',
			body: form
		})

		await router.push('/')
	} catch (error) {
		console.error('Error creating category:', error)
	} finally {
		loading.value = false
	}
}
</script>