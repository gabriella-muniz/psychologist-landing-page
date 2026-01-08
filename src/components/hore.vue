<template>
  <section class="w-full bg-[#F7F9F6]">
    <div class="mx-auto max-w-7xl px-6 py-16 grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">

      <!-- TEXTO -->
      <div class="order-2 lg:order-1 text-center lg:text-left flex flex-col items-center lg:items-start">

        <p class="text-base uppercase tracking-widest text-[#7A9B8B] mb-4">
          Dra. Helena Martins — Psicóloga Clínica
        </p>

        <h1 class="text-4xl md:text-6xl font-serif text-[#2F4F3E] leading-tight mb-6 max-w-xl">
          Cuidar da sua saúde emocional é um
          <span class="italic text-[#5E7F6F]">ato de coragem</span>.
        </h1>

        <p class="text-[#4A6A5A] text-lg leading-relaxed mb-8 max-w-xl">
          A psicoterapia é um espaço seguro para você se conhecer melhor,
          ressignificar experiências e desenvolver ferramentas para lidar com
          os desafios da vida com mais leveza e consciência.
        </p>

        <!-- BOTÕES -->
        <div class="flex flex-col lg:flex-row gap-4 w-full lg:w-auto">

           <button @click="modalOpen = true"
            class="flex items-center gap-3 justify-center rounded-xl bg-[#2F4F3E] px-8 py-4 text-white text-lg font-medium hover:bg-[#274235] transition w-full lg:w-auto">
            <ChatIcon class="w-6 h-6" />
            <span>Agendar uma conversa</span>
           </button>

          <a href="#sobre"
            class="rounded-xl bg-[#E6EFEA] px-8 py-4 text-[#2F4F3E] text-lg font-medium hover:bg-[#D9E6DF] transition w-full lg:w-auto">
            Conhecer mais
          </a>
        </div>
      </div>

      <!-- IMAGEM -->
      <div class="relative flex justify-center order-1 lg:order-2">
        <div class="rounded-3xl overflow-hidden shadow-lg bg-white p-3">
          <img :src="helena" alt="Dra. Helena Martins" class="rounded-2xl object-cover w-full max-w-md" />
        </div>

        <div class="absolute bottom-6 left-6 bg-white px-4 py-2 rounded-xl shadow text-sm text-[#2F4F3E]">
          <strong>+10 anos</strong><br />
          de experiência
        </div>
      </div>

    </div>
    <Modalexemple :open="modalOpen"
        @close="modalOpen = false" />
  </section>
</template>

<script setup>
import { ref } from 'vue'

import ChatIcon from './icons/chatIcon.vue'
import helena from '../assets/helena.png'
import Modalexemple from './modalexemple.vue';

const modalOpen = ref(false)
</script>
