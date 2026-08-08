<script setup>
  import { IonToolbar } from '@ionic/vue';
</script>

<template>
  <ion-toolbar>
    <!--afbeeldingen van https://ionic.io/ionicons    
      vervangend bedrijfslogo van svgrepo.com -->
    <div class="bar">
      <img src="@/icons/logo-apple-ar-svgrepo-com.svg" alt="logo" width="100" height="100">
      <div class="name">
        <h2>Real Estate Care</h2>
        <p>Caring is in our nature</p>
      </div>
      <div class="spacer"></div>
      <img src="@/icons/notification-bell.svg" alt="bell" width="50" height="50">
      <img src="@/icons/cog-white.svg" alt="cog" width="50" height="50"> 
    </div>
  </ion-toolbar>
</template>

<style scoped>
  @import url('https://fonts.googleapis.com/css2?family=Audiowide&family=Lexend:wght@100..900&family=Roboto+Condensed:ital,wght@0,100..900;1,100..900&family=Roboto:ital,wght@0,100..900;1,100..900&display=swap');
  .bar {
    display: flex;
    align-items: center;
    background-color: rgba(41,52,57,1);
    color: white;
    padding: 0 10px;
  }

  .name {
    display: flex;
    flex-direction: column;
    font-family: "roboto";
  }

  .name * {
    padding: 0;
    margin:0;
  }

  .spacer {
  flex: 1 1 auto;
  }
  
  img {
      color: white; 
      fill: white;
  }
  img:nth-of-type(2) {
  padding: 0 10px;
  }
  img:nth-of-type(3) {
  padding: 0 10px;
  }

  div > p {
  letter-spacing: 1px;
  text-align: center;
  }
</style>