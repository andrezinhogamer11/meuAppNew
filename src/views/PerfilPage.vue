Substitua TODO seu `src/views/PerfilPage.vue` por isso:

```vue id="p2x6ei"
<template>
  <IonPage>

    <!-- HEADER -->
    <IonHeader>

      <IonToolbar color="primary">

        <IonTitle>
          Meu Perfil
        </IonTitle>

      </IonToolbar>

    </IonHeader>

    <!-- CONTEÚDO -->
    <IonContent class="ion-padding">

      <!-- CARD PERFIL -->
      <IonCard>

        <IonCardContent class="ion-text-center">

          <!-- FOTO -->
          <IonAvatar class="perfil-avatar">

            <img
              src="https://i.pravatar.cc/300"
            />

          </IonAvatar>

          <h1>
            {{ nome || 'Usuário' }}
          </h1>

          <p>
            Estudante de Ionic + Vue
          </p>

        </IonCardContent>

      </IonCard>

      <!-- CARD INFORMAÇÕES -->
      <IonCard>

        <IonCardHeader>

          <IonCardTitle>
            Informações
          </IonCardTitle>

        </IonCardHeader>

        <IonCardContent>

          <!-- INPUT NOME -->
          <IonInput
            label="Seu nome"
            label-placement="floating"
            placeholder="Digite seu nome"
            v-model="nome"
          />

          <!-- SELECT -->
          <IonSelect
            label="Nível"
            label-placement="floating"
            placeholder="Escolha"
            class="ion-margin-top"
            v-model="nivel"
          >

            <IonSelectOption value="iniciante">
              Iniciante
            </IonSelectOption>

            <IonSelectOption value="intermediario">
              Intermediário
            </IonSelectOption>

            <IonSelectOption value="avancado">
              Avançado
            </IonSelectOption>

          </IonSelect>

        </IonCardContent>

      </IonCard>

      <!-- CARD ESTATÍSTICAS -->
      <IonCard>

        <IonCardHeader>

          <IonCardTitle>
            Estatísticas
          </IonCardTitle>

        </IonCardHeader>

        <IonCardContent>

          <IonItem>

            <IonIcon
              :icon="checkmarkCircleOutline"
              slot="start"
              color="success"
            />

            <IonLabel>
              Tarefas concluídas
            </IonLabel>

            <strong>
              12
            </strong>

          </IonItem>

          <IonItem>

            <IonIcon
              :icon="timeOutline"
              slot="start"
              color="warning"
            />

            <IonLabel>
              Pendentes
            </IonLabel>

            <strong>
              4
            </strong>

          </IonItem>

        </IonCardContent>

      </IonCard>

      <!-- BOTÃO -->
      <IonButton
        expand="block"
        color="danger"
        class="ion-margin-top"
      >

        <IonIcon
          :icon="logOutOutline"
          slot="start"
        />

        Sair

      </IonButton>

    </IonContent>

  </IonPage>
</template>

<script setup lang="ts">

import { ref } from 'vue'

import {

  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,

  IonCard,
  IonCardHeader,
  IonCardTitle,
  IonCardContent,

  IonAvatar,

  IonInput,

  IonSelect,
  IonSelectOption,

  IonItem,
  IonLabel,

  IonButton,
  IonIcon

} from '@ionic/vue'

import {

  checkmarkCircleOutline,
  timeOutline,
  logOutOutline

} from 'ionicons/icons'

const nome = ref('')

const nivel = ref('iniciante')

</script>

<style scoped>

.perfil-avatar {

  width: 120px;
  height: 120px;

  margin:
    20px auto;

}

h1 {

  margin-top: 16px;

  font-size: 28px;
  font-weight: bold;

}

p {

  opacity: 0.8;

}

</style>
```
