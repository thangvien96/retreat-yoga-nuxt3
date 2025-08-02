<script setup lang="ts">
import Footer from '~/components/mainLayout/Footer.vue';
import Header from '~/components/mainLayout/Header.vue';

</script>

<template>
    <div>
        <Header />

        <main>
            <slot />
        </main>

        <Footer />
    </div>
</template>