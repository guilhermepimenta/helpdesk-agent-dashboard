<template>
  <div id="agent-dashboard">
    <header>
      <h1>Painel do Atendente</h1>
      <div class="connection-status" :class="connectionStatus">
        {{
          connectionStatus === 'connected'
            ? soundEnabled
              ? 'Online'
              : 'Conectado'
            : connectionStatus === 'reconnecting'
              ? 'Reconectando...'
              : 'Desconectado'
        }}
      </div>
    </header>

    <main>
      <div class="requests-panel">
        <h2>Chamados Pendentes</h2>
        <ul v-if="pendingRequests.length > 0">
          <li
            v-for="request in pendingRequests"
            :key="request.sessionId"
            @click="acceptChat(request)"
          >
            <span>Sessão: ...{{ request.sessionId.slice(-6) }}</span>
            <button @click.stop="acceptChat(request)">Atender</button>
          </li>
        </ul>
        <p v-else>Nenhum chamado pendente no momento.</p>
      </div>

      <div class="chat-tabs-panel">
        <h2>Chats Ativos</h2>
        <ul v-if="activeChatIds.length > 0">
          <li
            v-for="sessionId in activeChatIds"
            :key="sessionId"
            @click="selectChat(sessionId)"
            :class="{ active: sessionId === currentChatSessionId }"
          >
            <span class="dot" v-if="activeChats[sessionId]?.hasNewMessage"></span>
            <span>...{{ sessionId.slice(-6) }}</span>
            <button class="close-tab" @click.stop="closeChat(sessionId)">×</button>
          </li>
        </ul>
        <p v-else>Nenhum chat ativo.</p>

        <h2 class="inactive-title">Chats Inativos</h2>
        <ul v-if="inactiveChatIds.length > 0">
          <li
            v-for="sessionId in inactiveChatIds"
            :key="sessionId"
            @click="selectChat(sessionId, true)"
          >
            <span>...{{ sessionId.slice(-6) }}</span>
            <div>
              <button class="review-btn" @click.stop="selectChat(sessionId, true)">Revisar</button>
              <button class="delete-btn" @click.stop="deleteChat(sessionId)">Deletar</button>
            </div>
          </li>
        </ul>
        <p v-else>Nenhum chat inativo.</p>
      </div>

      <div class="chat-panel">
        <div v-if="connectionStatus === 'connected' && !soundEnabled" class="go-online-panel">
          <button @click="enableSoundAndGoOnline">Ficar Online</button>
          <p>Clique para começar a receber chamados e ativar as notificações sonoras.</p>
        </div>

        <div v-else-if="currentChat" class="chat-window">
          <div class="chat-header">
            <h3>Conversando com ...{{ currentChatSessionId.slice(-6) }}</h3>
            <button
              v-if="activeChats[currentChatSessionId]"
              @click="closeChat(currentChatSessionId)"
            >
              Encerrar Atendimento
            </button>
          </div>
          <div class="messages-area" ref="messagesArea">
            <div
              v-for="(message, index) in currentChat.messages"
              :key="index"
              class="message-wrapper"
              :class="message.sender"
            >
              <div class="message-content">{{ message.text }}</div>
            </div>
          </div>
          <div class="input-area">
            <div class="canned-responses">
              <button @click="toggleCannedResponses" title="Respostas Prontas">📋</button>
              <ul v-if="showCannedResponses" class="canned-list">
                <li
                  v-for="response in cannedResponses"
                  :key="response.id"
                  @click="useCannedResponse(response.text)"
                >
                  <strong>{{ response.shortcut }}</strong
                  >: {{ response.text.substring(0, 40) }}...
                </li>
              </ul>
            </div>
            <input
              ref="inputField"
              type="text"
              v-model="newMessage"
              @keyup.enter="sendMessage"
              placeholder="Digite sua mensagem..."
              :disabled="!activeChats[currentChatSessionId]"
            />
            <button @click="sendMessage" :disabled="!activeChats[currentChatSessionId]">
              Enviar
            </button>
          </div>
        </div>

        <div v-else class="placeholder">
          <p>Selecione um chamado ou um chat ativo para começar.</p>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick, computed } from 'vue'
import { HubConnectionBuilder } from '@microsoft/signalr'
import axios from 'axios'

