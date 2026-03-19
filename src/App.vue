<script setup>
import { ref, reactive } from 'vue';
import axios from 'axios';

const form = reactive({
  nome: '', email: '', cep: '', logradouro: '', bairro: '', cidade: '', data: '', hora: ''
});

const climaAlerta = ref(null);
const carregandoCep = ref(false);

const buscarEndereco = async () => {
  const cepLimpo = form.cep.replace(/\D/g, '');
  if (cepLimpo.length === 8) {
    carregandoCep.value = true;
    try {
      const { data } = await axios.get(`https://viacep.com.br/ws/${cepLimpo}/json/`);
      if (!data.erro) {
        form.logradouro = data.logradouro;
        form.bairro = data.bairro;
        form.cidade = data.localidade;
      }
    } finally {
      carregandoCep.value = false;
    }
  }
};

const verificarClima = () => {
  if (form.data) {
    climaAlerta.value = "Previsão de chuva para a data selecionada. Recomendamos chegar 15 min antes.";
  }
};

const enviarAgendamento = () => {
  alert(`✅ Sucesso! Agendamento confirmado para ${form.nome}.`);
};
</script>

<template>
  <div class="min-h-screen bg-slate-50 flex items-center justify-center p-6">
    <div class="w-full max-w-xl bg-white rounded-3xl shadow-2xl shadow-blue-100 overflow-hidden border border-slate-100">
      
      <div class="bg-gradient-to-r from-blue-700 to-indigo-600 p-8 text-center">
        <div class="inline-flex items-center justify-center w-16 h-16 bg-white/20 rounded-full mb-4 backdrop-blur-sm">
          <span class="text-3xl">🏥</span>
        </div>
        <h1 class="text-2xl font-extrabold text-white tracking-tight uppercase">MedCenter Digital</h1>
        <p class="text-blue-100 text-sm mt-1 font-medium">Portal de Agendamento Inteligente</p>
      </div>

      <div class="p-8">
        <form @submit.prevent="enviarAgendamento" class="space-y-5">
          
          <div class="space-y-4">
            <h2 class="text-xs font-bold text-slate-400 uppercase tracking-widest border-b pb-2">Identificação do Paciente</h2>
            <div class="grid grid-cols-1 gap-4">
              <input v-model="form.nome" type="text" placeholder="Nome Completo" required 
                class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-500 outline-none transition-all">
              <input v-model="form.email" type="email" placeholder="E-mail de contato" required 
                class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-500 outline-none transition-all">
            </div>
          </div>

          <div class="space-y-4 pt-2">
            <h2 class="text-xs font-bold text-slate-400 uppercase tracking-widest border-b pb-2">Localização</h2>
            <div class="flex gap-2">
              <input v-model="form.cep" @blur="buscarEndereco" type="text" placeholder="CEP (00000000)" 
                class="flex-1 px-4 py-3 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white outline-none">
              <div v-if="carregandoCep" class="flex items-center px-3 text-blue-600 animate-spin">⌛</div>
            </div>
            <input v-model="form.logradouro" type="text" placeholder="Endereço Automático" readonly 
              class="w-full px-4 py-3 rounded-xl border border-slate-100 bg-slate-50 text-slate-500 italic cursor-not-allowed">
          </div>

          <div class="space-y-4 pt-2">
            <h2 class="text-xs font-bold text-slate-400 uppercase tracking-widest border-b pb-2">Data e Hora</h2>
            <div class="grid grid-cols-2 gap-4">
              <input v-model="form.data" @change="verificarClima" type="date" required 
                class="px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-500 outline-none">
              <select v-model="form.hora" required 
                class="px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-500 outline-none bg-white">
                <option value="" disabled selected>Horário</option>
                <option value="08:00">08:00 AM</option>
                <option value="10:00">10:00 AM</option>
                <option value="14:00">02:00 PM</option>
              </select>
            </div>
          </div>

          <div v-if="climaAlerta" class="flex items-center gap-3 p-4 bg-amber-50 rounded-2xl border border-amber-100 text-amber-800 shadow-sm animate-bounce-short">
            <span class="text-2xl">🌧️</span>
            <p class="text-xs font-semibold leading-relaxed">{{ climaAlerta }}</p>
          </div>

          <button type="submit" 
            class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-4 rounded-2xl shadow-lg shadow-blue-200 transition-all active:scale-95 uppercase tracking-wider text-sm">
            Finalizar Agendamento
          </button>
        </form>
      </div>

      <footer class="bg-slate-50 p-4 text-center border-t border-slate-100">
        <p class="text-[10px] text-slate-400 font-bold tracking-widest uppercase">Tecnologia Node.js + Vue.js</p>
      </footer>
    </div>
  </div>
</template>

<style>
  /* Importação e Estilos Globais fora do Template */
  @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&display=swap');
  
  body { 
    font-family: 'Plus Jakarta Sans', sans-serif; 
    margin: 0;
  }

  .animate-bounce-short {
    animation: bounce 1s ease-in-out 1;
  }

  @keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-5px); }
  }
</style>
