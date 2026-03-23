<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Recommendations</h2>
      <p>Set a budget to get AI-powered restocking recommendations for your inventory.</p>
    </div>

    <!-- Success state -->
    <div v-if="orderResult" class="card success-card">
      <div class="card-header">
        <h3 class="card-title">Order Placed Successfully</h3>
      </div>
      <div class="success-body">
        <div class="success-row">
          <span class="success-label">Order Number</span>
          <span class="success-value">{{ orderResult.order_number }}</span>
        </div>
        <div class="success-row">
          <span class="success-label">Total Value</span>
          <span class="success-value">${{ orderResult.total_value.toLocaleString() }}</span>
        </div>
        <div class="success-row">
          <span class="success-label">Order Date</span>
          <span class="success-value">{{ formatDate(orderResult.order_date) }}</span>
        </div>
        <div class="success-row">
          <span class="success-label">Expected Delivery</span>
          <span class="success-value">{{ formatDate(orderResult.expected_delivery) }}</span>
        </div>
        <div class="success-row">
          <span class="success-label">Status</span>
          <span class="badge info">{{ orderResult.status }}</span>
        </div>
      </div>
      <div class="success-actions">
        <button class="btn-secondary" @click="resetOrder">Place Another Order</button>
      </div>
    </div>

    <template v-else>
      <!-- Budget card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Restocking Budget</h3>
          <span class="budget-display">${{ budget.toLocaleString() }}</span>
        </div>
        <div class="slider-wrapper">
          <span class="slider-label">$0</span>
          <input
            type="range"
            class="budget-slider"
            min="0"
            max="100000"
            step="1000"
            v-model.number="budget"
          />
          <span class="slider-label">$100,000</span>
        </div>
        <div class="slider-ticks">
          <span>$0</span>
          <span>$25,000</span>
          <span>$50,000</span>
          <span>$75,000</span>
          <span>$100,000</span>
        </div>
      </div>

      <!-- Recommendations card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items</h3>
          <span v-if="!loading && !error" class="budget-meta">
            {{ recommendations.length }} item{{ recommendations.length !== 1 ? 's' : '' }} within budget
          </span>
        </div>

        <div v-if="loading" class="loading">Loading recommendations...</div>
        <div v-else-if="error" class="error">{{ error }}</div>
        <div v-else-if="recommendations.length === 0" class="empty-state">
          No items fit within the current budget. Try increasing the budget.
        </div>
        <div v-else>
          <div class="table-container">
            <table>
              <thead>
                <tr>
                  <th>SKU</th>
                  <th>Name</th>
                  <th>Trend</th>
                  <th>Forecasted Demand</th>
                  <th>Suggested Qty</th>
                  <th>Unit Cost</th>
                  <th>Total Cost</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="item in recommendations" :key="item.sku">
                  <td><strong>{{ item.sku }}</strong></td>
                  <td>{{ item.name }}</td>
                  <td>
                    <span :class="['badge', item.trend]">{{ item.trend }}</span>
                  </td>
                  <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                  <td>{{ item.suggested_quantity.toLocaleString() }}</td>
                  <td>${{ item.unit_cost.toFixed(2) }}</td>
                  <td>${{ item.total_cost.toLocaleString() }}</td>
                </tr>
              </tbody>
              <tfoot>
                <tr class="summary-row">
                  <td colspan="4"><strong>{{ recommendations.length }} item{{ recommendations.length !== 1 ? 's' : '' }} selected</strong></td>
                  <td><strong>{{ totalSuggestedQty.toLocaleString() }}</strong></td>
                  <td></td>
                  <td>
                    <strong>${{ totalCost.toLocaleString() }}</strong>
                    <span class="budget-remaining"> / ${{ budgetRemaining.toLocaleString() }} remaining</span>
                  </td>
                </tr>
              </tfoot>
            </table>
          </div>

          <div class="actions-row">
            <button
              class="btn-primary"
              :disabled="submitting || recommendations.length === 0"
              @click="placeOrder"
            >
              {{ submitting ? 'Placing Order...' : 'Place Order' }}
            </button>
            <span v-if="orderError" class="order-error">{{ orderError }}</span>
          </div>
        </div>
      </div>
    </template>
  </div>
</template>

