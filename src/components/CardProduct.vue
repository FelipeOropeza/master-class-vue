<script setup lang="ts">
  defineProps({
    nome: {
      type: String,
      required: true,
      default: ""
    },
    preco: {
      type: String,
      required: true,
      default: ""
    },
    quantidade: {
      type: Number,
      required: true,
      default: 0
    }
  });

</script>

<template>
  <div class="card bg-base-100 w-96 shadow-sm">
    <figure>
      <img
        src="https://img.daisyui.com/images/stock/photo-1606107557195-0e29a4b5b4aa.webp"
        alt="Shoes"
      />
    </figure>
    <div class="card-body">
      <h2 class="card-title">
        {{ nome }}
      </h2>
      <p>
        {{ preco }}
      </p>
      <p class="text-lg text-primary">
        {{ quantidade }}
      </p>
      <div class="card-actions justify-end">
        <button class="btn btn-primary">Comprar</button>
      </div>
    </div>
  </div>
</template>
