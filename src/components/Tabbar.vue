<template>
  <!--   DOORDAT ER GEEN ROUTER IS GEEFT DIT FOUTMELDINGEN IN DE CONSOLE!!!   -->
    <!--ion-tabs-->
    <!-- Tab bar -->
    <ion-tab-bar> <!--slot="bottom"-->

      <ion-tab-button tab="taak">
        <img src="@/icons/build-outline.svg" alt="taak" width="25" height="25">
        <ion-label>Actieve taak</ion-label>
      </ion-tab-button>

      <ion-tab-button tab="zoek">
        <img src="@/icons/search-outline.svg" alt="taak" width="25" height="25">
        <ion-label>Zoeken</ion-label>
      </ion-tab-button>

      <ion-tab-button tab="info">
        <img src="@/icons/information-circle-outline.svg" alt="taak" width="25" height="25">
        <ion-label>Informatie</ion-label>
      </ion-tab-button>

    </ion-tab-bar>
  <!--/ion-tabs-->
</template>

<script setup>
    import { IonTabBar, IonTabButton, IonTabs, IonLabel} from '@ionic/vue';
</script>

<style scoped>
    * {
        background-color: rgba(0,170,162,1);
        color: white;
    }    
</style>