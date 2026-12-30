<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref } from 'vue'
import type { ChatEntry, Furniture, InteractMode, Me, PlayerWire, RoomData, RoomItem } from './game/types'
import type { GatherHandle } from './game/engine'
import type { GatherScene } from './game/scene'

/** 語音功能開關（目前停用以節省 GCP RAM 與流量；未來要開 LiveKit 再改 true） */
const VOICE_ENABLED = false

/**
 * 注意：Phaser / socket.io-client / engine 一律在 onMounted 內動態 import。
 * portal-main 是 Nuxt SSR — 任何頂層的靜態 game import 都會在 server 端爆掉。
 */

const loading = ref(true)
const fatal = ref('')
const me = ref<Me | null>(null)
const room = ref<RoomData | null>(null)
const avatarFilename = ref<string | null>(null)
const spawn = ref({ x: 3, y: 3 })

const canvasHost = ref<HTMLElement | null>(null)
let handle: GatherHandle | null = null
const scene = ref<GatherScene | null>(null)

const connected = ref(false)
const players = ref<PlayerWire[]>([])
const chatLog = ref<ChatEntry[]>([])
const chatInput = ref('')
const chatInputEl = ref<HTMLInputElement | null>(null)
const inRoom = ref(false)

// avatar 上傳（首次必填；之後可從 HUD 更換）
const needAvatar = ref(false)
const changingAvatar = ref(false)
const avatarFile = ref<File | null>(null)
const avatarPreview = ref('')
const uploadingAvatar = ref(false)
const avatarError = ref('')

// 編輯模式（admin）
const isAdmin = computed(() => me.value?.role === 'admin')
const editMode = ref(false)
const placing = ref<number | null>(null)
const hasSelection = ref(false)
const selectedItem = ref<RoomItem | null>(null)
const selInteract = ref<{ label: string; url: string; mode: InteractMode }>({ label: '', url: '', mode: 'modal' })
const dirty = ref(false)
const savingLayout = ref(false)
const editorMsg = ref('')
const newFur = ref({ name: '', tile_w: 1, tile_h: 1, is_solid: true, file: null as File | null })
const furFileInput = ref<HTMLInputElement | null>(null)
const uploadingFur = ref(false)
const creatingArcade = ref(false)

// 物件互動（走到遊戲機／傳送點按 E 或點擊開啟）
const nearbyItem = ref<RoomItem | null>(null)
const activeModal = ref<{ label: string; url: string; rawUrl: string } | null>(null)

const INTERACT_PRESETS: Array<{ label: string; url: string; mode: InteractMode; chip: string }> = [
  { chip: '🎮 派對桌遊館', label: '派對桌遊館', url: '/boardgame?embed=1', mode: 'modal' },
  { chip: '💪 健身紀錄', label: '健身紀錄', url: '/projects/fitness', mode: 'modal' },
  { chip: '🚲 騎車紀錄', label: '騎車紀錄', url: '/projects/cycling', mode: 'modal' },
  { chip: '✨ 願望清單', label: '願望清單', url: '/projects/wishlist', mode: 'modal' },
]

// 語音（LiveKit）— 進房自動加入（像 Meet），拒絕麥克風也能聽
type Voice = InstanceType<typeof import('./game/voice').GatherVoice>
let voice: Voice | null = null
let volumeTimer: ReturnType<typeof setInterval> | null = null
let voiceMsgTimer: ReturnType<typeof setTimeout> | null = null
const voiceState = ref<'off' | 'connecting' | 'on'>('off')
const voiceMuted = ref(false)
const micOk = ref(true)
const audioBlocked = ref(false)
const voiceUserIds = ref<number[]>([])
const voiceMsg = ref('')

function setVoiceMsg(msg: string, ms = 7000) {
  voiceMsg.value = msg
  if (voiceMsgTimer) clearTimeout(voiceMsgTimer)
  if (msg) voiceMsgTimer = setTimeout(() => { voiceMsg.value = '' }, ms)
}

async function api<T>(path: string, init?: RequestInit): Promise<T> {
  const res = await fetch(path, { credentials: 'same-origin', ...init })
  if (!res.ok) {
    const body = await res.json().catch(() => null) as { statusMessage?: string; message?: string } | null
    throw new Error(body?.statusMessage || body?.message || `${res.status} ${res.statusText}`)
  }
  return res.json() as Promise<T>
}

onMounted(async () => {
  try {
    const meRes = await api<{ user: Me | null }>('/api/auth/me')
    if (!meRes.user) { fatal.value = '請先登入 portal'; return }
    me.value = meRes.user

    const [prof, roomData] = await Promise.all([
      api<{ profile: { avatar_filename: string | null; last_x: number; last_y: number } }>('/api/gather/profile'),
      api<RoomData>('/api/gather/room'),
    ])
    room.value = roomData
    avatarFilename.value = prof.profile.avatar_filename
    spawn.value = {
      x: Math.min(Math.max(prof.profile.last_x, 0), roomData.width - 1),
      y: Math.min(Math.max(prof.profile.last_y, 0), roomData.height - 1),
    }

    // 先收掉 loading 讓 .stage（canvasHost）渲染出來，才能掛 Phaser
    loading.value = false
    if (!avatarFilename.value) {
      needAvatar.value = true
      return
    }
    await nextTick()
    await enterRoom()
  } catch (e) {
    fatal.value = e instanceof Error ? e.message : String(e)
    loading.value = false
  }
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onGlobalKeydown)
  leaveVoice()
  handle?.destroy()
  handle = null
  if (avatarPreview.value) URL.revokeObjectURL(avatarPreview.value)
})

function onGlobalKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && activeModal.value) closeInteractModal()
}

function interactTitle(item: RoomItem): string {
  const custom = (item.interact_label || '').trim()
  if (custom) return custom
  const fur = room.value?.furniture.find(f => f.id === item.furniture_id)
  return fur?.name || '互動頁面'
}

function resolveInteractUrl(item: RoomItem): string | null {
  const raw = (item.interact_url || '').trim()
  if (!raw) return null
  if (!((raw.startsWith('/') && !raw.startsWith('//')) || /^https?:\/\//i.test(raw))) return null
  // 站內派對桌遊館自動補上 embed=1 與玩家名稱，走到遊戲機直接帶入名字開玩
  if (raw.startsWith('/boardgame')) {
    const u = new URL(raw, window.location.origin)
    if (item.interact_mode !== 'tab' && !u.searchParams.has('embed')) u.searchParams.set('embed', '1')
    const displayName = (me.value?.display_name || me.value?.username || '').trim().slice(0, 12)
    if (displayName && !u.searchParams.has('name')) u.searchParams.set('name', displayName)
    return u.pathname + u.search + u.hash
  }
  return raw
}

function openInteraction(item: RoomItem) {
  const url = resolveInteractUrl(item)
  if (!url) return
  if (item.interact_mode === 'tab') {
    window.open(url, '_blank', 'noopener,noreferrer')
    return
  }
  activeModal.value = { label: interactTitle(item), url, rawUrl: item.interact_url || url }
  scene.value?.setTyping(true)
}

function closeInteractModal() {
  activeModal.value = null
  scene.value?.setTyping(false)
}

// ---------- 語音 ----------

async function joinVoice() {
  if (!handle || voiceState.value !== 'off') return
  voiceState.value = 'connecting'
  setVoiceMsg('')
  try {
    const { token, url } = await api<{ token: string; url: string }>('/api/gather/voice-token')
    const { GatherVoice } = await import('./game/voice')
    voice = new GatherVoice({
      onStateChange: (s) => {
        if (s === 'disconnected' && voiceState.value !== 'off') {
          stopVoiceLocal()
          setVoiceMsg('語音已斷線')
        }
      },
      onSpeakers: (ids) => scene.value?.setSpeaking(ids),
      onParticipants: (ids) => { voiceUserIds.value = ids },
      onError: (msg) => setVoiceMsg(msg),
      onAudioBlocked: (blocked) => { audioBlocked.value = blocked },
    })
    const res = await voice.connect(url, token)
    micOk.value = res.micOk
    voiceMuted.value = false
    voiceState.value = 'on'
    if (!res.micOk) {
      setVoiceMsg('未開啟麥克風 — 你聽得到別人，別人聽不到你（網址列可重新允許）', 9000)
    }
    // 依距離調音量：≤2 格全音量，9 格外靜音
    volumeTimer = setInterval(() => {
      if (!voice || !handle) return
      const pos = handle.getPositions()
      voice.updateVolumes(pos.me, new Map(pos.others.map(o => [o.userId, { x: o.x, y: o.y }])))
    }, 400)
  } catch (e) {
    stopVoiceLocal()
    setVoiceMsg(e instanceof Error ? e.message : String(e))
  }
}

/** 瀏覽器擋自動播放時，使用者點一下解鎖聲音 */
async function enableSound() {
  await voice?.startAudio()
}

function toggleMute() {
  if (!voice) return
  voiceMuted.value = !voiceMuted.value
  voice.setMuted(voiceMuted.value)
}

/** 清掉本地語音狀態（不含 room.disconnect，給斷線 callback 用） */
function stopVoiceLocal() {
  if (volumeTimer) { clearInterval(volumeTimer); volumeTimer = null }
  voiceState.value = 'off'
  voiceMuted.value = false
  micOk.value = true
  audioBlocked.value = false
  voiceUserIds.value = []
  scene.value?.setSpeaking([])
}

function leaveVoice() {
  const v = voice
  voice = null
  stopVoiceLocal()
  v?.disconnect()
}

async function enterRoom() {
  if (!me.value || !room.value) return
  if (!canvasHost.value) {
    fatal.value = '畫布容器尚未就緒（canvasHost null）— 請回報這個 bug'
    return
  }
  const { createGather } = await import('./game/engine')
  handle = await createGather({
    parent: canvasHost.value,
    me: me.value,
    avatar: avatarFilename.value,
    room: room.value,
    spawn: spawn.value,
    onChat: (entry) => {
      chatLog.value = [...chatLog.value.slice(-30), entry]
    },
    onPlayers: (list) => { players.value = list },
    onRoomUpdated: async () => {
      // 別的 admin 改了佈置；自己正在編輯時不要蓋掉手上的修改
      if (editMode.value && dirty.value) return
      await reloadRoom()
    },
    onConnectionChange: (ok) => { connected.value = ok },
  })
  scene.value = handle.scene
  handle.scene.events.on('editor', (s: { hasSelection: boolean; selectedItem?: RoomItem | null; dirty: boolean; placing: number | null }) => {
    hasSelection.value = s.hasSelection
    selectedItem.value = s.selectedItem ?? null
    if (s.selectedItem) {
      selInteract.value = {
        label: s.selectedItem.interact_label || '',
        url: s.selectedItem.interact_url || '',
        mode: s.selectedItem.interact_mode === 'tab' ? 'tab' : 'modal',
      }
    }
    dirty.value = s.dirty
    placing.value = s.placing
  })
  handle.scene.events.on('nearby-interact', (item: RoomItem | null) => { nearbyItem.value = item })
  handle.scene.events.on('trigger-interact', (item: RoomItem) => {
    if (!activeModal.value && !editMode.value) openInteraction(item)
  })
  handle.scene.events.on('editor-error', (msg: string) => { editorMsg.value = msg })
  handle.scene.events.on('chat-focus', () => chatInputEl.value?.focus())
  handle.scene.syncNearbyInteraction()
  window.addEventListener('keydown', onGlobalKeydown)
  inRoom.value = true
  if (VOICE_ENABLED) joinVoice()
}

/** keepItems：編輯中重抓家具庫時，保住畫布上未儲存的擺放 */
async function reloadRoom(keepItems = false) {
  const fresh = await api<RoomData>('/api/gather/room')
  room.value = fresh
  scene.value?.refreshRoom(fresh, keepItems)
}

// ---------- avatar ----------

function pickAvatar(e: Event) {
  const f = (e.target as HTMLInputElement).files?.[0] ?? null
  avatarFile.value = f
  avatarError.value = ''
  if (avatarPreview.value) URL.revokeObjectURL(avatarPreview.value)
  avatarPreview.value = f ? URL.createObjectURL(f) : ''
}

async function uploadAvatar() {
  if (!avatarFile.value) return
  uploadingAvatar.value = true
  avatarError.value = ''
  try {
    const fd = new FormData()
    fd.append('image', avatarFile.value)
    const res = await api<{ filename: string }>('/api/gather/avatar', { method: 'POST', body: fd })
    avatarFilename.value = res.filename
    if (changingAvatar.value) {
      // 已在房內：本地立即換 + 廣播
      closeAvatarModal()
      handle?.changeAvatar(res.filename)
    } else {
      needAvatar.value = false
      await enterRoom()
    }
  } catch (e) {
    avatarError.value = e instanceof Error ? e.message : String(e)
  } finally {
    uploadingAvatar.value = false
  }
}

function openChangeAvatar() {
  changingAvatar.value = true
  avatarError.value = ''
}

function closeAvatarModal() {
  changingAvatar.value = false
  avatarFile.value = null
  if (avatarPreview.value) { URL.revokeObjectURL(avatarPreview.value); avatarPreview.value = '' }
}

/** modal 預覽：選了新檔用新檔；更換模式沒選檔時先顯示目前的頭像 */
const avatarPreviewUrl = computed(() => {
  if (avatarPreview.value) return avatarPreview.value
  if (changingAvatar.value && avatarFilename.value) return `/api/gather/assets/${avatarFilename.value}`
  return ''
})

// ---------- chat ----------

function sendChat(e?: Event) {
  const text = chatInput.value.trim()
  if (!text || !handle) return
  handle.sendChat(text)
  chatInput.value = ''
  // 送出後把焦點還給遊戲，方向鍵才能繼續走路（blur 會觸發 setTyping(false)）
  ;(e?.target as HTMLElement | undefined)?.blur?.()
}

function chatFocus(t: boolean) {
  scene.value?.setTyping(t)
}

// ---------- 編輯模式 ----------

async function toggleEdit() {
  if (!scene.value) return
  if (editMode.value && dirty.value && !confirm('有未儲存的佈置變更，放棄嗎？')) return
  const turningOff = editMode.value
  editMode.value = !editMode.value
  scene.value.setEditMode(editMode.value)
  editorMsg.value = ''
  if (turningOff) await reloadRoom() // 還原成 DB 現狀
}

function startPlacing(f: Furniture) {
  if (!scene.value) return
  if (placing.value === f.id) {
    scene.value.setPlacing(null)
    return
  }
  const isArcade = f.name.includes('桌遊') || f.name.includes('遊戲機')
  scene.value.setPlacing(
    f.id,
    isArcade ? { interact_label: '派對桌遊館', interact_url: '/boardgame?embed=1', interact_mode: 'modal' } : null,
  )
}

function deleteSelected() {
  scene.value?.deleteSelectedItem()
}

function applySelectedInteraction() {
  const url = selInteract.value.url.trim()
  const label = selInteract.value.label.trim()
  scene.value?.updateSelectedInteraction({
    interact_label: url ? (label || null) : null,
    interact_url: url || null,
    interact_mode: selInteract.value.mode === 'tab' ? 'tab' : 'modal',
  })
}

function applyPreset(p: { label: string; url: string; mode: InteractMode }) {
  selInteract.value = { label: p.label, url: p.url, mode: p.mode }
  applySelectedInteraction()
}

function clearSelectedInteraction() {
  selInteract.value = { label: '', url: '', mode: 'modal' }
  applySelectedInteraction()
}

/** 繪製一台復古像素風「派對桌遊機台」PNG，讓 admin 免準備素材也能一鍵放進 Gather */
async function makeArcadeImageFile(): Promise<File> {
  const c = document.createElement('canvas')
  c.width = 64
  c.height = 128
  const ctx = c.getContext('2d')!
  // 機台本體外框
  ctx.fillStyle = '#1b2442'
  ctx.fillRect(6, 6, 52, 116)
  ctx.strokeStyle = '#ffcf5c'
  ctx.lineWidth = 3
  ctx.strokeRect(7.5, 7.5, 49, 113)
  // 頂部燈箱
  ctx.fillStyle = '#ffcf5c'
  ctx.fillRect(12, 12, 40, 14)
  ctx.fillStyle = '#1b1a12'
  ctx.font = 'bold 10px sans-serif'
  ctx.textAlign = 'center'
  ctx.fillText('GAME', 32, 23)
  // 螢幕區
  ctx.fillStyle = '#0c1226'
  ctx.fillRect(12, 32, 40, 34)
  ctx.fillStyle = '#36d399'
  ctx.fillRect(16, 38, 12, 12)
  ctx.fillStyle = '#ff8573'
  ctx.fillRect(34, 42, 12, 12)
  ctx.fillStyle = '#ffcf5c'
  ctx.fillRect(24, 54, 16, 6)
  // 控制檯（搖桿 + 按鈕）
  ctx.fillStyle = '#2c3960'
  ctx.fillRect(10, 72, 44, 16)
  ctx.fillStyle = '#ff5b5b'
  ctx.beginPath(); ctx.arc(22, 80, 5, 0, Math.PI * 2); ctx.fill()
  ctx.fillStyle = '#ffcf5c'
  ctx.beginPath(); ctx.arc(38, 78, 3.5, 0, Math.PI * 2); ctx.fill()
  ctx.fillStyle = '#36d399'
  ctx.beginPath(); ctx.arc(46, 82, 3.5, 0, Math.PI * 2); ctx.fill()
  // 投幣口
  ctx.fillStyle = '#0f1628'
  ctx.fillRect(24, 96, 16, 14)
  ctx.fillStyle = '#ffcf5c'
  ctx.fillRect(30, 100, 4, 6)

  const blob = await new Promise<Blob>((resolve, reject) =>
    c.toBlob(b => (b ? resolve(b) : reject(new Error('無法產生機台圖片'))), 'image/png'),
  )
  return new File([blob], 'arcade-boardgame.png', { type: 'image/png' })
}

async function placeBoardgameArcade() {
  if (!scene.value || creatingArcade.value) return
  creatingArcade.value = true
  editorMsg.value = ''
  try {
    let arcade = room.value?.furniture.find(f => f.name === '派對桌遊機台' || f.name.includes('遊戲機'))
    if (!arcade) {
      const file = await makeArcadeImageFile()
      const fd = new FormData()
      fd.append('name', '派對桌遊機台')
      fd.append('tile_w', '1')
      fd.append('tile_h', '2')
      fd.append('is_solid', '1')
      fd.append('image', file)
      const res = await api<{ furniture: Furniture }>('/api/gather/furniture', { method: 'POST', body: fd })
      arcade = res.furniture
      await reloadRoom(true)
    }
    scene.value.setPlacing(arcade.id, {
      interact_label: '派對桌遊館',
      interact_url: '/boardgame?embed=1',
      interact_mode: 'modal',
    })
    editorMsg.value = '已選取「派對桌遊機台」✓ 請點擊地圖空位放置，放完按「儲存佈置」'
  } catch (e) {
    editorMsg.value = `建立機台失敗：${e instanceof Error ? e.message : e}`
  } finally {
    creatingArcade.value = false
  }
}

async function saveLayout() {
  if (!scene.value) return
  savingLayout.value = true
  editorMsg.value = ''
  try {
    const items = scene.value.getItems().map(({ furniture_id, x, y, interact_label, interact_url, interact_mode }) => ({
      furniture_id,
      x,
      y,
      interact_label: interact_label || null,
      interact_url: interact_url || null,
      interact_mode: interact_mode === 'tab' ? 'tab' : 'modal',
    }))
    await api('/api/gather/room-items', {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ items }),
    })
    await reloadRoom()
    scene.value.clearDirty()
    handle?.notifyRoomUpdated()
    editorMsg.value = '已儲存 ✓'
  } catch (e) {
    editorMsg.value = `儲存失敗：${e instanceof Error ? e.message : e}`
  } finally {
    savingLayout.value = false
  }
}

