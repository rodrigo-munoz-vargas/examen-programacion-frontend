<template>
  <br /><br />
  <form @submit.prevent="submitForm" class="container">
    <div class="form-group">
      <label for="nota1">Nota 1 (10-70):</label>
      <input
        type="number"
        id="nota1"
        v-model="form.nota1"
        @input="validateNota1"
        class="form-control"
      />
      <p v-if="errors.nota1" class="error-message">{{ errors.nota1 }}</p>
    </div>

    <div class="form-group">
      <label for="nota2">Nota 2 (10-70):</label>
      <input
        type="number"
        id="nota2"
        v-model="form.nota2"
        @input="validateNota2"
        class="form-control"
      />
      <p v-if="errors.nota2" class="error-message">{{ errors.nota2 }}</p>
    </div>

    <div class="form-group">
      <label for="nota3">Nota 3 (10-70):</label>
      <input
        type="number"
        id="nota3"
        v-model="form.nota3"
        @input="validateNota3"
        class="form-control"
      />
      <p v-if="errors.nota3" class="error-message">{{ errors.nota3 }}</p>
    </div>

    <div class="form-group">
      <label for="asistencia">Asistencia (0-100%):</label>
      <input
        type="number"
        id="asistencia"
        v-model="form.asistencia"
        @input="validateAsistencia"
        class="form-control"
      />
      <p v-if="errors.asistencia" class="error-message">{{ errors.asistencia }}</p>
    </div>

    <button type="submit" class="btn btn-primary">Calcular</button>

    <!-- resultado solo visible si mostrarResultado es true -->
    <div v-if="mostrarResultado" class="resultado">
      <h3>Resultado:</h3>
      <p><strong>Promedio:</strong> {{ promedio.toFixed(2) }}</p>
      <p><strong>Asistencia:</strong> {{ form.asistencia }}%</p>
      <p>
        <strong>Estado:</strong>
        <span :class="estado === 'Aprobado' ? 'aprobado' : 'reprobado'">
          {{ estado }}
        </span>
      </p>
    </div>
  </form>
</template>

<script>
export default {
  data() {
    return {
      form: {
        nota1: '',
        nota2: '',
        nota3: '',
        asistencia: '',
      },
      errors: {
        nota1: '',
        nota2: '',
        nota3: '',
        asistencia: '',
      },
      promedio: 0,
      estado: '',
      mostrarResultado: false,
    }
  },
  methods: {
    // validación nota 1
    validateNota1() {
      this.mostrarResultado = false
      if (this.form.nota1 === '' || this.form.nota1 === null) {
        this.errors.nota1 = 'El campo nota 1 es requerido'
      } else if (this.form.nota1 < 10 || this.form.nota1 > 70) {
        this.errors.nota1 = 'La nota debe estar entre 10 y 70'
      } else {
        this.errors.nota1 = ''
      }
    },
    // validación nota 2
    validateNota2() {
      this.mostrarResultado = false
      if (this.form.nota2 === '' || this.form.nota2 === null) {
        this.errors.nota2 = 'El campo nota 2 es requerido'
      } else if (this.form.nota2 < 10 || this.form.nota2 > 70) {
        this.errors.nota2 = 'La nota debe estar entre 10 y 70'
      } else {
        this.errors.nota2 = ''
      }
    },
    // validación nota 3
    validateNota3() {
      this.mostrarResultado = false
      if (this.form.nota3 === '' || this.form.nota3 === null) {
        this.errors.nota3 = 'El campo nota 3 es requerido'
      } else if (this.form.nota3 < 10 || this.form.nota3 > 70) {
        this.errors.nota3 = 'La nota debe estar entre 10 y 70'
      } else {
        this.errors.nota3 = ''
      }
    },
    // validación asistencia
    validateAsistencia() {
      this.mostrarResultado = false
      if (this.form.asistencia === '' || this.form.asistencia === null) {
        this.errors.asistencia = 'El campo asistencia es requerido'
      } else if (this.form.asistencia < 0 || this.form.asistencia > 100) {
        this.errors.asistencia = 'La asistencia debe estar entre 0 y 100%'
      } else {
        this.errors.asistencia = ''
      }
    },
    // cálculo final
    submitForm() {
      this.validateNota1()
      this.validateNota2()
      this.validateNota3()
      this.validateAsistencia()

      if (!Object.values(this.errors).some((error) => error !== '')) {
        // cálculo promedio ponderado
        this.promedio = this.form.nota1 * 0.35 + this.form.nota2 * 0.35 + this.form.nota3 * 0.3

        // determinar estado
        if (this.promedio >= 40 && this.form.asistencia >= 80) {
          this.estado = 'Aprobado'
        } else {
          this.estado = 'Reprobado'
        }

        this.mostrarResultado = true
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
.resultado {
  margin-top: 30px;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 5px;
  background-color: #f9f9f9;
}
.aprobado {
  color: green;
  font-weight: bold;
}
.reprobado {
  color: red;
  font-weight: bold;
}
form {
  display: flex;
  flex-direction: column;
}
</style>