// --- Estado Reativo ---
const hubConnection = ref(null)
const connectionStatus = ref('disconnected')
const soundEnabled = ref(false)
const pendingRequests = ref([])
const newMessage = ref('')
const messagesArea = ref(null)
const activeChats = ref({})
const inactiveChats = ref({})
const currentChatSessionId = ref(null)
const cannedResponses = ref([])
const showCannedResponses = ref(false)
const inputField = ref(null)

const authToken = ref(null)

const notificationSound = new Audio('/notification.mp3')
const hubUrl = 'https://localhost:7119/chatHub?isAgent=true'
const cannedApiUrl = 'https://localhost:7119/api/cannedresponses'

// --- Propriedades Computadas ---
const activeChatIds = computed(() => Object.keys(activeChats.value))
const inactiveChatIds = computed(() => Object.keys(inactiveChats.value))
const currentChat = computed(() => {
  if (!currentChatSessionId.value) return null
  return (
    activeChats.value[currentChatSessionId.value] || inactiveChats.value[currentChatSessionId.value]
  )
})

// --- Métodos ---
function enableSoundAndGoOnline() {
  notificationSound.muted = true
  notificationSound.play().catch(() => {})
  notificationSound.muted = false
  soundEnabled.value = true
}

async function fetchCannedResponses() {
  console.log('Token usado para canned responses:', authToken.value)
  try {
    const response = await axios.get(cannedApiUrl)
    cannedResponses.value = response.data
  } catch (error) {
    console.error('Erro ao buscar respostas prontas:', error)
  }
}

function toggleCannedResponses() {
  showCannedResponses.value = !showCannedResponses.value
}

function useCannedResponse(text) {
  newMessage.value = text
  showCannedResponses.value = false
  inputField.value?.focus()
}

onMounted(async () => {
  fetchCannedResponses()

  hubConnection.value = new HubConnectionBuilder().withUrl(hubUrl).withAutomaticReconnect().build()
  hubConnection.value.serverTimeoutInMilliseconds = 60000

  hubConnection.value.onreconnecting((error) => {
    console.warn(`Conexão perdida...`, error)
    connectionStatus.value = 'reconnecting'
  })

  hubConnection.value.onreconnected((connectionId) => {
    console.log(`Conexão restabelecida: ${connectionId}`)
    connectionStatus.value = 'connected'
  })

  hubConnection.value.on('NewHelpRequest', (sessionId, history) => {
    if (!pendingRequests.value.some((req) => req.sessionId === sessionId)) {
      pendingRequests.value.push({ sessionId, history })
      if (soundEnabled.value) notificationSound.play().catch((e) => console.warn(e))
    }
  })

  hubConnection.value.on('ReceiveGroupMessage', (sessionId, message, connectionId) => {
    if (hubConnection.value.connectionId !== connectionId) {
      const chat = activeChats.value[sessionId]
      if (chat) {
        chat.messages.push({ sender: 'user', text: message })
        if (sessionId !== currentChatSessionId.value) {
          chat.hasNewMessage = true
        }
        scrollToBottom()
      }
    }
  })

  hubConnection.value.on('ChatClosedBySystem', (sessionId, message) => {
    const chat = activeChats.value[sessionId]
    if (chat) {
      chat.messages.push({ sender: 'system', text: `(Sistema: ${message})` })
      setTimeout(() => {
        closeChat(sessionId, false)
      }, 5000)
    }
  })

  try {
    await hubConnection.value.start()
    connectionStatus.value = 'connected'
  } catch (err) {
    console.error('Erro ao conectar com SignalR:', err)
    connectionStatus.value = 'error'
  }
})

async function acceptChat(request) {
  const { sessionId, history } = request
  if (!activeChats.value[sessionId]) {
    activeChats.value[sessionId] = { sessionId, messages: history, hasNewMessage: false }
  }

  pendingRequests.value = pendingRequests.value.filter((req) => req.sessionId !== sessionId)
  selectChat(sessionId)

  await hubConnection.value.invoke('AgentAccepts', sessionId)
}

function selectChat(sessionId, isInactive = false) {
  currentChatSessionId.value = sessionId
  if (isInactive && inactiveChats.value[sessionId]) {
    activeChats.value[sessionId] = inactiveChats.value[sessionId]
    delete inactiveChats.value[sessionId]
  }
  if (activeChats.value[sessionId]) {
    activeChats.value[sessionId].hasNewMessage = false
  }
  scrollToBottom()
}

