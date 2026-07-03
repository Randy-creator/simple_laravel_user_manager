<template>
    <AppLayout>
        <div class="max-w-md mx-auto">
            <!-- Breadcrumb -->
            <div class="flex items-center gap-2 text-xs text-gray-400 mb-8">
                <Link href="/users" class="hover:text-gray-700 transition">utilisateurs</Link>
                <svg width="12" height="12" viewBox="0 0 12 12" fill="none">
                    <path d="M4 2l4 4-4 4" stroke="currentColor" stroke-width="1.3" stroke-linecap="round"
                        stroke-linejoin="round" />
                </svg>
                <span class="text-gray-700">modifier</span>
            </div>

            <!-- User preview -->
            <div class="flex items-center gap-3 mb-6">
                <div
                    class="w-10 h-10 rounded-lg bg-gray-900 flex items-center justify-center text-white text-xs font-semibold shrink-0">
                    {{ initials(user.name) }}
                </div>
                <div>
                    <p class="text-sm font-medium text-gray-900">{{ user.name }}</p>
                    <p class="text-xs text-gray-400">{{ user.email }}</p>
                </div>
                <div
                    class="ml-auto flex items-center gap-1.5 text-xs text-green-600 bg-green-50 px-2.5 py-1 rounded-full">
                    <div class="w-1.5 h-1.5 rounded-full bg-green-400"></div>
                    actif
                </div>
            </div>

            <h1 class="text-xl font-semibold text-gray-900 mb-6">modifier l'utilisateur</h1>

            <div class="bg-white rounded-xl border border-gray-200/80 p-6 space-y-4">

                <!-- Name -->
                <div>
                    <label class="block text-xs text-gray-500 mb-1.5">nom complet</label>
                    <input v-model="form.name" type="text"
                        class="w-full border border-gray-200 rounded-lg px-3.5 py-2.5 text-sm text-gray-900 focus:outline-none focus:ring-1 focus:ring-gray-900 focus:border-gray-900 transition" />
                    <p v-if="form.errors.name" class="flex items-center gap-1 text-red-500 text-xs mt-1.5">
                        <svg width="11" height="11" viewBox="0 0 12 12" fill="none">
                            <circle cx="6" cy="6" r="5" stroke="currentColor" stroke-width="1.3" />
                            <path d="M6 3.5v3M6 8.5v.5" stroke="currentColor" stroke-width="1.3"
                                stroke-linecap="round" />
                        </svg>
                        {{ form.errors.name }}
                    </p>
                </div>

                <!-- Email -->
                <div>
                    <label class="block text-xs text-gray-500 mb-1.5">adresse email</label>
                    <input v-model="form.email" type="email"
                        class="w-full border border-gray-200 rounded-lg px-3.5 py-2.5 text-sm text-gray-900 focus:outline-none focus:ring-1 focus:ring-gray-900 focus:border-gray-900 transition" />
                    <p v-if="form.errors.email" class="flex items-center gap-1 text-red-500 text-xs mt-1.5">
                        <svg width="11" height="11" viewBox="0 0 12 12" fill="none">
                            <circle cx="6" cy="6" r="5" stroke="currentColor" stroke-width="1.3" />
                            <path d="M6 3.5v3M6 8.5v.5" stroke="currentColor" stroke-width="1.3"
                                stroke-linecap="round" />
                        </svg>
                        {{ form.errors.email }}
                    </p>
                </div>

                <!-- Password -->
                <div>
                    <label class="block text-xs text-gray-500 mb-1.5">
                        nouveau mot de passe
                        <span class="text-gray-300 ml-1">(optionnel)</span>
                    </label>
                    <input v-model="form.password" type="password" placeholder="laisser vide pour ne pas changer"
                        class="w-full border border-gray-200 rounded-lg px-3.5 py-2.5 text-sm text-gray-900 placeholder-gray-300 focus:outline-none focus:ring-1 focus:ring-gray-900 focus:border-gray-900 transition" />
                    <p v-if="form.errors.password" class="flex items-center gap-1 text-red-500 text-xs mt-1.5">
                        <svg width="11" height="11" viewBox="0 0 12 12" fill="none">
                            <circle cx="6" cy="6" r="5" stroke="currentColor" stroke-width="1.3" />
                            <path d="M6 3.5v3M6 8.5v.5" stroke="currentColor" stroke-width="1.3"
                                stroke-linecap="round" />
                        </svg>
                        {{ form.errors.password }}
                    </p>
                </div>

                <!-- Actions -->
                <div class="border-t border-gray-100 pt-2 flex gap-3">
                    <Link href="/users"
                        class="flex-1 text-center border border-gray-200 text-gray-500 hover:border-gray-300 hover:text-gray-700 text-xs font-medium py-2.5 rounded-lg transition">
                        annuler
                    </Link>
                    <button @click="submit" :disabled="form.processing"
                        class="flex-1 flex items-center justify-center gap-2 bg-gray-900 hover:bg-gray-700 disabled:opacity-40 text-white text-xs font-medium py-2.5 rounded-lg transition">
                        <svg v-if="!form.processing" width="11" height="11" viewBox="0 0 12 12" fill="none">
                            <path d="M2 6.5l3 3 5-5.5" stroke="white" stroke-width="1.6" stroke-linecap="round"
                                stroke-linejoin="round" />
                        </svg>
                        {{ form.processing ? 'sauvegarde...' : 'sauvegarder' }}
                    </button>
                </div>
            </div>
        </div>
    </AppLayout>
</template>

<script setup>
import { Link, useForm } from '@inertiajs/vue3'
import AppLayout from '@/Layouts/AppLayout.vue'

const props = defineProps({ user: Object })

const initials = (name) =>
    name.split(' ').map(w => w[0]).join('').toUpperCase().slice(0, 2)

const form = useForm({
    name: props.user.name,
    email: props.user.email,
    password: '',
})

const submit = () => form.patch(`/users/${props.user.id}`)
</script>