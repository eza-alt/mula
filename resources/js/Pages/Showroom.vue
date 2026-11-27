<script setup>
import { Head, Link } from '@inertiajs/vue3';
import ApplicationLogo from '@/Components/ApplicationLogo.vue';
</script>

<template>
    <Head title="Showroom" />

    <div class="min-h-screen bg-gray-100">

        <nav class="bg-white shadow p-5">
            <div class="max-w-6xl mx-auto flex justify-between items-center">

                <ApplicationLogo />

                <div class="flex gap-6 items-center">
                    <Link href="/contact-us" class="text-gray-600 hover:text-blue-600">
                        Contact Us
                    </Link>

                    <Link href="/showroom" class="text-blue-600 font-semibold">
                        Showroom
                    </Link>
                </div>

            </div>
        </nav>

        <main class="max-w-6xl mx-auto py-16 px-6">

            <h2 class="text-4xl font-bold mb-4">
                Welcome to Our Showroom
            </h2>

            <p class="text-gray-600 mb-10">
                Explore our available products and collections.
            </p>

            <div class="grid md:grid-cols-3 gap-6">

                <div class="bg-white p-6 rounded-xl shadow hover:shadow-lg transition">
                    <h3 class="text-xl font-bold mb-2">Product One</h3>
                    <p class="text-gray-600">
                        Discover our first featured product.
                    </p>
                </div>

                <div class="bg-white p-6 rounded-xl shadow hover:shadow-lg transition">
                    <h3 class="text-xl font-bold mb-2">Product Two</h3>
                    <p class="text-gray-600">
                        Discover our second featured product.
                    </p>
                </div>

                <div class="bg-white p-6 rounded-xl shadow hover:shadow-lg transition">
                    <h3 class="text-xl font-bold mb-2">Product Three</h3>
                    <p class="text-gray-600">
                        Discover our third featured product.
                    </p>
                </div>

            </div>

            <Link
                href="/contact-us"
                class="inline-block mt-10 bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-lg"
            >
                Contact Us
            </Link>

        </main>
    </div>
</template>
