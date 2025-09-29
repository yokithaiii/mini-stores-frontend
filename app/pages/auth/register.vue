<script setup lang="ts">
import * as v from 'valibot'
import type { FormError, FormSubmitEvent, FormErrorEvent } from '@nuxt/ui'
import { log } from 'console'

const auth = useAuth()
const router = useRouter()
const toast = useToast()

// Состояние степпера
const currentStep = ref(0)

// Данные для каждого шага
const phoneState = reactive({
	phone: '' as string
})

const codeState = reactive({
	code: [] as number[]
})

const registerState = reactive({
	firstName: '' as string,
	lastName: '' as string,
	avatar: null as File | null,
	password: '' as string
})

const showPassword = ref(false)
const isLoading = ref(false)

const phoneSchema = v.object({
	phone: v.pipe(
		v.string('Номер телефона должен быть строкой'),
		v.minLength(10, 'Номер телефона должен содержать минимум 10 символов')
	)
})

const codeSchema = v.object({
	code: v.pipe(
		v.array(v.number('Код должен быть числом')),
		v.minLength(4, 'Код должен содержать 4 символов'),
		v.maxLength(4, 'Код должен содержать 4 символов')
	)
})

const registerSchema = v.object({
	firstName: v.pipe(
		v.string('Имя должно быть строкой'),
		v.minLength(2, 'Имя должно содержать минимум 2 символа')
	),
	lastName: v.pipe(
		v.string('Фамилия должна быть строкой'),
		v.minLength(2, 'Фамилия должна содержать минимум 2 символа')
	),
	password: v.pipe(
		v.string('Пароль должен быть строкой'),
		v.minLength(8, 'Пароль должен содержать минимум 8 символов')
	)
})

const validatePhone = (state: any): FormError[] => {
	const errors = []
	if (!state.phone) errors.push({ name: 'phone', message: 'Обязательное поле' })
	return errors
}

const validateCode = (state: any): FormError[] => {
	const errors = []
	if (!state.code) errors.push({ name: 'code', message: 'Обязательное поле' })
	return errors
}

const validateRegister = (state: any): FormError[] => {
	const errors = []
	if (!state.firstName) errors.push({ name: 'firstName', message: 'Обязательное поле' })
	if (!state.lastName) errors.push({ name: 'lastName', message: 'Обязательное поле' })
	return errors
}

function onError(event: FormErrorEvent) {
	if (event?.errors?.[0]?.id) {
		const element = document.getElementById(event.errors[0].id)
		element?.focus()
		element?.scrollIntoView({ behavior: 'smooth', block: 'center' })
	}
}

async function handlePhoneSubmit() {
	isLoading.value = true
	try {
		const phoneData = {
			phone: phoneState.phone
		}
		await auth.registerSendCode(phoneData)
		currentStep.value = 1
		toast.add({
			title: 'Код отправлен!',
			description: 'Проверьте ваши сообщения',
			color: 'success'
		})
	} catch (error: any) {
		toast.add({
			title: 'Ошибка',
			description: error.data?.error || 'Не удалось отправить код',
			color: 'error'
		})
	} finally {
		isLoading.value = false
	}
}

async function handleCodeSubmit() {
	isLoading.value = true
	try {
		const codeString = codeState.code.join('')
		await auth.registerConfirmCode(codeString)

		currentStep.value = 2
		toast.add({
			title: 'Код подтвержден!',
			color: 'success'
		})
	} catch (error: any) {
		toast.add({
			title: 'Ошибка',
			description: error.data?.error || 'Неверный код',
			color: 'error'
		})

		codeState.code = []
	} finally {
		isLoading.value = false
	}
}

async function handleRegisterSubmit() {
	isLoading.value = true
	try {
		const registerData = {
			firstname: registerState.firstName,
			lastname: registerState.lastName,
			password: registerState.password,
		};

		await auth.register(registerData)

		toast.add({
			title: 'Регистрация успешна!',
			color: 'success'
		})
		await router.push('/')
	} catch (error: any) {
		toast.add({
			title: 'Ошибка регистрации',
			description: error.data?.error || 'Что-то пошло не так',
			color: 'error'
		})
	} finally {
		isLoading.value = false
	}
}