async function sendMessage() {
  const agentMessage = newMessage.value.trim()
  if (
    !agentMessage ||
    !currentChatSessionId.value ||
    !activeChats.value[currentChatSessionId.value]
  )
    return

  const currentId = currentChatSessionId.value
  activeChats.value[currentId].messages.push({ sender: 'agent', text: agentMessage })
  await hubConnection.value.invoke('SendMessageToGroup', currentId, agentMessage)
  newMessage.value = ''
  scrollToBottom()
}

async function closeChat(sessionId, notifyServer = true) {
  const chatToClose = activeChats.value[sessionId]
  if (!chatToClose) return

  if (notifyServer) {
    await hubConnection.value.invoke('AgentClosesChat', sessionId)
  }

  inactiveChats.value[sessionId] = chatToClose
  delete activeChats.value[sessionId]

  if (currentChatSessionId.value === sessionId) {
    currentChatSessionId.value = null
  }
}

function deleteChat(sessionId) {
  if (
    window.confirm(
      `Tem certeza que deseja deletar permanentemente o chat ...${sessionId.slice(-6)}?`,
    )
  ) {
    delete inactiveChats.value[sessionId]
  }
}

async function scrollToBottom() {
  await nextTick()
  if (messagesArea.value) {
    messagesArea.value.scrollTop = messagesArea.value.scrollHeight
  }
}
</script>

<style scoped>
#agent-dashboard {
  width: 95vw;
  max-width: 1600px;
  margin: 2rem auto;
  font-family: sans-serif;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 20px;
  background: #2c3e50;
  color: white;
  border-radius: 8px 8px 0 0;
}
header h1 {
  font-size: 1.2em;
  margin: 0;
}
.connection-status {
  padding: 5px 10px;
  border-radius: 12px;
  font-size: 0.8em;
}
.connection-status.connected {
  background: #28a745;
}
.connection-status.disconnected,
.connection-status.error {
  background: #dc3545;
}
.connection-status.reconnecting {
  background: #ffc107;
  color: #333;
}
main {
  display: flex;
  height: 85vh;
}
.go-online-panel {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px;
  text-align: center;
}
.go-online-panel button {
  padding: 15px 30px;
  font-size: 1.2em;
  cursor: pointer;
  background-color: #28a745;
  color: white;
  border: none;
  border-radius: 5px;
  margin-bottom: 15px;
}
.go-online-panel p {
  color: #888;
}
.requests-panel {
  width: 25%;
  border-right: 1px solid #ddd;
  padding: 10px;
  overflow-y: auto;
}
.chat-tabs-panel {
  width: 25%;
  border-right: 1px solid #ddd;
  padding: 10px;
  overflow-y: auto;
  background-color: #f8f9fa;
}
.chat-tabs-panel h2,
.requests-panel h2 {
  font-size: 1em;
  text-align: center;
  color: #555;
  margin-bottom: 15px;
}
.inactive-title {
  margin-top: 30px;
}
.requests-panel ul,
.chat-tabs-panel ul {
  list-style: none;
  padding: 0;
  margin: 0;
}
.requests-panel li,
.chat-tabs-panel li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 15px;
  border-bottom: 1px solid #eee;
  cursor: pointer;
  transition: background-color 0.2s;
}
.requests-panel li:hover,
.chat-tabs-panel li:hover {
  background-color: #e9ecef;
}
.chat-tabs-panel li.active {
  background-color: #007bff;
  color: white;
  font-weight: bold;
}
.requests-panel button {
  background: #007bff;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 4px;
  cursor: pointer;
}
.requests-panel p,
.chat-tabs-panel p {
  text-align: center;
  color: #888;
  margin-top: 20px;
}
.review-btn,
.delete-btn {
  font-size: 0.8em;
}
.review-btn {
  background-color: #17a2b8;
}
.delete-btn {
  background-color: #6c757d;
}
.chat-tabs-panel li button {
  color: white;
  border: none;
  padding: 5px 8px;
  border-radius: 4px;
  cursor: pointer;
  margin-left: 5px;
}
.chat-panel {
  width: 50%;
  display: flex;
  flex-direction: column;
}
.placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  color: #aaa;
}
.chat-window {
  display: flex;
  flex-direction: column;
  height: 100%;
}
.chat-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  background: #f5f5f5;
  border-bottom: 1px solid #e0e0e0;
}
.chat-header h3 {
  margin: 0;
  font-size: 1em;
}
.chat-header button {
  background: #dc3545;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 4px;
  font-size: 0.9em;
  cursor: pointer;
}
.close-tab {
  background: none;
  border: none;
  font-size: 1.2em;
  cursor: pointer;
  color: #aaa;
  padding: 0 5px;
}
.active .close-tab {
  color: white;
}
.dot {
  height: 8px;
  width: 8px;
  background-color: #007bff;
  border-radius: 50%;
  display: inline-block;
  margin-right: 8px;
}
.messages-area {
  flex-grow: 1;
  padding: 20px;
  overflow-y: auto;
  background: #fff;
}
.message-wrapper {
  display: flex;
  margin-bottom: 15px;
}
.message-content {
  padding: 10px 15px;
  border-radius: 18px;
  max-width: 75%;
  line-height: 1.5;
}
.message-wrapper.system .message-content {
  background: #fffbe6;
  color: #8a6d3b;
  text-align: center;
  max-width: 100%;
  font-style: italic;
}
.message-wrapper.user {
  justify-content: flex-start;
}
.user .message-content {
  background: #e9e9eb;
  color: #333;
  border-top-left-radius: 4px;
}
.message-wrapper.agent {
  justify-content: flex-end;
}
.agent .message-content {
  background: #007bff;
  color: white;
  border-top-right-radius: 4px;
}
.input-area {
  position: relative;
  display: flex;
  padding: 15px;
  border-top: 1px solid #e0e0e0;
  align-items: center;
}
.input-area input {
  flex-grow: 1;
  padding: 10px;
  border-radius: 20px;
  border: 1px solid #ccc;
  margin-right: 10px;
  height: 20px;
}
.input-area button {
  padding: 10px 20px;
  border-radius: 20px;
  border: none;
  background: #007bff;
  color: white;
  cursor: pointer;
}
.input-area button:disabled,
.input-area input:disabled {
  background-color: #a0a0a0;
  cursor: not-allowed;
}
.canned-responses {
  position: relative;
}
.canned-responses > button {
  background: #f0f0f0;
  border: 1px solid #ccc;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  margin-right: 10px;
  cursor: pointer;
  font-size: 1.2em;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0;
}
.canned-list {
  position: absolute;
  bottom: 100%;
  left: 0;
  width: 350px;
  max-height: 200px;
  overflow-y: auto;
  background: white;
  border: 1px solid #ccc;
  border-radius: 8px;
  box-shadow: 0 -4px 12px rgba(0, 0, 0, 0.1);
  list-style: none;
  padding: 5px;
  margin: 0 0 10px 0;
  z-index: 10;
}
.canned-list li {
  padding: 10px;
  cursor: pointer;
  border-bottom: 1px solid #f0f0f0;
  font-size: 0.9em;
}
.canned-list li:last-child {
  border-bottom: none;
}
.canned-list li:hover {
  background-color: #f8f9fa;
}
.canned-list li strong {
  color: #007bff;
}
</style>

