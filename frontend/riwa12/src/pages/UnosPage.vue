<template>
  <q-page class="flex flex-center">
    <div class="column items-center">
      <img
        alt="Quasar logo"
        src="~@/assets/quasar-logo-vertical.svg"
        style="width: 200px; height: 200px"
      />

      <q-btn
        class="q-mt-md"
        color="primary"
        to="/"
        label="Go to First Page"
        no-caps
      />
    </div>
<div class="q-pa-md row items-start q-gutter-md">
      <q-input v-model="ime" label="Ime" />
      <q-input v-model="prezime" label="Prezime" />
    </div>
<div class="q-pa-md q-gutter-sm">
  <q-btn flat @click="spremi()">Spremi</q-btn>
</div>
  </q-page>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const msg = ref([])

const ime = ref('')
const prezime = ref('')

function initMsg() {
  msg.value.push({
    ime: 'Ime',
    prezime: 'Prezime'
  })
}

function spremi() {
  msg.value.push({
    ime: ime.value,
    prezime: prezime.value
  })

  console.log(msg.value)
}

onMounted(() => {
  initMsg()
})
</script>