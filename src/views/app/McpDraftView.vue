<script setup>
import { computed, ref, watch } from 'vue'
import { RouterLink, useRoute } from 'vue-router'
import api from '@/services/api'

const route = useRoute()
const draft = ref(null)
const pending = ref(true)
const busy = ref(false)
const error = ref('')
const urlFor = (id) => '/api/mcp-drafts/' + encodeURIComponent(id)
const amount = computed(() => {
  if (!draft.value) return ''
  const { amount: raw, currency } = draft.value
  const [whole, decimals] = String(raw).split('.')
  return currency + ' ' + whole.replace(/\B(?=(\d{3})+(?!\d))/g, '.') +
    (decimals ? ',' + decimals : '')
})

watch(() => route.params.id, async (id, _, onCleanup) => {
  const controller = new AbortController()
  onCleanup(() => controller.abort())
  pending.value = true
  busy.value = false
  error.value = ''
  draft.value = null
  try {
    const { data } = await api.get(urlFor(id), { signal: controller.signal })
    if (!controller.signal.aborted) draft.value = data
  } catch (e) {
    if (!controller.signal.aborted) error.value = e.response?.status === 404
      ? 'Draft tidak ditemukan atau bukan milik akun ini.'
      : 'Draft belum bisa dimuat. Muat ulang halaman untuk mencoba lagi.'
  } finally {
    if (!controller.signal.aborted) pending.value = false
  }
}, { immediate: true })

async function finish(action) {
  if (busy.value || draft.value?.status !== 'pending') return
  const { id } = draft.value
  busy.value = true
  error.value = ''
  try {
    const { data } = await api.post(urlFor(id) + '/' + action)
    if (draft.value?.id === id) draft.value = { ...draft.value, ...data }
  } catch (e) {
    if (draft.value?.id === id) {
      error.value = [409, 422].includes(e.response?.status)
        ? 'Draft tidak bisa diselesaikan. Draft mungkin sudah kedaluwarsa, dibatalkan, atau detail dompet/kategori berubah.'
        : 'Hasil belum terverifikasi. Muat ulang halaman untuk mengecek status, atau coba simpan lagi tanpa membuat transaksi ganda.'
    }
  } finally {
    if (draft.value?.id === id) busy.value = false
  }
}
</script>

<template>
  <section class="mx-auto max-w-2xl space-y-4 px-4 py-6" aria-labelledby="mcp-title">
    <h1 id="mcp-title" class="text-2xl font-semibold">Tinjau transaksi dari AI</h1>
    <p v-if="pending" role="status">Memuat draft…</p>
    <p v-if="error" role="alert" class="font-medium">{{ error }}</p>
    <div v-if="draft" class="space-y-4 rounded-xl border border-gray-400/40 p-5">
      <p v-if="draft.status === 'pending'">Periksa detailnya. Saldo baru berubah setelah kamu menekan Simpan transaksi.</p>
      <p v-else-if="draft.status === 'saved'" role="status">Transaksi tersimpan. ID: {{ draft.transactionId }}</p>
      <p v-else-if="draft.status === 'cancelled'" role="status">Draft dibatalkan. Saldo tidak berubah.</p>
      <p v-else role="status">Draft sudah kedaluwarsa atau koneksi AI dicabut.</p>
      <dl class="grid grid-cols-2 gap-3 break-words">
        <dt>Jenis</dt><dd>{{ draft.type === 'income' ? 'Pemasukan' : 'Pengeluaran' }}</dd>
        <dt>Nominal</dt><dd class="font-semibold">{{ amount }}</dd>
        <dt>Dompet</dt><dd>{{ draft.walletName }}</dd>
        <dt>Kategori</dt><dd>{{ draft.categoryName }}</dd>
        <dt>Tanggal</dt><dd>{{ draft.transactionDate }}</dd>
        <dt v-if="draft.description">Catatan</dt><dd v-if="draft.description">{{ draft.description }}</dd>
      </dl>
      <div v-if="draft.status === 'pending'" class="flex flex-wrap gap-3">
        <button type="button" :disabled="busy" class="rounded-lg bg-blue-700 px-4 py-2 font-semibold text-white disabled:opacity-50" @click="finish('confirm')">Simpan transaksi</button>
        <button type="button" :disabled="busy" class="rounded-lg border border-gray-400/40 px-4 py-2 disabled:opacity-50" @click="finish('cancel')">Batalkan draft</button>
      </div>
      <RouterLink v-else :to="{ name: 'app-transactions' }" class="inline-block underline">Lihat riwayat transaksi</RouterLink>
    </div>
  </section>
</template>
