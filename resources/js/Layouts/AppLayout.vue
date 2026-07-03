<template>
    <div class="min-h-screen bg-[#F7F7F5]" style="font-family: 'JetBrains Mono', monospace;">
        <header
            class="bg-white border-b border-gray-200/80 px-8 py-4 flex items-center justify-between sticky top-0 z-10 backdrop-blur-sm">
            <div class="flex items-center gap-2">
                <svg width="22" height="22" viewBox="0 0 22 22" fill="none">
                    <rect width="22" height="22" rx="6" fill="#18181B" />
                    <path d="M6 11h10M11 6v10" stroke="white" stroke-width="1.8" stroke-linecap="round" />
                </svg>
                <span class="text-sm font-600 text-gray-900 tracking-tight">user_manager</span>
            </div>

            <nav class="flex items-center gap-6">
                <Link href="/users"
                    class="text-xs text-gray-500 hover:text-gray-900 transition flex items-center gap-1.5">
                    <svg width="14" height="14" viewBox="0 0 16 16" fill="none">
                        <path d="M2 12c0-2.21 2.686-4 6-4s6 1.79 6 4" stroke="currentColor" stroke-width="1.4"
                            stroke-linecap="round" />
                        <circle cx="8" cy="5" r="2.5" stroke="currentColor" stroke-width="1.4" />
                    </svg>
                    utilisateurs
                </Link>
                <Link href="/users/create"
                    class="bg-gray-900 hover:bg-gray-700 text-white text-xs font-medium px-3.5 py-2 rounded-lg transition flex items-center gap-1.5">
                    <svg width="12" height="12" viewBox="0 0 12 12" fill="none">
                        <path d="M6 1v10M1 6h10" stroke="white" stroke-width="1.6" stroke-linecap="round" />
                    </svg>
                    nouveau
                </Link>
            </nav>
        </header>

        <main class="max-w-6xl mx-auto px-8 py-10">
            <slot />
        </main>
    </div>
</template>

<script setup>
import { Link } from '@inertiajs/vue3'
</script>