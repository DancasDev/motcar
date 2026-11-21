<script setup lang="ts">
import { ref, computed, watch } from 'vue'
import { useDisplay } from 'vuetify'
import { useBranchesStore } from '@/modules/branches/stores/branches.store'
import { usePermission } from '@/composables/usePermission'
import {
  fetchParticipantStatement,
  generateParticipantReceivables,
  updateParticipant
} from '../api/financing.api'
import { updateAccountReceivable } from '@/modules/accounting/api/accounting.api'
import type { ParticipantStatement, StatementInstallment } from '../types'
import { money } from '@/utils/format'
import AppModal from '@/components/common/AppModal.vue'

interface Props {
  modelValue: boolean
  participantId: number | string | null
  groupId?: number | string | null
}

const props = defineProps<Props>()
const emit = defineEmits<{
  (e: 'update:modelValue', val: boolean): void
  (e: 'quotes-generated'): void
  (e: 'message', text: string, color?: 'success' | 'error' | 'warning' | 'info'): void
}>()

const { smAndDown } = useDisplay()
const branchesStore = useBranchesStore()
const { can } = usePermission()

const isOpen = computed({
  get: () => props.modelValue,
  set: (val: boolean) => emit('update:modelValue', val)
})

const isLoading = ref(false)
const isGenerating = ref(false)
const isRefreshing = ref(false)
const recalculateDialogOpen = ref(false)
const recalculateBaseDate = ref<string | null>('')
const editDueDateDialogOpen = ref(false)
const editingInstallment = ref<StatementInstallment | null>(null)
const editingDueDate = ref<string | null>('')
const isSavingDueDate = ref(false)
const statement = ref<ParticipantStatement | null>(null)
const errorMsg = ref<string | null>(null)

const feedbackSnackbar = ref<{
  show: boolean
  text: string
  color: 'success' | 'error' | 'warning'
}>({
  show: false,
  text: '',
  color: 'success'
})

const activeScope = computed(() =>
  branchesStore.activeBranchId ? String(branchesStore.activeBranchId) : undefined
)

const effectiveGroupId = computed(() => props.groupId || statement.value?.participant?.group_id)

const hasGeneratedInstallments = computed(() => {
  return (statement.value?.installments?.length ?? 0) > 0
})

const canGenerateQuotes = computed(() => {
  if (!statement.value?.participant) return false
  if (String(statement.value.participant.status) !== '1') return false
  return can('fnc_san_participants', 'create', activeScope.value)
})

const canEditBaseDate = computed(() => {
  return can('fnc_san_participants', 'update', activeScope.value)
})

const canEditInstallmentDate = computed(() => {
  return can('acc_receivables', 'update', activeScope.value)
})

function canAdjustInstallment(item: StatementInstallment): boolean {
  return (
    canEditInstallmentDate.value &&
    String(item.status) === '0' &&
    Number(item.paid_amount || 0) === 0
  )
}

const headers = computed(() => {
  const base: Array<{
    title: string
    key: string
    align: 'start' | 'center' | 'end'
    width?: string
    sortable?: boolean
  }> = [
    { title: 'Descripción', key: 'description', align: 'start' },
    { title: 'Vencimiento', key: 'due_date', align: 'center', width: '130px' },
    { title: 'Monto', key: 'total_amount', align: 'end', width: '100px' },
    { title: 'Abonado', key: 'paid_amount', align: 'end', width: '100px' },
    { title: 'Saldo', key: 'pending_amount', align: 'end', width: '100px' },
    { title: 'Estado', key: 'status', align: 'center', width: '110px' }
  ]
  if (canEditInstallmentDate.value) {
    base.push({ title: 'Acciones', key: 'actions', align: 'end', sortable: false, width: '72px' })
  }
  return base
})

const recalculateBaseDateHint = computed(() => {
  const groupBase = statement.value?.participant?.group_frequency_base_date
    ? String(statement.value.participant.group_frequency_base_date).substring(0, 10)
    : 'N/A'
  return `Opcional. Déjalo vacío para heredar la fecha del grupo (${groupBase})`
})

