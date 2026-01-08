<script setup>
import { ref } from 'vue'
import ChatIcon from './icons/chatIcon.vue';
import ReceptionIcon from './icons/receptionIcon.vue';
import Modalexemple from './modalexemple.vue';

const modalOpen = ref(false)


</script>

<template>
    <section class="min-h-screen bg-[#FAF8F5] flex flex-col items-center justify-center text-center px-4">
        <div class="bg-[#E0EBE6] p-6 rounded-full">
            <reception-icon class="w-8 h-8 text-[#4A6A5A]" />
        </div>


        <h1 class="mt-6 mb-4 text-3xl md:text-5xl font-serif font-medium leading-tight text-[#1F3D33]">
            Você não precisa enfrentar <br />
            <span class="italic text-[#3F6F5C]">
                tudo sozinho(a).
            </span>
        </h1>

        <p class="max-w-xl text-lg leading-relaxed text-[#5F6F68] mb-8">
            O primeiro passo para cuidar de si é permitir-se pedir ajuda.
            Estou aqui para caminhar ao seu lado nessa jornada de
            autoconhecimento e cuidado emocional.
        </p>

         <button @click="modalOpen = true"
            class="inline-flex items-center justify-center rounded-xl bg-[#3F6F5C] px-7 py-3 text-lg font-medium text-white transition hover:bg-[#355F4F] hover:-translate-y-0.5">
            <ChatIcon class="w-6 h-6 text-white mr-3" />
            Agendar uma conversa no WhatsApp
         </button>

        <p class="mt-5 text-sm text-[#7A8B84]">
            Atendimento presencial em São Paulo e online para todo o Brasil.
        </p>

        <modalexemple :open="modalOpen"
        @close="modalOpen = false" />
    </section>
</template>
