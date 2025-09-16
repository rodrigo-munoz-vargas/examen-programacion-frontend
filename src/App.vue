<template>
  <div id="app">
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
      <div class="container">
        <a class="navbar-brand" href="#">Programación Front End</a>
        <div class="navbar-nav">
          <router-link to="/" class="nav-link">Cálculo de Calificaciones</router-link>
          <router-link to="/formulario-registro" class="nav-link"
            >Formulario de Registro</router-link
          >
        </div>
      </div>
    </nav>
    <router-view />
  </div>
</template>
