# Vue 3 + TypeScript Senior Frontend Developer Interview Preparation Guide

**Position**: Senior Frontend Developer at ePay (Payment Processing Company)
**Interviewer**: Sam Blowes (https://www.linkedin.com/in/blowsie)
**Test Format**: 3-hour onsite coding assessment
**Stack**: Vue 3, TypeScript
**Post-test**: Possible meeting with HR and IT management

---

## Welcome! 🎯

You're preparing for a senior-level position at a payment company. This means they'll evaluate not just your coding skills, but your architectural thinking, security awareness, and production-ready mindset. Let's get you ready!

---

## Table of Contents

1. [Interview Questions & Model Answers](#part-1-interview-questions--model-answers)
2. [Practice Tests](#part-2-practice-tests)
3. [Technical Deep-Dives](#part-3-technical-deep-dives)
4. [Quick Reference Cheatsheet](#part-4-quick-reference-cheatsheet)
5. [Time Management Strategy](#time-management-strategy)
6. [Success Criteria](#success-criteria-what-evaluators-look-for)
7. [Final Encouragement](#final-words-of-encouragement)

---

## Part 1: Interview Questions & Model Answers

### Question 1: "Why did you choose composables over Pinia?"

**What they're really testing:**
- Understanding of state management patterns
- Decision-making based on requirements
- Knowledge of when to reach for heavy vs. lightweight solutions

**Model Answer:**

"Great question! The decision between composables and Pinia depends on several factors:

**When I choose Composables:**
- Local, feature-scoped state that doesn't need to be shared globally
- Simple state that benefits from co-location with the logic
- When I want zero boilerplate and direct reactivity

**When I choose Pinia:**
- Complex state shared across many unrelated components
- State that needs time-travel debugging with Vue DevTools
- When the team benefits from standardized patterns
- State that needs to be reset or replaced entirely
- When plugins (persistence, etc.) add significant value

Let me show you both approaches for a transaction filter feature:

```typescript
// Approach 1: Composable (My choice for this scenario)
// composables/use-transaction-filters.ts
import { ref, computed } from 'vue'

interface TransactionFilters {
  status: string[]
  dateFrom: string | null
  dateTo: string | null
  searchTerm: string
}

export function useTransactionFilters() {
  const filters = ref<TransactionFilters>({
    status: [],
    dateFrom: null,
    dateTo: null,
    searchTerm: ''
  })

  const hasActiveFilters = computed(() => {
    return filters.value.status.length > 0
      || filters.value.dateFrom !== null
      || filters.value.dateTo !== null
      || filters.value.searchTerm !== ''
  })

  function resetFilters() {
    filters.value = {
      status: [],
      dateFrom: null,
      dateTo: null,
      searchTerm: ''
    }
  }

  function applyFilters(newFilters: Partial<TransactionFilters>) {
    filters.value = { ...filters.value, ...newFilters }
  }

  return {
    filters,
    hasActiveFilters,
    resetFilters,
    applyFilters
  }
}
```

```typescript
// Approach 2: Pinia (Better for complex app-wide state)
// stores/transaction-filters.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useTransactionFiltersStore = defineStore('transactionFilters', () => {
  const filters = ref<TransactionFilters>({
    status: [],
    dateFrom: null,
    dateTo: null,
    searchTerm: ''
  })

  // Pinia gives us DevTools integration, persistence plugins, etc.
  const hasActiveFilters = computed(() => {
    return filters.value.status.length > 0
      || filters.value.dateFrom !== null
      || filters.value.dateTo !== null
      || filters.value.searchTerm !== ''
  })

  function $reset() {
    filters.value = {
      status: [],
      dateFrom: null,
      dateTo: null,
      searchTerm: ''
    }
  }

  return { filters, hasActiveFilters, $reset }
})
```

**My decision for this assessment:**

For a 3-hour coding test, I'd likely use composables because:
1. **Faster setup** - No Pinia installation/configuration needed
2. **Simpler mental model** - Direct reactivity, no store ceremony
3. **Better for demos** - Shows pure Vue 3 knowledge
4. **Appropriate scope** - Most test scenarios are feature-scoped, not app-wide

However, if the test explicitly requires multi-route state persistence or has complex cross-component communication, I'd reach for Pinia without hesitation.

**Bonus points:** Mention that you can upgrade from composables to Pinia later if needed - it's a natural migration path."

---

### Question 2: "How would you handle authentication in this app?"

**What they're testing:**
- Security awareness (critical for payment companies)
- Understanding of authentication flows
- Production-ready patterns
- Multi-layer defense thinking

**Model Answer:**

"For a payment application, authentication needs multiple layers of defense. Here's my comprehensive approach:

**Architecture Overview:**
1. **Auth Composable** - Single source of truth for auth state
2. **HTTP Interceptors** - Automatic token injection and refresh
3. **Route Guards** - Navigation protection
4. **API Error Handling** - Graceful 401/403 handling

Let me walk you through the implementation:

```typescript
// composables/use-auth.ts
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'

interface User {
  id: string
  email: string
  role: 'admin' | 'merchant' | 'user'
  merchantId?: string
}

interface AuthTokens {
  accessToken: string
  refreshToken: string
  expiresAt: number
}

// Singleton state shared across all instances
const user = ref<User | null>(null)
const tokens = ref<AuthTokens | null>(null)
const isLoading = ref(false)
const error = ref<string | null>(null)

export function useAuth() {
  const router = useRouter()

  const isAuthenticated = computed(() => user.value !== null)

  const isTokenExpired = computed(() => {
    if (!tokens.value) return true
    return Date.now() >= tokens.value.expiresAt
  })

  async function login(email: string, password: string) {
    isLoading.value = true
    error.value = null

    try {
      const response = await fetch('/api/auth/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email, password })
      })

      if (!response.ok) {
        throw new Error('Invalid credentials')
      }

      const data = await response.json()

      // Store tokens securely
      tokens.value = {
        accessToken: data.accessToken,
        refreshToken: data.refreshToken,
        expiresAt: Date.now() + (data.expiresIn * 1000)
      }

      user.value = data.user

      // Persist to secure storage (httpOnly cookie is better, but localStorage for demo)
      localStorage.setItem('auth_tokens', JSON.stringify(tokens.value))
      localStorage.setItem('user', JSON.stringify(user.value))

      return true
    } catch (e) {
      error.value = e instanceof Error ? e.message : 'Login failed'
      return false
    } finally {
      isLoading.value = false
    }
  }

  async function refreshAccessToken() {
    if (!tokens.value?.refreshToken) {
      await logout()
      return false
    }

    try {
      const response = await fetch('/api/auth/refresh', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ refreshToken: tokens.value.refreshToken })
      })

      if (!response.ok) throw new Error('Refresh failed')

      const data = await response.json()
      tokens.value = {
        accessToken: data.accessToken,
        refreshToken: data.refreshToken,
        expiresAt: Date.now() + (data.expiresIn * 1000)
      }

      localStorage.setItem('auth_tokens', JSON.stringify(tokens.value))
      return true
    } catch {
      await logout()
      return false
    }
  }

  async function logout() {
    // Call logout endpoint to invalidate tokens server-side
    if (tokens.value?.accessToken) {
      await fetch('/api/auth/logout', {
        method: 'POST',
        headers: { 'Authorization': `Bearer ${tokens.value.accessToken}` }
      }).catch(() => {}) // Don't block on logout errors
    }

    user.value = null
    tokens.value = null
    localStorage.removeItem('auth_tokens')
    localStorage.removeItem('user')

    router.push('/login')
  }

  function restoreSession() {
    const storedTokens = localStorage.getItem('auth_tokens')
    const storedUser = localStorage.getItem('user')

    if (storedTokens && storedUser) {
      tokens.value = JSON.parse(storedTokens)
      user.value = JSON.parse(storedUser)

      // Check if token is expired
      if (isTokenExpired.value) {
        refreshAccessToken()
      }
    }
  }

  function hasRole(...roles: User['role'][]) {
    return user.value ? roles.includes(user.value.role) : false
  }

  return {
    user,
    isAuthenticated,
    isLoading,
    error,
    login,
    logout,
    refreshAccessToken,
    restoreSession,
    hasRole,
    getAccessToken: () => tokens.value?.accessToken
  }
}
```

**Layer 2: HTTP Interceptor (if using axios/fetch wrapper)**

```typescript
// utils/api-client.ts
import { useAuth } from '@/composables/use-auth'

class ApiClient {
  private baseURL = '/api'

  async request<T>(
    endpoint: string,
    options: RequestInit = {}
  ): Promise<T> {
    const { getAccessToken, refreshAccessToken, logout } = useAuth()

    const url = `${this.baseURL}${endpoint}`
    const token = getAccessToken()

    const headers = {
      'Content-Type': 'application/json',
      ...options.headers,
      ...(token ? { 'Authorization': `Bearer ${token}` } : {})
    }

    try {
      let response = await fetch(url, { ...options, headers })

      // Handle token expiration
      if (response.status === 401) {
        const refreshed = await refreshAccessToken()

        if (refreshed) {
          // Retry with new token
          const newToken = getAccessToken()
          headers.Authorization = `Bearer ${newToken}`
          response = await fetch(url, { ...options, headers })
        } else {
          // Refresh failed, force logout
          await logout()
          throw new Error('Session expired')
        }
      }

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`)
      }

      return await response.json()
    } catch (error) {
      console.error('API request failed:', error)
      throw error
    }
  }

  get<T>(endpoint: string) {
    return this.request<T>(endpoint, { method: 'GET' })
  }

  post<T>(endpoint: string, data: unknown) {
    return this.request<T>(endpoint, {
      method: 'POST',
      body: JSON.stringify(data)
    })
  }

  put<T>(endpoint: string, data: unknown) {
    return this.request<T>(endpoint, {
      method: 'PUT',
      body: JSON.stringify(data)
    })
  }

  delete<T>(endpoint: string) {
    return this.request<T>(endpoint, { method: 'DELETE' })
  }
}

export const apiClient = new ApiClient()
```

**Layer 3: Route Guards**

```typescript
// router/guards.ts
import { NavigationGuardNext, RouteLocationNormalized } from 'vue-router'
import { useAuth } from '@/composables/use-auth'

export function authGuard(
  to: RouteLocationNormalized,
  from: RouteLocationNormalized,
  next: NavigationGuardNext
) {
  const { isAuthenticated, hasRole } = useAuth()

  // Public routes
  if (to.meta.public) {
    return next()
  }

  // Require authentication
  if (!isAuthenticated.value) {
    return next({
      name: 'login',
      query: { redirect: to.fullPath }
    })
  }

  // Check role requirements
  if (to.meta.roles) {
    const requiredRoles = to.meta.roles as string[]
    if (!hasRole(...requiredRoles)) {
      return next({ name: 'forbidden' })
    }
  }

  next()
}

// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'
import { authGuard } from './guards'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/login',
      name: 'login',
      component: () => import('@/views/LoginView.vue'),
      meta: { public: true }
    },
    {
      path: '/dashboard',
      name: 'dashboard',
      component: () => import('@/views/DashboardView.vue'),
      // Protected by default (no meta.public)
    },
    {
      path: '/admin',
      name: 'admin',
      component: () => import('@/views/AdminView.vue'),
      meta: { roles: ['admin'] }
    }
  ]
})

