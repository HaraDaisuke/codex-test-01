<script setup>
import { computed, reactive, ref } from 'vue'
import { VueFlow, Background, Controls, MiniMap, Panel } from '@vue-flow/core'
import '@vue-flow/core/dist/style.css'
import '@vue-flow/core/dist/theme-default.css'
import '@vue-flow/minimap/dist/style.css'
import '@vue-flow/controls/dist/style.css'
import '@vue-flow/background/dist/style.css'

const categoryPalette = {
  system: {
    label: 'システム',
    border: '#2563eb',
    background: 'rgba(37, 99, 235, 0.12)',
    text: '#1e3a8a',
  },
  function: {
    label: '機能',
    border: '#059669',
    background: 'rgba(5, 150, 105, 0.12)',
    text: '#064e3b',
  },
  data: {
    label: 'データ',
    border: '#7c3aed',
    background: 'rgba(124, 58, 237, 0.12)',
    text: '#4c1d95',
  },
  integration: {
    label: '連携',
    border: '#f97316',
    background: 'rgba(249, 115, 22, 0.12)',
    text: '#7c2d12',
  },
}

const buildNodeStyle = (category, isContainer = false) => {
  const palette = categoryPalette[category] ?? categoryPalette.system
  const baseStyle = {
    borderRadius: '18px',
    border: `2px solid ${palette.border}`,
    background: palette.background,
    color: palette.text,
    fontWeight: 600,
    boxShadow: '0 14px 30px rgba(15, 23, 42, 0.12)',
    transition: 'box-shadow 0.2s ease, transform 0.2s ease',
  }

  if (isContainer) {
    return {
      ...baseStyle,
      width: 380,
      minHeight: 240,
      padding: '24px 20px',
      display: 'flex',
      flexDirection: 'column',
      gap: '12px',
      background: 'rgba(255,255,255,0.9)',
      border: `2px solid ${palette.border}`,
    }
  }

  return {
    ...baseStyle,
    padding: '12px 18px',
  }
}

const initialNodes = [
  {
    id: 'system-core',
    label: '基幹システム',
    position: { x: 200, y: 120 },
    data: {
      label: '基幹システム',
      category: 'system',
      isContainer: true,
      description: '主要業務を担う中心システム',
    },
    style: buildNodeStyle('system', true),
    draggable: true,
  },
  {
    id: 'function-orders',
    label: '受注管理',
    position: { x: 32, y: 90 },
    parentNode: 'system-core',
    extent: 'parent',
    data: {
      label: '受注管理',
      category: 'function',
      description: '注文を登録し、進捗を追跡',
    },
    style: buildNodeStyle('function'),
  },
  {
    id: 'function-inventory',
    label: '在庫同期',
    position: { x: 32, y: 170 },
    parentNode: 'system-core',
    extent: 'parent',
    data: {
      label: '在庫同期',
      category: 'function',
      description: '倉庫システムとの在庫連携',
    },
    style: buildNodeStyle('function'),
  },
  {
    id: 'data-orders',
    label: '受注データ',
    position: { x: 420, y: 200 },
    data: {
      label: '受注データ',
      category: 'data',
      description: '受注管理機能で作成されるデータ群',
    },
    style: buildNodeStyle('data'),
  },
]

const initialEdges = [
  {
    id: 'edge-orders-data',
    source: 'function-orders',
    target: 'data-orders',
    label: '書き込み',
    type: 'smoothstep',
    animated: true,
    style: { strokeWidth: 2, stroke: '#2563eb' },
  },
  {
    id: 'edge-inventory-data',
    source: 'function-inventory',
    target: 'data-orders',
    label: '参照',
    type: 'smoothstep',
    style: { strokeWidth: 2, stroke: '#7c3aed' },
  },
]

const nodes = ref(initialNodes)
const edges = ref(initialEdges)

const nodeIdCounter = ref(initialNodes.length + 1)
const edgeIdCounter = ref(initialEdges.length + 1)

