<template>
    <AppLayout>
        <!-- Header -->
        <div class="mb-8">
            <p class="text-xs text-gray-400 mb-1 tracking-widest uppercase">dashboard</p>
            <h1 class="text-2xl font-semibold text-gray-900">Utilisateurs</h1>
        </div>

        <!-- Stats row -->
        <div class="grid grid-cols-3 gap-4 mb-8">
            <div class="bg-white rounded-xl border border-gray-200/80 px-5 py-4">
                <p class="text-xs text-gray-400 mb-1">total</p>
                <p class="text-2xl font-semibold text-gray-900">{{ users.length }}</p>
            </div>
            <div class="bg-white rounded-xl border border-gray-200/80 px-5 py-4">
                <p class="text-xs text-gray-400 mb-1">actifs</p>
                <p class="text-2xl font-semibold text-green-600">{{ users.length }}</p>
            </div>
            <div class="bg-white rounded-xl border border-gray-200/80 px-5 py-4">
                <p class="text-xs text-gray-400 mb-1">résultats</p>
                <p class="text-2xl font-semibold text-gray-900">{{ filtered.length }}</p>
            </div>
        </div>

        <!-- Search bar -->
        <div class="bg-white rounded-xl border border-gray-200/80 px-4 py-3 mb-6 flex items-center gap-3">
            <svg width="15" height="15" viewBox="0 0 16 16" fill="none" class="text-gray-400 shrink-0">
                <circle cx="7" cy="7" r="4.5" stroke="currentColor" stroke-width="1.4" />
                <path d="M10.5 10.5L14 14" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" />
            </svg>
            <input v-model="search" type="text" placeholder="rechercher par nom ou email..."
                class="flex-1 text-sm text-gray-800 bg-transparent focus:outline-none placeholder-gray-300" />
            <span v-if="search" @click="search = ''" class="text-xs text-gray-400 hover:text-gray-600 cursor-pointer">
                effacer
            </span>
        </div>

        <!-- Empty state -->
        <div v-if="filtered.length === 0" class="bg-white rounded-xl border border-gray-200/80 py-20 text-center">
            <div class="w-12 h-12 bg-gray-100 rounded-xl flex items-center justify-center mx-auto mb-4">
                <svg width="22" height="22" viewBox="0 0 22 22" fill="none">
                    <path d="M4 17c0-3.314 3.134-6 7-6s7 2.686 7 6" stroke="#9CA3AF" stroke-width="1.5"
                        stroke-linecap="round" />
                    <circle cx="11" cy="7" r="3.5" stroke="#9CA3AF" stroke-width="1.5" />
                </svg>
            </div>
            <p class="text-sm font-medium text-gray-900 mb-1">aucun utilisateur trouvé</p>
            <p class="text-xs text-gray-400 mb-5">créez votre premier utilisateur pour commencer</p>
            <Link href="/users/create"
                class="inline-flex items-center gap-2 bg-gray-900 text-white text-xs font-medium px-4 py-2.5 rounded-lg hover:bg-gray-700 transition">
                <svg width="11" height="11" viewBox="0 0 12 12" fill="none">
                    <path d="M6 1v10M1 6h10" stroke="white" stroke-width="1.6" stroke-linecap="round" />
                </svg>
                créer un utilisateur
            </Link>
        </div>

        <!-- Cards grid -->
        <div v-else class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
            <div v-for="user in filtered" :key="user.id"
                class="bg-white rounded-xl border border-gray-200/80 p-5 flex flex-col gap-4 hover:border-gray-300 hover:shadow-sm transition-all duration-200 group">
                <!-- Top row -->
                <div class="flex items-start justify-between">
                    <div class="flex items-center gap-3">
                        <div
                            class="w-10 h-10 rounded-lg bg-gray-900 flex items-center justify-center text-white text-xs font-semibold shrink-0">
                            {{ initials(user.name) }}
                        </div>
                        <div class="min-w-0">
                            <p class="text-sm font-medium text-gray-900 truncate leading-tight">{{ user.name }}</p>
                            <p class="text-xs text-gray-400 truncate mt-0.5">{{ user.email }}</p>
                        </div>
                    </div>
                    <div class="w-1.5 h-1.5 rounded-full bg-green-400 mt-1 shrink-0" title="actif"></div>
                </div>

                <!-- Meta -->
                <div class="flex items-center gap-1.5 text-xs text-gray-400 border-t border-gray-100 pt-3">
                    <svg width="12" height="12" viewBox="0 0 14 14" fill="none">
                        <rect x="1" y="2.5" width="12" height="10" rx="2" stroke="currentColor" stroke-width="1.3" />
                        <path d="M1 6h12" stroke="currentColor" stroke-width="1.3" />
                        <path d="M4.5 1v3M9.5 1v3" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" />
                    </svg>
                    <span>{{ formatDate(user.created_at) }}</span>
                    <span class="ml-auto text-gray-300">#{{ user.id }}</span>
                </div>

                <!-- Actions -->
                <div class="flex gap-2">
                    <Link :href="`/users/${user.id}/edit`"
                        class="flex-1 flex items-center justify-center gap-1.5 border border-gray-200 text-gray-600 hover:border-gray-900 hover:text-gray-900 text-xs font-medium py-2 rounded-lg transition">
                        <svg width="12" height="12" viewBox="0 0 14 14" fill="none">
                            <path d="M9.5 2.5l2 2L4 12H2v-2L9.5 2.5z" stroke="currentColor" stroke-width="1.3"
                                stroke-linejoin="round" />
                        </svg>
                        modifier
                    </Link>
                    <button @click="destroy(user.id)"
                        class="flex-1 flex items-center justify-center gap-1.5 border border-gray-200 text-gray-400 hover:border-red-200 hover:text-red-500 hover:bg-red-50 text-xs font-medium py-2 rounded-lg transition">
                        <svg width="12" height="12" viewBox="0 0 14 14" fill="none">
                            <path d="M2 4h10M5 4V2.5h4V4M5.5 6.5v4M8.5 6.5v4M3 4l.7 7.5h6.6L11 4" stroke="currentColor"
                                stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round" />
                        </svg>
                        supprimer
                    </button>
                </div>
            </div>
        </div>
    </AppLayout>
</template>

<script setup>
import { ref, computed } from 'vue'
import { Link, router } from '@inertiajs/vue3'
import AppLayout from '@/Layouts/AppLayout.vue'

const props = defineProps({
    users: Array,
})

const search = ref('')

const filtered = computed(() =>
    props.users.filter(u =>
        u.name.toLowerCase().includes(search.value.toLowerCase()) ||
        u.email.toLowerCase().includes(search.value.toLowerCase())
    )
)

const initials = (name) =>
    name.split(' ').map(w => w[0]).join('').toUpperCase().slice(0, 2)

const formatDate = (date) =>
    new Date(date).toLocaleDateString('fr-FR', {
        day: '2-digit', month: 'short', year: 'numeric'
    })

const destroy = (id) => {
    if (confirm('Supprimer cet utilisateur ?')) {
        router.delete(`/users/${id}`)
    }
}
</script>