router.beforeEach(authGuard)

export default router
```

**Security Considerations for Payment Companies:**

1. **Never store sensitive tokens in localStorage in production** - Use httpOnly cookies
2. **Implement CSRF protection** for state-changing operations
3. **Use short-lived access tokens** (5-15 minutes) with refresh tokens
4. **Implement request signing** for critical operations (withdrawals, transfers)
5. **Add rate limiting** on the client side to prevent brute force
6. **Log authentication events** for audit trails
7. **Implement session timeout** with user warning

**What I'd mention in interview:**
'In production, I'd also implement suspicious activity detection, multi-factor authentication for sensitive operations, and ensure all auth happens over HTTPS with strict CSP headers. For a payment company, security isn't just about authentication - it's about defense in depth.'"

---

### Question 3: "What would you do differently with more time?"

**What they're testing:**
- Awareness of production best practices
- Understanding of technical debt trade-offs
- Prioritization skills
- Depth of experience

**Model Answer:**

"Great question! In a 3-hour assessment, I focus on core functionality and clean architecture. With more time, here's how I'd enhance the application:

**1. Comprehensive Testing Strategy**

```typescript
// Unit Tests for Composables
// composables/__tests__/use-transaction-filters.spec.ts
import { describe, it, expect } from 'vitest'
import { useTransactionFilters } from '../use-transaction-filters'

describe('useTransactionFilters', () => {
  it('initializes with empty filters', () => {
    const { filters, hasActiveFilters } = useTransactionFilters()

    expect(filters.value.status).toEqual([])
    expect(filters.value.searchTerm).toBe('')
    expect(hasActiveFilters.value).toBe(false)
  })

  it('detects active filters correctly', () => {
    const { filters, hasActiveFilters, applyFilters } = useTransactionFilters()

    applyFilters({ status: ['completed'] })

    expect(hasActiveFilters.value).toBe(true)
  })

  it('resets filters to initial state', () => {
    const { filters, resetFilters, applyFilters } = useTransactionFilters()

    applyFilters({ status: ['completed'], searchTerm: 'test' })
    resetFilters()

    expect(filters.value.status).toEqual([])
    expect(filters.value.searchTerm).toBe('')
  })
})
```

```typescript
// Component Tests with Vue Test Utils
// components/__tests__/TransactionCard.spec.ts
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'
import TransactionCard from '../TransactionCard.vue'

describe('TransactionCard', () => {
  const mockTransaction = {
    id: 'txn_123',
    amount: 1500.00,
    currency: 'USD',
    status: 'completed',
    merchantName: 'ACME Corp',
    createdAt: '2025-01-22T10:00:00Z'
  }

  it('renders transaction details correctly', () => {
    const wrapper = mount(TransactionCard, {
      props: { transaction: mockTransaction }
    })

    expect(wrapper.text()).toContain('$1,500.00')
    expect(wrapper.text()).toContain('ACME Corp')
    expect(wrapper.find('.status').classes()).toContain('status-completed')
  })

  it('emits view-details when clicked', async () => {
    const wrapper = mount(TransactionCard, {
      props: { transaction: mockTransaction }
    })

    await wrapper.trigger('click')

    expect(wrapper.emitted('view-details')).toBeTruthy()
    expect(wrapper.emitted('view-details')?.[0]).toEqual([mockTransaction.id])
  })

  it('formats currency based on locale', () => {
    const wrapper = mount(TransactionCard, {
      props: {
        transaction: { ...mockTransaction, currency: 'EUR', amount: 2000 }
      }
    })

    // Assuming you have a currency formatter
    expect(wrapper.text()).toContain('€2,000.00')
  })
})
```

```typescript
// E2E Tests with Playwright
// e2e/transaction-flow.spec.ts
import { test, expect } from '@playwright/test'