function pickFurImage(e: Event) {
  newFur.value.file = (e.target as HTMLInputElement).files?.[0] ?? null
}

async function uploadFurniture() {
  const f = newFur.value
  if (!f.file || !f.name.trim()) { editorMsg.value = '家具需要名稱和圖片'; return }
  const w = Math.round(Number(f.tile_w)), h = Math.round(Number(f.tile_h))
  if (!(w >= 1 && w <= 8 && h >= 1 && h <= 8)) {
    editorMsg.value = '寬高單位是「格」（1 格 = 32 像素），請填 1–8。'
    return
  }
  f.tile_w = w; f.tile_h = h
  uploadingFur.value = true
  editorMsg.value = ''
  try {
    const fd = new FormData()
    fd.append('name', f.name.trim())
    fd.append('tile_w', String(f.tile_w))
    fd.append('tile_h', String(f.tile_h))
    fd.append('is_solid', f.is_solid ? '1' : '0')
    fd.append('image', f.file)
    await api('/api/gather/furniture', { method: 'POST', body: fd })
    newFur.value = { name: '', tile_w: 1, tile_h: 1, is_solid: true, file: null }
    // DOM 的檔案選擇也要清，否則畫面看似還掛著檔案、model 卻是空的，
    // 連續選同一檔案時 change 也不會再觸發
    if (furFileInput.value) furFileInput.value.value = ''
    await reloadRoom(true) // 保住畫布上尚未儲存的擺放
    editorMsg.value = '家具已新增 ✓'
  } catch (e) {
    editorMsg.value = `上傳失敗：${e instanceof Error ? e.message : e}`
  } finally {
    uploadingFur.value = false
  }
}