<!-- <template>
  <div id="app-container">
    <UserLogin v-if="!isAuthenticated" @loggedIn="onLoggedIn" />

    <div v-else id="agent-dashboard">
      <header>
        <h1>Painel do Atendente</h1>
        <div class="status-container">
          <div class="connection-status" :class="connectionStatus">
            {{
              connectionStatus === 'connected'
                ? soundEnabled
                  ? 'Online'
                  : 'Conectado'
                : connectionStatus === 'reconnecting'
                  ? 'Reconectando...'
                  : connectionStatus === 'disconnected'
                    ? 'Desconectado'
                    : 'Erro'
            }}
          </div>
          <button @click="logout" class="logout-btn">Sair</button>
        </div>
      </header>

      <main>
        <div v-if="!soundEnabled" class="go-online-panel">
          <button @click="goOnline">Ficar Online</button>
          <p>Clique para começar a receber chamados e ativar as notificações sonoras.</p>
        </div>

        <template v-if="soundEnabled">
          <div class="requests-panel">
            <h2>Chamados Pendentes</h2>
            <ul v-if="pendingRequests.length > 0">
              <li
                v-for="request in pendingRequests"
                :key="request.sessionId"
                @click="acceptChat(request)"
              >
                <span>Sessão: ...{{ request.sessionId.slice(-6) }}</span>
                <button @click.stop="acceptChat(request)">Atender</button>
              </li>
            </ul>
            <p v-else>Nenhum chamado pendente no momento.</p>
          </div>

          <div class="chat-tabs-panel">
            <h2>Chats Ativos</h2>
            <ul v-if="activeChatIds.length > 0">
              <li
                v-for="sessionId in activeChatIds"
                :key="sessionId"
                @click="selectChat(sessionId)"
                :class="{ active: sessionId === currentChatSessionId }"
              >
                <span class="dot" v-if="activeChats[sessionId]?.hasNewMessage"></span>
                <span>...{{ sessionId.slice(-6) }}</span>
                <button class="close-tab" @click.stop="closeChat(sessionId)">×</button>
              </li>
            </ul>
            <p v-else>Nenhum chat ativo.</p>

            <h2 class="inactive-title">Chats Inativos</h2>
            <ul v-if="inactiveChatIds.length > 0">
              <li
                v-for="sessionId in inactiveChatIds"
                :key="sessionId"
                @click="selectChat(sessionId, true)"
              >
                <span>...{{ sessionId.slice(-6) }}</span>
                <div>
                  <button class="review-btn" @click.stop="selectChat(sessionId, true)">
                    Revisar
                  </button>
                  <button class="delete-btn" @click.stop="deleteChat(sessionId)">Deletar</button>
                </div>
              </li>
            </ul>
            <p v-else>Nenhum chat inativo.</p>
          </div>

          <div class="chat-panel">
            <div v-if="currentChat" class="chat-window">
              <div class="chat-header">
                <h3>Conversando com ...{{ currentChatSessionId.slice(-6) }}</h3>
                <button
                  v-if="activeChats[currentChatSessionId]"
                  @click="closeChat(currentChatSessionId)"
                >
                  Encerrar Atendimento
                </button>
              </div>
              <div class="messages-area" ref="messagesArea">
                <div
                  v-for="(message, index) in currentChat.messages"
                  :key="index"
                  class="message-wrapper"
                  :class="message.sender"
                >
                  <div class="message-content">{{ message.text }}</div>
                </div>
              </div>
              <div class="input-area">
                <div class="canned-responses">
                  <button @click="toggleCannedResponses" title="Respostas Prontas">📋</button>
                  <ul v-if="showCannedResponses" class="canned-list">
                    <li
                      v-for="response in cannedResponses"
                      :key="response.id"
                      @click="useCannedResponse(response.text)"
                    >
                      <strong>{{ response.shortcut }}</strong
                      >: {{ response.text.substring(0, 40) }}...
                    </li>
                  </ul>
                </div>
                <input
                  ref="inputField"
                  type="text"
                  v-model="newMessage"
                  @keyup.enter="sendMessage"
                  placeholder="Digite sua mensagem..."
                  :disabled="!activeChats[currentChatSessionId]"
                />
                <button @click="sendMessage" :disabled="!activeChats[currentChatSessionId]">
                  Enviar
                </button>
              </div>
            </div>
            <div v-else class="placeholder">
              <p>Selecione um chamado ou um chat ativo para começar.</p>
            </div>
          </div>
        </template>
      </main>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick, computed } from 'vue'
