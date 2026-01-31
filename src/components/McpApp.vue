<template>
  <div class="mcp-app">
    <NyaomaruWorld />
    <div class="mcp-overlay">
      <div
        class="mcp-status"
        :class="`mcp-status--${status}`"
      >
        MCP UI: {{ statusLabel }}
      </div>
      <div
        v-if="lastTool || lastMessage"
        class="mcp-panel"
      >
        <div class="mcp-panel-title">Latest tool</div>
        <div
          v-if="lastTool"
          class="mcp-panel-row"
        >
          <span class="mcp-panel-label">name</span>
          <span class="mcp-panel-value">{{ lastTool }}</span>
        </div>
        <pre
          v-if="lastMessage"
          class="mcp-panel-body"
        >{{ lastMessage }}</pre>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { App } from '@modelcontextprotocol/ext-apps'
import NyaomaruWorld from './NyaomaruWorld.vue'

const status = ref<'connecting' | 'connected' | 'error'>('connecting')
const lastTool = ref<string | null>(null)
const lastMessage = ref<string | null>(null)

const statusLabel = computed(() => {
  if (status.value === 'connected') return 'connected'
  if (status.value === 'error') return 'error'
  return 'connecting'
})

const app = new App(
  {
    name: 'Nyaomaru MCP App',
    version: '0.1.0',
  },
  {},
  { autoResize: true }
)

const formatPayload = (payload: unknown) => {
  if (payload == null) return null
  let text: string
  if (typeof payload === 'string') {
    text = payload
  } else {
    try {
      text = JSON.stringify(payload, null, 2)
    } catch {
      text = '[unserializable payload]'
    }
  }
  if (!text) return null
  const maxLength = 1200
  return text.length > maxLength ? `${text.slice(0, maxLength)}…` : text
}

app.ontoolinput = (tool) => {
  lastTool.value = app.getHostContext()?.toolInfo?.tool?.name ?? null
  lastMessage.value = formatPayload(tool.arguments)
}

app.ontoolresult = (result) => {
  const textContent = result.content?.find((item) => item.type === 'text')
  const formatted = formatPayload(textContent?.text)
  if (formatted) lastMessage.value = formatted
}

onMounted(async () => {
  try {
    await app.connect()
    status.value = 'connected'
  } catch (error) {
    status.value = 'error'
    console.error('[mcp-app] failed to connect', error)
  }
})

onBeforeUnmount(() => {
  app.close()
})
</script>

<style scoped>
.mcp-app {
  position: relative;
  width: 100%;
  height: 100%;
}

.mcp-overlay {
  position: absolute;
  top: 16px;
  right: 16px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  pointer-events: none;
}

.mcp-status {
  align-self: flex-end;
  padding: 6px 12px;
  border-radius: 999px;
  font-size: 12px;
  letter-spacing: 0.4px;
  text-transform: uppercase;
  background: rgba(18, 14, 10, 0.7);
  color: #f7e7c2;
  border: 1px solid rgba(247, 231, 194, 0.4);
}

.mcp-status--connected {
  background: rgba(12, 40, 20, 0.7);
  border-color: rgba(125, 220, 160, 0.6);
  color: #d8f5e4;
}

.mcp-status--error {
  background: rgba(58, 18, 18, 0.75);
  border-color: rgba(255, 145, 145, 0.6);
  color: #ffe4e4;
}

.mcp-panel {
  width: min(360px, 80vw);
  padding: 10px 12px;
  border-radius: 12px;
  background: rgba(15, 12, 8, 0.72);
  color: #f7e7c2;
  border: 1px solid rgba(247, 231, 194, 0.35);
  box-shadow: 0 8px 18px rgba(0, 0, 0, 0.3);
}

.mcp-panel-title {
  font-size: 12px;
  letter-spacing: 0.4px;
  text-transform: uppercase;
  margin-bottom: 6px;
}

.mcp-panel-row {
  display: flex;
  align-items: baseline;
  gap: 8px;
  margin-bottom: 6px;
}

.mcp-panel-label {
  font-size: 11px;
  text-transform: uppercase;
  opacity: 0.8;
}

.mcp-panel-value {
  font-size: 12px;
  font-weight: 600;
}

.mcp-panel-body {
  margin: 0;
  font-size: 11px;
  line-height: 1.4;
  white-space: pre-wrap;
}
</style>