const stepperItems = ref([
	{
		title: 'Номер телефона',
		description: 'Отправим код на номер',
		icon: 'i-lucide-phone'
	},
	{
		title: 'Подтверждение',
		description: 'Введите код из СМС',
		icon: 'i-lucide-message-square'
	},
	{
		title: 'Регистрация',
		description: 'Заполните данные',
		icon: 'i-lucide-user'
	},
])
</script>

<template>
	<UCard variant="subtle" class="max-w-md mx-auto">
		<template #header>
			<h1 class="text-2xl font-bold text-center">Регистрация</h1>
			<UStepper :items="stepperItems" :model-value="currentStep" class="mt-4" disabled size="sm" />
		</template>

		<UForm v-if="currentStep === 0" :schema="phoneSchema" :state="phoneState" :validate="validatePhone"
			@submit="handlePhoneSubmit" @error="onError" class="space-y-4">
			<UFormField label="Номер телефона" name="phone">
				<UInput v-model="phoneState.phone" class="w-[100%]" type="tel" placeholder="+7 (999) 999-99-99"
					autocomplete="tel" />
			</UFormField>

			<UButton type="submit" :loading="isLoading" block size="lg">
				Получить код
			</UButton>
		</UForm>

		<UForm v-else-if="currentStep === 1" :schema="codeSchema" :state="codeState" :validate="validateCode"
			@submit="handleCodeSubmit" @error="onError" class="space-y-4">
			<UFormField label="Код подтверждения" name="code">
				<UPinInput v-model="codeState.code" class="w-[100%] justify-center" :length="4" type="number"
					size="xl" />
			</UFormField>

			<div class="flex gap-2">
				<UButton variant="outline" @click="currentStep = 0" block>
					Назад
				</UButton>
				<UButton type="submit" :loading="isLoading" block>
					Подтвердить
				</UButton>
			</div>
		</UForm>

		<UForm v-else-if="currentStep === 2" :schema="registerSchema" :state="registerState"
			:validate="validateRegister" @submit="handleRegisterSubmit" @error="onError" class="space-y-4">
			<UFormField label="Имя" name="firstName">
				<UInput v-model="registerState.firstName" class="w-[100%]" placeholder="Введите ваше имя" />
			</UFormField>

			<UFormField label="Фамилия" name="lastName">
				<UInput v-model="registerState.lastName" class="w-[100%]" placeholder="Введите вашу фамилию" />
			</UFormField>

			<UFormField label="Пароль" name="password">
				<UInput v-model="registerState.password" class="w-[100%]" placeholder="Придумайте пароль" :type="showPassword ? 'text' : 'password'"
					:ui="{ trailing: 'pe-1' }">
					<template #trailing>
						<UButton color="neutral" variant="link" size="sm"
							:icon="showPassword ? 'i-lucide-eye-off' : 'i-lucide-eye'"
							:aria-label="showPassword ? 'Hide password' : 'Show password'" :aria-pressed="showPassword"
							aria-controls="password" @click="showPassword = !showPassword" />
					</template>
				</UInput>
			</UFormField>

			<div class="flex gap-2">
				<UButton variant="outline" @click="currentStep = 0" block>
					Назад
				</UButton>
				<UButton type="submit" :loading="isLoading" block>
					Зарегистрироваться
				</UButton>
			</div>
		</UForm>

		<div class="max-w-md mx-auto mt-4 text-center">
			<span class="text-sm">
				У меня есть аккаунт,
			</span>
			<NuxtLink class="text-sm text-blue-500 hover:text-blue-600 transition-colors" to="/auth/login">
				Войти
			</NuxtLink>
		</div>
	</UCard>
</template>