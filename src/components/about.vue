<template>
  <section id="sobre" class="w-full bg-white py-20 px-6">
    <div class="max-w-5xl mx-auto text-center">

      <!-- SUBTÍTULO -->
      <p class="uppercase tracking-[0.2em] text-[#7A9B8B] text-sm mb-3">
        Sobre
      </p>

      <!-- TÍTULO -->
      <h2 class="text-4xl md:text-5xl font-serif text-[#2F4F3E] mb-6">
        Conheça a Dra. Helena Martins
      </h2>

      <!-- TEXTO PRINCIPAL -->
      <p class="text-[#4A6A5A] text-lg leading-relaxed max-w-3xl mx-auto mb-12">
        Psicóloga clínica com mais de 10 anos de experiência, especializada em
        psicoterapia para adultos. Minha abordagem integra diferentes
        perspectivas teóricas, sempre respeitando a individualidade de cada pessoa.
      </p>

      <!-- BLOCO DESTACADO -->
      <div
        class="bg-[#FBF8F2] rounded-3xl shadow-sm p-8 md:p-12 text-left text-[#4A6A5A] text-lg leading-relaxed max-w-4xl mx-auto">
        <p class="mb-6">
          Acredito que cada pessoa carrega em si a capacidade de transformação.
          Meu papel como psicóloga é caminhar ao seu lado nesse processo, oferecendo um espaço de escuta atenta e livre
          de julgamentos, onde você possa se reconectar consigo mesmo e descobrir novos caminhos.
        </p>

        <p>
          Graduada pela Universidade de São Paulo (USP) e com especialização em
          Psicoterapia Psicanalítica, atuo em consultório particular e também
          ofereço atendimento online para todo o Brasil.
        </p>
      </div>
    </div>

    <!-- PILARES -->
    <div class="max-w-6xl mx-auto mt-20 grid grid-cols-1 md:grid-cols-3 gap-12 text-center">

      <!-- Card 1 -->
      <div class="flex flex-col items-center">
        <div class="w-16 h-16 rounded-2xl bg-[#E6EFEA] flex items-center justify-center mb-4">
          <HeartIcon />
        </div>
        <h3 class="text-2xl font-serif text-[#2F4F3E] mb-2 font-bold">
          Acolhimento
        </h3>
        <p class="text-[#4A6A5A] text-sm md:text-sm leading-snug max-w-[220px] min-h-[48px] mx-auto">
          Ambiente seguro e sem julgamentos para você se expressar livremente.
        </p>

      </div>

      <!-- Card 2 -->
      <div class="flex flex-col items-center">
        <div class="w-16 h-16 rounded-2xl bg-[#E6EFEA] flex items-center justify-center mb-4">
          <EticIcon />
        </div>
        <h3 class="text-2xl font-serif text-[#2F4F3E] mb-2 font-bold">
          Ética Profissional
        </h3>
        <p class="text-[#4A6A5A] text-sm md:text-sm leading-snug max-w-[220px] min-h-[48px] mx-auto">
          Sigilo absoluto e respeito às suas particularidades e ritmo
        </p>

      </div>

      <!-- Card 3 -->
      <div class="flex flex-col items-center">
        <div class="w-16 h-16 rounded-2xl bg-[#E6EFEA] flex items-center justify-center mb-4">
          <RoseIcon />
        </div>
        <h3 class="text-2xl font-serif text-[#2F4F3E] mb-2 font-bold">
          Escuta Ativa
        </h3>
        <p class="text-[#4A6A5A] text-sm md:text-sm leading-snug max-w-[220px] min-h-[48px] mx-auto">
          Atenção genuína às suas necessidades e história de vida
        </p>

      </div>

    </div>
  </section>
</template>

<script setup>
import EticIcon from './icons/eticIcon.vue';
import HeartIcon from './icons/heartIcon.vue';
import RoseIcon from './icons/roseIcon.vue';

</script>
