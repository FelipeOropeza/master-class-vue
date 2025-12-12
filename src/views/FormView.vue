<script setup lang="ts">
  import { ref } from "vue";

  const form = ref({
    nome: "",
    estado: "",
  });

  function Enviar() {
    alert(`Nome: ${form.value.nome}\nEstado: ${form.value.estado}`);
  }
</script>

<template>
  <div class="p-5">
    <div>
      <span class="text-lg">Formulario</span>
    </div>
    <div class="p-4">
      <form class="flex gap-4 items-center">
        <fieldset class="fieldset">
          <legend class="fieldset-legend">Qual seu nome?</legend>
          <input v-model="form.nome" type="text" class="input" placeholder="Type here" />
          <p class="label">Optional</p>
        </fieldset>

        <fieldset class="fieldset">
          <legend class="fieldset-legend">Qual seu estado?</legend>
          <input v-model="form.estado" type="text" class="input" placeholder="Type here" />
          <p class="label">Optional</p>
        </fieldset>

        <pre>
          {{ form }}
        </pre>

        <div>
          <button class="btn btn-primary" @click="Enviar">Enviar</button>
        </div>
      </form>
    </div>
  </div>
</template>
