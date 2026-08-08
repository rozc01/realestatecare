<template>
  <ion-card>
    <img src="@/icons/bookmark-outline.svg" alt="&gt;" width="175" height="175" />
  <ion-card-header>
      <ion-card-title>Toegewezen</ion-card-title>
    </ion-card-header>
  </ion-card>
</template>

<script setup>
  import { IonCard, IonCardHeader, IonCardTitle } from '@ionic/vue';
  
</script>


<style scoped>
  ion-card {
    display: flex;
    flex: auto;
    flex-flow: column nowrap;
    justify-content: center;
    border: 1px solid gray;
    text-align: center;
    align-items: center;
    font-family: "roboto";
    color: rgba(41,52,57,1);
    padding: 25px;
    border-radius: 2%;
    box-shadow: 0em 0.1em 0em 0em rgba(41,52,57,1);
    max-width: 300px;
  }
  img {
    inline-size: 75%;
    aspect-ratio: 100%;
  }
</style>
