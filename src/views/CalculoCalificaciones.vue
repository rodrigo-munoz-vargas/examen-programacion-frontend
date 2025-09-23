<template>
  <div class="container mt-5">
    <!-- Formulario de cálculo de notas -->
    <form @submit.prevent="calcular">
      <!-- Campo para la primera nota -->
      <div class="mb-3 form-group">
        <label for="nota1" class="form-label">Nota 1</label>
        <input
          type="number"
          class="form-control"
          id="nota1"
          v-model="form.nota1"
          @input="validarNota1"
          :class="{ 'is-invalid': errors.nota1 }"
          placeholder="Nota 1"
        />
        <!-- Mensaje de error para nota 1 -->
        <div v-if="errors.nota1" class="invalid-feedback">
          {{ errors.nota1 }}
        </div>
      </div>

      <!-- Campo para la segunda nota -->
      <div class="mb-3 form-group">
        <label for="nota2" class="form-label">Nota 2</label>
        <input
          type="number"
          class="form-control"
          id="nota2"
          v-model="form.nota2"
          @input="validarNota2"
          :class="{ 'is-invalid': errors.nota2 }"
          placeholder="Nota 2"
        />
        <!-- Mensaje de error para nota 2 -->
        <div v-if="errors.nota2" class="invalid-feedback">
          {{ errors.nota2 }}
        </div>
      </div>

      <!-- Campo para la tercera nota -->
      <div class="mb-3 form-group">
        <label for="nota3" class="form-label">Nota 3</label>
        <input
          type="number"
          class="form-control"
          id="nota3"
          v-model="form.nota3"
          @input="validarNota3"
          :class="{ 'is-invalid': errors.nota3 }"
          placeholder="Nota 3"
        />
        <!-- Mensaje de error para nota 3 -->
        <div v-if="errors.nota3" class="invalid-feedback">
          {{ errors.nota3 }}
        </div>
      </div>

      <!-- Campo para el porcentaje de asistencia -->
      <div class="mb-3 form-group">
        <label for="asistencia" class="form-label">Asistencia %</label>
        <input
          type="number"
          class="form-control"
          id="asistencia"
          v-model="form.asistencia"
          @input="validateAsistencia"
          :class="{ 'is-invalid': errors.asistencia }"
          placeholder="Asistencia"
        />
        <!-- Mensaje de error para asistencia -->
        <div v-if="errors.asistencia" class="invalid-feedback">
          {{ errors.asistencia }}
        </div>
      </div>

      <!-- Botón para calcular el promedio -->
      <button type="submit" class="btn btn-primary">Calcular</button>

      <!-- Mensaje general de error -->
      <div v-if="generalError" class="error-message-general">
        Por favor, ingrese valores válidos para las notas y la asistencia
      </div>
    </form>

    <!-- Sección de resultados -->
    <div v-if="mostrarResultado && !generalError" class="mt-3 resultado-centrado">
      <!-- Muestra el promedio calculado -->
      <p>El promedio es: {{ promedio }}</p>
      <!-- Muestra si está aprobado o reprobado -->
      <p v-if="aprobado" class="text-success">Tu estado es: Aprobado</p>
      <p v-else class="text-danger">Tu estado es: Reprobado</p>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      // Datos del formulario
      form: {
        nota1: '',
        nota2: '',
        nota3: '',
        asistencia: '',
      },
      // Mensajes de error para cada campo
      errors: {
        nota1: '',
        nota2: '',
        nota3: '',
        asistencia: '',
      },
      // Variables para el resultado
      promedio: 0,
      aprobado: false,
      mostrarResultado: false,
      generalError: false,
    }
  },
  methods: {
    // Validación de la primera nota
    validarNota1() {
      this.mostrarResultado = false
      this.generalError = false
      if (this.form.nota1 === '' || this.form.nota1 === null) {
        this.errors.nota1 = 'El campo nota 1 es requerido'
      } else if (parseFloat(this.form.nota1) < 10) {
        this.errors.nota1 = 'El valor debe ser superior o igual a 10'
      } else if (parseFloat(this.form.nota1) > 70) {
        this.errors.nota1 = 'El valor debe ser inferior o igual a 70'
      } else {
        this.errors.nota1 = ''
      }
    },

    // Validación de la segunda nota
    validarNota2() {
      this.mostrarResultado = false
      this.generalError = false
      if (this.form.nota2 === '' || this.form.nota2 === null) {
        this.errors.nota2 = 'El campo nota 2 es requerido'
      } else if (parseFloat(this.form.nota2) < 10) {
        this.errors.nota2 = 'El valor debe ser superior o igual a 10'
      } else if (parseFloat(this.form.nota2) > 70) {
        this.errors.nota2 = 'El valor debe ser inferior o igual a 70'
      } else {
        this.errors.nota2 = ''
      }
    },

    // Validación de la tercera nota
    validarNota3() {
      this.mostrarResultado = false
      this.generalError = false
      if (this.form.nota3 === '' || this.form.nota3 === null) {
        this.errors.nota3 = 'El campo nota 3 es requerido'
      } else if (parseFloat(this.form.nota3) < 10) {
        this.errors.nota3 = 'El valor debe ser superior o igual a 10'
      } else if (parseFloat(this.form.nota3) > 70) {
        this.errors.nota3 = 'El valor debe ser inferior o igual a 70'
      } else {
        this.errors.nota3 = ''
      }
    },

    // Validación del porcentaje de asistencia
    validateAsistencia() {
      this.mostrarResultado = false
      this.generalError = false
      if (this.form.asistencia === '' || this.form.asistencia === null) {
        this.errors.asistencia = 'El campo asistencia es requerido'
      } else if (parseFloat(this.form.asistencia) < 0) {
        this.errors.asistencia = 'La asistencia debe ser superior o igual a 0'
      } else if (parseFloat(this.form.asistencia) > 100) {
        this.errors.asistencia = 'La asistencia debe ser inferior o igual a 100'
      } else {
        this.errors.asistencia = ''
      }
    },

    // Función principal de cálculo
    calcular() {
      // Validar todos los campos
      this.validarNota1()
      this.validarNota2()
      this.validarNota3()
      this.validateAsistencia()

      // Verificar si hay errores
      const hayErrores =
        this.errors.nota1 !== '' ||
        this.errors.nota2 !== '' ||
        this.errors.nota3 !== '' ||
        this.errors.asistencia !== ''

      // Verificar si hay campos vacíos
      const hayCamposVacios =
        this.form.nota1 === '' ||
        this.form.nota2 === '' ||
        this.form.nota3 === '' ||
        this.form.asistencia === ''

      // Si hay errores, mostrar mensaje general
      if (hayErrores || hayCamposVacios) {
        this.generalError = true
        this.mostrarResultado = false
        return
      }

      // Calcular promedio y determinar aprobación
      this.generalError = false
      const { nota1, nota2, nota3, asistencia } = this.form
      this.promedio = (
        parseFloat(nota1) * 0.35 +
        parseFloat(nota2) * 0.35 +
        parseFloat(nota3) * 0.3
      ).toFixed(2)
      this.aprobado = parseFloat(this.promedio) >= 40 && parseFloat(asistencia) >= 80
      this.mostrarResultado = true
    },
  },
}
</script>

