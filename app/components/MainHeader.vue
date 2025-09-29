<script setup lang="ts">
import type { NavigationMenuItem } from '@nuxt/ui'

const route = useRoute()
const { isAuthenticated } = useAuth()

const navItems = computed<{ left: NavigationMenuItem[]; right: NavigationMenuItem[] }>(() => {
  const leftItems = [
    {
      label: 'Main',
      to: '/',
      active: route.path === '/'
    },
    {
      label: 'Stores',
      to: '/stores',
      active: route.path.startsWith('/stores')
    },
    {
      label: 'Products',
      to: '/products',
      active: route.path.startsWith('/products')
    },
  ]

  const rightItems = isAuthenticated.value 
    ? [
        {
          label: 'Profile',
          to: '/profile',
          active: route.path.startsWith('/profile')
        },
        {
          label: 'Logout',
          to: '/auth/logout'
        },
      ]
    : [
        {
          label: 'Auth',
          to: '/auth/login',
          active: route.path.startsWith('/auth')
        },
      ]

  return {
    left: leftItems,
    right: rightItems
  }
})
</script>

<template>
  <UHeader>
    <UNavigationMenu :items="navItems.left" />
    
    <template #right>
      <UColorModeButton />
      <UNavigationMenu :items="navItems.right" />
    </template>
  </UHeader>
</template>