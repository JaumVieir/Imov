<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { authService } from '../lib/auth'

const router = useRouter()
const fullName = ref('')
const cpf = ref('')
const email = ref('')
const creci = ref('')
const password = ref('')
const confirmPassword = ref('')
const termsAccepted = ref(false)
const error = ref('')
const loading = ref(false)

const handleRegister = async () => {
  error.value = ''

  if (!termsAccepted.value) {
    error.value = 'Você precisa aceitar os termos para continuar'
    return
  }

  if (password.value !== confirmPassword.value) {
    error.value = 'As senhas não coincidem'
    return
  }

  if (password.value.length < 6) {
    error.value = 'A senha deve ter pelo menos 6 caracteres'
    return
  }

  loading.value = true

  try {
    const { data, error: signUpError } = await authService.signUp({
      email: email.value,
      password: password.value,
      fullName: fullName.value,
      cpf: cpf.value,
      creci: creci.value,
    })

    if (signUpError) {
      throw signUpError
    }

    if (data.user) {
      router.push('/dashboard')
    }
  } catch (err: any) {
    error.value = err.message || 'Ocorreu um erro ao criar sua conta'
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="auth-container">
    <div class="auth-card">
      <div class="auth-header">
        <div class="register-icon">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/>
            <circle cx="9" cy="7" r="4"/>
            <path d="M20 8v6"/>
            <path d="M23 11h-6"/>
          </svg>
        </div>
        <h1>Cadastro de Corretor</h1>
        <p>Preencha os dados abaixo para se tornar um corretor parceiro</p>
      </div>

            <form @submit.prevent="handleRegister" class="auth-form">
        <div class="form-row">
          <div class="form-group">
            <label for="fullName">Nome Completo *</label>
            <input
              id="fullName"
              v-model="fullName"
              type="text"
              placeholder="Digite seu nome completo"
              required
              :disabled="loading"
            />
          </div>

          <div class="form-group">
            <label for="cpf">CPF *</label>
            <input
              id="cpf"
              v-model="cpf"
              type="text"
              placeholder="000.000.000-00"
              required
              :disabled="loading"
            />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="email">E-mail *</label>
            <input
              id="email"
              v-model="email"
              type="email"
              placeholder="seu@email.com"
              required
              :disabled="loading"
            />
          </div>

          <div class="form-group">
            <label for="creci">CRECI *</label>
            <input
              id="creci"
              v-model="creci"
              type="text"
              placeholder="Número do CRECI"
              required
              :disabled="loading"
            />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="password">Senha *</label>
            <input
              id="password"
              v-model="password"
              type="password"
              placeholder="Mínimo 6 caracteres"
              required
              :disabled="loading"
            />
          </div>

          <div class="form-group">
            <label for="confirmPassword">Confirmar Senha *</label>
            <input
              id="confirmPassword"
              v-model="confirmPassword"
              type="password"
              placeholder=""
              required
              :disabled="loading"
            />
          </div>
        </div>

        <div class="documents-info">
          <p class="documents-title">Documentos necessários (upload disponível após aprovação):</p>
          <ul class="documents-list">
            <li>Selfie com documento</li>
            <li>Documento de identidade (RG ou CNH)</li>
          </ul>
        </div>

        <div class="terms-checkbox">
          <input type="checkbox" id="terms" v-model="termsAccepted" required />
          <label for="terms">
            Eu li e concordo com os 
            <a href="#" target="_blank">Termos de Uso</a>, 
            <a href="#" target="_blank">Política de Privacidade</a> e 
            <a href="#" target="_blank">LGPD</a>
          </label>
        </div>

        <div v-if="error" class="error-message">
          {{ error }}
        </div>

        <button type="submit" class="btn-primary" :disabled="loading || !termsAccepted">
          {{ loading ? 'Criando conta...' : 'Criar Conta' }}
        </button>

        <p class="auth-footer">
          Já tem uma conta? 
          <router-link to="/login">Fazer login</router-link>
        </p>
      </form>
    </div>
    <div class="system-info">
      Sistema de Gestão de Corretores Parceiros
    </div>
  </div>
</template>

<style scoped>
.auth-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #0a1629;
  padding: 2rem;
}

.auth-card {
  background: white;
  border-radius: 8px;
  padding: 2.5rem;
  width: 100%;
  max-width: 600px;
  margin-bottom: 2rem;
}

.register-icon {
  width: 48px;
  height: 48px;
  background: #0a1629;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 1.5rem;
  color: white;
}

.auth-header {
  text-align: center;
  margin-bottom: 2rem;
}

.auth-header h1 {
  color: #000;
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
  font-weight: 600;
}

.auth-header p {
  color: #6c757d;
  font-size: 0.9rem;
}

.auth-form {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  width: 100%;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  width: 100%;
}

.form-group label {
  color: #000;
  font-weight: 500;
  font-size: 0.875rem;
  display: flex;
  align-items: center;
}

.form-group input {
  padding: 0.75rem 1rem;
  border: 1px solid #dee2e6;
  border-radius: 4px;
  font-size: 0.95rem;
  width: 100%;
  transition: all 0.2s;
}

.form-group input:focus {
  outline: none;
  border-color: #000;
}

.form-group input::placeholder {
  color: #adb5bd;
}

.documents-info {
  background: #f8f9fa;
  padding: 1rem;
  border-radius: 4px;
  margin-top: 0.5rem;
}

.documents-title {
  color: #000;
  font-size: 0.875rem;
  font-weight: 500;
  margin-bottom: 0.5rem;
}

.documents-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.documents-list li {
  color: #6c757d;
  font-size: 0.875rem;
  margin-bottom: 0.25rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.documents-list li::before {
  content: "•";
  color: #000;
}

.terms-checkbox {
  display: flex;
  gap: 0.5rem;
  align-items: flex-start;
  font-size: 0.875rem;
  color: #6c757d;
}

.terms-checkbox input[type="checkbox"] {
  margin-top: 0.25rem;
}

.terms-checkbox a {
  color: #000;
  text-decoration: none;
}

.terms-checkbox a:hover {
  text-decoration: underline;
}

.error-message {
  color: #dc3545;
  font-size: 0.85rem;
  margin-top: 0.5rem;
}

.btn-primary {
  background: #0a1629;
  color: white;
  padding: 0.75rem 1.5rem;
  border-radius: 4px;
  font-weight: 500;
  width: 100%;
  border: none;
  cursor: pointer;
  transition: all 0.2s;
  font-size: 0.95rem;
}

.btn-primary:hover {
  background: #152238;
}

.btn-primary:disabled {
  background: #6c757d;
  cursor: not-allowed;
}

.auth-footer {
  text-align: center;
  margin-top: 1.5rem;
  font-size: 0.875rem;
  color: #6c757d;
}

.auth-footer a {
  color: #000;
  font-weight: 500;
  text-decoration: none;
  margin-left: 0.25rem;
}

.auth-footer a:hover {
  text-decoration: underline;
}

.system-info {
  color: #6c757d;
  font-size: 0.75rem;
  text-align: center;
}

@media (max-width: 640px) {
  .form-row {
    grid-template-columns: 1fr;
  }

  .auth-card {
    padding: 1.5rem;
  }
}

.auth-header {
  text-align: center;
  margin-bottom: 2rem;
}

.auth-header h1 {
  color: #667eea;
  font-size: 2rem;
  margin-bottom: 0.5rem;
  font-weight: 700;
}

.auth-header p {
  color: #64748b;
  font-size: 0.95rem;
}

.auth-form {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-group label {
  color: #334155;
  font-weight: 500;
  font-size: 0.9rem;
}

.form-group input {
  padding: 0.75rem 1rem;
  border: 1.5px solid #e2e8f0;
  border-radius: 8px;
  font-size: 0.95rem;
  transition: all 0.2s;
  background: white;
}

.form-group input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.helper-text {
  font-size: 0.85rem;
  color: #64748b;
  margin-top: 0.5rem;
}

#creci {
  text-transform: uppercase;
  letter-spacing: 1px;
  font-weight: 600;
}

.error-message {
  background: #fee2e2;
  color: #dc2626;
  padding: 0.75rem 1rem;
  border-radius: 8px;
  font-size: 0.9rem;
  border-left: 4px solid #dc2626;
}

.btn-primary {
  padding: 0.875rem 1.5rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s;
  margin-top: 0.5rem;
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);
}

.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.auth-footer {
  text-align: center;
  color: #64748b;
  font-size: 0.9rem;
  margin-top: 0.5rem;
}

.auth-footer a {
  color: #667eea;
  font-weight: 600;
  text-decoration: none;
  transition: color 0.2s;
}

.auth-footer a:hover {
  color: #764ba2;
}
</style>
