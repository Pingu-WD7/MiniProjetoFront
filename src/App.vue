<script setup lang="ts">
import { ref } from 'vue';
import 'bootstrap/dist/css/bootstrap.min.css';
import 'bootstrap/dist/js/bootstrap.bundle.min.js';

import type Funcionario from './models/Funcionario';
import { L } from 'vue-router/dist/index-BzEKChPW.js';

const funcionario = ref({} as Funcionario)
const lista = ref([] as Funcionario[])

function salvaFuncionario() {
  lista.value.push(funcionario.value)
  funcionario.value = {} as Funcionario

  function salvaFuncionario() {
  const f = funcionario.value;

  if (!f.nome || !f.cargo || !f.email || !f.salario || f.salario <= 0) {
    alert("Preencha todos os campos corretamente.");
    return;
  }

  const emailExiste = lista.value.some(item => 
    item.email === f.email && item.id !== f.id
  );

  if (emailExiste) {
    alert("Este e-mail já está cadastrado.");
    return;
  }

  if (!f.id) {
    lista.value.push({ ...f, id: Date.now() });
  } else {
    const index = lista.value.findIndex(item => item.id === f.id);
    if (index !== -1) lista.value[index] = { ...f };
  }
  funcionario.value = {} as Funcionario;
}


  // Limpa o formulário
  funcionario.value = {} as Funcionario;
}
  

function excluirFuncionario(id: number) {
  lista.value = lista.value.filter(item => item.id !== id)
}

function editarFuncionario(id: number) {
  const funcionarioExistente = lista.value.find(item => item.id === id)
  if (funcionarioExistente) {
    funcionario.value = { ...funcionarioExistente }
    lista.value = lista.value.filter(item => item.id !== id)
    
  }
}



</script>

<template>
  <nav class="navbar navbar-expand-lg bg-body-tertiary">
  <div class="container-fluid">
    <a class="navbar-brand" href="#">SENAI</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNavAltMarkup" aria-controls="navbarNavAltMarkup" aria-expanded="false" aria-label="Toggle navigation">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarNavAltMarkup">
      <div class="navbar-nav">
        <a class="nav-link active" aria-current="page" href="#">Home</a>
        <a class="nav-link" href="#">Sobre</a>
      </div>
    </div>
  </div>
</nav>
  <div class="container">
    <div class="row">
      <div class="col">
        <form @submit.prevent="salvaFuncionario">
          <div class="mb-3">
            <label for="nome" class="form-label">Nome</label>
            <input v-model="funcionario.nome" type="text" class="form-control" id="nome">
          </div>
          <div class="mb-3">
            <label for="preco" class="form-label">Email</label>
            <input v-model="funcionario.email" type="email" class="form-control" id="preco">
          </div>
          <div class="mb-3">
            <label for="desc" class="form-label">Cargo</label>
            <input v-model="funcionario.cargo" type="text" class="form-control" id="desc">
          </div>
          <div class="mb-3">
            <label for="desc" class="form-label">Salario</label>
            <input v-model="funcionario.salario" type="number" class="form-control" id="desc">
          </div>
          <button type="submit" class="btn btn-primary">Salvar</button>
        </form>
        <div>

          <h8>ordenação</h8>
          <select class="form-select" aria-label="Default select example">
  <option value="1">nome</option>
  <option value="2">salario</option>
</select>
        </div>
        <table class="table mt-3">
          <thead>
            <tr>
              <th scope="col">#</th>
              <th scope="col">Nome</th>   
              <th scope="col">Email</th>
              <th scope="col">Cargo</th>
              <th scope="col">Salario</th>
              <th scope="col">Ações</th>

            </tr>
          </thead>
          <tbody>
            <tr v-for="item in lista" :key="item.nome">
              <th scope="row">{{ item.id }}</th>
              <td>{{ item.nome }}</td>
              <td>{{ item.email }}</td>
              <td>{{ item.cargo }}</td>
              <td>{{ item.salario }}</td>


              <button type="button" class="btn btn-danger" @click="excluirFuncionario(item.id)">🗑️</button>
              <button type="button" class="btn btn-warning" @click="editarFuncionario(item.id)">📝</button>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>

</template>

<style>

body{
  background-color: #f8f9fa;
}

</style>