function extractErrorMessage(err: unknown, fallback: string): string {
  const errorObj = err as {
    response?: { data?: { message?: string; error?: string; messages?: { error?: string } | Record<string, string> } }
  }
  const data = errorObj?.response?.data
  if (data?.messages && typeof data.messages === 'object') {
    if ('error' in data.messages && data.messages.error) return String(data.messages.error)
    const first = Object.values(data.messages).find(Boolean)
    if (first) return String(first)
  }
  return data?.message || data?.error || (err instanceof Error ? err.message : fallback)
}

async function loadStatement(silent: boolean = false): Promise<void> {
  if (!isOpen.value || !props.participantId || !branchesStore.activeBranchId) {
    statement.value = null
    return
  }

  if (!silent) {
    isLoading.value = true
  }
  errorMsg.value = null
  try {
    const res = await fetchParticipantStatement(
      branchesStore.activeBranchId,
      props.participantId,
      props.groupId
    )
    statement.value = res.data
  } catch (err: unknown) {
    console.error('Error al cargar estado de cuenta:', err)
    errorMsg.value = 'No se pudo cargar el estado de cuenta del participante.'
    statement.value = null
  } finally {
    if (!silent) {
      isLoading.value = false
    }
  }
}

async function handleRefreshStatement(): Promise<void> {
  isRefreshing.value = true
  try {
    await loadStatement(true)
  } finally {
    isRefreshing.value = false
  }
}

async function runGenerateReceivables(): Promise<void> {
  const gId = effectiveGroupId.value
  const pId = props.participantId || statement.value?.participant?.id
  const bId = branchesStore.activeBranchId

  if (!gId || !pId || !bId || !canGenerateQuotes.value) return

  const res = await generateParticipantReceivables(bId, gId, pId)
  const count = res.data?.generated ?? 0
  const preserved = res.data?.preserved ?? 0
  const msg =
    preserved > 0
      ? `Cronograma actualizado: ${count} ${count === 1 ? 'cuota generada' : 'cuotas generadas'} y ${preserved} con pagos preservadas.`
      : `Cuotas generadas exitosamente (${count} ${count === 1 ? 'cuota' : 'cuotas'}).`

  feedbackSnackbar.value = { show: true, text: msg, color: 'success' }
  emit('quotes-generated')
  emit('message', msg, 'success')
  await loadStatement(true)
}

async function executeGenerateQuotes(): Promise<void> {
  if (!canGenerateQuotes.value) return

  isGenerating.value = true
  try {
    await runGenerateReceivables()
  } catch (err: unknown) {
    const msg = extractErrorMessage(err, 'Error al generar cuotas del participante.')
    feedbackSnackbar.value = { show: true, text: msg, color: 'error' }
    emit('message', msg, 'error')
  } finally {
    isGenerating.value = false
  }
}

function openRecalculateDialog(): void {
  const custom = statement.value?.participant?.frequency_base_date
  recalculateBaseDate.value = custom ? String(custom).substring(0, 10) : ''
  recalculateDialogOpen.value = true
}

function handleCalculateClick(): void {
  if (hasGeneratedInstallments.value) {
    openRecalculateDialog()
    return
  }
  executeGenerateQuotes()
}