async function removeFurniture(f: Furniture) {
  if (!confirm(`刪除家具「${f.name}」？已擺放的會一併移除。`)) return
  try {
    await api(`/api/gather/furniture/${f.id}`, { method: 'DELETE' })
    await reloadRoom()
  } catch (e) {
    editorMsg.value = `刪除失敗：${e instanceof Error ? e.message : e}`
  }
}
</script>

<template>
  <div class="gather">
    <p v-if="loading" class="state">載入中…</p>
    <p v-else-if="fatal" class="state error">{{ fatal }}</p>

    <template v-else>
      <div class="stage-wrap">
        <div class="stage-box">
          <div ref="canvasHost" class="stage" :class="{ editing: editMode }" />

          <!-- HUD：左上 — 連線狀態與在線名單 -->
          <div class="hud hud-tl" :title="players.map(p => p.name).join('、')">
            <span class="dot" :class="{ on: connected }" />
            <span>{{ players.length }} 人在線</span>
            <span class="hud-names">{{ players.map(p => p.name).join('、') }}</span>
          </div>

          <!-- HUD：右上 — 編輯與頭像控制（語音依 VOICE_ENABLED 切換） -->
          <div v-if="inRoom" class="hud hud-tr">
            <template v-if="VOICE_ENABLED">
              <button v-if="voiceState === 'off'" class="btn" @click="joinVoice">🎤 加入語音</button>
              <span v-else-if="voiceState === 'connecting'" class="hud-chip">語音連線中…</span>
              <template v-else>
                <span class="voice-count" :title="`${voiceUserIds.length} 人在語音中`">🔊 {{ voiceUserIds.length }}</span>
                <span v-if="!micOk" class="hud-chip" title="瀏覽器未允許麥克風，你聽得到別人，別人聽不到你">僅收聽</span>
                <button v-else class="btn" :class="{ danger: voiceMuted }" @click="toggleMute">
                  {{ voiceMuted ? '取消靜音' : '靜音' }}
                </button>
                <button class="btn" @click="leaveVoice">離開語音</button>
              </template>
            </template>
            <button class="btn" title="更換你的人物照片" @click="openChangeAvatar">換頭像</button>
            <button v-if="isAdmin" class="btn" :class="{ active: editMode }" @click="toggleEdit">
              {{ editMode ? '結束編輯' : '編輯佈置' }}
            </button>
          </div>

          <!-- 上中 toast：離線 / 語音訊息 / 點擊開聲音 -->
          <div class="hud-toasts">
            <p v-if="inRoom && !connected" class="toast warn">
              ⚠️ 即時同步未連線 — 看不到其他人、訊息送不出去
            </p>
            <p v-if="voiceMsg" class="toast warn">🎤 {{ voiceMsg }}</p>
            <button v-if="audioBlocked" class="toast action" @click="enableSound">
              🔊 點一下開啟聲音
            </button>
          </div>

          <!-- 右下：地圖縮放 -->
          <div v-if="inRoom" class="hud hud-br">
            <button class="btn zoom" title="縮小（滾輪也可以）" @click="scene?.adjustZoom(-0.2)">−</button>
            <button class="btn zoom" title="放大（滾輪也可以）" @click="scene?.adjustZoom(0.2)">＋</button>
          </div>

          <div v-if="chatLog.length && !editMode" class="chat-log">
            <p v-for="c in chatLog.slice(-6)" :key="c.at + c.sid">
              <b>{{ c.name }}</b>：{{ c.text }}
            </p>
          </div>

          <!-- 靠近互動家具時的提示按鈕（阻止事件穿透到畫布，手機點擊不誤走動） -->
          <button
            v-if="nearbyItem && !editMode && !activeModal"
            type="button"
            class="interact-prompt"
            @pointerdown.stop
            @touchstart.stop
            @click.stop="openInteraction(nearbyItem)"
          >
            <span class="keycap">E</span>
            <span>點此開啟「{{ interactTitle(nearbyItem) }}」</span>
          </button>

          <!-- 底部聊天列（畫布內）；.stop 防止 Enter 冒泡回 Phaser 又把焦點抓回來 -->
          <div v-if="inRoom" class="chat-dock">
            <input
              ref="chatInputEl"
              v-model="chatInput"
              placeholder="說點什麼…（Enter 輸入 / E 互動 / Z 揮擊）"
              maxlength="200"
              @focus="chatFocus(true)"
              @blur="chatFocus(false)"
              @keydown.enter.stop="sendChat"
            >
            <button class="btn" @click="sendChat">送出</button>
          </div>

          <aside v-if="editMode" class="editor">
          <div class="arcade-quick">
            <h3>🎮 加入小遊戲機台</h3>
            <button
              type="button"
              class="btn primary"
              :disabled="creatingArcade"
              @click="placeBoardgameArcade"
            >
              {{ creatingArcade ? '建立機台中…' : '🕹️ 一鍵放置「派對桌遊機台」' }}
            </button>
            <p class="hint">按一下再點地圖空位就能放上遊戲機（自動綁定派對桌遊館），放完按「儲存佈置」即可。點選地圖上任何家具也能綁定自訂頁面。</p>
          </div>

          <h3>家具庫</h3>
          <div class="fur-grid">
            <div
              v-for="f in room?.furniture" :key="f.id"
              class="fur" :class="{ placing: placing === f.id }"
              @click="startPlacing(f)"
            >
              <img :src="`/api/gather/assets/${f.image_filename}`" :alt="f.name">
              <span class="fur-name">{{ f.name }}</span>
              <span class="fur-meta">{{ f.tile_w }}×{{ f.tile_h }}{{ f.is_solid ? '・阻擋' : '' }}</span>
              <button class="fur-del" title="刪除家具" @click.stop="removeFurniture(f)">×</button>
            </div>
            <p v-if="!room?.furniture.length" class="hint">還沒有家具，先在下面上傳一個。</p>
          </div>
          <p class="hint">點家具後在地圖點擊放置（右鍵取消）；拖曳已擺放的家具可移動。</p>

          <div class="editor-actions">
            <button class="btn danger" :disabled="!hasSelection" @click="deleteSelected">刪除選取</button>
            <button class="btn primary" :disabled="!dirty || savingLayout" @click="saveLayout">
              {{ savingLayout ? '儲存中…' : '儲存佈置' }}
            </button>
          </div>

          <div v-if="selectedItem" class="interact-box">
            <h3>選取家具互動設定（選填）</h3>
            <p class="hint">走到這個家具旁按 E（或點擊提示）可開啟指定遊戲或頁面。</p>
            <div class="preset-row">
              <button
                v-for="p in INTERACT_PRESETS"
                :key="p.url"
                type="button"
                class="preset-chip"
                @click="applyPreset(p)"
              >
                {{ p.chip }}
              </button>
              <button v-if="selInteract.url" type="button" class="preset-chip clear" @click="clearSelectedInteraction">
                清除
              </button>
            </div>
            <input
              v-model="selInteract.label"
              type="text"
              placeholder="顯示標題（如：狼人殺機台）"
              maxlength="80"
              @focus="chatFocus(true)"
              @blur="chatFocus(false)"
              @input="applySelectedInteraction"
            >
            <input
              v-model="selInteract.url"
              type="text"
              placeholder="網址（如 /boardgame?embed=1）"
              maxlength="500"
              @focus="chatFocus(true)"
              @blur="chatFocus(false)"
              @input="applySelectedInteraction"
            >
            <div class="row">
              <label><input v-model="selInteract.mode" type="radio" value="modal" @change="applySelectedInteraction"> 內嵌彈窗</label>
              <label><input v-model="selInteract.mode" type="radio" value="tab" @change="applySelectedInteraction"> 開新分頁</label>
            </div>
          </div>

          <h3>新增家具</h3>
          <div class="fur-form">
            <input
              v-model="newFur.name"
              placeholder="名稱（如：遊戲機、會議桌）"
              maxlength="50"
              @focus="chatFocus(true)"
              @blur="chatFocus(false)"
            >
            <div class="row">
              <label>寬 <input v-model.number="newFur.tile_w" type="number" min="1" max="8"> 格</label>
              <label>高 <input v-model.number="newFur.tile_h" type="number" min="1" max="8"> 格</label>
              <label class="solid"><input v-model="newFur.is_solid" type="checkbox"> 阻擋</label>
            </div>
            <p class="hint">尺寸單位是「格」（1 格 = 32 像素），1–8 格。例：桌子 2×1、沙發 2×2。</p>
            <input ref="furFileInput" type="file" accept="image/*" @change="pickFurImage">
            <button class="btn primary" :disabled="uploadingFur" @click="uploadFurniture">
              {{ uploadingFur ? '上傳中…' : '上傳家具' }}
            </button>
          </div>
          <p v-if="editorMsg" class="hint">{{ editorMsg }}</p>
          </aside>
        </div>
      </div>

      <div v-if="activeModal" class="modal-mask interact-mask" @click.self="closeInteractModal">
        <div class="interact-modal">
          <div class="interact-modal-bar">
            <strong>{{ activeModal.label }}</strong>
            <div class="interact-modal-actions">
              <a :href="activeModal.url" target="_blank" rel="noopener noreferrer" class="btn">新分頁開啟</a>
              <button type="button" class="btn danger" @click="closeInteractModal">關閉 (ESC)</button>
            </div>
          </div>
          <iframe :src="activeModal.url" class="interact-frame" :title="activeModal.label" />
        </div>
      </div>

      <div v-if="needAvatar || changingAvatar" class="modal-mask">
        <div class="modal">
          <h3>{{ changingAvatar ? '更換大頭照' : '上傳你的大頭照' }}</h3>
          <p class="hint">照片會裁成圓形，當作你在辦公室裡的頭。</p>
          <div class="avatar-preview" :style="avatarPreviewUrl ? { backgroundImage: `url(${avatarPreviewUrl})` } : {}">
            <span v-if="!avatarPreviewUrl">?</span>
          </div>
          <input type="file" accept="image/*" @change="pickAvatar">
          <p v-if="avatarError" class="state error">{{ avatarError }}</p>
          <button class="btn primary" :disabled="!avatarFile || uploadingAvatar" @click="uploadAvatar">
            {{ uploadingAvatar ? '上傳中…' : (changingAvatar ? '更換' : '進入辦公室') }}
          </button>
          <button v-if="changingAvatar" class="btn" :disabled="uploadingAvatar" @click="closeAvatarModal">取消</button>
        </div>
      </div>
    </template>
  </div>