test.describe('Transaction Management Flow', () => {
  test.beforeEach(async ({ page }) => {
    // Login
    await page.goto('/login')
    await page.fill('[data-testid="email-input"]', 'admin@epay.com')
    await page.fill('[data-testid="password-input"]', 'password123')
    await page.click('[data-testid="login-button"]')
    await expect(page).toHaveURL('/dashboard')
  })

  test('creates a new transaction', async ({ page }) => {
    await page.click('[data-testid="create-transaction-btn"]')

    await page.fill('[data-testid="amount-input"]', '250.00')
    await page.selectOption('[data-testid="merchant-select"]', 'merchant_123')
    await page.fill('[data-testid="description-input"]', 'Test payment')

    await page.click('[data-testid="submit-transaction"]')

    // Verify success message
    await expect(page.locator('[data-testid="success-toast"]'))
      .toContainText('Transaction created successfully')

    // Verify transaction appears in list
    await expect(page.locator('[data-testid="transaction-list"]'))
      .toContainText('$250.00')
  })

  test('filters transactions by status', async ({ page }) => {
    await page.selectOption('[data-testid="status-filter"]', 'completed')

    // All visible transactions should have completed status
    const statusBadges = page.locator('[data-testid="transaction-status"]')
    const count = await statusBadges.count()

    for (let i = 0; i < count; i++) {
      await expect(statusBadges.nth(i)).toContainText('Completed')
    }
  })
})
```

**Testing Coverage Goals:**
- Composables: 90%+ (they're pure logic, easy to test)
- Components: 80%+ (focus on user interactions)
- E2E: Critical paths (auth, transactions, payments)

**2. Performance Optimizations**

```typescript
// Virtual Scrolling for Large Lists
// components/TransactionVirtualList.vue
<script setup lang="ts">
import { ref, computed } from 'vue'
import { useVirtualList } from '@vueuse/core'

interface Transaction {
  id: string
  amount: number
  status: string
  createdAt: string
}

const props = defineProps<{
  transactions: Transaction[]
}>()

const containerRef = ref<HTMLElement | null>(null)

// Only render visible items + buffer
const { list, containerProps, wrapperProps } = useVirtualList(
  computed(() => props.transactions),
  {
    itemHeight: 80, // Height of each transaction card
    overscan: 5 // Render 5 extra items for smooth scrolling
  }
)
</script>

<template>
  <div ref="containerRef" v-bind="containerProps" class="transaction-list">
    <div v-bind="wrapperProps">
      <TransactionCard
        v-for="item in list"
        :key="item.data.id"
        :transaction="item.data"
      />
    </div>
  </div>
</template>
```

```typescript
// Debounced Search
// composables/use-debounced-search.ts
import { ref, watch } from 'vue'
import { useDebounceFn } from '@vueuse/core'

export function useDebouncedSearch(
  searchFn: (term: string) => Promise<void>,
  delay = 300
) {
  const searchTerm = ref('')
  const isSearching = ref(false)

  const debouncedSearch = useDebounceFn(async (term: string) => {
    if (!term.trim()) {
      isSearching.value = false
      return
    }

    isSearching.value = true
    try {
      await searchFn(term)
    } finally {
      isSearching.value = false
    }
  }, delay)

  watch(searchTerm, (newTerm) => {
    debouncedSearch(newTerm)
  })

  return {
    searchTerm,
    isSearching
  }
}
```

```typescript
// Lazy Loading Routes
// router/index.ts
const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/transactions',
      component: () => import('@/views/TransactionsView.vue')
      // Code splitting: only loads when route is visited
    },
    {
      path: '/reports',
      component: () => import(
        /* webpackChunkName: "reports" */
        '@/views/ReportsView.vue'
      )
    }
  ]
})
```

**3. Advanced Type Safety**

```typescript
// Type-safe API responses with discriminated unions
type ApiResponse<T> =
  | { success: true; data: T }
  | { success: false; error: string; code: string }

async function fetchTransaction(id: string): Promise<ApiResponse<Transaction>> {
  try {
    const data = await apiClient.get<Transaction>(`/transactions/${id}`)
    return { success: true, data }
  } catch (error) {
    return {
      success: false,
      error: error instanceof Error ? error.message : 'Unknown error',
      code: 'FETCH_ERROR'
    }
  }
}

// Usage with type narrowing
const response = await fetchTransaction('txn_123')

if (response.success) {
  console.log(response.data.amount) // TypeScript knows data exists
} else {
  console.error(response.error, response.code) // TypeScript knows error exists
}
```

```typescript
// Branded types for sensitive data
type TransactionId = string & { readonly __brand: 'TransactionId' }
type MerchantId = string & { readonly __brand: 'MerchantId' }

function createTransactionId(id: string): TransactionId {
  return id as TransactionId
}

// Now you can't accidentally pass a MerchantId where TransactionId is expected
function getTransaction(id: TransactionId) { /* ... */ }

const txnId = createTransactionId('txn_123')
getTransaction(txnId) // ✅ OK
getTransaction('txn_456') // ❌ TypeScript error
```

**4. Accessibility Improvements**

```vue
<!-- ARIA labels, keyboard navigation, screen reader support -->
<template>
  <div
    role="listbox"
    aria-label="Transaction list"
    @keydown.arrow-down="focusNext"
    @keydown.arrow-up="focusPrevious"
  >
    <div
      v-for="(transaction, index) in transactions"
      :key="transaction.id"
      role="option"
      :aria-selected="selectedId === transaction.id"
      :tabindex="selectedId === transaction.id ? 0 : -1"
      @click="selectTransaction(transaction.id)"
    >
      <span class="sr-only">
        Transaction {{ transaction.id }},
        Amount {{ formatCurrency(transaction.amount) }},
        Status {{ transaction.status }}
      </span>
      <!-- Visual content -->
    </div>
  </div>
</template>
```

**5. Error Monitoring & Logging**

```typescript
// Structured logging for production debugging
interface LogContext {
  userId?: string
  transactionId?: string
  merchantId?: string
  action: string
  component: string
}

class Logger {
  error(message: string, context: LogContext, error?: Error) {
    const logEntry = {
      level: 'error',
      message,
      context,
      stack: error?.stack,
      timestamp: new Date().toISOString(),
      userAgent: navigator.userAgent
    }

    // Send to monitoring service (Sentry, LogRocket, etc.)
    console.error(logEntry)

    // In production:
    // Sentry.captureException(error, { contexts: { custom: context } })
  }

  warn(message: string, context: LogContext) {
    // Similar implementation
  }

  info(message: string, context: LogContext) {
    // Similar implementation
  }
}

export const logger = new Logger()
```

**6. Documentation Standards**

```typescript
/**
 * Processes a payment transaction with validation and fraud checks
 *
 * @param transaction - The transaction details to process
 * @param options - Additional processing options
 * @returns Promise resolving to processed transaction with confirmation
 *
 * @throws {ValidationError} When transaction data is invalid
 * @throws {FraudDetectionError} When fraud checks fail
 * @throws {InsufficientFundsError} When merchant has insufficient balance
 *
 * @example
 * ```ts
 * const result = await processTransaction({
 *   merchantId: 'mch_123',
 *   amount: 1500.00,
 *   currency: 'USD'
 * }, {
 *   skipFraudCheck: false
 * })
 * ```
 */
async function processTransaction(
  transaction: TransactionInput,
  options?: ProcessingOptions
): Promise<ProcessedTransaction> {
  // Implementation
}
```

**What I'd say in the interview:**
'I'd also add request caching with SWR patterns, implement optimistic UI updates for better perceived performance, add feature flags for gradual rollouts, and set up comprehensive monitoring dashboards. The key is balancing perfection with delivery - in 3 hours, I prioritize working features with clean architecture. Everything else is iteration.'"

---

### Question 4: "How would you test this component?"

**What they're testing:**
- Testing philosophy and strategy
- Knowledge of testing tools
- Practical testing experience
- Understanding of what to test (and what not to)

**Model Answer:**

"I follow the testing pyramid approach: lots of unit tests, some integration tests, few E2E tests. Let me walk through testing a TransactionForm component:

**Component to Test:**

```vue
<!-- components/TransactionForm.vue -->
<script setup lang="ts">
import { ref, computed } from 'vue'
import { useVuelidate } from '@vuelidate/core'
import { required, minValue, maxValue } from '@vuelidate/validators'

