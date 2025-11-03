<script setup lang="ts">
import { ref, computed } from 'vue'
import { Line } from 'vue-chartjs'
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Title,
  Tooltip,
  Legend,
  Filler,
} from 'chart.js'

ChartJS.register(
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Title,
  Tooltip,
  Legend,
  Filler
)

const chartData = ref({
  labels: ['10k', '15k', '20k', '25k', '30k', '35k', '40k', '45k', '50k', '55k', '60k'],
  datasets: [
    {
      label: 'Sales',
      data: [25, 30, 28, 35, 64, 42, 38, 45, 52, 48, 55],
      borderColor: '#667eea',
      backgroundColor: 'rgba(102, 126, 234, 0.1)',
      fill: true,
      tension: 0.4,
      pointRadius: 4,
      pointBackgroundColor: '#667eea',
      pointBorderColor: '#fff',
      pointBorderWidth: 2,
      pointHoverRadius: 6,
    },
  ],
})

const chartOptions = ref({
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: {
      display: false,
    },
    tooltip: {
      backgroundColor: '#1e293b',
      padding: 12,
      cornerRadius: 8,
      titleFont: {
        size: 14,
      },
      bodyFont: {
        size: 13,
      },
    },
  },
  scales: {
    x: {
      grid: {
        display: false,
      },
      ticks: {
        color: '#64748b',
        font: {
          size: 11,
        },
      },
    },
    y: {
      grid: {
        color: '#f1f5f9',
        borderDash: [5, 5],
      },
      ticks: {
        color: '#64748b',
        font: {
          size: 11,
        },
        callback: (value: any) => value + '%',
      },
      max: 100,
    },
  },
})

// Mock data for corretores (brokers) and clientes (clients)
const brokers = ref([
  { id: 1, status: 'approved' },
  { id: 2, status: 'approved' },
  { id: 3, status: 'rejected' },
  { id: 4, status: 'pending' },
  { id: 5, status: 'approved' },
  { id: 6, status: 'pending' },
])

const clients = ref([
  { id: 1, status: 'approved' },
  { id: 2, status: 'not_approved' },
  { id: 3, status: 'approved' },
  { id: 4, status: 'pending' },
  { id: 5, status: 'approved' },
  { id: 6, status: 'pending' },
  { id: 7, status: 'not_approved' },
])

const totalBrokers = computed(() => brokers.value.length)
const brokersApproved = computed(() => brokers.value.filter(b => b.status === 'approved').length)
const brokersRejected = computed(() => brokers.value.filter(b => b.status === 'rejected').length)
const brokersPending = computed(() => brokers.value.filter(b => b.status === 'pending').length)

const totalClients = computed(() => clients.value.length)
const clientsApproved = computed(() => clients.value.filter(c => c.status === 'approved').length)
const clientsNotApproved = computed(() => clients.value.filter(c => c.status === 'not_approved').length)
const clientsPending = computed(() => clients.value.filter(c => c.status === 'pending').length)

const stats = ref([
  {
    key: 'brokers',
    title: 'Corretores',
    total: totalBrokers,
    approved: brokersApproved,
    rejected: brokersRejected
  },
  {
    key: 'clients',
    title: 'Clientes',
    total: totalClients,
    approved: clientsApproved,
    notApproved: clientsNotApproved,
    notApproved: clientsNotApproved
  },
  {
    key: 'brokersPending',
    title: 'Corretores Pendentes',
    total: brokersPending,
    icon: '🏠',  // ícone casa como na barra lateral⭐',
  },
  {
    key: 'clientsPending',
    title: 'Clientes Pendentes',
    total: clientsPending,
    icon: '📊',  // ícone gráfico como na barra lateral�',
  },
])

// Resolved stats: converte possíveis computed refs em valores primitivos para facilitar o template
const resolvedStats = computed(() => {
  return stats.value.map((s: any) => ({
    key: s.key,
    title: s.title,
    total: typeof s.total === 'object' && 'value' in s.total ? s.total.value : s.total,
    approved: s.approved ? (typeof s.approved === 'object' && 'value' in s.approved ? s.approved.value : s.approved) : undefined,
    rejected: s.rejected ? (typeof s.rejected === 'object' && 'value' in s.rejected ? s.rejected.value : s.rejected) : undefined,
    notApproved: s.notApproved ? (typeof s.notApproved === 'object' && 'value' in s.notApproved ? s.notApproved.value : s.notApproved) : undefined,
  }))
})
</script>

