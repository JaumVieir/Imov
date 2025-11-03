<![CDATA[<template><![CDATA[<script setup lang="ts"><![CDATA[<script setup lang="ts">&lt;script setup lang="ts"&gt;

  <div class="corretores-container">

    <div class="corretores-header">import { ref, computed } from 'vue'

      <div class="header-content">

        <h1 class="title">Corretores</h1>import DashboardLayout from '../layouts/DashboardLayout.vue'import DashboardLayout from '@/layouts/DashboardLayout.vue'

        <div class="pending-badge">

          {{ corretoresPendentes }} pendentesconst corretores = ref([

        </div>

      </div>  { id: 1, nome: 'João Silva', email: 'joao@email.com', creci: '123456', status: 'approved', telefone: '(11) 99999-9999' },import { ref, computed } from 'vue'import { ref, computed } from 'vue'

      <div class="search-box">

        <input   { id: 2, nome: 'Maria Santos', email: 'maria@email.com', creci: '234567', status: 'pending', telefone: '(11) 98888-8888' },

          type="text"

          v-model="searchTerm"  { id: 3, nome: 'Pedro Oliveira', email: 'pedro@email.com', creci: '345678', status: 'approved', telefone: '(11) 97777-7777' },

          placeholder="Pesquisar por nome, email, CRECI ou telefone..."

          class="search-input"  { id: 4, nome: 'Ana Costa', email: 'ana@email.com', creci: '456789', status: 'pending', telefone: '(11) 96666-6666' },

        >

        <span class="search-icon">🔍</span>  { id: 5, nome: 'Carlos Ferreira', email: 'carlos@email.com', creci: '567890', status: 'approved', telefone: '(11) 95555-5555' },const corretores = ref([// Mock data para corretores

      </div>

    </div>])



    <div class="corretores-list">  { id: 1, nome: 'João Silva', email: 'joao@email.com', creci: '123456', status: 'approved', telefone: '(11) 99999-9999' },const corretores = ref([

      <div v-for="corretor in corretoresFiltrados"

           :key="corretor.id"const searchTerm = ref('')

           class="corretor-card"

           :class="{ 'pending': corretor.status === 'pending' }">  { id: 2, nome: 'Maria Santos', email: 'maria@email.com', creci: '234567', status: 'pending', telefone: '(11) 98888-8888' },  { id: 1, nome: 'João Silva', email: 'joao@email.com', creci: '123456', status: 'approved', telefone: '(11) 99999-9999' },

        <div class="corretor-info">

          <div class="corretor-principal">const corretoresFiltrados = computed(() => {

            <h3 class="corretor-nome">{{ corretor.nome }}</h3>

            <span class="corretor-creci">CRECI: {{ corretor.creci }}</span>  const termo = searchTerm.value.toLowerCase()  { id: 3, nome: 'Pedro Oliveira', email: 'pedro@email.com', creci: '345678', status: 'approved', telefone: '(11) 97777-7777' },  { id: 2, nome: 'Maria Santos', email: 'maria@email.com', creci: '234567', status: 'pending', telefone: '(11) 98888-8888' },

          </div>

          <div class="corretor-contato">  return corretores.value.filter(corretor => 

            <span class="corretor-email">{{ corretor.email }}</span>

            <span class="corretor-telefone">{{ corretor.telefone }}</span>    corretor.nome.toLowerCase().includes(termo) ||  { id: 4, nome: 'Ana Costa', email: 'ana@email.com', creci: '456789', status: 'pending', telefone: '(11) 96666-6666' },  { id: 3, nome: 'Pedro Oliveira', email: 'pedro@email.com', creci: '345678', status: 'approved', telefone: '(11) 97777-7777' },

          </div>

        </div>    corretor.email.toLowerCase().includes(termo) ||

        <div class="corretor-status">

          <span class="status-badge" :class="corretor.status">    corretor.creci.includes(termo) ||  { id: 5, nome: 'Carlos Ferreira', email: 'carlos@email.com', creci: '567890', status: 'approved', telefone: '(11) 95555-5555' },  { id: 4, nome: 'Ana Costa', email: 'ana@email.com', creci: '456789', status: 'pending', telefone: '(11) 96666-6666' },

            {{ corretor.status === 'approved' ? 'Aprovado' : 'Pendente' }}

          </span>    corretor.telefone.includes(termo)

        </div>

      </div>  )])  { id: 5, nome: 'Carlos Ferreira', email: 'carlos@email.com', creci: '567890', status: 'approved', telefone: '(11) 95555-5555' },

    </div>

  </div>})

</template>

])

<script setup lang="ts">

import { ref, computed } from 'vue'const corretoresPendentes = computed(() => 



const corretores = ref([  corretores.value.filter(corretor => corretor.status === 'pending').lengthconst searchTerm = ref('')

  { id: 1, nome: 'João Silva', email: 'joao@email.com', creci: '123456', status: 'approved', telefone: '(11) 99999-9999' },

  { id: 2, nome: 'Maria Santos', email: 'maria@email.com', creci: '234567', status: 'pending', telefone: '(11) 98888-8888' },)

  { id: 3, nome: 'Pedro Oliveira', email: 'pedro@email.com', creci: '345678', status: 'approved', telefone: '(11) 97777-7777' },

  { id: 4, nome: 'Ana Costa', email: 'ana@email.com', creci: '456789', status: 'pending', telefone: '(11) 96666-6666' },</script>// Termo de pesquisa

  { id: 5, nome: 'Carlos Ferreira', email: 'carlos@email.com', creci: '567890', status: 'approved', telefone: '(11) 95555-5555' },

])



const searchTerm = ref('')<template>const corretoresFiltrados = computed(() => {const searchTerm = ref('')



const corretoresFiltrados = computed(() => {  <div class="corretores-container">

  const termo = searchTerm.value.toLowerCase()

  return corretores.value.filter(corretor =>     <div class="corretores-header">  const termo = searchTerm.value.toLowerCase()

    corretor.nome.toLowerCase().includes(termo) ||

    corretor.email.toLowerCase().includes(termo) ||      <div class="header-content">

    corretor.creci.includes(termo) ||

    corretor.telefone.includes(termo)        <h1 class="title">Corretores</h1>  return corretores.value.filter(corretor => // Corretores filtrados baseado na pesquisa

  )

})        <div class="pending-badge">



const corretoresPendentes = computed(() =>           {{ corretoresPendentes }} pendentes    corretor.nome.toLowerCase().includes(termo) ||const corretoresFiltrados = computed(() => {

  corretores.value.filter(corretor => corretor.status === 'pending').length

)        </div>

</script>

      </div>    corretor.email.toLowerCase().includes(termo) ||  const termo = searchTerm.value.toLowerCase()

<style scoped>

.corretores-container {      <div class="search-box">

  padding: 2rem;

  width: 100%;        <input     corretor.creci.includes(termo) ||  return corretores.value.filter(corretor => 

  height: 100%;

  overflow-y: auto;          type="text"

}

          v-model="searchTerm"    corretor.telefone.includes(termo)    corretor.nome.toLowerCase().includes(termo) ||

.corretores-header {

  display: flex;          placeholder="Pesquisar por nome, email, CRECI ou telefone..."

  justify-content: space-between;

  align-items: center;          class="search-input"  )    corretor.email.toLowerCase().includes(termo) ||

  margin-bottom: 2rem;

  gap: 2rem;        >

}

        <span class="search-icon">🔍</span>})    corretor.creci.includes(termo) ||

.header-content {

  display: flex;      </div>

  align-items: center;

  gap: 1rem;    </div>    corretor.telefone.includes(termo)

}



.title {

  color: white;    <div class="corretores-list">const corretoresPendentes = computed(() =>   )

  font-size: 1.75rem;

  font-weight: 700;      <div v-for="corretor in corretoresFiltrados"

  margin: 0;

}           :key="corretor.id"  corretores.value.filter(corretor => corretor.status === 'pending').length})



.pending-badge {           class="corretor-card"

  background: rgba(239,68,68,0.1);

  color: #ef4444;           :class="{ 'pending': corretor.status === 'pending' }">)

  padding: 0.5rem 1rem;

  border-radius: 6px;        <div class="corretor-info">

  font-size: 0.875rem;

  font-weight: 500;          <div class="corretor-principal"></script>// Total de corretores pendentes

}

            <h3 class="corretor-nome">{{ corretor.nome }}</h3>

.search-box {

  position: relative;            <span class="corretor-creci">CRECI: {{ corretor.creci }}</span>const corretoresPendentes = computed(() => 

  flex: 1;

  max-width: 400px;          </div>

}

          <div class="corretor-contato"><template>  corretores.value.filter(corretor => corretor.status === 'pending').length

.search-input {

  width: 100%;            <span class="corretor-email">{{ corretor.email }}</span>

  padding: 0.75rem 1rem 0.75rem 2.5rem;

  background: rgba(255,255,255,0.05);            <span class="corretor-telefone">{{ corretor.telefone }}</span>  <div class="corretores-container">)

  border: 1px solid rgba(255,255,255,0.1);

  border-radius: 8px;          </div>

  color: white;

  font-size: 0.875rem;        </div>    <div class="corretores-header">&lt;/script&gt;

  transition: all 0.2s;

}        <div class="corretor-status">



.search-input::placeholder {          <span class="status-badge" :class="corretor.status">      <div class="header-content">

  color: rgba(255,255,255,0.4);

}            {{ corretor.status === 'approved' ? 'Aprovado' : 'Pendente' }}



.search-input:focus {          </span>        <h1 class="title">Corretores</h1>&lt;template&gt;

  outline: none;

  background: rgba(255,255,255,0.08);        </div>

  border-color: rgba(255,255,255,0.2);

}      </div>        <div class="pending-badge">  &lt;DashboardLayout&gt;



.search-icon {    </div>

  position: absolute;

  left: 0.75rem;  </div>          {{ corretoresPendentes }} pendentes    &lt;div class="corretores-container"&gt;

  top: 50%;

  transform: translateY(-50%);</template>

  color: rgba(255,255,255,0.4);

  font-size: 0.875rem;        </div>      &lt;div class="corretores-header"&gt;

}

<style scoped>

.corretores-list {

  display: grid;.corretores-container {      </div>        &lt;div class="header-content"&gt;

  gap: 1rem;

}  padding: 2rem;



.corretor-card {  width: 100%;      <div class="search-box">          &lt;h1 class="title"&gt;Corretores&lt;/h1&gt;

  background: rgba(255,255,255,0.05);

  border: 1px solid rgba(255,255,255,0.1);  height: 100%;

  border-radius: 12px;

  padding: 1.25rem;  overflow-y: auto;        <input           &lt;div class="pending-badge"&gt;

  display: flex;

  justify-content: space-between;}

  align-items: center;

  transition: all 0.2s;          type="text"             {{ corretoresPendentes }} pendentes

}

.corretores-header {

.corretor-card:hover {

  background: rgba(255,255,255,0.08);  display: flex;          v-model="searchTerm"           &lt;/div&gt;

  transform: translateY(-2px);

}  justify-content: space-between;



.corretor-info {  align-items: center;          placeholder="Pesquisar por nome, email, CRECI ou telefone..."        &lt;/div&gt;

  display: flex;

  flex-direction: column;  margin-bottom: 2rem;

  gap: 0.5rem;

}  gap: 2rem;          class="search-input"        &lt;div class="search-box"&gt;



.corretor-principal {}

  display: flex;

  align-items: center;        >          &lt;input 

  gap: 1rem;

}.header-content {



.corretor-nome {  display: flex;        <span class="search-icon">🔍</span>            type="text" 

  color: white;

  font-size: 1rem;  align-items: center;

  font-weight: 600;

  margin: 0;  gap: 1rem;      </div>            v-model="searchTerm" 

}

}

.corretor-creci {

  color: rgba(255,255,255,0.6);    </div>            placeholder="Pesquisar por nome, email, CRECI ou telefone..."

  font-size: 0.875rem;

}.title {



.corretor-contato {  color: white;            class="search-input"

  display: flex;

  gap: 1.5rem;  font-size: 1.75rem;

}

  font-weight: 700;    <div class="corretores-list">          &gt;

.corretor-email,

.corretor-telefone {  margin: 0;

  color: rgba(255,255,255,0.6);

  font-size: 0.875rem;}      <div v-for="corretor in corretoresFiltrados"           &lt;span class="search-icon"&gt;🔍&lt;/span&gt;

}



.status-badge {

  padding: 0.5rem 1rem;.pending-badge {           :key="corretor.id"         &lt;/div&gt;

  border-radius: 6px;

  font-size: 0.875rem;  background: rgba(239,68,68,0.1);

  font-weight: 500;

}  color: #ef4444;           class="corretor-card"      &lt;/div&gt;



.status-badge.approved {  padding: 0.5rem 1rem;

  background: rgba(16,185,129,0.1);

  color: #10b981;  border-radius: 6px;           :class="{ 'pending': corretor.status === 'pending' }">

}

  font-size: 0.875rem;

.status-badge.pending {

  background: rgba(239,68,68,0.1);  font-weight: 500;        <div class="corretor-info">      &lt;div class="corretores-list"&gt;

  color: #ef4444;

}}



.corretor-card.pending {          <div class="corretor-principal">        &lt;div v-for="corretor in corretoresFiltrados" 

  border-color: rgba(239,68,68,0.2);

}.search-box {



@media (max-width: 768px) {  position: relative;            <h3 class="corretor-nome">{{ corretor.nome }}</h3>             :key="corretor.id" 

  .corretores-header {

    flex-direction: column;  flex: 1;

    align-items: stretch;

  }  max-width: 400px;            <span class="corretor-creci">CRECI: {{ corretor.creci }}</span>             class="corretor-card"



  .search-box {}

    max-width: none;

  }          </div>             :class="{ 'pending': corretor.status === 'pending' }"&gt;



  .corretor-card {.search-input {

    flex-direction: column;

    align-items: flex-start;  width: 100%;          <div class="corretor-contato">          &lt;div class="corretor-info"&gt;

    gap: 1rem;

  }  padding: 0.75rem 1rem 0.75rem 2.5rem;



  .corretor-principal {  background: rgba(255,255,255,0.05);            <span class="corretor-email">{{ corretor.email }}</span>            &lt;div class="corretor-principal"&gt;

    flex-direction: column;

    align-items: flex-start;  border: 1px solid rgba(255,255,255,0.1);

    gap: 0.25rem;

  }  border-radius: 8px;            <span class="corretor-telefone">{{ corretor.telefone }}</span>              &lt;h3 class="corretor-nome"&gt;{{ corretor.nome }}&lt;/h3&gt;



  .corretor-contato {  color: white;

    flex-direction: column;

    gap: 0.25rem;  font-size: 0.875rem;          </div>              &lt;span class="corretor-creci"&gt;CRECI: {{ corretor.creci }}&lt;/span&gt;

  }

}  transition: all 0.2s;

</style>]]>
}        </div>            &lt;/div&gt;



.search-input::placeholder {        <div class="corretor-status">            &lt;div class="corretor-contato"&gt;

  color: rgba(255,255,255,0.4);

}          <span class="status-badge" :class="corretor.status">              &lt;span class="corretor-email"&gt;{{ corretor.email }}&lt;/span&gt;



.search-input:focus {            {{ corretor.status === 'approved' ? 'Aprovado' : 'Pendente' }}              &lt;span class="corretor-telefone"&gt;{{ corretor.telefone }}&lt;/span&gt;

  outline: none;

  background: rgba(255,255,255,0.08);          </span>            &lt;/div&gt;

  border-color: rgba(255,255,255,0.2);

}        </div>          &lt;/div&gt;



.search-icon {      </div>          &lt;div class="corretor-status"&gt;

  position: absolute;

  left: 0.75rem;    </div>            &lt;span class="status-badge" :class="corretor.status"&gt;

  top: 50%;

  transform: translateY(-50%);  </div>              {{ corretor.status === 'approved' ? 'Aprovado' : 'Pendente' }}

  color: rgba(255,255,255,0.4);

  font-size: 0.875rem;</template>            &lt;/span&gt;

}

          &lt;/div&gt;

.corretores-list {

  display: grid;<style scoped>        &lt;/div&gt;

  gap: 1rem;

}.corretores-container {      &lt;/div&gt;



.corretor-card {  padding: 2rem;    &lt;/div&gt;

  background: rgba(255,255,255,0.05);

  border: 1px solid rgba(255,255,255,0.1);  width: 100%;  &lt;/DashboardLayout&gt;

  border-radius: 12px;

  padding: 1.25rem;  height: 100%;&lt;/template&gt;

  display: flex;

  justify-content: space-between;  overflow-y: auto;

  align-items: center;

  transition: all 0.2s;}&lt;style scoped&gt;

}

.corretores-container {

.corretor-card:hover {

  background: rgba(255,255,255,0.08);.corretores-header {  padding: 2rem;

  transform: translateY(-2px);

}  display: flex;  width: 100%;



.corretor-info {  justify-content: space-between;}

  display: flex;

  flex-direction: column;  align-items: center;

  gap: 0.5rem;

}  margin-bottom: 2rem;.corretores-header {



.corretor-principal {  gap: 2rem;  display: flex;

  display: flex;

  align-items: center;}  justify-content: space-between;

  gap: 1rem;

}  align-items: center;



.corretor-nome {.header-content {  margin-bottom: 2rem;

  color: white;

  font-size: 1rem;  display: flex;  gap: 2rem;

  font-weight: 600;

  margin: 0;  align-items: center;}

}

  gap: 1rem;

.corretor-creci {

  color: rgba(255,255,255,0.6);}.header-content {

  font-size: 0.875rem;

}  display: flex;



.corretor-contato {.title {  align-items: center;

  display: flex;

  gap: 1.5rem;  color: white;  gap: 1rem;

}

  font-size: 1.75rem;}

.corretor-email,

.corretor-telefone {  font-weight: 700;

  color: rgba(255,255,255,0.6);

  font-size: 0.875rem;  margin: 0;.title {

}

}  color: white;

.status-badge {

  padding: 0.5rem 1rem;  font-size: 1.75rem;

  border-radius: 6px;

  font-size: 0.875rem;.pending-badge {  font-weight: 700;

  font-weight: 500;

}  background: rgba(239,68,68,0.1);  margin: 0;



.status-badge.approved {  color: #ef4444;}

  background: rgba(16,185,129,0.1);

  color: #10b981;  padding: 0.5rem 1rem;

}

  border-radius: 6px;.pending-badge {

.status-badge.pending {

  background: rgba(239,68,68,0.1);  font-size: 0.875rem;  background: rgba(239,68,68,0.1);

  color: #ef4444;

}  font-weight: 500;  color: #ef4444;



.corretor-card.pending {}  padding: 0.5rem 1rem;

  border-color: rgba(239,68,68,0.2);

}  border-radius: 6px;



@media (max-width: 768px) {.search-box {  font-size: 0.875rem;

  .corretores-header {

    flex-direction: column;  position: relative;  font-weight: 500;

    align-items: stretch;

  }  flex: 1;}



  .search-box {  max-width: 400px;

    max-width: none;

  }}.search-box {



  .corretor-card {  position: relative;

    flex-direction: column;

    align-items: flex-start;.search-input {  flex: 1;

    gap: 1rem;

  }  width: 100%;  max-width: 400px;



  .corretor-principal {  padding: 0.75rem 1rem 0.75rem 2.5rem;}

    flex-direction: column;

    align-items: flex-start;  background: rgba(255,255,255,0.05);

    gap: 0.25rem;

  }  border: 1px solid rgba(255,255,255,0.1);.search-input {



  .corretor-contato {  border-radius: 8px;  width: 100%;

    flex-direction: column;

    gap: 0.25rem;  color: white;  padding: 0.75rem 1rem 0.75rem 2.5rem;

  }

}  font-size: 0.875rem;  background: rgba(255,255,255,0.05);

</style>]]>
  transition: all 0.2s;  border: 1px solid rgba(255,255,255,0.1);

}  border-radius: 8px;

  color: white;

.search-input::placeholder {  font-size: 0.875rem;

  color: rgba(255,255,255,0.4);  transition: all 0.2s;

}}



.search-input:focus {.search-input::placeholder {

  outline: none;  color: rgba(255,255,255,0.4);

  background: rgba(255,255,255,0.08);}

  border-color: rgba(255,255,255,0.2);

}.search-input:focus {

  outline: none;

.search-icon {  background: rgba(255,255,255,0.08);

  position: absolute;  border-color: rgba(255,255,255,0.2);

  left: 0.75rem;}

  top: 50%;

  transform: translateY(-50%);.search-icon {

  color: rgba(255,255,255,0.4);  position: absolute;

  font-size: 0.875rem;  left: 0.75rem;

}  top: 50%;

  transform: translateY(-50%);

.corretores-list {  color: rgba(255,255,255,0.4);

  display: grid;  font-size: 0.875rem;

  gap: 1rem;}

}

.corretores-list {

.corretor-card {  display: grid;

  background: rgba(255,255,255,0.05);  gap: 1rem;

  border: 1px solid rgba(255,255,255,0.1);}

  border-radius: 12px;

  padding: 1.25rem;.corretor-card {

  display: flex;  background: rgba(255,255,255,0.05);

  justify-content: space-between;  border: 1px solid rgba(255,255,255,0.1);

  align-items: center;  border-radius: 12px;

  transition: all 0.2s;  padding: 1.25rem;

}  display: flex;

  justify-content: space-between;

.corretor-card:hover {  align-items: center;

  background: rgba(255,255,255,0.08);  transition: all 0.2s;

  transform: translateY(-2px);}

}

.corretor-card:hover {

.corretor-info {  background: rgba(255,255,255,0.08);

  display: flex;  transform: translateY(-2px);

  flex-direction: column;}

  gap: 0.5rem;

}.corretor-info {

  display: flex;

.corretor-principal {  flex-direction: column;

  display: flex;  gap: 0.5rem;

  align-items: center;}

  gap: 1rem;

}.corretor-principal {

  display: flex;

.corretor-nome {  align-items: center;

  color: white;  gap: 1rem;

  font-size: 1rem;}

  font-weight: 600;

  margin: 0;.corretor-nome {

}  color: white;

  font-size: 1rem;

.corretor-creci {  font-weight: 600;

  color: rgba(255,255,255,0.6);  margin: 0;

  font-size: 0.875rem;}

}

.corretor-creci {

.corretor-contato {  color: rgba(255,255,255,0.6);

  display: flex;  font-size: 0.875rem;

  gap: 1.5rem;}

}

.corretor-contato {

.corretor-email,  display: flex;

.corretor-telefone {  gap: 1.5rem;

  color: rgba(255,255,255,0.6);}

  font-size: 0.875rem;

}.corretor-email,

.corretor-telefone {

.status-badge {  color: rgba(255,255,255,0.6);

  padding: 0.5rem 1rem;  font-size: 0.875rem;

  border-radius: 6px;}

  font-size: 0.875rem;

  font-weight: 500;.status-badge {

}  padding: 0.5rem 1rem;

  border-radius: 6px;

.status-badge.approved {  font-size: 0.875rem;

  background: rgba(16,185,129,0.1);  font-weight: 500;

  color: #10b981;}

}

.status-badge.approved {

.status-badge.pending {  background: rgba(16,185,129,0.1);

  background: rgba(239,68,68,0.1);  color: #10b981;

  color: #ef4444;}

}

.status-badge.pending {

.corretor-card.pending {  background: rgba(239,68,68,0.1);

  border-color: rgba(239,68,68,0.2);  color: #ef4444;

}}



@media (max-width: 768px) {.corretor-card.pending {

  .corretores-header {  border-color: rgba(239,68,68,0.2);

    flex-direction: column;}

    align-items: stretch;

  }@media (max-width: 768px) {

  .corretores-header {

  .search-box {    flex-direction: column;

    max-width: none;    align-items: stretch;

  }  }



  .corretor-card {  .search-box {

    flex-direction: column;    max-width: none;

    align-items: flex-start;  }

    gap: 1rem;

  }  .corretor-card {

    flex-direction: column;

  .corretor-principal {    align-items: flex-start;

    flex-direction: column;    gap: 1rem;

    align-items: flex-start;  }

    gap: 0.25rem;

  }  .corretor-principal {

    flex-direction: column;

  .corretor-contato {    align-items: flex-start;

    flex-direction: column;    gap: 0.25rem;

    gap: 0.25rem;  }

  }

}  .corretor-contato {

</style>]]>    flex-direction: column;
    gap: 0.25rem;
  }
}
&lt;/style&gt;
