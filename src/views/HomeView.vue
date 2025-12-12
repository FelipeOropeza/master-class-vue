<script setup lang="ts">
import { ref, computed } from "vue";
import { useRouter } from "vue-router";

import CardProduct from "@/components/CardProduct.vue";

const router = useRouter();

const nomeProd = ref("Produto Legal");
const quantidade = ref<number>(0);

const descProd = "Aqui vai uma descrição bem legal do produto que você está vendo.";

const quantidadeLabel = computed(() => {
  return `Quantidade: ${quantidade.value}`;
});

const exibirBadge = computed(() => {
  return quantidade.value === 0 ? true : false;
});

function mudarNome() {
  nomeProd.value = "Produto Incrível";
}

function mudarQuantidade() {
  quantidade.value += 1;
}

function irParaFormulario() {
  router.push({ name: "formulario" });
}

const produtos = [
  {
    nome: "Produto A",
    quantidade: 10,
    preco: "29.99",
  },
  {
    nome: "Produto B",
    quantidade: 0,
    preco: "49.99",
  },
  {
    nome: "Produto C",
    quantidade: 5,
    preco: "19.99",
  },
];
</script>

<template>
  <div class="flex gap-4">
    <CardProduct
      v-for="(produto, index) in produtos"
      :key="index"
      :nome="produto.nome"
      :preco="produto.preco"
      :quantidade="produto.quantidade"
    />
  </div>
  <div class="p-3 mt3">
    <button class="btn btn-primary" @click="irParaFormulario">Formulário</button>
  </div>
</template>
