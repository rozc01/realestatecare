<template>
    <ion-header>
        <Topbar></Topbar>
    </ion-header>

    <div class="bttns">
        <Toegewezen />
        <Uitgevoerd />
        <Kennisbase />
        <Instellingen />
    </div>

    <ion-footer>
        <Tabbar></Tabbar>
    </ion-footer>
</template>

<script setup>
    import { IonHeader, IonFooter, IonContent, IonApp } from '@ionic/vue';
    
    import Toegewezen from './Toegewezen.vue'
    import Uitgevoerd from './Uitgevoerd.vue'
    import Kennisbase from './Kennisbase.vue'
    import Instellingen from './Instellingen.vue'
    import Topbar from './Topbar.vue';
    import Tabbar from './Tabbar.vue';
</script>



<style scoped>
    .bttns {
        background-color: white;
        display: grid;
        grid-template-columns: auto auto;
        grid-template-rows: auto auto;
    }

    @media screen and (min-width: 800px) {
        .bttns {
        grid-template-columns: auto auto auto auto;
        grid-template-rows: auto;
        }
    }
</style>