</template>

<style scoped>
.gather { display: flex; flex-direction: column; gap: 10px; }
.state { color: var(--tx-3); padding: 40px 0; text-align: center; }
.state.error { color: var(--danger); }

/* HUD：浮在畫布上的控制列 */
.hud {
  position: absolute; z-index: 8; /* 高於編輯器浮窗，結束編輯等按鈕永遠點得到 */
  display: flex; align-items: center; gap: 8px;
  padding: 6px 10px;
  font-size: 12px; color: var(--tx-2);
  background: rgba(10, 12, 16, .72);
  border: 1px solid var(--line-2);
  border-radius: var(--r-sm);
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
  max-width: calc(100% - 20px);
}
.hud-tl { top: 10px; left: 10px; }
.hud-tr { top: 10px; right: 10px; flex-wrap: wrap; justify-content: flex-end; }
.hud-br { bottom: 10px; right: 10px; gap: 4px; }
.hud .btn { padding: 4px 10px; }
.hud .btn.zoom { padding: 2px 11px; font-size: 16px; line-height: 1.4; }
.hud-chip { color: var(--tx-3); flex: none; }
.hud-names {
  overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
  color: var(--tx-3); max-width: 24vw;
}
.dot {
  width: 8px; height: 8px; border-radius: 50%;
  background: var(--tx-4); flex: none;
}
.dot.on { background: var(--success); }