<template>
  <div class="dashboard">
    <div class="dashboard-header">
      <h1 class="dashboard-title">Dashboard</h1>
      <div class="header-actions">
        <button class="btn-notification">
          Notificações
        </button>
      </div>
    </div>

    <div class="stats-grid">
      <div v-for="(stat, index) in resolvedStats" :key="index" class="stat-card">
        <div class="stat-content">
          <div class="stat-info">
            <h3 class="stat-title">{{ stat.title }}</h3>
            <p class="stat-value">{{ stat.total }}</p>

            <div class="stat-subcounts" v-if="stat.key === 'brokers' || stat.key === 'clients'">
              <div class="mini-badge approved">
                <div class="mini-icon">
                  <span class="arrow up">▲</span>
                </div>
                <div class="mini-label">Aprovados</div>
                <div class="mini-count">{{ stat.approved ?? 0 }}</div>
              </div>

              <div v-if="stat.rejected !== undefined" class="mini-badge rejected">
                <div class="mini-icon">
                  <span class="arrow down">▼</span>
                </div>
                <div class="mini-label">Reprovados</div>
                <div class="mini-count">{{ stat.rejected ?? 0 }}</div>
              </div>

              <div v-if="stat.notApproved !== undefined" class="mini-badge rejected">
                <div class="mini-icon">
                  <span class="arrow down">▼</span>
                </div>
                <div class="mini-label">Reprovados</div>
                <div class="mini-count">{{ stat.notApproved ?? 0 }}</div>
              </div>
            </div>
          </div>
        </div>
        <div class="stat-icon" v-if="stat.key === 'brokers'">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="3" y="3" width="7" height="7"></rect>
            <rect x="14" y="3" width="7" height="7"></rect>
            <rect x="14" y="14" width="7" height="7"></rect>
            <rect x="3" y="14" width="7" height="7"></rect>
          </svg>
        </div>
        <div class="stat-icon" v-else-if="stat.key === 'clients'">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M17 21v-2a4 4 0 0 0-3-3.87"></path>
            <path d="M7 21v-2a4 4 0 0 1 3-3.87"></path>
            <circle cx="12" cy="7" r="4"></circle>
          </svg>
        </div>
        <div class="stat-icon" v-else-if="stat.key === 'brokersPending'">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"></path>
            <polyline points="9 22 9 12 15 12 15 22"></polyline>
          </svg>
        </div>
        <div class="stat-icon" v-else-if="stat.key === 'clientsPending'">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="18" y1="20" x2="18" y2="10"></line>
            <line x1="12" y1="20" x2="12" y2="4"></line>
            <line x1="6" y1="20" x2="6" y2="14"></line>
          </svg>
        </div>
      </div>
    </div>

    <div class="chart-section">
      <div class="chart-header">
        <h2>Gráfico de CRM</h2>
        <select class="month-selector">
          <option>October</option>
          <option>November</option>
          <option>December</option>
        </select>
      </div>
      <div class="chart-container">
        <Line :data="chartData" :options="chartOptions" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.dashboard {
  min-width: 100%;
  min-height: 100%;
  padding: 2rem;
  box-sizing: border-box;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 2rem;
  background: linear-gradient(to bottom, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0.05));
  border-radius: 16px;
  flex: 1;
}

.dashboard-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}

.dashboard-header h1 {
  font-size: 2rem;
  margin: 0;
}

.dashboard-title {
  display: inline-block;
  color: white;
  font-weight: 700;
  font-size: 1.75rem;
}

.header-actions {
  display: flex;
  gap: 1rem;
}

.btn-notification {
  padding: 0.5rem 1rem;
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 8px;
  color: rgba(255,255,255,0.85);
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-notification:hover {
  border-color: rgba(255,255,255,0.12);
  color: white;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.5rem;
  width: 100%;
}

.stat-card {
  background: rgba(255,255,255,0.15);
  border-radius: 12px;
  padding: 1.25rem;
  border: 1px solid rgba(255,255,255,0.2);
  transition: all 0.18s ease;
  backdrop-filter: blur(8px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  display: flex;
  flex-direction: column;
  min-height: 140px;
  position: relative;
}

.stat-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 30px rgba(2,6,23,0.6);
}

.stat-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.75rem;
  flex: 1;
}

