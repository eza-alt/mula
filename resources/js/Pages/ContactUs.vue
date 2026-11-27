<script setup>
import { Head, Link } from '@inertiajs/vue3';
</script>

<template>
    <Head title="Contact Us" />

    <div class="min-h-screen bg-gray-100">

        <!-- Navigation Bar -->
        <nav class="bg-blue-700 text-white shadow">
            <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">

                <h1 class="text-xl font-bold">
                    DC3 Prelim Activity
                </h1>

                <div class="flex gap-6">
                    <Link href="/contact-us" class="font-semibold">
                        Contact Us
                    </Link>

                    <Link href="/showroom">
                        Showroom
                    </Link>

                    <Link href="/login">
                        Login
                    </Link>
                </div>

            </div>
        </nav>

        <!-- Contact Us Content -->
        <div class="max-w-3xl mx-auto mt-12 px-6">

            <div class="bg-white p-8 rounded-lg shadow">

                <h2 class="text-3xl font-bold text-gray-800 mb-4">
                    Contact Us
                </h2>

                <p class="text-gray-600 mb-6">
                    Welcome to our website! We are happy to assist you.
                    Feel free to contact us using the information below.
                </p>

                <div class="space-y-4">

                    <div>
                        <h3 class="font-bold text-gray-800">Email</h3>
                        <p class="text-gray-600">
                            example@gmail.com
                        </p>
                    </div>

                    <div>
                        <h3 class="font-bold text-gray-800">Phone</h3>
                        <p class="text-gray-600">
                            09123456789
                        </p>
                    </div>

                    <div>
                        <h3 class="font-bold text-gray-800">Address</h3>
                        <p class="text-gray-600">
                            Bohol, Philippines
                        </p>
                    </div>

                </div>

            </div>

        </div>

    </div>
</template>