.hud-toasts {
  position: absolute; z-index: 6;
  top: 52px; left: 50%; transform: translateX(-50%);
  display: flex; flex-direction: column; align-items: center; gap: 6px;
  width: max-content; max-width: 90%;
  pointer-events: none;
}
.toast {
  margin: 0; padding: 7px 12px;
  font-size: 12px; border-radius: var(--r-sm);
  pointer-events: none; /* 警告類不收事件，免得擋到底下的 HUD/畫布 */
}
.toast.action { pointer-events: auto; }
.toast.warn {
  color: #ffb454;
  background: rgba(30, 22, 8, .85);
  border: 1px solid rgba(255, 180, 84, .3);
}
.toast.action {
  color: var(--success);
  background: rgba(8, 28, 20, .9);
  border: 1px solid var(--success);
  cursor: pointer;
}

.btn {
  border: 1px solid var(--line-3); border-radius: var(--r-sm);
  padding: 6px 14px; font-size: 12px; color: var(--tx-2);
  transition: all .15s;
}
.btn:hover:not(:disabled) { color: var(--tx-1); background: var(--hover-bg); }
.btn:disabled { opacity: .4; cursor: default; }
.btn.active { border-color: var(--success); color: var(--success); }
.btn.primary { border-color: var(--success); color: var(--success); }
.btn.danger { border-color: var(--danger); color: var(--danger); }

