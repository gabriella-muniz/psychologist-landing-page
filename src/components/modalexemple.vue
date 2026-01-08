<script setup>
defineProps({
  open: {
    type: Boolean,
    required: true,
  },
})

const emit = defineEmits(['close'])
</script>

<template>
  <transition name="fade">
    <div
      v-if="open"
      class="fixed inset-0 z-[60] flex items-center justify-center bg-black/50 px-4"
    >
      <div
        class="bg-white rounded-3xl max-w-md w-full p-6 text-center shadow-xl relative"
      >
        <!-- Botão fechar -->
        <button
          @click="emit('close')"
          class="absolute top-4 right-4 text-gray-400 hover:text-gray-600"
          aria-label="Fechar modal"
        >
          ✕
        </button>

        <!-- Imagem -->
        <img
          src="https://media.istockphoto.com/id/2027690301/pt/vetorial/backend-development-coding-and-programming-it-specialist-sit-and-write-code-on-a-laptop.jpg?s=612x612&w=0&k=20&c=iODn7MtnCtGAmxJCjKl5zaFrAH1PPwRWabJcsDcoDGY="
          alt="Funcionalidade em desenvolvimento"
          class="mx-auto mb-6 w-40"
        />

        <!-- Texto -->
        <h2 class="text-xl font-serif font-semibold text-[#2F4F3E]">
          Funcionalidade em desenvolvimento
        </h2>

        <p class="mt-4 text-gray-600">
          Este agendamento é apenas um exemplo de interface.
          Em um projeto real, aqui estaria integrado um sistema
          de agenda ou WhatsApp.
        </p>

        <!-- Botão -->
        <button
          @click="emit('close')"
          class="mt-6 inline-flex items-center justify-center rounded-full bg-[#3F6B55] px-6 py-3 text-white font-medium hover:bg-[#355C49] transition"
        >
          Entendi
        </button>
      </div>
    </div>
  </transition>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