<script>
import { ref, computed, watch } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(50000)
    const recommendations = ref([])
    const loading = ref(false)
    const error = ref(null)
    const submitting = ref(false)
    const orderError = ref(null)
    const orderResult = ref(null)

    let debounceTimer = null

    const totalCost = computed(() => {
      return recommendations.value.reduce((sum, item) => sum + item.total_cost, 0)
    })

    const totalSuggestedQty = computed(() => {
      return recommendations.value.reduce((sum, item) => sum + item.suggested_quantity, 0)
    })

    const budgetRemaining = computed(() => {
      return budget.value - totalCost.value
    })

    const loadRecommendations = async (budgetValue) => {
      loading.value = true
      error.value = null
      try {
        recommendations.value = await api.getRestockingRecommendations(budgetValue)
      } catch (err) {
        error.value = 'Failed to load recommendations. Please try again.'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      submitting.value = true
      orderError.value = null
      try {
        const items = recommendations.value.map(item => ({
          sku: item.sku,
          name: item.name,
          quantity: item.suggested_quantity,
          unit_cost: item.unit_cost,
          total_cost: item.total_cost
        }))
        orderResult.value = await api.createRestockingOrder(items)
      } catch (err) {
        orderError.value = 'Failed to place order. Please try again.'
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    const resetOrder = () => {
      orderResult.value = null
      orderError.value = null
      recommendations.value = []
      budget.value = 50000
      loadRecommendations(50000)
    }

    const formatDate = (dateStr) => {
      if (!dateStr) return 'N/A'
      const date = new Date(dateStr)
      if (isNaN(date.getTime())) return dateStr
      return date.toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' })
    }

    watch(budget, (newBudget) => {
      clearTimeout(debounceTimer)
      debounceTimer = setTimeout(() => {
        loadRecommendations(newBudget)
      }, 400)
    }, { immediate: true })

    return {
      budget,
      recommendations,
      loading,
      error,
      submitting,
      orderError,
      orderResult,
      totalCost,
      totalSuggestedQty,
      budgetRemaining,
      placeOrder,
      resetOrder,
      formatDate
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

.budget-display {
  font-size: 1.5rem;
  font-weight: 700;
  color: #2563eb;
  letter-spacing: -0.025em;
}

.slider-wrapper {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.5rem 0;
}

.slider-label {
  font-size: 0.813rem;
  color: #64748b;
  white-space: nowrap;
  min-width: 4rem;
}

.slider-label:last-child {
  text-align: right;
}

.budget-slider {
  flex: 1;
  -webkit-appearance: none;
  appearance: none;
  height: 6px;
  border-radius: 3px;
  background: #e2e8f0;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid #ffffff;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.budget-slider::-webkit-slider-thumb:hover {
  transform: scale(1.15);
  box-shadow: 0 2px 8px rgba(37, 99, 235, 0.5);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid #ffffff;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
}

.budget-slider::-webkit-slider-runnable-track {
  background: linear-gradient(to right, #2563eb 0%, #2563eb var(--progress, 50%), #e2e8f0 var(--progress, 50%), #e2e8f0 100%);
  height: 6px;
  border-radius: 3px;
}

.slider-ticks {
  display: flex;
  justify-content: space-between;
  padding: 0 0.25rem;
  margin-top: 0.25rem;
}

.slider-ticks span {
  font-size: 0.75rem;
  color: #94a3b8;
}

.budget-meta {
  font-size: 0.875rem;
  color: #64748b;
  font-weight: 500;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}

.summary-row {
  background: #f8fafc;
  border-top: 2px solid #e2e8f0;
}

.summary-row td {
  font-size: 0.875rem;
  color: #0f172a;
  padding-top: 0.75rem;
  padding-bottom: 0.75rem;
}

.budget-remaining {
  font-size: 0.75rem;
  color: #64748b;
  font-weight: 400;
}

.actions-row {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem 0 0.25rem;
}

.btn-primary {
  padding: 0.625rem 1.5rem;
  background: #2563eb;
  color: #ffffff;
  border: none;
  border-radius: 6px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease, opacity 0.2s ease;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-secondary {
  padding: 0.625rem 1.5rem;
  background: #ffffff;
  color: #2563eb;
  border: 1px solid #2563eb;
  border-radius: 6px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.btn-secondary:hover {
  background: #eff6ff;
}

.order-error {
  font-size: 0.875rem;
  color: #991b1b;
}

.success-card {
  border-color: #bbf7d0;
  background: #f0fdf4;
}

.success-card .card-header {
  border-bottom-color: #bbf7d0;
}

.success-card .card-title {
  color: #065f46;
}

.success-body {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 0.5rem 0 1.25rem;
}

.success-row {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.success-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #374151;
  min-width: 160px;
}

.success-value {
  font-size: 0.938rem;
  color: #0f172a;
  font-weight: 500;
}

.success-actions {
  padding-top: 0.5rem;
  border-top: 1px solid #bbf7d0;
}
</style>