.voice-count { color: var(--success); font-size: 12px; flex: none; }

.stage-wrap { display: flex; }
.stage-box {
  position: relative;
  flex: 1; min-width: 0;
}
.stage {
  width: 100%;
  /* RESIZE 模式：canvas 跟容器大小走，攝影機負責瀏覽地圖 →
     直接吃滿視窗剩餘高度（扣 topbar + 外層 padding） */
  height: calc(100vh - 70px);
  height: calc(100dvh - 70px);
  border: 1px solid var(--line-2); border-radius: var(--r-md);
  overflow: hidden;
  background: #0d0f14;
}
.stage.editing { border-color: var(--success); }
.stage :deep(canvas) { display: block; width: 100% !important; height: 100% !important; }

.chat-log {
  position: absolute; left: 12px; bottom: 60px; z-index: 4;
  max-width: 46%;
  background: rgba(0, 0, 0, .55);
  border-radius: var(--r-sm);
  padding: 8px 10px;
  font-size: 11px; color: var(--tx-2);
  pointer-events: none;
}
.chat-log p { margin: 2px 0; }
.chat-log b { color: var(--tx-1); font-weight: 600; }

.chat-dock {
  position: absolute; z-index: 5;
  left: 50%; bottom: 10px; transform: translateX(-50%);
  width: min(520px, calc(100% - 20px));
  display: flex; gap: 8px;
}
.chat-dock input {
  flex: 1; min-width: 0;
  background: rgba(10, 12, 16, .72);
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
  border: 1px solid var(--line-2); border-radius: var(--r-sm);
  padding: 8px 12px; color: var(--tx-1); outline: none;
}
.chat-dock input:focus { border-color: var(--focus-ring); }
.chat-dock .btn {
  background: rgba(10, 12, 16, .72);
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
}

.editor {
  position: absolute; z-index: 7;
  top: 54px; right: 10px; bottom: 10px; /* 從 HUD 下緣開始，不蓋住右上控制列 */
  width: min(272px, calc(100% - 20px));
  border: 1px solid var(--line-2); border-radius: var(--r-md);
  background: rgba(13, 13, 13, .92);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  padding: 14px;
  display: flex; flex-direction: column; gap: 10px;
  overflow-y: auto;
}
.editor h3 {
  margin: 0; font-size: 11px; letter-spacing: .2em;
  color: var(--tx-3); font-weight: 600;
}
.fur-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
.fur {
  position: relative;
  border: 1px solid var(--line-2); border-radius: var(--r-sm);
  padding: 8px; cursor: pointer; text-align: center;
  display: flex; flex-direction: column; gap: 4px; align-items: center;
}
.fur:hover { background: var(--hover-bg); }
.fur.placing { border-color: var(--success); background: rgba(0, 209, 138, .07); }
.fur img { width: 48px; height: 48px; object-fit: contain; }
.fur-name { font-size: 11px; color: var(--tx-1); }
.fur-meta { font-size: 10px; color: var(--tx-3); }
.fur-del {
  position: absolute; top: 2px; right: 2px;
  width: 18px; height: 18px; line-height: 16px;
  border-radius: 50%; font-size: 12px;
  color: var(--tx-3);
}
.fur-del:hover { color: var(--danger); }