const defaultEdgeOptions = {
  type: 'smoothstep',
  animated: false,
  style: {
    strokeWidth: 2,
    stroke: '#94a3b8',
  },
}

const creationForm = reactive({
  label: '',
  category: 'system',
  parentId: '',
  isContainer: false,
})

const availableParentNodes = computed(() =>
  nodes.value.filter((node) => node.data?.isContainer)
)

const nextCanvasOffset = ref(0)

const resetForm = () => {
  creationForm.label = ''
  creationForm.category = 'system'
  creationForm.parentId = ''
  creationForm.isContainer = false
}

const addNode = () => {
  if (!creationForm.label.trim()) {
    return
  }

  const id = `node-${nodeIdCounter.value++}`
  const isContainer = creationForm.isContainer
  const category = creationForm.category

  const position = creationForm.parentId
    ? { x: 32 + Math.random() * 160, y: 80 + Math.random() * 120 }
    : { x: 120 + nextCanvasOffset.value, y: 120 + nextCanvasOffset.value }

  const newNode = {
    id,
    label: creationForm.label.trim(),
    data: {
      label: creationForm.label.trim(),
      category,
      isContainer,
    },
    position,
    style: buildNodeStyle(category, isContainer),
    draggable: true,
  }

  if (creationForm.parentId) {
    newNode.parentNode = creationForm.parentId
    newNode.extent = 'parent'
  }

  nodes.value = [...nodes.value, newNode]
  nextCanvasOffset.value = (nextCanvasOffset.value + 70) % 280
  resetForm()
}

const handleConnect = (connection) => {
  if (!connection.source || !connection.target) return
  const id = `edge-${edgeIdCounter.value++}`
  edges.value = [
    ...edges.value,
    {
      id,
      ...connection,
      type: 'smoothstep',
    },
  ]
}

const categoryLabel = (value) => categoryPalette[value]?.label ?? value
</script>

<template>
  <div class="layout">
    <aside class="sidebar">
      <header class="sidebar__header">
        <h1>システムマップ作成ツール</h1>
        <p>
          ノードとエッジを配置して、システム全体の構成要素や関係性を可視化します。ノード同士をドラッグして接続したり、親子関係を設定して入れ子構造を表現できます。
        </p>
      </header>

      <section class="panel">
        <h2>ノードを追加</h2>
        <form class="form" @submit.prevent="addNode">
          <label class="form__group">
            <span>名称</span>
            <input v-model="creationForm.label" type="text" placeholder="例：顧客管理" required />
          </label>

          <label class="form__group">
            <span>カテゴリ</span>
            <select v-model="creationForm.category">
              <option value="system">システム</option>
              <option value="function">機能</option>
              <option value="data">データ</option>
              <option value="integration">連携</option>
            </select>
          </label>

          <label class="form__group">
            <span>親ノード (任意)</span>
            <select v-model="creationForm.parentId">
              <option value="">親なし</option>
              <option v-for="node in availableParentNodes" :key="node.id" :value="node.id">
                {{ node.data.label }}
              </option>
            </select>
          </label>

          <label class="form__checkbox">
            <input v-model="creationForm.isContainer" type="checkbox" />
            <span>子ノードを内包するコンテナとして作成</span>
          </label>

          <button type="submit" class="primary">ノードを追加</button>
        </form>
      </section>

      <section class="panel panel--hint">
        <h2>使い方</h2>
        <ul>
          <li>ノードをドラッグして位置を調整できます。</li>
          <li>ノード間をドラッグしてエッジを作成できます。</li>
          <li>コンテナノードを作成すると、その中に他のノードを入れ子にできます。</li>
          <li>ミニマップとズーム操作で全体像を確認できます。</li>
        </ul>
      </section>
    </aside>

    <main class="canvas">
      <VueFlow
        v-model:nodes="nodes"
        v-model:edges="edges"
        :default-edge-options="defaultEdgeOptions"
        :fit-view-on-init="true"
        class="canvas__flow"
        @connect="handleConnect"
      >
        <Background pattern-color="#dbeafe" :gap="16" />
        <MiniMap pannable zoomable />
        <Controls position="bottom-left" />

        <Panel position="top-right" class="canvas__legend">
          <h3>カテゴリ</h3>
          <ul>
            <li v-for="(palette, key) in categoryPalette" :key="key">
              <span class="dot" :style="{ background: palette.border }"></span>
              {{ categoryLabel(key) }}
            </li>
          </ul>
        </Panel>
      </VueFlow>
    </main>
  </div>
