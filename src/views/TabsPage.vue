<template>
  <IonPage>

    <IonTabs :animated="true">

      <IonRouterOutlet />

      <IonTabBar slot="bottom">

        <IonTabButton
          tab="tarefas"
          href="/tabs/tarefas"
        >
          <IonIcon :icon="checkboxOutline" />
          <IonLabel>Tarefas</IonLabel>
        </IonTabButton>

        <IonTabButton
          tab="perfil"
          href="/tabs/perfil"
        >
          <IonIcon :icon="personOutline" />
          <IonLabel>Perfil</IonLabel>
        </IonTabButton>

      </IonTabBar>

    </IonTabs>

  </IonPage>
</template>

<script setup lang="ts">

import {
  IonPage,
  IonTabs,
  IonRouterOutlet,
  IonTabBar,
  IonTabButton,
  IonIcon,
  IonLabel
} from '@ionic/vue'

import {
  checkboxOutline,
  personOutline
} from 'ionicons/icons'

</script>