<style scoped>
/* Contenedor principal del formulario */
.container {
  width: 50%;
  margin: 0 auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

/* Grupo de cada campo del formulario */
.form-group {
  margin-bottom: 20px;
  position: relative;
}

/* Estilo de las etiquetas */
.form-label {
  text-align: center;
  display: block;
  width: 100%;
  font-weight: normal;
  margin-bottom: 8px;
  font-size: 16px;
}

/* Estilo de los campos de entrada */
.form-control {
  text-align: left;
  display: block;
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
  box-sizing: border-box;
}

/* Color del texto placeholder */
.form-control::placeholder {
  color: #999;
}

/* Estilo de los mensajes de error (globo de cómic) */
.invalid-feedback {
  display: block;
  width: auto;
  max-width: 300px;
  margin: 5px auto 0;
  font-size: 0.875em;
  color: #721c24;
  background-color: #ffffff;
  border: 1px solid #b1b1b1;
  border-radius: 10px;
  padding: 8px 12px;
  text-align: center;
  position: relative;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

/* Triángulo superior del globo de error */
.invalid-feedback::before {
  content: '';
  position: absolute;
  top: -8px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 0;
  border-left: 8px solid transparent;
  border-right: 8px solid transparent;
  border-bottom: 8px solid #b1b1b1;
}

/* Triángulo interior del globo de error */
.invalid-feedback::after {
  content: '';
  position: absolute;
  top: -6px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 0;
  border-left: 6px solid transparent;
  border-right: 6px solid transparent;
  border-bottom: 6px solid #ffffff;
}

/* Mensaje general de error */
.error-message-general {
  color: #dc3545;
  text-align: center;
  margin-top: 15px;
  font-weight: normal;
  font-size: 14px;
}

/* Estilo del botón calcular */
.btn-primary {
  background-color: #007bff;
  color: #fff;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  width: auto;
  min-width: 100px;
  margin: 20px auto 0;
  display: block;
}

/* Contenedor de resultados */
.resultado-centrado {
  text-align: center;
  margin-top: 30px;
  padding: 0;
  border: none;
  border-radius: 0;
  background-color: transparent;
}

/* Estructura del formulario */
form {
  display: flex;
  flex-direction: column;
}

/* Título principal */
h2 {
  text-align: center;
  margin-bottom: 30px;
  font-weight: normal;
}
</style>
