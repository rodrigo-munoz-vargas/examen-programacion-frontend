<template>
  <br /><br />
  <form @submit.prevent="submitForm" class="container">
    <!-- Campo Nombre -->
    <div class="form-group">
      <label for="name">Nombre:</label>
      <input type="text" id="name" v-model="form.name" @input="validateName" class="form-control" />
      <p v-if="errors.name" class="error-message">{{ errors.name }}</p>
    </div>

    <!-- Campo Correo -->
    <div class="form-group">
      <label for="email">Correo:</label>
      <input
        type="text"
        id="email"
        v-model="form.email"
        @input="validateEmail"
        class="form-control"
      />
      <p v-if="errors.email" class="error-message">{{ errors.email }}</p>
    </div>

    <!-- Campo Contraseña -->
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

    <!-- Campo Repetir Contraseña -->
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

    <!-- Botón Enviar -->
    <button type="submit" class="btn btn-primary">Enviar</button>
  </form>
</template>

<script>
export default {
  data() {
    return {
      form: {
        name: '',
        email: '',
        password: '',
        confirmPassword: '',
      },
      errors: {
        name: '',
        email: '',
        password: '',
        confirmPassword: '',
      },
    }
  },
  methods: {
    // Validación de nombre: solo letras (mayúsculas, minúsculas, acentos, ñ) y espacios
    validateName() {
      if (!this.form.name) {
        this.errors.name = 'El campo nombre es requerido'
      } else if (!/^[A-Za-zÁÉÍÓÚáéíóúÑñ\s]+$/.test(this.form.name)) {
        this.errors.name = 'El nombre solo debe contener letras y espacios'
      } else {
        this.errors.name = ''
      }
    },

    // Validación de correo con regex
    validateEmail() {
      if (!this.form.email) {
        this.errors.email = 'El campo correo es requerido'
      } else if (!/^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/.test(this.form.email)) {
        this.errors.email = 'El correo no es válido'
      } else {
        this.errors.email = ''
      }
    },

    // Validación de contraseña
    validatePassword() {
      if (!this.form.password) {
        this.errors.password = 'El campo contraseña es requerido'
      } else if (this.form.password.length < 3) {
        this.errors.password = 'La contraseña debe tener al menos 3 caracteres'
      } else {
        this.errors.password = ''
      }

      // Validar confirmación si ya se ingresó
      if (this.form.confirmPassword) {
        this.validateConfirmPassword()
      }
    },

    // Validación de confirmación de contraseña
    validateConfirmPassword() {
      if (!this.form.confirmPassword) {
        this.errors.confirmPassword = 'El campo repetir contraseña es requerido'
      } else if (this.form.password !== this.form.confirmPassword) {
        this.errors.confirmPassword = 'Las contraseñas no coinciden'
      } else {
        this.errors.confirmPassword = ''
      }
    },

    // Función que se ejecuta al enviar el formulario
    submitForm() {
      // Ejecuta todas las validaciones
      this.validateName()
      this.validateEmail()
      this.validatePassword()
      this.validateConfirmPassword()

      // Si no hay errores, mostrar alerta de éxito
      if (!Object.values(this.errors).some((error) => error !== '')) {
        alert('El registro se ha realizado correctamente')
      }
    },
  },
}
</script>

<style scoped>
/* Contenedor principal */
.container {
  width: 50%;
  margin: 0 auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

/* Agrupación de campos */
.form-group {
  margin-bottom: 20px;
}

/* Estilo inputs */
.form-control {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
  box-sizing: border-box;
}

/* Mensajes de error */
.error-message {
  color: red;
  margin-top: 5px;
  text-align: center;
}

/* Botón principal */
.btn-primary {
  background-color: #4caf50;
  color: #fff;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  width: 80px;
}

/* Formulario en columna */
form {
  display: flex;
  flex-direction: column;
}

label {
  margin-bottom: 5px;
  text-align: center;
  display: block;
}

input[type='text'],
input[type='password'],
input[type='email'] {
  margin-bottom: 10px;
}

button {
  margin-top: 20px;
}
</style>