import UserLogin from './components/UserLogin.vue'
import axios from 'axios'
import { HubConnectionBuilder } from '@microsoft/signalr'

// --- ESTADO DE AUTENTICAÇÃO ---
const isAuthenticated = ref(false)
const authToken = ref(null)

// --- ESTADO DO PAINEL ---
const hubConnection = ref(null)
const connectionStatus = ref('disconnected')
const soundEnabled = ref(false)
const pendingRequests = ref([])
const newMessage = ref('')
const messagesArea = ref(null)
const activeChats = ref({})
const inactiveChats = ref({})
const currentChatSessionId = ref(null)
const cannedResponses = ref([])
const showCannedResponses = ref(false)
const inputField = ref(null)

const notificationSound = new Audio('/notification.mp3')
const hubUrl = 'https://localhost:7119/chatHub'
const cannedApiUrl = 'https://localhost:7119/api/cannedresponses'

// --- LÓGICA DE LOGIN/LOGOUT ---
function onLoggedIn(token) {
  localStorage.setItem('authToken', token)
  authToken.value = token
  isAuthenticated.value = true
  axios.defaults.headers.common['Authorization'] = `Bearer ${token}`

  // Apenas busca as respostas prontas. NÃO conecta ao SignalR.
  fetchCannedResponses()
}

function logout() {
  localStorage.removeItem('authToken')
  authToken.value = null
  isAuthenticated.value = false
  axios.defaults.headers.common['Authorization'] = null
  if (hubConnection.value) {
    hubConnection.value.stop()
  }
  soundEnabled.value = false
  pendingRequests.value = []
  activeChats.value = {}
  inactiveChats.value = {}
  currentChatSessionId.value = null
  connectionStatus.value = 'disconnected'
}