.editor-actions { display: flex; gap: 8px; }
.editor-actions .btn { flex: 1; }

.fur-form { display: flex; flex-direction: column; gap: 8px; }
.fur-form input[type="text"], .fur-form > input:first-child {
  background: var(--bg-input);
  border: 1px solid var(--line-2); border-radius: var(--r-sm);
  padding: 7px 10px; color: var(--tx-1); outline: none; width: 100%;
}
.fur-form .row { display: flex; gap: 8px; align-items: center; font-size: 12px; color: var(--tx-2); }
.fur-form .row label { display: flex; gap: 4px; align-items: center; }
.fur-form .row input[type="number"] {
  width: 44px;
  background: var(--bg-input);
  border: 1px solid var(--line-2); border-radius: var(--r-sm);
  padding: 4px 6px; color: var(--tx-1);
}
.fur-form input[type="file"] { font-size: 11px; color: var(--tx-3); }

.hint { font-size: 11px; color: var(--tx-3); margin: 0; }

.interact-prompt {
  position: absolute; z-index: 20;
  left: 50%; bottom: 60px; transform: translateX(-50%);
  display: inline-flex; align-items: center; gap: 8px;
  padding: 10px 16px;
  background: rgba(15, 22, 40, .95);
  border: 2px solid #ffcf5c;
  border-radius: 999px;
  color: #ffcf5c;
  font-size: 13px; font-weight: 700;
  cursor: pointer;
  white-space: nowrap;
  box-shadow: 0 6px 24px rgba(0, 0, 0, .55);
  transition: transform .15s, background .15s;
}
.interact-prompt:hover { transform: translateX(-50%) translateY(-2px); background: rgba(23, 32, 58, .96); }
.keycap {
  display: inline-flex; align-items: center; justify-content: center;
  min-width: 22px; height: 22px; padding: 0 5px;
  border-radius: 5px;
  background: #ffcf5c; color: #1b1a12;
  font-size: 11px; font-weight: 800;
}

.interact-box {
  border: 1px solid rgba(255, 207, 92, .35);
  background: rgba(255, 207, 92, .05);
  border-radius: var(--r-sm);
  padding: 10px;
  display: flex; flex-direction: column; gap: 7px;
}
.arcade-quick {
  border: 1px solid rgba(0, 209, 138, .4);
  background: rgba(0, 209, 138, .08);
  border-radius: var(--r-sm);
  padding: 10px;
  display: flex; flex-direction: column; gap: 7px;
}
.arcade-quick .btn { width: 100%; font-weight: 600; }
.interact-box input[type="text"] {
  background: var(--bg-input);
  border: 1px solid var(--line-2); border-radius: var(--r-sm);
  padding: 6px 9px; color: var(--tx-1); outline: none; width: 100%; font-size: 12px;
}
.interact-box .row { display: flex; gap: 12px; font-size: 12px; color: var(--tx-2); }
.interact-box .row label { display: flex; gap: 4px; align-items: center; cursor: pointer; }
.preset-row { display: flex; flex-wrap: wrap; gap: 5px; }
.preset-chip {
  font-size: 11px; padding: 3px 8px;
  border-radius: 999px;
  border: 1px solid var(--line-3);
  background: rgba(255, 255, 255, .04);
  color: var(--tx-2); cursor: pointer;
}
.preset-chip:hover { color: var(--tx-1); border-color: #ffcf5c; }
.preset-chip.clear { color: var(--danger); border-color: rgba(255, 91, 91, .4); }

.interact-mask { padding: 16px; }
.interact-modal {
  width: min(94vw, 1080px);
  height: min(88dvh, 820px);
  background: #0f1628;
  border: 1px solid var(--line-2);
  border-radius: var(--r-lg);
  display: flex; flex-direction: column;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, .65);
}
.interact-modal-bar {
  flex: 0 0 auto;
  display: flex; align-items: center; gap: 10px;
  padding: 10px 14px;
  background: #131b31;
  border-bottom: 1px solid var(--line-2);
  color: var(--tx-1); font-size: 14px;
}
.interact-modal-actions { margin-left: auto; display: flex; gap: 8px; align-items: center; }
.interact-modal-actions a.btn { text-decoration: none; }
.interact-frame { flex: 1 1 auto; width: 100%; border: 0; background: #0f1628; }

.modal-mask {
  position: fixed; inset: 0; z-index: 50;
  background: rgba(0, 0, 0, .7);
  display: flex; align-items: center; justify-content: center;
}
.modal {
  background: var(--bg-elev);
  border: 1px solid var(--line-2); border-radius: var(--r-lg);
  padding: 28px; width: min(92vw, 360px);
  display: flex; flex-direction: column; gap: 14px; align-items: center;
  text-align: center;
}
.modal h3 { margin: 0; font-size: 15px; }
.avatar-preview {
  width: 110px; height: 110px; border-radius: 50%;
  background: var(--bg-input) center / cover no-repeat;
  border: 2px solid var(--line-3);
  display: flex; align-items: center; justify-content: center;
  color: var(--tx-4); font-size: 36px;
}
.modal input[type="file"] { font-size: 12px; color: var(--tx-3); }
.modal .btn { width: 100%; padding: 10px; }

@media (max-width: 640px) {
  .hud-names { display: none; }
  .chat-log { max-width: 70%; bottom: 56px; }
  .interact-mask { padding: 0; }
  .interact-modal { width: 100vw; height: 100dvh; border-radius: 0; border: 0; }
}
</style>
