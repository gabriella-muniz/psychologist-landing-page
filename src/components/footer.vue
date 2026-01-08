<script setup>
import EmailIcon from './icons/emailIcon.vue'
import InstagramIcon from './icons/instagramIcon.vue'
import LocationIcon from './icons/locationIcon.vue'
</script>

<template>
    <footer class="bg-white border-t border-gray-200">
        <div class="max-w-7xl mx-auto px-6 py-12">

            <!-- Grid principal -->
            <div class="grid grid-cols-1 md:grid-cols-3
               gap-8 md:gap-2
               text-gray-600
               items-start
               md:justify-items-center">

                <!-- Coluna 1 -->
                <div class="text-left md:text-center">
                    <h2 class="text-xl font-serif font-semibold text-gray-900">
                        Dra. Helena Martins
                    </h2>
                    <p class="mt-3">Psicóloga Clínica</p>
                    <p class="text-sm">CRP 00/000000</p>
                </div>

                <!-- Coluna 2 -->
                <div class="text-left">
                    <h3 class="font-semibold text-gray-900 mb-3">Contato</h3>

                    <div class="flex items-center gap-3 mb-2">
                        <EmailIcon />
                        <span>contato@drahelena.com.br</span>
                    </div>

                    <div class="flex items-center gap-3">
                        <InstagramIcon />
                        <span>@dra.helenamartinsficticio</span>
                    </div>
                </div>

                <!-- Coluna 3 -->
                <div class="text-left">
                    <h3 class="font-semibold text-gray-900 mb-3">Localização</h3>

                    <div class="flex items-start gap-3">
                        <LocationIcon />
                        <div>
                            <p>Av. ficticia, 1000</p>
                            <p>São Paulo, SP</p>
                            <p class="text-sm mt-1">
                                Atendimento online para todo o Brasil
                            </p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Divider -->
            <div class="border-t border-gray-200 my-8"></div>

            <!-- Rodapé inferior -->
            <div class="text-center text-sm text-gray-500">
                <p>© 2026 Dra. Helena Martins. Todos os direitos reservados.</p>
                <p class="mt-1">
                    Este site é um projeto desenvolvido por Gabriella Muniz, é totalmente fictício para fins de
                    portfólio.
                </p>
            </div>
        </div>
    </footer>
</template>