</template>

<style scoped>
.layout {
  display: grid;
  grid-template-columns: 340px 1fr;
  min-height: 100vh;
  background: var(--surface-alt);
}

.sidebar {
  background: var(--surface);
  border-right: 1px solid var(--border);
  padding: 28px 24px 36px;
  display: flex;
  flex-direction: column;
  gap: 28px;
  overflow-y: auto;
}

.sidebar__header h1 {
  font-size: 1.5rem;
  margin: 0 0 0.5rem;
  color: #0f172a;
}

.sidebar__header p {
  margin: 0;
  color: var(--text-muted);
  font-size: 0.95rem;
}

.panel {
  background: linear-gradient(180deg, #ffffff, #f8fbff);
  border: 1px solid rgba(148, 163, 184, 0.35);
  border-radius: 18px;
  padding: 20px 18px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  box-shadow: 0 14px 24px rgba(15, 23, 42, 0.08);
}

.panel h2 {
  margin: 0;
  font-size: 1.1rem;
  color: #1f2937;
}

.panel--hint ul {
  margin: 0;
  padding-left: 1.1rem;
  color: var(--text-muted);
  font-size: 0.95rem;
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.form__group {
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 0.95rem;
  color: #334155;
}

.form__group input,
.form__group select {
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 10px 12px;
  background: #fff;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.form__group input:focus,
.form__group select:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 4px var(--accent-soft);
  outline: none;
}

.form__checkbox {
  display: flex;
  gap: 10px;
  align-items: center;
  font-size: 0.95rem;
  color: #1f2937;
}

.form__checkbox input {
  width: 18px;
  height: 18px;
  accent-color: var(--accent);
}

button.primary {
  border: none;
  border-radius: 999px;
  padding: 10px 18px;
  background: linear-gradient(90deg, #2563eb, #3b82f6);
  color: #fff;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

button.primary:hover {
  transform: translateY(-1px);
  box-shadow: 0 12px 20px rgba(37, 99, 235, 0.25);
}

button.primary:active {
  transform: translateY(0);
}

.canvas {
  position: relative;
  background: radial-gradient(circle at top, rgba(191, 219, 254, 0.45), transparent 55%),
    radial-gradient(circle at bottom, rgba(191, 219, 254, 0.35), transparent 60%),
    #e2e8f0;
}

.canvas__flow {
  width: 100%;
  height: 100vh;
}

.canvas__legend {
  background: rgba(15, 23, 42, 0.88);
  color: #e2e8f0;
  padding: 16px 20px;
  border-radius: 16px;
  box-shadow: 0 18px 30px rgba(15, 23, 42, 0.32);
  backdrop-filter: blur(12px);
}

.canvas__legend h3 {
  margin: 0 0 0.6rem;
  font-size: 1rem;
  font-weight: 600;
}

.canvas__legend ul {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  font-size: 0.92rem;
}

.canvas__legend .dot {
  width: 10px;
  height: 10px;
  border-radius: 999px;
  display: inline-block;
  margin-right: 8px;
}

@media (max-width: 1080px) {
  .layout {
    grid-template-columns: 320px 1fr;
  }
}

@media (max-width: 900px) {
  .layout {
    grid-template-columns: 1fr;
  }

  .sidebar {
    border-right: none;
    border-bottom: 1px solid var(--border);
  }

  .canvas__flow {
    height: calc(100vh - 520px);
  }
}
</style>