interface TransactionFormData {
  merchantId: string
  amount: number
  currency: string
  description: string
}

const emit = defineEmits<{
  submit: [data: TransactionFormData]
  cancel: []
}>()

const form = ref<TransactionFormData>({
  merchantId: '',
  amount: 0,
  currency: 'USD',
  description: ''
})

const rules = {
  merchantId: { required },
  amount: {
    required,
    minValue: minValue(0.01),
    maxValue: maxValue(100000)
  },
  currency: { required },
  description: { required }
}

const v$ = useVuelidate(rules, form)

const canSubmit = computed(() => !v$.value.$invalid)

async function handleSubmit() {
  const isValid = await v$.value.$validate()
  if (isValid) {
    emit('submit', form.value)
  }
}
</script>

<template>
  <form @submit.prevent="handleSubmit" data-testid="transaction-form">
    <div class="form-group">
      <label for="merchant">Merchant</label>
      <select
        id="merchant"
        v-model="form.merchantId"
        data-testid="merchant-select"
      >
        <option value="">Select merchant</option>
        <option value="mch_1">ACME Corp</option>
        <option value="mch_2">TechStart Inc</option>
      </select>
      <span v-if="v$.merchantId.$error" class="error">
        {{ v$.merchantId.$errors[0].$message }}
      </span>
    </div>

    <div class="form-group">
      <label for="amount">Amount</label>
      <input
        id="amount"
        v-model.number="form.amount"
        type="number"
        step="0.01"
        data-testid="amount-input"
      />
      <span v-if="v$.amount.$error" class="error">
        {{ v$.amount.$errors[0].$message }}
      </span>
    </div>

    <div class="form-group">
      <label for="description">Description</label>
      <textarea
        id="description"
        v-model="form.description"
        data-testid="description-input"
      />
    </div>

    <div class="form-actions">
      <button
        type="button"
        @click="emit('cancel')"
        data-testid="cancel-button"
      >
        Cancel
      </button>
      <button
        type="submit"
        :disabled="!canSubmit"
        data-testid="submit-button"
      >
        Submit
      </button>
    </div>
  </form>
</template>
```

**Level 1: Unit Tests (Fast, Many)**

```typescript
// components/__tests__/TransactionForm.spec.ts
import { describe, it, expect, vi } from 'vitest'
import { mount } from '@vue/test-utils'
import TransactionForm from '../TransactionForm.vue'

describe('TransactionForm', () => {
  // Test 1: Initial State
  it('renders with empty form', () => {
    const wrapper = mount(TransactionForm)

    expect(wrapper.find('[data-testid="merchant-select"]').element.value).toBe('')
    expect(wrapper.find('[data-testid="amount-input"]').element.value).toBe('0')
    expect(wrapper.find('[data-testid="submit-button"]').attributes('disabled')).toBeDefined()
  })

  // Test 2: User Input
  it('updates form values on input', async () => {
    const wrapper = mount(TransactionForm)

    await wrapper.find('[data-testid="merchant-select"]').setValue('mch_1')
    await wrapper.find('[data-testid="amount-input"]').setValue(150.50)
    await wrapper.find('[data-testid="description-input"]').setValue('Test transaction')

    expect(wrapper.find('[data-testid="merchant-select"]').element.value).toBe('mch_1')
  })

  // Test 3: Validation
  it('shows validation errors for invalid amount', async () => {
    const wrapper = mount(TransactionForm)

    await wrapper.find('[data-testid="amount-input"]').setValue(-50)
    await wrapper.find('[data-testid="amount-input"]').trigger('blur')

    expect(wrapper.text()).toContain('Value must be greater than')
  })

  // Test 4: Submit Event
  it('emits submit event with form data when valid', async () => {
    const wrapper = mount(TransactionForm)

    await wrapper.find('[data-testid="merchant-select"]').setValue('mch_1')
    await wrapper.find('[data-testid="amount-input"]').setValue(250)
    await wrapper.find('[data-testid="description-input"]').setValue('Payment')

    await wrapper.find('[data-testid="transaction-form"]').trigger('submit')

    expect(wrapper.emitted('submit')).toBeTruthy()
    expect(wrapper.emitted('submit')?.[0]).toEqual([{
      merchantId: 'mch_1',
      amount: 250,
      currency: 'USD',
      description: 'Payment'
    }])
  })

  // Test 5: Cancel Event
  it('emits cancel event when cancel button clicked', async () => {
    const wrapper = mount(TransactionForm)

    await wrapper.find('[data-testid="cancel-button"]').trigger('click')

    expect(wrapper.emitted('cancel')).toBeTruthy()
  })

  // Test 6: Disabled State
  it('disables submit button when form is invalid', async () => {
    const wrapper = mount(TransactionForm)

    const submitButton = wrapper.find('[data-testid="submit-button"]')
    expect(submitButton.attributes('disabled')).toBeDefined()

    // Fill form completely
    await wrapper.find('[data-testid="merchant-select"]').setValue('mch_1')
    await wrapper.find('[data-testid="amount-input"]').setValue(100)
    await wrapper.find('[data-testid="description-input"]').setValue('Test')

    expect(submitButton.attributes('disabled')).toBeUndefined()
  })

  // Test 7: Edge Cases
  it('handles maximum amount validation', async () => {
    const wrapper = mount(TransactionForm)

    await wrapper.find('[data-testid="amount-input"]').setValue(150000)
    await wrapper.find('[data-testid="amount-input"]').trigger('blur')

    expect(wrapper.text()).toContain('Value must be less than')
  })
})
```

**Level 2: Integration Tests (API Mocking)**

```typescript
// components/__tests__/TransactionForm.integration.spec.ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { mount, flushPromises } from '@vue/test-utils'
import TransactionFormContainer from '../TransactionFormContainer.vue'

// Mock API
const mockApiClient = {
  post: vi.fn()
}

vi.mock('@/utils/api-client', () => ({
  apiClient: mockApiClient
}))

describe('TransactionFormContainer Integration', () => {
  beforeEach(() => {
    mockApiClient.post.mockClear()
  })

  it('submits transaction and shows success message', async () => {
    mockApiClient.post.mockResolvedValue({
      success: true,
      data: { id: 'txn_123' }
    })

    const wrapper = mount(TransactionFormContainer)

    // Fill form
    await wrapper.find('[data-testid="merchant-select"]').setValue('mch_1')
    await wrapper.find('[data-testid="amount-input"]').setValue(500)
    await wrapper.find('[data-testid="description-input"]').setValue('Test')

    // Submit
    await wrapper.find('[data-testid="submit-button"]').trigger('click')
    await flushPromises()

    // Verify API call
    expect(mockApiClient.post).toHaveBeenCalledWith('/transactions', {
      merchantId: 'mch_1',
      amount: 500,
      currency: 'USD',
      description: 'Test'
    })

    // Verify success message
    expect(wrapper.text()).toContain('Transaction created successfully')
  })

  it('shows error message when API fails', async () => {
    mockApiClient.post.mockRejectedValue(new Error('Network error'))

    const wrapper = mount(TransactionFormContainer)

    // Fill and submit form
    await wrapper.find('[data-testid="merchant-select"]').setValue('mch_1')
    await wrapper.find('[data-testid="amount-input"]').setValue(500)
    await wrapper.find('[data-testid="description-input"]').setValue('Test')
    await wrapper.find('[data-testid="submit-button"]').trigger('click')
    await flushPromises()

    // Verify error message
    expect(wrapper.text()).toContain('Failed to create transaction')
  })
})
```

**Level 3: E2E Tests (Critical Paths Only)**

```typescript
// e2e/transaction-creation.spec.ts
import { test, expect } from '@playwright/test'

