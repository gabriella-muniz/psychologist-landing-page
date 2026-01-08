<template>
    <section id="servicos" class="py-20 bg-[#F8F9F4]" >
        <div class="max-w-6xl mx-auto px-6">

            <h2 class="uppercase tracking-[0.2em] text-[#7A9B8B] text-sm mb-3 text-center">
                Serviços
            </h2>

            <h3 class="text-4xl md:text-5xl font-serif text-[#2F4F3E] mb-6 text-center">
                Como posso te ajudar
            </h3>

            <p class="text-[#4A6A5A] text-lg leading-relaxed max-w-3xl mx-auto mb-12 text-center">
                Ofereço diferentes modalidades de atendimento para acompanhar você em sua jornada de desenvolvimento
                pessoal e saúde emocional.
            </p>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <div v-for="service in services" :key="service.id" class="bg-white rounded-2xl shadow-md p-6 transition-all duration-300
                 hover:-translate-y-1 hover:shadow-xl cursor-pointer group">
                    <div class="w-12 h-12 rounded-xl flex items-center justify-center
                   bg-gray-200 text-[#2F4F3E] transition-all duration-300
                   group-hover:bg-[#567C63] group-hover:text-white">
                        <component :is="service.icon" class="w-6 h-6"></component>
                    </div>

                    <h4 class="text-xl font-serif text-[#2F4F3E] mb-2 font-bold mt-4">
                        {{ service.title }}
                    </h4>

                    <p class="mt-2 text-[#4A6A5A] leading-relaxed">
                        {{ service.description }}
                    </p>
                </div>
            </div>
            
        </div>
    </section>
</template>

<script setup>


import userIcon from '../components/icons/userIcon.vue'
import brainIcon from '../components/icons/brainIcon.vue'
import pcIcon from '../components/icons/pcIcon.vue'
import receptionIcon from '../components/icons/receptionIcon.vue'



const services = [
    {
        id: 1,
        title: 'Psicoterapia Individual',
        description:
            'Atendimento personalizado focado nas suas necessidades específicas, promovendo autoconhecimento e bem-estar emocional.',
        icon: userIcon,
    },
    {
        id: 2,
        title: 'Ansiedade e Estresse',
        description:
            'Acompanhamento especializado para lidar com sintomas de ansiedade, estresse e suas manifestações no dia a dia.',
        icon: brainIcon,
    },
    {
        id: 3,
        title: 'Autoconhecimento',
        description:
            'Jornada de descoberta pessoal para entender seus padrões e construir uma vida mais alinhada com seus valores.',
        icon: receptionIcon, 
    },
    {
        id: 4,
        title: 'Atendimento Online',
        description:
            'Sessões por videoconferência com a mesma qualidade do atendimento presencial, onde você estiver.',
        icon: pcIcon,
    },
]

</script>