onMounted(() => {
  const token = localStorage.getItem('authToken')
  if (token) {
    onLoggedIn(token)
  }
})

// --- LÓGICA DO PAINEL ---
const activeChatIds = computed(() => Object.keys(activeChats.value))
const inactiveChatIds = computed(() => Object.keys(inactiveChats.value))
const currentChat = computed(() => {
  if (!currentChatSessionId.value) return null
  return (
    activeChats.value[currentChatSessionId.value] || inactiveChats.value[currentChatSessionId.value]
  )
})

// FUNÇÃO "FICAR ONLINE": Habilita o som e INICIA O SIGNALR
function goOnline() {
  console.log("ATENDENTE: Clicou em 'Ficar Online'.")
  notificationSound.muted = true
  notificationSound.play().catch(() => {})
  notificationSound.muted = false
  soundEnabled.value = true

  // Só agora iniciamos a conexão com o Hub
  initializeSignalR()
}

async function fetchCannedResponses() {
  try {
    const response = await axios.get(cannedApiUrl)
    cannedResponses.value = response.data
  } catch (error) {
    console.error('Erro ao buscar respostas prontas:', error)
    if (error.response?.status === 401) {
      logout()
    }
  }
}

function toggleCannedResponses() {
  showCannedResponses.value = !showCannedResponses.value
}

function useCannedResponse(text) {
  newMessage.value = text
  showCannedResponses.value = false
  inputField.value?.focus()
}

// ESTA FUNÇÃO SÓ É CHAMADA QUANDO O BOTÃO "FICAR ONLINE" É CLICADO
async function initializeSignalR() {
  console.log('ATENDENTE: Inicializando conexão SignalR...')

  hubConnection.value = new HubConnectionBuilder()
    .withUrl(hubUrl, { accessTokenFactory: () => authToken.value })
    .withAutomaticReconnect()
    .build()

  hubConnection.value.serverTimeoutInMilliseconds = 60000

  hubConnection.value.onreconnecting(() => {
    console.warn(`ATENDENTE: Conexão perdida...`)
    connectionStatus.value = 'reconnecting'
  })

  hubConnection.value.onreconnected((connectionId) => {
    console.log(`ATENDENTE: Conexão restabelecida: ${connectionId}`)
    connectionStatus.value = 'connected'
  })

  // --- "OUVINTES" DO "QUADRO DE AVISOS" ---
  hubConnection.value.on('ReceivePendingRequests', (requests) => {
    console.log('ATENDENTE (ESPIÃO 1): Recebida lista inicial de chamados:', requests)
    pendingRequests.value = requests
  })

  hubConnection.value.on('NewHelpRequest', (request) => {
    console.log('ATENDENTE (ESPIÃO 2): Novo chamado recebido:', request)
    if (!pendingRequests.value.some((r) => r.sessionId === request.sessionId)) {
      pendingRequests.value.push(request)
      if (soundEnabled.value) notificationSound.play().catch((e) => console.warn(e))
    }
  })

  hubConnection.value.on('RequestAccepted', (sessionId) => {
    console.log('ATENDENTE (ESPIÃO 3): Chamado aceito por outro:', sessionId)
    pendingRequests.value = pendingRequests.value.filter((req) => req.sessionId !== sessionId)
  })

  hubConnection.value.on('ReceiveGroupMessage', (sessionId, message, connectionId) => {
    if (hubConnection.value.connectionId !== connectionId) {
      const chat = activeChats.value[sessionId]
      if (chat) {
        chat.messages.push({ sender: 'user', text: message })
        if (sessionId !== currentChatSessionId.value) {
          chat.hasNewMessage = true
        }
        scrollToBottom()
      }
    }
  })

  hubConnection.value.on('ChatClosedBySystem', (sessionId, message) => {
    const chat = activeChats.value[sessionId]
    if (chat) {
      chat.messages.push({ sender: 'system', text: `(Sistema: ${message})` })
      setTimeout(() => {
        closeChat(sessionId, false)
      }, 5000)
    }
  })

  try {
    console.log('ATENDENTE: Tentando conectar ao SignalR...')
    await hubConnection.value.start()
    connectionStatus.value = 'connected'
    console.log('ATENDENTE: Conectado ao SignalR com sucesso!')
  } catch (err) {
    console.error('ATENDENTE: Erro ao conectar com SignalR:', err)
    connectionStatus.value = 'error'
    if (err.statusCode === 401) {
      logout()
    }
  }
}