test.describe('Transaction Creation Flow', () => {
  test('completes full transaction creation workflow', async ({ page }) => {
    // Login
    await page.goto('/login')
    await page.fill('[data-testid="email-input"]', 'test@epay.com')
    await page.fill('[data-testid="password-input"]', 'password')
    await page.click('[data-testid="login-button"]')

    // Navigate to transactions
    await page.click('[data-testid="nav-transactions"]')
    await expect(page).toHaveURL('/transactions')

    // Open create form
    await page.click('[data-testid="create-transaction-btn"]')

    // Fill form
    await page.selectOption('[data-testid="merchant-select"]', 'mch_1')
    await page.fill('[data-testid="amount-input"]', '1250.75')
    await page.fill('[data-testid="description-input"]', 'E2E test transaction')

    // Submit
    await page.click('[data-testid="submit-button"]')

    // Wait for success
    await expect(page.locator('[data-testid="success-toast"]'))
      .toBeVisible()

    // Verify transaction in list
    await expect(page.locator('[data-testid="transaction-list"]'))
      .toContainText('$1,250.75')
    await expect(page.locator('[data-testid="transaction-list"]'))
      .toContainText('E2E test transaction')
  })

  test('shows validation errors before allowing submit', async ({ page }) => {
    await page.goto('/transactions/new')

    // Try to submit empty form
    await page.click('[data-testid="submit-button"]')

    // Submit button should be disabled
    await expect(page.locator('[data-testid="submit-button"]'))
      .toBeDisabled()
  })
})
```

**Testing Strategy Summary:**

| Test Type | Coverage | Speed | Cost | When to Use |
|-----------|----------|-------|------|-------------|
| Unit | High (80-90%) | Very Fast | Low | All logic, pure functions, component behavior |
| Integration | Medium (40-60%) | Fast | Medium | API interactions, complex workflows |
| E2E | Low (10-20%) | Slow | High | Critical user journeys only |

**What NOT to test:**
- Framework features (Vue's reactivity)
- Third-party libraries
- Trivial getters/setters
- CSS styling (use visual regression instead)

**Coverage Goals:**
- **Composables**: 90%+ (business logic)
- **Components**: 70-80% (user interactions)
- **E2E**: Happy paths + critical errors

**What I'd mention:**
'I'd also add accessibility testing with axe-core, visual regression tests for critical components, and performance benchmarks for complex interactions. But in a 3-hour test, I'd focus on demonstrating testing knowledge through comprehensive unit tests rather than trying to cover everything.'"

---

## Part 2: Practice Tests

### Test 1: Transaction Dashboard (90 minutes, Medium)

**Scenario:**
You're building the main transaction management interface for ePay. Merchants need to view, filter, and manage their transactions efficiently.

**Requirements:**

**Must Have:**
1. **Transaction List**
   - Display transactions in a table OR card grid (your choice)
   - Show: ID, merchant name, amount, status, date
   - Handle loading state
   - Handle empty state

2. **Filtering**
   - Status filter (pending, completed, failed, refunded)
   - Search by merchant name or transaction ID
   - Date range filter

3. **Transaction Details**
   - Click transaction to view full details
   - Show all transaction metadata
   - Display formatted timestamps

4. **Create Transaction**
   - Form with validation
   - Amount, merchant, description fields
   - Success/error handling

5. **Status Updates**
   - Button to change transaction status
   - Confirmation for critical actions
   - Optimistic UI update

**TypeScript Interfaces:**

```typescript
interface Transaction {
  id: string
  merchantId: string
  merchantName: string
  amount: number
  currency: string
  status: 'pending' | 'completed' | 'failed' | 'refunded'
  description: string
  createdAt: string
  updatedAt: string
  metadata: Record<string, unknown>
}

interface TransactionFilters {
  status: string[]
  searchTerm: string
  dateFrom: string | null
  dateTo: string | null
}

interface CreateTransactionInput {
  merchantId: string
  amount: number
  currency: string
  description: string
}
```

**Mock Data:**

```typescript
export const mockTransactions: Transaction[] = [
  {
    id: 'txn_001',
    merchantId: 'mch_1',
    merchantName: 'ACME Corporation',
    amount: 1250.00,
    currency: 'USD',
    status: 'completed',
    description: 'Monthly subscription',
    createdAt: '2025-01-20T10:30:00Z',
    updatedAt: '2025-01-20T10:35:00Z',
    metadata: { orderId: 'ord_123', customerId: 'cust_456' }
  },
  {
    id: 'txn_002',
    merchantId: 'mch_2',
    merchantName: 'TechStart Inc',
    amount: 5000.00,
    currency: 'USD',
    status: 'pending',
    description: 'Hardware purchase',
    createdAt: '2025-01-22T08:15:00Z',
    updatedAt: '2025-01-22T08:15:00Z',
    metadata: {}
  },
  {
    id: 'txn_003',
    merchantId: 'mch_1',
    merchantName: 'ACME Corporation',
    amount: 300.00,
    currency: 'USD',
    status: 'failed',
    description: 'Failed payment attempt',
    createdAt: '2025-01-21T14:20:00Z',
    updatedAt: '2025-01-21T14:22:00Z',
    metadata: { errorCode: 'insufficient_funds' }
  }
]
```

**Component Architecture Suggestion:**

```
TransactionDashboardView.vue (page)
  ├─ TransactionFilters.vue (filter controls)
  ├─ TransactionList.vue (list container)
  │   └─ TransactionCard.vue (individual item)
  ├─ TransactionDetails.vue (modal/side panel)
  └─ CreateTransactionModal.vue (form)

Composables:
  - useTransactions() (data fetching, CRUD)
  - useTransactionFilters() (filter state & logic)
```

**Key Features to Demonstrate:**
- Clean component composition
- Type-safe props and emits
- Proper loading/error states
- Responsive design thinking
- Form validation
- Computed properties for filtering

**Bonus Points:**
- Pagination or virtual scrolling
- Export to CSV functionality
- Keyboard shortcuts (e.g., "n" for new transaction)
- Undo for status changes
- Transaction statistics summary
- Accessibility (keyboard navigation, ARIA labels)

**What They're Evaluating:**
1. Component architecture and organization
2. TypeScript usage
3. State management approach
4. User experience (loading, errors, empty states)
5. Code cleanliness and readability

---

### Test 2: Multi-Step Payment Form (60 minutes, Medium-Hard)

**Scenario:**
Create a wizard-style payment form with 3 steps. State must persist between steps and in the URL.

**Requirements:**

**Step 1: Payment Details**
- Amount (required, min $1, max $10,000)
- Currency selector (USD, EUR, GBP)
- Payment method (credit card, bank transfer, wallet)
- Fee calculation display

**Step 2: Customer Information**
- Full name (required)
- Email (required, valid format)
- Phone (optional, format validation)
- Billing address (optional)

**Step 3: Confirmation**
- Summary of all entered data
- Editable (click section to go back)
- Final submit button
- Processing state

**Technical Requirements:**
- URL should reflect current step (`/payment?step=1`)
- Browser back/forward should work
- Refresh should preserve data (localStorage)
- Validation before advancing
- Can navigate back to edit

**Type Definitions:**

```typescript
interface PaymentFormData {
  step1: {
    amount: number
    currency: string
    paymentMethod: string
    fee: number
  }
  step2: {
    fullName: string
    email: string
    phone: string
    billingAddress: string
  }
}

type Step = 1 | 2 | 3