async function handleConfirmRecalculate(): Promise<void> {
  const gId = effectiveGroupId.value
  const pId = props.participantId || statement.value?.participant?.id
  const bId = branchesStore.activeBranchId

  if (!gId || !pId || !bId || !canGenerateQuotes.value) return

  isGenerating.value = true
  try {
    const rawDate = (recalculateBaseDate.value ?? '').trim() || null
    const groupBaseDate = statement.value?.participant?.group_frequency_base_date
      ? String(statement.value.participant.group_frequency_base_date).substring(0, 10)
      : null
    const currentCustomBaseDate = statement.value?.participant?.frequency_base_date
      ? String(statement.value.participant.frequency_base_date).substring(0, 10)
      : null

    if (canEditBaseDate.value) {
      const targetCustomBaseDate = rawDate && rawDate !== groupBaseDate ? rawDate : null
      if (targetCustomBaseDate !== currentCustomBaseDate) {
        await updateParticipant(bId, gId, pId, { frequency_base_date: targetCustomBaseDate })
      }
    }

    await runGenerateReceivables()
    recalculateDialogOpen.value = false
  } catch (err: unknown) {
    const msg = extractErrorMessage(err, 'Error al recalcular las cuotas del participante.')
    feedbackSnackbar.value = { show: true, text: msg, color: 'error' }
    emit('message', msg, 'error')
  } finally {
    isGenerating.value = false
  }
}

function openEditDueDateDialog(item: StatementInstallment): void {
  editingInstallment.value = item
  editingDueDate.value = item.due_date ? String(item.due_date).substring(0, 10) : ''
  editDueDateDialogOpen.value = true
}

async function handleSaveInstallmentDueDate(): Promise<void> {
  const bId = branchesStore.activeBranchId
  if (!editingInstallment.value || !bId) return

  const cleaned = (editingDueDate.value ?? '').trim()
  if (!cleaned) {
    feedbackSnackbar.value = {
      show: true,
      text: 'Debes ingresar una fecha de vencimiento válida.',
      color: 'error'
    }
    return
  }

  isSavingDueDate.value = true
  try {
    const res = await updateAccountReceivable(bId, editingInstallment.value.id, { due_date: cleaned })
    editDueDateDialogOpen.value = false
    editingInstallment.value = null

    if (res.data?.affected === false) {
      feedbackSnackbar.value = {
        show: true,
        text: 'No se realizaron cambios porque la cuota ya tenía esa fecha o posee abonos.',
        color: 'warning'
      }
      return
    }

    const msg = 'Fecha de vencimiento actualizada exitosamente.'
    feedbackSnackbar.value = { show: true, text: msg, color: 'success' }
    emit('quotes-generated')
    emit('message', msg, 'success')
    await loadStatement(true)
  } catch (err: unknown) {
    const msg = extractErrorMessage(err, 'Error al actualizar la fecha de vencimiento.')
    feedbackSnackbar.value = { show: true, text: msg, color: 'error' }
    emit('message', msg, 'error')
  } finally {
    isSavingDueDate.value = false
  }
}

watch(() => [isOpen.value, props.participantId], ([open, pid]) => {
  if (open && pid) {
    loadStatement()
  } else {
    statement.value = null
    errorMsg.value = null
    recalculateDialogOpen.value = false
    editDueDateDialogOpen.value = false
    editingInstallment.value = null
  }
})

function getInstallmentStatusColor(item: StatementInstallment): string {
  if (item.pending_amount <= 0) return 'success'
  if (item.is_overdue) return 'error'
  if (item.paid_amount > 0) return 'warning'
  return 'default'
}

function getInstallmentStatusText(item: StatementInstallment): string {
  if (item.pending_amount <= 0) return 'Pagada'
  if (item.is_overdue) return 'En Mora'
  if (item.paid_amount > 0) return 'Parcial'
  return 'Pendiente'
}

const nextPendingDueDate = computed<string>(() => {
  if (!statement.value?.installments || statement.value.installments.length === 0) {
    return 'N/A'
  }
  const pending = statement.value.installments.find(i => Number(i.pending_amount) > 0)
  return pending ? pending.due_date : 'Al día'
})
</script>

