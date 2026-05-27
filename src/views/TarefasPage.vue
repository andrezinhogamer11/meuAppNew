Substitua TODO seu `src/views/TarefasPage.vue` por isso:

```vue id="yyrv7x"
<template>
  <IonPage>

    <IonHeader>
      <IonToolbar color="primary">
        <IonTitle>Minhas Tarefas</IonTitle>
      </IonToolbar>
    </IonHeader>

    <IonContent class="ion-padding">

      <!-- CARD FORMULÁRIO -->
      <IonCard>

        <IonCardHeader>
          <IonCardTitle>
            Nova Tarefa
          </IonCardTitle>
        </IonCardHeader>

        <IonCardContent>

          <!-- INPUT -->
          <IonInput
            label="Nome da tarefa"
            label-placement="floating"
            placeholder="Ex: Estudar Vue.js"
            v-model="novaTarefa"
            :clear-input="true"
            :error-text="erroTarefa"
            :class="{ 'ion-invalid ion-touched': erroTarefa }"
          />

          <!-- BOTÃO -->
          <IonButton
            expand="block"
            color="primary"
            class="ion-margin-top"
            @click="adicionarTarefa"
          >

            <IonIcon
              :icon="addOutline"
              slot="start"
            />

            Adicionar

          </IonButton>

        </IonCardContent>

      </IonCard>

      <!-- CARD LISTA -->
      <IonCard>

        <IonCardHeader>
          <IonCardTitle>
            Minhas Tarefas ({{ tarefas.length }})
          </IonCardTitle>
        </IonCardHeader>

        <IonCardContent>

          <!-- LISTA VAZIA -->
          <p
            v-if="!tarefas.length"
            class="ion-text-center ion-padding"
          >
            Nenhuma tarefa cadastrada.
          </p>

          <!-- LISTA -->
          <IonList>

            <IonItem
              v-for="tarefa in tarefas"
              :key="tarefa.id"
              button
              @click="abrirDetalhe(tarefa.id)"
            >

              <IonIcon
                slot="start"
                :icon="checkmarkCircleOutline"
              />

              <IonLabel>

                <h2>
                  {{ tarefa.nome }}
                </h2>

                <p>
                  {{
                    tarefa.concluida
                      ? 'Concluída'
                      : 'Pendente'
                  }}
                </p>

              </IonLabel>

              <!-- BOTÃO REMOVER -->
              <IonButton
                slot="end"
                fill="clear"
                color="danger"
                @click.stop="removerTarefa(tarefa.id)"
              >

                <IonIcon :icon="trashOutline" />

              </IonButton>

            </IonItem>

          </IonList>

        </IonCardContent>

      </IonCard>

    </IonContent>

  </IonPage>
</template>

<script setup lang="ts">

import {
  ref,
  computed
} from 'vue'

import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonInput,
  IonButton,
  IonIcon,
  IonList,
  IonItem,
  IonLabel,
  IonCard,
  IonCardHeader,
  IonCardTitle,
  IonCardContent,
  useIonRouter
} from '@ionic/vue'

import {
  addOutline,
  trashOutline,
  checkmarkCircleOutline
} from 'ionicons/icons'

const ionRouter = useIonRouter()

const novaTarefa = ref('')

const tarefas = ref([
  {
    id: 1,
    nome: 'Estudar Ionic',
    concluida: false
  },
  {
    id: 2,
    nome: 'Aprender Vue',
    concluida: false
  }
])

const erroTarefa = computed(() =>

  !novaTarefa.value.trim()
    ? 'Campo obrigatório'
    : ''

)

function adicionarTarefa() {

  if (!novaTarefa.value.trim()) return

  tarefas.value.push({
    id: Date.now(),
    nome: novaTarefa.value,
    concluida: false
  })

  novaTarefa.value = ''

}

function removerTarefa(id: number) {

  tarefas.value =
    tarefas.value.filter(
      t => t.id !== id
    )

}

function abrirDetalhe(id: number) {

  ionRouter.push(
    `/tabs/tarefas/${id}`
  )

}

</script>
```