async function acceptChat(request) {
  console.log('ATENDENTE: Aceitando chamado:', request.sessionId)
  const { sessionId, history } = request
  if (!activeChats.value[sessionId]) {
    activeChats.value[sessionId] = {
      sessionId,
      messages: history.map((h) => ({ sender: h.sender, text: h.text })),
      hasNewMessage: false,
    }
  }

  pendingRequests.value = pendingRequests.value.filter((req) => req.sessionId !== sessionId)
  selectChat(sessionId)

  await hubConnection.value.invoke('AgentAccepts', sessionId)
}

function selectChat(sessionId, isInactive = false) {
  console.log('ATENDENTE: Selecionando chat:', sessionId)
  currentChatSessionId.value = sessionId
  if (isInactive && inactiveChats.value[sessionId]) {
    activeChats.value[sessionId] = inactiveChats.value[sessionId]
    delete inactiveChats.value[sessionId]
  }
  if (activeChats.value[sessionId]) {
    activeChats.value[sessionId].hasNewMessage = false
  }
  scrollToBottom()
}

async function sendMessage() {
  const agentMessage = newMessage.value.trim()
  if (
    !agentMessage ||
    !currentChatSessionId.value ||
    !activeChats.value[currentChatSessionId.value]
  )
    return

  const currentId = currentChatSessionId.value
  activeChats.value[currentId].messages.push({ sender: 'agent', text: agentMessage })
  await hubConnection.value.invoke('SendMessageToGroup', currentId, agentMessage)
  newMessage.value = ''
  scrollToBottom()
}

async function closeChat(sessionId, notifyServer = true) {
  const chatToClose = activeChats.value[sessionId]
  if (!chatToClose) return

  if (notifyServer) {
    await hubConnection.value.invoke('AgentClosesChat', sessionId)
  }

  inactiveChats.value[sessionId] = chatToClose
  delete activeChats.value[sessionId]

  if (currentChatSessionId.value === sessionId) {
    currentChatSessionId.value = null
  }
}

function deleteChat(sessionId) {
  if (
    window.confirm(
      `Tem certeza que deseja deletar permanentemente o chat ...${sessionId.slice(-6)}?`,
    )
  ) {
    delete inactiveChats.value[sessionId]
  }
}

async function scrollToBottom() {
  await nextTick()
  if (messagesArea.value) {
    messagesArea.value.scrollTop = messagesArea.value.scrollHeight
  }
}
</script>

