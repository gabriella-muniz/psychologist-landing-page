<template>
  <div class="pt-20">
    <Header />
    <Hore />
    <About />
    <Services/>
    <Process /> 
    <Testimonials/>
    <HelpEtic/>
    <Footer /> 
  </div>
</template>

<script setup >
import About from './components/about.vue';
import Footer from './components/footer.vue';
import Header from './components/header.vue';
import HelpEtic from './components/helpEtic.vue';
import Hore from './components/hore.vue';
import Process from './components/process.vue';
import Services from './components/services.vue';
import Testimonials from './components/testimonials.vue';

</script>