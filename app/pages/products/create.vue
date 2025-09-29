<template>
	<div class="max-w-2xl mx-auto py-6 sm:px-6 lg:px-8">
		<div class="px-4 py-6 sm:px-0">
			<h1 class="text-2xl font-bold text-gray-900 mb-6">Создать товар</h1>

			<form @submit.prevent="createProduct" class="space-y-6 bg-white p-6 rounded-lg shadow-md">
				<UISelect v-model="form.category_id" label="Категория" :options="categoryOptions"
					placeholder="Выберите категорию" required />

				<UIInput v-model="form.name" label="Название товара" placeholder="Введите название" required />

				<UITextarea v-model="form.description" label="Описание" placeholder="Введите описание товара"
					rows="3" />

				<UIInput v-model="form.price" label="Цена" type="number" placeholder="0.00" step="0.01" required />

				<UIInput v-model="form.quantity" label="Количество" type="number" placeholder="0" required />

				<UIButton type="submit" :loading="loading">
					Создать товар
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
	category_id: null as number | null,
	name: '',
	description: '',
	price: 0,
	quantity: 0
})

const categories = ref<Category[]>([])
const loading = ref(false)
const router = useRouter()
const api = useApi()

const categoryOptions = computed(() =>
	categories.value.map(category => ({
		value: category.id,
		label: category.name
	}))
)

onMounted(async () => {
	try {
		categories.value = await api<Category[]>('/categories')
	} catch (error) {
		console.error('Error loading categories:', error)
	}
})

const createProduct = async () => {
	loading.value = true

	try {
		await api('/products', {
			method: 'POST',
			body: {
				...form,
				price: parseFloat(form.price.toString()),
				quantity: parseInt(form.quantity.toString())
			}
		})

		await router.push('/')
	} catch (error) {
		console.error('Error creating product:', error)
	} finally {
		loading.value = false
	}
}
</script>