.stat-info {
  flex: 1;
  min-width: 0;
  max-width: calc(100% - 54px);
}

.stat-title {
  color: rgba(255,255,255,0.95);
  font-size: 0.95rem;
  font-weight: 600;
  margin: 0 0 0.6rem 0;
  text-shadow: 0 1px 2px rgba(0,0,0,0.1);
}

.stat-value {
  color: white;
  font-size: 1.6rem;
  font-weight: 700;
  margin: 0 0 0.5rem 0;
  text-shadow: 0 1px 3px rgba(0,0,0,0.2);
}

.stat-subcounts {
  display: flex;
  gap: 0.5rem;
  margin-top: 0.5rem;
}

.mini-badge {
  height: 28px;
  background: rgba(255,255,255,0.03);
  border-radius: 6px;
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 8px;
  padding: 0 10px;
  box-sizing: border-box;
  min-width: 120px;
}

.mini-badge .mini-icon {
  display: flex;
  align-items: center;
}

.mini-badge .mini-label {
  font-size: 0.75rem;
  color: rgba(255,255,255,0.7);
  letter-spacing: 0.2px;
  flex: 1;
  padding-left: 4px;
}

.mini-badge .mini-count {
  font-size: 0.875rem;
  font-weight: 600;
  color: white;
  padding-left: 8px;
  margin-right: 4px;
  border-left: 1px solid rgba(255,255,255,0.1);
}

.mini-badge.approved {
  background: rgba(16,185,129,0.1);
}

.mini-badge.rejected {
  background: rgba(239,68,68,0.1);
}

.arrow.up {
  color: rgb(16,185,129);
  font-size: 0.7rem;
}

.arrow.down {
  color: rgb(239,68,68);
  font-size: 0.7rem;
}

.arrow.up {
  color: #10b981;
  font-size: 0.85rem;
}

.arrow.down {
  color: #ef4444;
  font-size: 0.85rem;
}

.stat-icon {
  width: 42px;
  height: 42px;
  border-radius: 8px;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-shrink: 0;
  color: #94a3b8;
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(255,255,255,0.06);
  transition: all 0.2s ease;
  position: absolute;
  top: 18px;
  right: 18px;
  margin: 0;
}

.stat-icon svg {
  width: 24px;
  height: 24px;
  stroke-width: 2;
}

.stat-icon svg {
  width: 24px;
  height: 24px;
  stroke-width: 2;
}

.stat-card:hover .stat-icon {
  color: white;
  background: rgba(255,255,255,0.08);
  border-color: rgba(255,255,255,0.1);
}

.chart-section {
  background: rgba(255,255,255,0.15);
  border-radius: 12px;
  padding: 1.5rem;
  border: 1px solid rgba(255,255,255,0.2);
  width: 100%;
  flex: 1;
  min-height: 0;
  overflow: hidden; /* evita que o gráfico vaze para fora do card */
  backdrop-filter: blur(8px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.chart-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}

.chart-header h2 {
  font-size: 1.25rem;
  color: white;
  margin: 0;
  font-weight: 600;
}

.month-selector {
  padding: 0.5rem 1rem;
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 8px;
  color: rgba(255,255,255,0.85);
  font-size: 0.9rem;
  cursor: pointer;
  background: rgba(255,255,255,0.02);
  transition: border-color 0.2s;
}

.month-selector:focus {
  outline: none;
  border-color: rgba(255,255,255,0.12);
}

.chart-container {
  height: 240px; /* reduz altura do gráfico para evitar overflow */
  position: relative;
}

.chart-container canvas {
  display: block;
  max-height: 100% !important;
  width: 100% !important;
}

.stat-content {
  gap: 0.75rem;
}

@media (max-width: 768px) {
  .dashboard-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }

  .stats-grid {
    grid-template-columns: 1fr;
  }

  .chart-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }
}
</style>
