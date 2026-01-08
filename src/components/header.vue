<template>
    <header class="fixed top-0 left-0 w-full bg-[#F7F9F6] border-b border-[#E5ECE8] z-50">

        <div class="mx-auto max-w-7xl px-6 h-20 flex items-center justify-between">
            <!-- Logo -->
            <div class="font-serif text-xl font-semibold text-foreground text-[#2F4F3E]">
                Dra. Helena Martins
            </div>

            <!-- Desktop -->
            <div class="hidden md:flex items-center gap-8">
                <nav class="flex items-center gap-6 text-base text-[#5F7F70]">
                    <a href="#sobre" class="hover:text-[#2F4F3E] transition">Sobre</a>
                    <a href="#servicos" class="hover:text-[#2F4F3E] transition">Serviços</a>
                    <a href="#como-funciona" class="hover:text-[#2F4F3E] transition">Como funciona</a>
                    <a href="#depoimentos" class="hover:text-[#2F4F3E] transition">Depoimentos</a>
                </nav>
                <button @click="modalOpen = true"
                    class="flex items-center gap-2 rounded-xl bg-[#3F6B55] px-5 py-2.5 text-sm font-medium text-white hover:bg-[#355C49] transition">
                    <ChatIcon class="w-4 h-4" />
                    <span>Agendar</span>
                </button>
            </div>

            <!-- Mobile: Botão hamburguer / Close -->
            <button @click="menuOpen = !menuOpen" class="md:hidden flex justify-center items-center"
                aria-label="Abrir menu">
                <template v-if="!menuOpen">
                    <MenuIcon class="w-6 h-6" />
                </template>
                <template v-else>
                    <CloseIcon class="w-6 h-6" />
                </template>
            </button>
        </div>

        <!-- Mobile Menu -->
        <transition name="fade-slide">
            <div v-if="menuOpen" class="md:hidden bg-[#F7F9F6] border-t border-[#E5ECE8]">
                <nav class="flex flex-col px-6 py-6 gap-5 text-[#2F4F3E]">
                    <a @click="closeMenu" href="#sobre">Sobre</a>
                    <a @click="closeMenu" href="#servicos">Serviços</a>
                    <a @click="closeMenu" href="#como-funciona">Como funciona</a>
                    <a @click="closeMenu" href="#depoimentos">Depoimentos</a>

                     <button @click="modalOpen = true"
                        class="mt-4 flex items-center justify-center gap-2 rounded-full bg-[#3F6B55] px-6 py-3 text-white font-medium">
                        <ChatIcon class="w-4 h-4" />
                        <span>Agendar uma conversa</span>
                    </button>

                </nav>
            </div>
        </transition>
        <Modalexemple :open="modalOpen"
        @close="modalOpen = false" />
        

    </header>

</template>

<script setup lang="ts">
import { ref } from 'vue'
import ChatIcon from './icons/chatIcon.vue';
import MenuIcon from './icons/menuIcon.vue';
import CloseIcon from './icons/closeIcon.vue';
import Modalexemple from './modalexemple.vue';


const menuOpen = ref(false)
const modalOpen = ref(false)

function closeMenu() {
    menuOpen.value = false
}
</script>

<style scoped>
/* Fade + slide menu */
.fade-slide-enter-active {
    transition: opacity 0.5s ease, transform 0.5s ease;
}

.fade-slide-leave-active {
    transition: opacity 0.3s ease, transform 0.3s ease;
}

.fade-slide-enter-from {
    opacity: 0;
    transform: translateY(-20px);
}

.fade-slide-enter-to {
    opacity: 1;
    transform: translateY(0);
}

.fade-slide-leave-from {
    opacity: 1;
    transform: translateY(0);
}

.fade-slide-leave-to {
    opacity: 0;
    transform: translateY(-20px);
}
</style>
