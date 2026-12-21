<script setup>
import { onMounted, ref } from 'vue'
import { RouterLink } from 'vue-router'
import api from '@/services/api'

const base = '/api/mcp-settings'
const settings = ref(null)
const inbox = ref(null)
const loading = ref(true)
const creating = ref(false)
const revoking = ref('')
const confirmRevoke = ref(null)
const error = ref('')
const feedback = ref('')
const secret = ref('')
const label = ref('Claude')
const canReadHistory = ref(false)
const canDraft = ref(false)
const date = value => new Intl.DateTimeFormat('id-ID', { dateStyle: 'medium', timeStyle: 'short' }).format(new Date(value))
const state = (item) => item.revokedAt ? 'Dicabut' : Date.parse(item.expiresAt) <= Date.now() ? 'Kedaluwarsa' : 'Aktif'

async function reload() {
  loading.value = true
  error.value = ''
  try {
    const [config, pending] = await Promise.all([api.get(base), api.get(base + '/drafts')])
    settings.value = config.data
    inbox.value = pending.data
  } catch {
    error.value = 'Pengaturan belum bisa dimuat. Coba lagi.'
  } finally {
    loading.value = false
  }
}

async function issue() {
  if (creating.value || !label.value.trim() || !settings.value?.endpoint) return
  if (secret.value) return
  creating.value = true
  error.value = ''
  feedback.value = ''
  try {
    const { data } = await api.post(base + '/connections', {
      label: label.value.trim(), canReadHistory: canReadHistory.value, canDraft: canDraft.value,
    })
    const { token, ...connection } = data
    secret.value = token
    settings.value.connections = [connection, ...settings.value.connections]
  } catch (e) {
    error.value = e.response?.status === 409 ? 'Maksimal lima koneksi aktif. Cabut salah satu lalu coba lagi.'
      : e.response?.status === 429 ? 'Terlalu banyak token dibuat. Coba lagi nanti.'
      : 'Token tidak dapat dibuat. Periksa koneksi sebelum mencoba lagi.'
  } finally {
    creating.value = false
  }
}

async function revoke() {
  const item = confirmRevoke.value
  if (!item || revoking.value) return
  revoking.value = item.id
  error.value = ''
  feedback.value = ''
  try {
    const { data } = await api.post(base + '/connections/' + item.id + '/revoke')
    settings.value.connections = settings.value.connections.map(row => row.id === item.id ? data : row)
    confirmRevoke.value = null
    secret.value = ''
    feedback.value = 'Koneksi dicabut.'
    await reload()
  } catch {
    error.value = 'Koneksi belum terverifikasi dicabut. Coba muat ulang daftar.'
  } finally {
    revoking.value = ''
  }
}

async function copy(text, name) {
  try {
    await navigator.clipboard.writeText(text)
    feedback.value = name + ' disalin.'
  } catch {
    feedback.value = 'Tidak bisa menyalin otomatis. Pilih dan salin teks di kolom secara manual.'
  }
}

onMounted(reload)
</script>

