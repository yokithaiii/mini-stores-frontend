<script setup lang="ts">
import * as v from 'valibot'
import type { FormError, FormSubmitEvent, FormErrorEvent } from '@nuxt/ui'

const auth = useAuth()
const router = useRouter()
const toast = useToast()

type FormData = v.InferOutput<typeof schema>

const state = reactive({
	email: '',
	password: ''
})

const isLoading = ref(false)

const schema = v.object({
	email: v.pipe(
		v.string('Email должен быть строкой'),
		v.email('Email введен неверно')
	),
	password: v.pipe(
		v.string('Пароль должен быть строкой'),
		v.minLength(8, 'Пароль должен содержать как мининум 8 символов')
	)
})

const validate = (state: any): FormError[] => {
	const errors = []
	if (!state.email) errors.push({ name: 'email', message: 'Обязательное поле' })
	if (!state.password) errors.push({ name: 'password', message: 'Обязательное поле' })
	return errors
}

function onError(event: FormErrorEvent) {
	if (event?.errors?.[0]?.id) {
		const element = document.getElementById(event.errors[0].id)
		element?.focus()
		element?.scrollIntoView({ behavior: 'smooth', block: 'center' })
	}
}

async function onSubmit(event: FormSubmitEvent<FormData>) {
	isLoading.value = true

	try {
		await auth.loginByEmail(state.email, state.password)
		toast.add({
			title: 'Успешный вход!',
			color: 'success'
		})
		await router.push('/')
	} catch (error: any) {
		console.error('Login error:', error)
		toast.add({
			title: 'Ошибка входа',
			description: error.data?.message || 'Неверный email или пароль',
			color: 'error'
		})
	} finally {
		isLoading.value = false
	}
}
</script>

<template>
	<UCard variant="subtle" class="max-w-md mx-auto">
		<template #header>
			<h1 class="text-2xl font-bold">Авторизация</h1>
		</template>

		<UForm :schema="schema" :state="state" :validate="validate" @submit="onSubmit" @error="onError"
			class="space-y-4">
			<UFormField label="Email" name="email">
				<UInput v-model="state.email" class="w-[100%]" type="email" placeholder="Введите ваш email" />
			</UFormField>

			<UFormField label="Пароль" name="password">
				<UInput v-model="state.password" class="w-[100%]" type="password" placeholder="Введите ваш пароль" />
			</UFormField>

			<UButton type="submit" class="mb-2" :loading="isLoading" block size="lg">
				Войти
			</UButton>

			<div class="max-w-md mx-auto" >
				<span class="text-sm">
					У меня нет аккаунта, 
				</span>
				<NuxtLink class="text-sm text-blue-500 hover:text-blue-600 transition-colors" to="/auth/register">
					Зарегистрироваться
				</NuxtLink>
			</div>

		</UForm>

	</UCard>
</template>