<template>
  <br /><br />
  <form @submit.prevent="submitForm" class="container">
    <div class="form-group">
      <label for="name">Nombre:</label>
      <input type="text" id="name" v-model="form.name" @input="validateName" class="form-control" />
      <p v-if="errors.name" class="error-message">{{ errors.name }}</p>
    </div>

    <div class="form-group">
      <label for="email">Correo:</label>
      <!-- cambiado a type="text" para no depender de validación nativa -->
      <input
        type="text"
        id="email"
        v-model="form.email"
        @input="validateEmail"
        class="form-control"
      />
      <p v-if="errors.email" class="error-message">{{ errors.email }}</p>
    </div>

    <div class="form-group">
      <label for="password">Contraseña:</label>
      <input
        type="password"
        id="password"
        v-model="form.password"
        @input="validatePassword"
        class="form-control"
      />
      <p v-if="errors.password" class="error-message">{{ errors.password }}</p>
    </div>

    <div class="form-group">
      <label for="confirmPassword">Repetir Contraseña:</label>
      <input
        type="password"
        id="confirmPassword"
        v-model="form.confirmPassword"
        @input="validateConfirmPassword"
        class="form-control"
      />
      <p v-if="errors.confirmPassword" class="error-message">{{ errors.confirmPassword }}</p>
    </div>

    <button type="submit" class="btn btn-primary">Enviar</button>
  </form>
</template>

<script>
export default {
  data() {
    return {
      // datos del formulario
      form: {
        name: '',
        email: '',
        password: '',
        confirmPassword: '',
      },
      // errores asociados a cada campo
      errors: {
        name: '',
        email: '',
        password: '',
        confirmPassword: '',
      },
    }
  },
  methods: {
    // validación de nombre: requerido y sin números
    validateName() {
      if (!this.form.name) {
        this.errors.name = 'El campo nombre es requerido'
      } else if (/\d/.test(this.form.name)) {
        this.errors.name = 'El nombre no debe contener números'
      } else {
        this.errors.name = ''
      }
    },
    // validación de correo usando regex propio
    validateEmail() {
      if (!this.form.email) {
        this.errors.email = 'El campo correo es requerido'
      } else if (!/^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/.test(this.form.email)) {
        this.errors.email = 'El correo es inválido'
      } else {
        this.errors.email = ''
      }
    },
    // validación de contraseña (mínimo 6 caracteres)
    validatePassword() {
      if (!this.form.password) {
        this.errors.password = 'El campo contraseña es requerido'
      } else if (this.form.password.length < 6) {
        this.errors.password = 'La contraseña debe tener al menos 6 caracteres'
      } else {
        this.errors.password = ''
      }

      // también validar confirmación al cambiar contraseña
      if (this.form.confirmPassword) {
        this.validateConfirmPassword()
      }
    },
    // validación de confirmación de contraseña
    validateConfirmPassword() {
      if (!this.form.confirmPassword) {
        this.errors.confirmPassword = 'Debe repetir la contraseña'
      } else if (this.form.password !== this.form.confirmPassword) {
        this.errors.confirmPassword = 'Las contraseñas no coinciden'
      } else {
        this.errors.confirmPassword = ''
      }
    },
    // validación final antes de enviar
    submitForm() {
      this.validateName()
      this.validateEmail()
      this.validatePassword()
      this.validateConfirmPassword()

      // si no hay errores → mostrar alert
      if (!Object.values(this.errors).some((error) => error !== '')) {
        alert('El registro se ha realizado correctamente')
      }
    },
  },
}
</script>

<style scoped>
.container {
  width: 50%;
  margin: 0 auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 5px;
}
.form-group {
  margin-bottom: 20px;
}
.error-message {
  color: red;
  margin-top: 5px;
}
.btn-primary {
  background-color: #007bff;
  color: #fff;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}
form {
  display: flex;
  flex-direction: column;
}
</style>
