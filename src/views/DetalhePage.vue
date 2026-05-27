<template>
  <IonPage>

    <IonHeader>

      <IonToolbar color="primary">

        <IonButtons slot="start">
          <IonBackButton defaultHref="/tabs/tarefas" />
        </IonButtons>

        <IonTitle>Detalhe</IonTitle>

      </IonToolbar>

    </IonHeader>

    <IonContent class="ion-padding">

      <h2>Tarefa ID: {{ id }}</h2>

      <IonButton
        color="danger"
        @click="confirmarExclusao"
      >
        Excluir
      </IonButton>

    </IonContent>

  </IonPage>
</template>

<script setup lang="ts">

import { computed } from 'vue'

import { useRoute } from 'vue-router'

import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonButtons,
  IonBackButton,
  IonButton,
  alertController
} from '@ionic/vue'

const route = useRoute()

const id = computed(() =>
  Number(route.params.id)
)

async function confirmarExclusao() {

  const alert = await alertController.create({
    header: 'Excluir tarefa?',
    message: 'Esta ação não pode ser desfeita.',
    buttons: [
      {
        text: 'Cancelar',
        role: 'cancel'
      },
      {
        text: 'Excluir',
        role: 'destructive',
        handler: () => {
          console.log('Excluído')
        }
      }
    ]
  })

  await alert.present()
}

</script>