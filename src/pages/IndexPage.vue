<template>
  <q-page class="q-pa-md">
    <q-form class="q-gutter-md" style="max-width: 600px">
      <!-- Your name * และ hint="Name and surname" -->
      <q-input filled v-model="name" label="Your name *" hint="Name and surname" />
      
      <!-- Your age * -->
      <q-input filled type="number" v-model="age" label="Your age*" />
      
      <!-- I accept the license and terms -->
      <q-toggle v-model="accept" label="I accept the license and terms" />
      
      <!-- ปุ่ม SUBMIT และ RESET -->
      <div>
        <q-btn label="SUBMIT" type="submit" color="primary" />
        <q-btn label="RESET" type="reset" color="primary" flat class="q-ml-sm" />
      </div>
    </q-form>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('')
const age = ref(null)
const accept = ref(false)
</script>