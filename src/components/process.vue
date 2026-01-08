<template>
  <section class="py-16 bg-[#F2F3F0] " id="como-funciona">
    <div class="max-w-7xl mx-auto px-6 text-center">
      <!-- Título e descrição -->
      <p class="text-sm text-[#5F7F70] uppercase mb-3">Processo</p>
      <h2 class="text-4xl md:text-5xl font-serif text-[#2F4F3E] mb-6 text-center">Como funciona</h2>
      <p class="text-[#4A6A5A] text-lg leading-relaxed max-w-3xl mx-auto mb-12">
        Dar o primeiro passo é mais simples do que você imagina. Veja como começar sua
        jornada de cuidado emocional.
      </p>

      <!-- Cards do processo -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-2 justify-items-center">


        <!-- Card 01 -->
        <div class="relative bg-[#FAF8F5] rounded-2xl p-8 pt-14 shadow-sm
           flex flex-col items-center text-center max-w-xs">
          <div class="absolute -top-5 left-1/2 -translate-x-1/2
             w-8 h-8 bg-[#3F6B55] text-white
             rounded-full flex items-center justify-center
             text-sm font-semibold ">
            01
          </div>

          <div class="bg-[#E5ECE8] rounded-xl p-4 mb-4">
            <ChatIcon class="w-8 h-8 text-[#4A6A5A]" />
          </div>

          <h3 class="font-semibold text-[#2F4F3E] mb-2">
            Entre em contato
          </h3>

          <p class="text-[#5F7F70] text-sm leading-relaxed">
            Envie uma mensagem pelo WhatsApp para tirar suas dúvidas iniciais.
          </p>
        </div>

        <!-- Card 02 -->
        <div class="relative bg-[#FAF8F5] rounded-2xl p-8 pt-14 shadow-sm
           flex flex-col items-center text-center max-w-xs">
          <div class="absolute -top-5 left-1/2 -translate-x-1/2
             w-8 h-8 bg-[#3F6B55] text-white
             rounded-full flex items-center justify-center
             text-sm font-semibold">
            02
          </div>

          <div class="bg-[#E5ECE8] rounded-xl p-4 mb-4">
            <CalendarIcon class="w-8 h-8 text-[#4A6A5A]" />
          </div>

          <h3 class="font-semibold text-[#2F4F3E] mb-2">
            Agende sua sessão
          </h3>

          <p class="text-[#5F7F70] text-sm leading-relaxed">
            Escolha o melhor horário para sua primeira conversa.
          </p>
        </div>

        <!-- Card 03 -->
        <div class="relative bg-[#FAF8F5] rounded-2xl p-8 pt-14 shadow-sm
           flex flex-col items-center text-center max-w-xs">
          <div class="absolute -top-5 left-1/2 -translate-x-1/2
             w-8 h-8 bg-[#3F6B55] text-white
             rounded-full flex items-center justify-center
             text-sm font-semibold">
            03
          </div>

          <div class="bg-[#E5ECE8] rounded-xl p-4 mb-4">
            <HeartIcon class="w-8 h-8 text-[#4A6A5A]" />
          </div>

          <h3 class="font-semibold text-[#2F4F3E] mb-2">
            Inicie o acompanhamento
          </h3>

          <p class="text-[#5F7F70] text-sm leading-relaxed">
            Comece sua jornada de autoconhecimento e cuidado emocional.
          </p>
        </div>

      </div>

    </div>
  </section>
</template>

<script setup>
import CalendarIcon from './icons/calendarIcon.vue';
import ChatIcon from './icons/chatIcon.vue'
import HeartIcon from './icons/heartIcon.vue'
</script>