<style scoped>
/* Seus estilos corretos */
#app-container {
  height: 100vh;
  width: 100vw;
  background-color: #f0f2f5;
}
#agent-dashboard {
  width: 95vw;
  max-width: 1600px;
  margin: 2rem auto;
  font-family: sans-serif;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 20px;
  background: #2c3e50;
  color: white;
  border-radius: 8px 8px 0 0;
}
header h1 {
  font-size: 1.2em;
  margin: 0;
}
.status-container {
  display: flex;
  align-items: center;
  gap: 15px;
}
.logout-btn {
  background: #6c757d;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 4px;
  cursor: pointer;
}
.connection-status {
  padding: 5px 10px;
  border-radius: 12px;
  font-size: 0.8em;
}
.connection-status.connected {
  background: #28a745;
}
.connection-status.disconnected,
.connection-status.error {
  background: #dc3545;
}
.connection-status.reconnecting {
  background: #ffc107;
  color: #333;
}
main {
  display: flex;
  height: 85vh;
}
.go-online-panel {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px;
  text-align: center;
}
.go-online-panel button {
  padding: 15px 30px;
  font-size: 1.2em;
  cursor: pointer;
  background-color: #28a745;
  color: white;
  border: none;
  border-radius: 5px;
  margin-bottom: 15px;
}
.go-online-panel p {
  color: #888;
}
.requests-panel {
  width: 25%;
  border-right: 1px solid #ddd;
  padding: 10px;
  overflow-y: auto;
}
.chat-tabs-panel {
  width: 25%;
  border-right: 1px solid #ddd;
  padding: 10px;
  overflow-y: auto;
  background-color: #f8f9fa;
}
.chat-tabs-panel h2,
.requests-panel h2 {
  font-size: 1em;
  text-align: center;
  color: #555;
  margin-bottom: 15px;
}
.inactive-title {
  margin-top: 30px;
}
.requests-panel ul,
.chat-tabs-panel ul {
  list-style: none;
  padding: 0;
  margin: 0;
}
.requests-panel li,
.chat-tabs-panel li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 15px;
  border-bottom: 1px solid #eee;
  cursor: pointer;
  transition: background-color 0.2s;
}
.requests-panel li:hover,
.chat-tabs-panel li:hover {
  background-color: #e9ecef;
}
.chat-tabs-panel li.active {
  background-color: #007bff;
  color: white;
  font-weight: bold;
}
.requests-panel button {
  background: #007bff;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 4px;
  cursor: pointer;
}
.requests-panel p,
.chat-tabs-panel p {
  text-align: center;
  color: #888;
  margin-top: 20px;
}
.review-btn,
.delete-btn {
  font-size: 0.8em;
}
.review-btn {
  background-color: #17a2b8;
}
.delete-btn {
  background-color: #6c757d;
}
.chat-tabs-panel li button {
  color: white;
  border: none;
  padding: 5px 8px;
  border-radius: 4px;
  cursor: pointer;
  margin-left: 5px;
}
.chat-panel {
  width: 50%;
  display: flex;
  flex-direction: column;
}
.placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  color: #aaa;
}
.chat-window {
  display: flex;
  flex-direction: column;
  height: 100%;
}
.chat-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  background: #f5f5f5;
  border-bottom: 1px solid #e0e0e0;
}
.chat-header h3 {
  margin: 0;
  font-size: 1em;
}
.chat-header button {
  background: #dc3545;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 4px;
  font-size: 0.9em;
  cursor: pointer;
}
.close-tab {
  background: none;
  border: none;
  font-size: 1.2em;
  cursor: pointer;
  color: #aaa;
  padding: 0 5px;
}
.active .close-tab {
  color: white;
}
.dot {
  height: 8px;
  width: 8px;
  background-color: #007bff;
  border-radius: 50%;
  display: inline-block;
  margin-right: 8px;
}
.messages-area {
  flex-grow: 1;
  padding: 20px;
  overflow-y: auto;
  background: #fff;
}
.message-wrapper {
  display: flex;
  margin-bottom: 15px;
}
.message-content {
  padding: 10px 15px;
  border-radius: 18px;
  max-width: 75%;
  line-height: 1.5;
}
.message-wrapper.system .message-content {
  background: #fffbe6;
  color: #8a6d3b;
  text-align: center;
  max-width: 100%;
  font-style: italic;
}
.message-wrapper.user {
  justify-content: flex-start;
}
.user .message-content {
  background: #e9e9eb;
  color: #333;
  border-top-left-radius: 4px;
}
.message-wrapper.agent {
  justify-content: flex-end;
}
.agent .message-content {
  background: #007bff;
  color: white;
  border-top-right-radius: 4px;
}
.input-area {
  position: relative;
  display: flex;
  padding: 15px;
  border-top: 1px solid #e0e0e0;
  align-items: center;
}
.input-area input {
  flex-grow: 1;
  padding: 10px;
  border-radius: 20px;
  border: 1px solid #ccc;
  margin-right: 10px;
  height: 20px;
}
.input-area button {
  padding: 10px 20px;
  border-radius: 20px;
  border: none;
  background: #007bff;
  color: white;
  cursor: pointer;
}
.input-area button:disabled,
.input-area input:disabled {
  background-color: #a0a0a0;
  cursor: not-allowed;
}
.canned-responses {
  position: relative;
}
.canned-responses > button {
  background: #f0f0f0;
  border: 1px solid #ccc;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  margin-right: 10px;
  cursor: pointer;
  font-size: 1.2em;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0;
}
.canned-list {
  position: absolute;
  bottom: 100%;
  left: 0;
  width: 350px;
  max-height: 200px;
  overflow-y: auto;
  background: white;
  border: 1px solid #ccc;
  border-radius: 8px;
  box-shadow: 0 -4px 12px rgba(0, 0, 0, 0.1);
  list-style: none;
  padding: 5px;
  margin: 0 0 10px 0;
  z-index: 10;
}
.canned-list li {
  padding: 10px;
  cursor: pointer;
  border-bottom: 1px solid #f0f0f0;
  font-size: 0.9em;
}
.canned-list li:last-child {
  border-bottom: none;
}
.canned-list li:hover {
  background-color: #f8f9fa;
}
.canned-list li strong {
  color: #007bff;
}
</style> -->