<template>
  <v-dialog
    v-model="isOpen"
    :fullscreen="smAndDown"
    max-width="960"
    scrollable
    persistent
  >
    <v-card class="d-flex flex-column" data-testid="statement-modal">
      <!-- Encabezado -->
      <v-toolbar color="primary" density="compact" class="px-2">
        <v-toolbar-title class="text-subtitle-1 font-weight-bold d-flex align-center ga-2">
          <v-icon size="20">mdi-file-document-outline</v-icon>
          <span>Estado de cuenta</span>
        </v-toolbar-title>
        <v-spacer />
        <v-btn icon="mdi-close" variant="text" size="small" @click="isOpen = false" />
      </v-toolbar>

      <v-card-text class="pa-4 flex-grow-1 overflow-y-auto">
        <!-- Estado de Carga -->
        <div v-if="isLoading" class="text-center py-10" data-testid="statement-loading">
          <v-progress-circular indeterminate color="primary" size="48" class="mb-3" />
          <div class="text-body-2 text-medium-emphasis">Cargando estado de cuenta...</div>
        </div>

        <!-- Estado de Error -->
        <v-alert
          v-else-if="errorMsg"
          type="error"
          variant="tonal"
          class="mb-4"
          data-testid="statement-error"
        >
          {{ errorMsg }}
        </v-alert>

        <!-- Contenido Principal -->
        <div v-else-if="statement">
          <!-- Cabecera de Datos del Cliente & Grupo -->
          <v-card elevation="0" rounded="lg" class="border bg-grey-lighten-5 pa-3 mb-4">
            <v-row density="compact" align="center">
              <v-col cols="12" md="7">
                <div class="d-flex align-center ga-2 mb-1">
                  <span class="text-h6 font-weight-bold" data-testid="statement-client-name">
                    {{ statement.client.name }}
                  </span>
                  <v-chip size="small" variant="outlined" color="primary" class="font-weight-medium">
                    {{ statement.client.identification_type === '0' ? 'V' : 'E' }}-{{ statement.client.identification_value }}
                  </v-chip>
                </div>
                <div class="text-body-2 text-medium-emphasis d-flex flex-wrap align-center ga-2">
                  <span>Grupo: <strong>{{ statement.participant.group_name }}</strong></span>
                  <span>&bull;</span>
                  <span>Turno: <strong>{{ statement.participant.position ? `#${statement.participant.position}` : 'N/A' }}</strong></span>
                  <span>&bull;</span>
                  <span>Próx. Vencimiento: <strong>{{ nextPendingDueDate }}</strong></span>
                </div>
              </v-col>

              <v-col cols="12" md="5" class="text-md-end mt-2 mt-md-0">
                <v-chip
                  v-if="statement.participant.is_awarded"
                  color="purple"
                  variant="flat"
                  size="small"
                  class="font-weight-bold mr-2 mb-1"
                  prepend-icon="mdi-certificate-outline"
                >
                  Beneficio Entregado
                </v-chip>
                <v-chip
                  v-if="statement.summary.overdue_amount > 0"
                  color="error"
                  variant="flat"
                  size="small"
                  class="font-weight-bold mb-1"
                  prepend-icon="mdi-alert-circle"
                >
                  En Mora ({{ statement.summary.installments_overdue }} cuotas)
                </v-chip>
                <v-chip
                  v-else
                  color="success"
                  variant="flat"
                  size="small"
                  class="font-weight-bold mb-1"
                  prepend-icon="mdi-check-circle"
                >
                  Al Día
                </v-chip>

                <!-- Referente info -->
                <div v-if="statement.referrer" class="text-caption text-medium-emphasis mt-1">
                  Referido por: <strong>{{ statement.referrer.name }}</strong>
                </div>
              </v-col>
            </v-row>
          </v-card>

          <!-- Tarjetas de Métricas Resumen -->
          <v-row density="compact" class="mb-4">
            <v-col cols="6" sm="3">
              <v-card elevation="0" rounded="lg" class="border pa-3 text-center bg-white h-100">
                <div class="d-flex align-center justify-center ga-1 mb-1">
                  <v-icon icon="mdi-cash-multiple" size="18" color="medium-emphasis" />
                  <span class="text-caption font-weight-bold text-medium-emphasis text-uppercase" style="letter-spacing: 0.04em;">
                    Comprometido
                  </span>
                </div>
                <div class="text-subtitle-1 font-weight-bold text-high-emphasis" data-testid="statement-total-committed">
                  {{ money(statement.summary.total_committed) }}
                </div>
              </v-card>
            </v-col>
            <v-col cols="6" sm="3">
              <v-card elevation="0" rounded="lg" class="border pa-3 text-center bg-white h-100">
                <div class="d-flex align-center justify-center ga-1 mb-1">
                  <v-icon icon="mdi-cash-check" size="18" color="medium-emphasis" />
                  <span class="text-caption font-weight-bold text-medium-emphasis text-uppercase" style="letter-spacing: 0.04em;">
                    Cancelado
                  </span>
                </div>
                <div class="text-subtitle-1 font-weight-bold text-high-emphasis" data-testid="statement-total-collected">
                  {{ money(statement.summary.total_collected) }}
                </div>
              </v-card>
            </v-col>
            <v-col cols="6" sm="3">
              <v-card elevation="0" rounded="lg" class="border pa-3 text-center bg-white h-100">
                <div class="d-flex align-center justify-center ga-1 mb-1">
                  <v-icon icon="mdi-cash-clock" size="18" color="medium-emphasis" />
                  <span class="text-caption font-weight-bold text-medium-emphasis text-uppercase" style="letter-spacing: 0.04em;">
                    Saldo Pendiente
                  </span>
                </div>
                <div class="text-subtitle-1 font-weight-bold text-high-emphasis" data-testid="statement-total-pending">
                  {{ money(statement.summary.total_pending) }}
                </div>
              </v-card>
            </v-col>
            <v-col cols="6" sm="3">
              <v-card elevation="0" rounded="lg" class="border pa-3 text-center bg-white h-100">
                <div class="d-flex align-center justify-center ga-1 mb-1">
                  <v-icon icon="mdi-alert-circle-outline" size="18" color="medium-emphasis" />
                  <span class="text-caption font-weight-bold text-medium-emphasis text-uppercase" style="letter-spacing: 0.04em;">
                    En Mora
                  </span>
                </div>
                <div class="text-subtitle-1 font-weight-bold text-high-emphasis" data-testid="statement-overdue-amount">
                  {{ money(statement.summary.overdue_amount) }}
                </div>
              </v-card>
            </v-col>
          </v-row>

          <!-- Barra de Título del Cronograma y Acción Generar Cuota -->
          <div class="d-flex flex-wrap align-center justify-space-between ga-2 mb-3">
            <div class="d-flex align-center ga-2">
              <span class="text-subtitle-2 font-weight-bold text-high-emphasis">
                Cronograma de Cuotas y Pagos
              </span>
              <v-chip
                v-if="statement.installments && statement.installments.length > 0"
                size="x-small"
                variant="tonal"
                color="primary"
                class="font-weight-medium"
              >
                {{ statement.installments.length }} {{ statement.installments.length === 1 ? 'cuota' : 'cuotas' }}
              </v-chip>
            </div>

            <div class="d-flex align-center ga-2">
              <v-btn
                v-if="canGenerateQuotes"
                :variant="hasGeneratedInstallments ? 'tonal' : 'flat'"
                color="primary"
                size="small"
                class="text-none font-weight-bold"
                :prepend-icon="hasGeneratedInstallments ? 'mdi-calculator-variant-outline' : 'mdi-calculator'"
                :loading="isGenerating"
                data-testid="statement-calculate-btn"
                @click="handleCalculateClick"
              >
                {{ hasGeneratedInstallments ? 'Recalcular cuotas' : 'Generar cuotas' }}
              </v-btn>

              <v-tooltip
                text="Recargar cronograma"
                location="top"
                color="#1E293B"
              >
                <template #activator="{ props: tooltipProps }">
                  <v-btn
                    v-bind="tooltipProps"
                    icon="mdi-refresh"
                    variant="flat"
                    color="white"
                    size="small"
                    class="border rounded-circle flex-shrink-0"
                    :loading="isRefreshing"
                    data-testid="statement-refresh-btn"
                    @click="handleRefreshStatement"
                  />
                </template>
              </v-tooltip>
            </div>
          </div>

          <!-- Tabla de Cuotas -->
          <v-data-table
            :headers="headers"
            :items="statement.installments"
            :mobile="smAndDown"
            density="compact"
            class="border rounded-lg bg-white"
            data-testid="statement-table"
            :items-per-page="50"
            hover
          >
            <!-- Slot para cuando no hay cuotas -->
            <template #no-data>
              <div class="text-center py-8">
                <v-icon icon="mdi-calculator-variant-outline" size="44" color="medium-emphasis" class="mb-2" />
                <div class="text-body-2 font-weight-medium text-high-emphasis mb-1">
                  No hay cuotas generadas
                </div>
                <div class="text-caption text-medium-emphasis mb-3">
                  Este participante aún no tiene cuotas registradas en su cronograma.
                </div>
                <v-btn
                  v-if="canGenerateQuotes"
                  color="primary"
                  variant="flat"
                  size="small"
                  prepend-icon="mdi-calculator"
                  :loading="isGenerating"
                  data-testid="statement-empty-calculate-btn"
                  @click="executeGenerateQuotes"
                >
                  Generar cuota
                </v-btn>
              </div>
            </template>

            <!-- Cuota / Glosa con detalle de pagos -->
            <template #[`item.description`]="{ item }">
              <div>
                <div class="font-weight-medium text-body-2">{{ item.description }}</div>
                <div v-if="item.payments && item.payments.length > 0" class="text-caption text-medium-emphasis">
                  <span v-for="(p, idx) in item.payments" :key="idx" class="d-inline-block mr-2">
                    &bull; {{ p.receipt_code }} ({{ money(p.applied_amount) }})
                  </span>
                </div>
              </div>
            </template>

            <!-- Vencimiento -->
            <template #[`item.due_date`]="{ item }">
              <span class="text-caption font-mono font-weight-medium text-high-emphasis">
                {{ item.due_date }}
              </span>
            </template>

            <!-- Monto -->
            <template #[`item.total_amount`]="{ item }">
              <span class="text-body-2 font-weight-medium">{{ money(item.total_amount) }}</span>
            </template>

            <!-- Abonado -->
            <template #[`item.paid_amount`]="{ item }">
              <span class="text-body-2 text-success font-weight-medium">{{ money(item.paid_amount) }}</span>
            </template>

            <!-- Saldo -->
            <template #[`item.pending_amount`]="{ item }">
              <span class="text-body-2 font-weight-bold" :class="item.pending_amount > 0 ? 'text-primary' : 'text-medium-emphasis'">
                {{ money(item.pending_amount) }}
              </span>
            </template>

            <!-- Estado -->
            <template #[`item.status`]="{ item }">
              <v-chip
                size="x-small"
                :color="getInstallmentStatusColor(item)"
                variant="tonal"
                class="font-weight-medium"
              >
                {{ getInstallmentStatusText(item) }}
              </v-chip>
            </template>

            <!-- Acciones -->
            <template v-if="canEditInstallmentDate" #[`item.actions`]="{ item }">
              <div class="d-flex align-center justify-end">
                <v-tooltip
                  v-if="canAdjustInstallment(item)"
                  text="Ajustar fecha de vencimiento"
                  location="top"
                  color="#1E293B"
                >
                  <template #activator="{ props: ttProps }">
                    <v-btn
                      v-bind="ttProps"
                      icon="mdi-calendar-edit"
                      variant="text"
                      size="small"
                      color="primary"
                      data-testid="btn-statement-edit-due-date"
                      @click="openEditDueDateDialog(item)"
                    />
                  </template>
                </v-tooltip>
              </div>
            </template>

            <template #bottom></template>
          </v-data-table>
        </div>
      </v-card-text>

      <v-divider />

      <v-card-actions class="pa-3 bg-grey-lighten-5 justify-start">
        <v-btn variant="plain" @click="isOpen = false">Cerrar</v-btn>
      </v-card-actions>

      <!-- Snackbar de Notificaciones Internas -->
      <v-snackbar
        v-model="feedbackSnackbar.show"
        :color="feedbackSnackbar.color"
        timeout="3500"
        location="top"
      >
        <div class="d-flex align-center ga-2">
          <v-icon :icon="feedbackSnackbar.color === 'success' ? 'mdi-check-circle-outline' : 'mdi-alert-circle-outline'" />
          <span>{{ feedbackSnackbar.text }}</span>
        </div>
      </v-snackbar>
    </v-card>

    <!-- Sub-modal: Recalcular cuotas (con ajuste opcional de fecha base) -->
    <AppModal
      v-model="recalculateDialogOpen"
      title="Recalcular cuotas"
      subtitle="Actualización del cronograma de pagos pendiente"
      max-width="480"
      persistent
      :loading="isGenerating"
      submit-text="Recalcular"
      submit-icon="mdi-calculator-variant-outline"
      submit-test-id="btn-confirm-recalculate-quotes"
      form-id="form-recalculate-participant-quotes"
    >
      <v-form id="form-recalculate-participant-quotes" @submit.prevent="handleConfirmRecalculate">
        <v-text-field
          v-model="recalculateBaseDate"
          label="Fecha Base de Cobro"
          type="date"
          variant="outlined"
          density="comfortable"
          clearable
          :disabled="!canEditBaseDate"
          :hint="recalculateBaseDateHint"
          persistent-hint
          class="mb-4"
          data-testid="input-recalculate-base-date"
        />

        <v-alert
          type="info"
          variant="tonal"
          density="compact"
          rounded="lg"
          text="Las cuotas ya pagadas o con abonos parciales se conservarán intactas; las pendientes sin abonos se reemplazarán según el ciclo vigente sin duplicarse."
        />
      </v-form>
    </AppModal>

    <!-- Sub-modal: Ajustar fecha de una única cuota -->
    <AppModal
      v-model="editDueDateDialogOpen"
      title="Ajustar fecha de vencimiento"
      subtitle="Modifica únicamente la fecha de esta cuota sin alterar el resto del ciclo"
      max-width="440"
      persistent
      :loading="isSavingDueDate"
      submit-text="Actualizar"
      submit-icon="mdi-check"
      submit-test-id="btn-save-statement-due-date"
      form-id="form-statement-edit-due-date"
    >
      <v-form id="form-statement-edit-due-date" @submit.prevent="handleSaveInstallmentDueDate">
        <div v-if="editingInstallment" class="mb-4 pa-3 bg-grey-lighten-4 rounded-lg border">
          <div class="d-flex justify-space-between align-center mb-1">
            <span class="text-caption text-medium-emphasis">Cuota:</span>
            <span class="text-caption font-weight-bold text-high-emphasis">
              {{ editingInstallment.description }}
            </span>
          </div>
          <div class="d-flex justify-space-between align-center mb-1">
            <span class="text-caption text-medium-emphasis">Monto:</span>
            <span class="text-caption font-weight-bold text-high-emphasis">
              {{ money(editingInstallment.total_amount) }}
            </span>
          </div>
          <div class="d-flex justify-space-between align-center">
            <span class="text-caption text-medium-emphasis">Vencimiento actual:</span>
            <span class="text-caption font-mono font-weight-bold text-primary">
              {{ editingInstallment.due_date ? String(editingInstallment.due_date).substring(0, 10) : '—' }}
            </span>
          </div>
        </div>

        <v-text-field
          v-model="editingDueDate"
          label="Nueva Fecha de Vencimiento *"
          type="date"
          variant="outlined"
          density="comfortable"
          data-testid="input-statement-installment-due-date"
        />
      </v-form>
    </AppModal>
  </v-dialog>
</template>