interface StepConfig {
  step: Step
  title: string
  isValid: boolean
  isComplete: boolean
}
```

**Fee Calculation Logic:**

```typescript
function calculateFee(amount: number, method: string): number {
  const fees = {
    'credit_card': 0.029, // 2.9%
    'bank_transfer': 0.005, // 0.5%
    'wallet': 0.01 // 1%
  }
  return amount * (fees[method] || 0)
}
```

**Component Architecture:**

```
PaymentWizardView.vue
  ├─ StepIndicator.vue (progress bar)
  ├─ PaymentDetailsStep.vue (step 1)
  ├─ CustomerInfoStep.vue (step 2)
  ├─ ConfirmationStep.vue (step 3)
  └─ StepNavigation.vue (back/next buttons)

Composables:
  - usePaymentWizard() (step navigation, data management)
  - useStepValidation() (per-step validation)
```

**What They're Testing:**
- Complex state management across components
- URL sync and browser history
- Form validation strategy
- Step-by-step UX patterns
- Data persistence

**Bonus Points:**
- Animated transitions between steps
- Auto-save draft to localStorage
- "Jump to step" if data is complete
- Mobile-responsive wizard
- Progress percentage

---

### Test 3: Real-Time Transaction Monitor (75 minutes, Hard)

**Scenario:**
Build a live dashboard that simulates real-time transaction monitoring with controls.

**Requirements:**

**Transaction Feed**
- Live-updating list of transactions (simulated with setTimeout)
- Auto-scroll with pause on hover
- Visual indicators for status changes
- Limit to 50 most recent transactions

**Statistics Panel**
- Total transactions count
- Total volume (sum of amounts)
- Success rate percentage
- Average transaction value
- Update in real-time

**Alert System**
- Alert for failed transactions
- Alert for high-value transactions (>$5000)
- Alert list with timestamps
- Dismiss functionality
- Sound toggle (optional)

**Feed Controls**
- Play/Pause button
- Speed control (1x, 2x, 5x)
- Clear feed button
- Filter by status toggle

**Technical Requirements:**
- Simulate new transactions every 2 seconds
- Clean up intervals on unmount
- Performant updates (no unnecessary re-renders)
- Memory management (limit feed size)

**Type Definitions:**

```typescript
interface Transaction {
  id: string
  merchantName: string
  amount: number
  status: 'completed' | 'failed' | 'pending'
  timestamp: Date
}

interface Statistics {
  totalCount: number
  totalVolume: number
  successRate: number
  averageValue: number
}

interface Alert {
  id: string
  type: 'high_value' | 'failure'
  transaction: Transaction
  timestamp: Date
  dismissed: boolean
}

interface FeedControls {
  isPlaying: boolean
  speed: number
  statusFilter: string[]
}
```

**Mock Transaction Generator:**

```typescript
function generateRandomTransaction(): Transaction {
  const statuses: Array<'completed' | 'failed' | 'pending'> = [
    'completed', 'completed', 'completed', // 75% success
    'failed'
  ]

  const merchants = [
    'ACME Corp', 'TechStart', 'Global Industries',
    'Local Shop', 'E-Commerce Plus'
  ]

  return {
    id: `txn_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`,
    merchantName: merchants[Math.floor(Math.random() * merchants.length)],
    amount: Math.floor(Math.random() * 10000) + 1,
    status: statuses[Math.floor(Math.random() * statuses.length)],
    timestamp: new Date()
  }
}
```

**Component Architecture:**

```
TransactionMonitorView.vue
  ├─ StatisticsPanel.vue
  │   └─ StatCard.vue (reusable stat display)
  ├─ TransactionFeed.vue
  │   └─ TransactionFeedItem.vue
  ├─ AlertsList.vue
  │   └─ AlertItem.vue
  └─ FeedControls.vue

Composables:
  - useTransactionStream() (simulation logic)
  - useStatistics() (calculations)
  - useAlerts() (alert detection)
```

**What They're Testing:**
- Real-time data handling
- Performance optimization
- Memory leak prevention
- Lifecycle management (onMounted, onUnmounted)
- Complex computed properties
- User controls for live data

**Bonus Points:**
- WebSocket integration (mock with EventEmitter)
- Animations for new items
- Export feed to CSV
- Historical playback mode
- Chart visualization of trends

**Key Performance Considerations:**

```typescript
// Use computed for expensive calculations
const statistics = computed(() => {
  // Only recalculates when transactions change
  return calculateStatistics(transactions.value)
})

// Cleanup intervals
onUnmounted(() => {
  if (intervalId) clearInterval(intervalId)
})

// Limit array size to prevent memory issues
watch(transactions, (newTransactions) => {
  if (newTransactions.length > 50) {
    transactions.value = newTransactions.slice(0, 50)
  }
})
```

---

### Test 4: Merchant Management CRUD (45 minutes, Easy-Medium)

**Scenario:**
Simple CRUD interface for managing merchant accounts. Great warmup or if you finish early.

**Requirements:**

**Merchant List**
- Table with: name, email, status, created date
- Active/Inactive status indicator
- Actions: Edit, Delete, Toggle Status

**Create/Edit Form**
- Merchant name (required)
- Email (required, valid)
- Phone (optional)
- Status toggle (active/inactive)
- Validation

**Delete Confirmation**
- Modal with confirmation message
- Show merchant name being deleted
- Cancel/Confirm actions

**Type Definitions:**

```typescript
interface Merchant {
  id: string
  name: string
  email: string
  phone: string
  isActive: boolean
  createdAt: string
}

interface MerchantFormData {
  name: string
  email: string
  phone: string
  isActive: boolean
}
```

**Mock Data:**

```typescript
export const mockMerchants: Merchant[] = [
  {
    id: 'mch_1',
    name: 'ACME Corporation',
    email: 'contact@acme.com',
    phone: '+1-555-0100',
    isActive: true,
    createdAt: '2024-01-15T10:00:00Z'
  },
  {
    id: 'mch_2',
    name: 'TechStart Inc',
    email: 'hello@techstart.io',
    phone: '+1-555-0200',
    isActive: true,
    createdAt: '2024-03-20T14:30:00Z'
  },
  {
    id: 'mch_3',
    name: 'Legacy Systems Ltd',
    email: 'info@legacysystems.com',
    phone: '',
    isActive: false,
    createdAt: '2023-11-10T09:15:00Z'
  }
]
```

**Component Structure:**

```
MerchantManagementView.vue
  ├─ MerchantTable.vue
  │   └─ MerchantRow.vue
  ├─ MerchantFormModal.vue
  └─ DeleteConfirmationModal.vue

Composables:
  - useMerchants() (CRUD operations)
```

**What They're Testing:**
- Basic CRUD patterns
- Form handling
- Modals and overlays
- Confirmation flows
- Clean, maintainable code

**Bonus Points:**
- Search/filter merchants
- Sort by columns
- Pagination
- Bulk actions (delete multiple)
- Input debouncing for search

---

## Part 3: Technical Deep-Dives

### 1. Composition API Patterns

#### Pattern 1: Composable with Cleanup

```typescript
// composables/use-interval.ts
import { onUnmounted } from 'vue'

export function useInterval(callback: () => void, delay: number) {
  let intervalId: number | null = null

  function start() {
    if (intervalId !== null) return // Already running

    intervalId = window.setInterval(callback, delay)
  }

  function stop() {
    if (intervalId !== null) {
      clearInterval(intervalId)
      intervalId = null
    }
  }

  function restart() {
    stop()
    start()
  }

  // Auto-cleanup when component unmounts
  onUnmounted(() => {
    stop()
  })

  return { start, stop, restart }
}

// Usage in component
const { start, stop } = useInterval(() => {
  console.log('Tick')
}, 1000)

onMounted(() => start())
```

#### Pattern 2: Shared State Between Components

```typescript
// composables/use-shared-counter.ts
import { ref, readonly } from 'vue'