<template>
  <div class="mx-auto max-w-3xl space-y-5 pb-8">
    <header>
      <p class="text-sm text-text-secondary">Pengaturan</p>
      <h1 class="text-2xl font-semibold text-text-primary">Integrasi AI</h1>
      <p class="mt-2 text-sm text-text-secondary">Hubungkan Claude untuk membaca data yang kamu izinkan dan menyiapkan draft. Hanya kamu yang bisa menyimpan transaksi.</p>
    </header>
    <p v-if="loading" role="status" class="text-sm">Memuat integrasi…</p>
    <p v-if="error" role="alert" class="text-sm text-negative">{{ error }}</p>
    <p v-if="feedback" role="status" class="text-sm text-text-secondary">{{ feedback }}</p>
    <button v-if="!settings && !loading" type="button" class="underline" @click="reload">Coba lagi</button>
    <template v-if="settings">
      <section class="space-y-4 rounded-2xl border border-white/10 bg-ds-black-300/85 p-5">
        <h2 class="text-lg font-semibold">Hubungkan Claude</h2>
        <p v-if="!settings.endpoint" class="text-sm text-text-secondary">MCP jarak jauh belum diaktifkan di server. Kamu masih bisa mencabut koneksi lama.</p>
        <template v-else>
          <label class="block text-sm" for="ai-endpoint">URL server MCP</label>
          <div class="flex flex-wrap gap-2">
            <input id="ai-endpoint" class="min-w-0 flex-1 rounded-lg border border-white/10 bg-black/10 p-2 text-sm" :value="settings.endpoint" readonly @focus="$event.target.select()" />
            <button type="button" class="rounded-lg border border-white/15 px-3 py-2 text-sm" @click="copy(settings.endpoint, 'URL')">Salin URL</button>
          </div>
          <form v-if="!secret" class="space-y-3" @submit.prevent="issue">
            <label class="block text-sm" for="ai-label">Nama koneksi</label>
            <input id="ai-label" v-model="label" maxlength="60" required class="w-full rounded-lg border border-white/10 bg-black/10 p-2 text-sm" />
            <p class="text-sm text-text-secondary">Izin dasar: baca daftar dompet dan kategori. Pilih izin tambahan bila diperlukan.</p>
            <label class="flex items-center gap-2 text-sm"><input v-model="canReadHistory" type="checkbox" /> Baca riwayat transaksi</label>
            <label class="flex items-center gap-2 text-sm"><input v-model="canDraft" type="checkbox" /> Buat draft pemasukan dan pengeluaran</label>
            <button :disabled="creating" type="submit" class="rounded-lg bg-accent-primary px-4 py-2 text-sm font-semibold text-white disabled:opacity-50">Buat token</button>
          </form>
          <div v-else class="space-y-2 rounded-lg border border-white/15 p-3">
            <label for="ai-token" class="block text-sm font-semibold">Token baru, ditampilkan sekali</label>
            <p class="text-sm text-text-secondary">Salin nilai ini hanya ke kolom <strong>Request headers</strong> di pengaturan Claude, dengan nama header <code>Authorization</code>. Jangan tempel ke chat. Token berlaku 30 hari dan bisa dicabut kapan saja.</p>
            <input id="ai-token" :value="'Bearer ' + secret" readonly autocomplete="off" spellcheck="false" class="w-full rounded-lg border border-white/10 bg-black/10 p-2 text-sm" @focus="$event.target.select()" />
            <div class="flex flex-wrap gap-3 text-sm">
              <button type="button" class="underline" @click="copy('Bearer ' + secret, 'Header Authorization')">Salin header</button>
              <button type="button" class="underline" @click="secret = ''; feedback = ''">Sembunyikan token</button>
            </div>
          </div>
          <p class="text-sm text-text-secondary">Di Claude: <strong>Customize → Connectors → Add → Custom → Web</strong>. Masukkan URL di atas, pilih <strong>No sign in</strong> untuk alur OAuth, lalu isi header <code>Authorization</code> secara manual.</p>
        </template>
      </section>

      <section class="space-y-3 rounded-2xl border border-white/10 bg-ds-black-300/85 p-5">
        <h2 class="text-lg font-semibold">Draft menunggu konfirmasi</h2>
        <p v-if="!inbox?.drafts.length" class="text-sm text-text-secondary">Tidak ada draft aktif.</p>
        <ul v-else class="divide-y divide-white/10">
          <li v-for="draft in inbox.drafts" :key="draft.id" class="flex flex-wrap items-center justify-between gap-2 py-3 text-sm">
            <div class="min-w-0 break-words">
              <p>{{ draft.type === 'income' ? 'Pemasukan' : 'Pengeluaran' }} · {{ draft.currency }} {{ draft.amount }}</p>
              <p class="text-xs text-text-secondary">{{ draft.walletName }} · {{ draft.categoryName }} · {{ draft.transactionDate }}</p>
              <p class="text-xs text-text-secondary">Berlaku sampai {{ date(draft.expiresAt) }}</p>
            </div>
            <RouterLink :to="{ name: 'app-mcp-draft', params: { id: draft.id } }" class="underline">Tinjau draft</RouterLink>
          </li>
        </ul>
        <p v-if="inbox?.truncated" class="text-sm text-text-secondary">Menampilkan 100 draft. Selesaikan beberapa draft untuk melihat sisanya.</p>
        <button type="button" :disabled="loading" class="text-sm underline" @click="reload">Perbarui daftar</button>
      </section>

      <section class="space-y-3 rounded-2xl border border-white/10 bg-ds-black-300/85 p-5">
        <h2 class="text-lg font-semibold">Koneksi</h2>
        <p v-if="settings.connections.length === 0" class="text-sm text-text-secondary">Belum ada koneksi.</p>
        <ul v-else class="divide-y divide-white/10">
          <li v-for="item in settings.connections" :key="item.id" class="flex flex-wrap items-center justify-between gap-2 py-3 text-sm">
            <div class="min-w-0 break-words">
              <p class="font-medium">{{ item.label }} · {{ state(item) }}</p>
              <p class="text-xs text-text-secondary">Dompet dan kategori<span v-if="item.canReadHistory">, riwayat</span><span v-if="item.canDraft">, buat draft</span> · berakhir {{ date(item.expiresAt) }}</p>
            </div>
            <button v-if="!item.revokedAt" type="button" :disabled="!!revoking" class="text-negative underline" @click="confirmRevoke = item">Cabut akses</button>
          </li>
        </ul>
        <div v-if="confirmRevoke" class="space-y-2 rounded-lg border border-white/15 p-3">
          <p class="text-sm">Cabut akses <strong>{{ confirmRevoke.label }}</strong>? Draft yang belum disimpan dari koneksi ini tidak lagi bisa dikonfirmasi.</p>
          <button type="button" :disabled="!!revoking" class="mr-4 text-sm text-negative underline" @click="revoke">Ya, cabut akses</button>
          <button type="button" :disabled="!!revoking" class="text-sm underline" @click="confirmRevoke = null">Batal</button>
        </div>
      </section>
    </template>
  </div>
</template>