// State is outside the function = shared across all instances
const count = ref(0)

export function useSharedCounter() {
  function increment() {
    count.value++
  }

  function decrement() {
    count.value--
  }

  function reset() {
    count.value = 0
  }

  // Return readonly to prevent external modification
  return {
    count: readonly(count),
    increment,
    decrement,
    reset
  }
}

// Component A and Component B will share the same count!
```

#### Pattern 3: Composable Composition

```typescript
// composables/use-async-data.ts
import { ref } from 'vue'

export function useAsyncData<T>(
  fetchFn: () => Promise<T>
) {
  const data = ref<T | null>(null)
  const error = ref<Error | null>(null)
  const isLoading = ref(false)

  async function execute() {
    isLoading.value = true
    error.value = null

    try {
      data.value = await fetchFn()
    } catch (e) {
      error.value = e as Error
    } finally {
      isLoading.value = false
    }
  }

  return { data, error, isLoading, execute }
}

// composables/use-transactions.ts
import { useAsyncData } from './use-async-data'
import { apiClient } from '@/utils/api-client'

export function useTransactions() {
  // Compose multiple composables
  const {
    data: transactions,
    error,
    isLoading,
    execute: fetchTransactions
  } = useAsyncData(() => apiClient.get<Transaction[]>('/transactions'))

  return {
    transactions,
    error,
    isLoading,
    fetchTransactions
  }
}
```

---

### 2. Advanced TypeScript

#### Type Guards

```typescript
// Type guard for discriminated unions
interface SuccessResponse<T> {
  success: true
  data: T
}

interface ErrorResponse {
  success: false
  error: string
  code: string
}

type ApiResponse<T> = SuccessResponse<T> | ErrorResponse

// Type guard function
function isSuccessResponse<T>(
  response: ApiResponse<T>
): response is SuccessResponse<T> {
  return response.success === true
}

// Usage
const response = await fetchData()

if (isSuccessResponse(response)) {
  console.log(response.data) // TypeScript knows this exists
} else {
  console.error(response.error) // TypeScript knows this exists
}
```

#### Utility Types for API Responses

```typescript
// Extract specific properties
type TransactionSummary = Pick<Transaction, 'id' | 'amount' | 'status'>

// Make all properties optional
type PartialTransaction = Partial<Transaction>

// Make all properties required
type RequiredTransaction = Required<Transaction>

// Omit properties
type TransactionWithoutMetadata = Omit<Transaction, 'metadata'>

// Create new type from keys
type TransactionStatus = Transaction['status'] // 'pending' | 'completed' | 'failed' | 'refunded'

// Mapped types for form state
type TransactionForm = {
  [K in keyof Transaction]: {
    value: Transaction[K]
    error: string | null
    touched: boolean
  }
}
```

#### Template Literal Types

```typescript
// Event names with type safety
type TransactionEvent = `transaction:${Transaction['status']}`
// Result: 'transaction:pending' | 'transaction:completed' | 'transaction:failed' | 'transaction:refunded'

// API endpoints
type Endpoint = `/api/v1/${string}`

function callEndpoint(endpoint: Endpoint) {
  // Only accepts strings starting with /api/v1/
}

callEndpoint('/api/v1/transactions') // ✅ OK
callEndpoint('/api/v2/transactions') // ❌ Error
```

#### Conditional Types

```typescript
// Return type based on input
type ApiResult<T, E extends boolean> = E extends true
  ? Promise<T>
  : T

function fetchData<E extends boolean = false>(
  async: E
): ApiResult<Transaction[], E> {
  const data = [/* transactions */]

  if (async) {
    return Promise.resolve(data) as any
  }

  return data as any
}

const syncData = fetchData(false) // Transaction[]
const asyncData = fetchData(true) // Promise<Transaction[]>
```

---

### 3. Performance Patterns

#### Computed for Expensive Operations

```typescript
<script setup lang="ts">
import { ref, computed } from 'vue'

const transactions = ref<Transaction[]>([])

// ❌ BAD: Recalculates on every render
const getTotalVolume = () => {
  return transactions.value.reduce((sum, t) => sum + t.amount, 0)
}

// ✅ GOOD: Only recalculates when transactions change
const totalVolume = computed(() => {
  return transactions.value.reduce((sum, t) => sum + t.amount, 0)
})

const successRate = computed(() => {
  const completed = transactions.value.filter(t => t.status === 'completed')
  return (completed.length / transactions.value.length) * 100
})
</script>
```

#### Lazy Loading with defineAsyncComponent

```typescript
<script setup lang="ts">
import { defineAsyncComponent } from 'vue'

// Only loads when component is rendered
const TransactionChart = defineAsyncComponent(() =>
  import('@/components/TransactionChart.vue')
)

// With loading and error states
const HeavyComponent = defineAsyncComponent({
  loader: () => import('@/components/HeavyComponent.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  delay: 200, // Show loading after 200ms
  timeout: 5000 // Timeout after 5s
})
</script>

<template>
  <Suspense>
    <TransactionChart />
    <template #fallback>
      <LoadingSpinner />
    </template>
  </Suspense>
</template>
```

#### Virtual Scrolling for Large Lists

```typescript
<script setup lang="ts">
import { ref, computed } from 'vue'

const transactions = ref<Transaction[]>(/* 10,000 items */)
const scrollTop = ref(0)
const containerHeight = 600
const itemHeight = 80
const buffer = 5

// Only render visible items
const visibleTransactions = computed(() => {
  const startIndex = Math.max(0, Math.floor(scrollTop.value / itemHeight) - buffer)
  const endIndex = Math.ceil((scrollTop.value + containerHeight) / itemHeight) + buffer

  return {
    items: transactions.value.slice(startIndex, endIndex),
    offsetY: startIndex * itemHeight,
    totalHeight: transactions.value.length * itemHeight
  }
})

function onScroll(event: Event) {
  scrollTop.value = (event.target as HTMLElement).scrollTop
}
</script>

<template>
  <div
    class="transaction-list"
    :style="{ height: containerHeight + 'px' }"
    @scroll="onScroll"
  >
    <div :style="{ height: visibleTransactions.totalHeight + 'px' }">
      <div :style="{ transform: `translateY(${visibleTransactions.offsetY}px)` }">
        <TransactionCard
          v-for="transaction in visibleTransactions.items"
          :key="transaction.id"
          :transaction="transaction"
        />
      </div>
    </div>
  </div>
</template>
```

#### Debouncing User Input

```typescript
<script setup lang="ts">
import { ref, watch } from 'vue'
import { useDebounceFn } from '@vueuse/core'

const searchTerm = ref('')
const searchResults = ref<Transaction[]>([])
const isSearching = ref(false)

// Debounce the search function
const debouncedSearch = useDebounceFn(async (term: string) => {
  if (!term.trim()) {
    searchResults.value = []
    return
  }

  isSearching.value = true
  try {
    searchResults.value = await apiClient.get(`/transactions/search?q=${term}`)
  } finally {
    isSearching.value = false
  }
}, 300)

// Watch for changes and trigger debounced search
watch(searchTerm, (newTerm) => {
  debouncedSearch(newTerm)
})
</script>

<template>
  <input
    v-model="searchTerm"
    type="text"
    placeholder="Search transactions..."
  />

  <div v-if="isSearching">Searching...</div>
  <div v-else>
    <TransactionCard
      v-for="transaction in searchResults"
      :key="transaction.id"
      :transaction="transaction"
    />
  </div>
</template>
```

---

## Part 4: Quick Reference Cheatsheet

### Component Setup Template

```vue
<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'

// Props
interface Props {
  modelValue: string
  disabled?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  disabled: false
})

// Emits
interface Emits {
  (e: 'update:modelValue', value: string): void
  (e: 'submit'): void
}

const emit = defineEmits<Emits>()

// State
const localValue = ref(props.modelValue)
const isLoading = ref(false)

// Computed
const canSubmit = computed(() => {
  return localValue.value.length > 0 && !props.disabled
})

// Watch
watch(() => props.modelValue, (newValue) => {
  localValue.value = newValue
})

// Methods
function handleSubmit() {
  if (canSubmit.value) {
    emit('submit')
  }
}

// Lifecycle
onMounted(() => {
  console.log('Component mounted')
})

onUnmounted(() => {
  console.log('Cleanup')
})
</script>

<template>
  <div>
    <input v-model="localValue" :disabled="disabled" />
    <button @click="handleSubmit" :disabled="!canSubmit">
      Submit
    </button>
  </div>
</template>

<style scoped>
/* Component styles */
</style>
```

### Common Composables

```typescript
// useAsyncState
const { data, error, isLoading, execute } = useAsyncState(fetchFn)

// useDebounce
const debouncedValue = useDebounce(searchTerm, 300)

// useToggle
const [isOpen, toggle] = useToggle(false)

// useLocalStorage
const stored = useLocalStorage('key', defaultValue)

// useEventListener
useEventListener(window, 'resize', handleResize)
```

### Validation Patterns

```typescript
// Simple validation
const rules = {
  email: { required, email },
  amount: { required, minValue: minValue(0.01) },
  phone: { minLength: minLength(10) }
}

const v$ = useVuelidate(rules, form)

// Custom validator
const isValidTransactionId = (value: string) => {
  return value.startsWith('txn_')
}

// Async validator
const isUniqueEmail = async (value: string) => {
  const response = await apiClient.get(`/check-email?email=${value}`)
  return response.isUnique
}
```

### Essential TypeScript Types

```typescript
// Component instance type
type ComponentInstance = InstanceType<typeof MyComponent>

// Extract props type
type Props = ComponentProps<typeof MyComponent>

// Template ref type
const inputRef = ref<HTMLInputElement | null>(null)

// Generic function with constraint
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key]
}

// Readonly vs Ref
const count = ref(0) // Ref<number>
const readonlyCount = readonly(count) // DeepReadonly<Ref<number>>
```

### Common Gotchas to Avoid

```typescript
// ❌ Destructuring loses reactivity
const { count } = useCounterStore()

// ✅ Use storeToRefs
const { count } = storeToRefs(useCounterStore())

// ❌ Forgot .value in script
function increment() {
  count++ // Error!
}

// ✅ Remember .value
function increment() {
  count.value++
}

// ❌ Mutating props
props.value = 'new' // Error!

// ✅ Emit to parent
emit('update:value', 'new')

// ❌ Using reactive() for primitives
const count = reactive(0) // Wrong!

// ✅ Use ref() for primitives
const count = ref(0)
```

---

## Time Management Strategy

### 3-Hour Breakdown

**0:00 - 0:15 (15 minutes): Requirements Analysis**
- Read requirements twice
- Identify must-have vs nice-to-have
- Sketch component hierarchy on paper
- List TypeScript interfaces needed
- Identify potential challenges

**0:15 - 1:45 (90 minutes): Core Functionality**
- Set up basic component structure (15 min)
- Implement data layer (composables/mock data) (20 min)
- Build main components (40 min)
- Wire up basic interactions (15 min)

**1:45 - 2:30 (45 minutes): Validation & Polish**
- Add form validation (15 min)
- Implement loading states (10 min)
- Add error handling (10 min)
- Improve UX (empty states, feedback) (10 min)

**2:30 - 3:00 (30 minutes): Testing & Documentation**
- Write at least 2-3 unit tests (15 min)
- Add inline code comments (5 min)
- Quick README with setup instructions (5 min)
- Final testing and bug fixes (5 min)

### Priority Framework

**P0 (Must Complete):**
- Core functionality works
- TypeScript compiles without errors
- Basic user interactions work
- No console errors

**P1 (Should Complete):**
- Loading and error states
- Form validation
- Clean code organization
- At least basic tests

**P2 (Nice to Have):**
- Animations/transitions
- Advanced features
- Comprehensive tests
- Perfect styling

### When You're Stuck (5-Minute Rule)

If stuck on something for >5 minutes:
1. **Skip and come back** - Mark with `// TODO` comment
2. **Simplify** - Use a simpler approach first
3. **Mock it** - Hardcode temporarily and refine later
4. **Ask** - If interviewer is present, clarify requirements

---

## Success Criteria: What Evaluators Look For

### 1. Code Organization & Architecture (25%)

**Excellent:**
- Clear component hierarchy
- Logical separation of concerns
- Reusable components
- Well-organized file structure

**Red Flags:**
- Everything in one giant component
- No clear separation between UI and logic
- Duplicate code everywhere

### 2. Type Safety & TypeScript Usage (20%)

**Excellent:**
- Proper interfaces for all data
- Type-safe props and emits
- No `any` types
- Leverages TypeScript features

**Red Flags:**
- `any` everywhere
- Missing type annotations
- Type errors ignored with `//@ts-ignore`

### 3. Vue 3 Best Practices (25%)

**Excellent:**
- Uses `<script setup>` syntax
- Proper use of Composition API
- Clean composables
- Lifecycle hooks used correctly

**Red Flags:**
- Using Options API when Composition API is available
- Not understanding reactivity
- Memory leaks (no cleanup)

### 4. User Experience (20%)

**Excellent:**
- Loading states for async operations
- Error messages that help users
- Empty states with guidance
- Disabled states prevent errors

**Red Flags:**
- No feedback for user actions
- Errors crash the app
- Confusing UX with no guidance

### 5. Code Quality (10%)

**Excellent:**
- Readable and maintainable
- Consistent naming conventions
- Helpful comments where needed
- No console.log statements

**Red Flags:**
- Inconsistent code style
- Cryptic variable names
- No comments for complex logic

---

## Final Words of Encouragement

### You've Got This! 🚀

Remember, **they're not expecting perfection** in 3 hours. They want to see:
- Your thought process
- How you prioritize
- How you handle constraints
- Your problem-solving approach

### Key Mindset Shifts

1. **Working > Perfect** - A simple, working solution beats a complex, broken one
2. **Communication** - Think out loud, ask questions, explain trade-offs
3. **MVP First** - Get core functionality working, then enhance
4. **Time Boxing** - Don't get stuck perfecting one component for 90 minutes

### Which Test Should You Tackle First?

**For Practice:**
1. **Start with Test 4 (Merchant CRUD)** - Warm up with fundamentals
2. **Then Test 1 (Transaction Dashboard)** - Most representative of real interviews
3. **Then Test 2 (Multi-Step Form)** - Practice complex state
4. **Finally Test 3 (Real-Time Monitor)** - Challenge yourself

**In The Actual Interview:**
- They'll likely give you Test 1 or something similar
- Test 3 is for senior/staff level roles
- Test 2 tests your architectural thinking

### Day Before The Interview

- [ ] Review this guide one more time
- [ ] Practice one full test under time pressure
- [ ] Set up your development environment
- [ ] Prepare questions to ask them
- [ ] Get a good night's sleep

### During The Interview

- [ ] Take the first 15 minutes to plan
- [ ] Ask clarifying questions upfront
- [ ] Think out loud as you code
- [ ] Don't be afraid to simplify
- [ ] Leave time for testing

---

## Need More Help?

This guide should prepare you thoroughly for the interview. Practice the tests, review the patterns, and trust your preparation.

**Good luck! You're going to crush this interview! 💪**

---

**Document Created**: 2026-01-22
**For**: Senior Frontend Developer Position at ePay
**Interviewer**: Sam Blowes
**Format**: 3-hour coding assessment
