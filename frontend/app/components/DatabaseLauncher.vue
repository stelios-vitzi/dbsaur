<script setup lang="ts">
import dbsaurIcon from '../assets/images/dbsaur.svg?no-inline'
import AppIcon from './AppIcon.vue'

import type { SavedConnection } from '../../shared/database'

defineProps<{
  savedConnections: SavedConnection[]
  busy: boolean
  error: string
}>()
const emit = defineEmits<{
  reconnect: [id: string]
  manage: [id: string]
  add: []
  sample: []
}>()
</script>

<template>
  <main class="launcher-main">
    <section class="launcher-content" aria-labelledby="launcher-title">
      <div class="launcher-heading">
        <span class="launcher-mark">
          <svg width="36" height="36" viewBox="0 0 512 512" aria-hidden="true">
            <use :href="`${dbsaurIcon}#mark`" />
          </svg>
        </span>
        <div>
          <h1 id="launcher-title">Your databases</h1>
          <p>Choose a saved connection or add a database.</p>
        </div>
      </div>
      <p v-if="error" class="connection-feedback failure" role="alert">{{ error }}</p>
      <div class="connection-grid" aria-label="Database connections">
        <article class="connection-tile sample-tile">
          <button
            class="connection-tile-open"
            type="button"
            :disabled="busy"
            @click="emit('sample')"
          >
            <span class="connection-tile-icon"><AppIcon name="table" :size="20" /></span>
            <strong>Sample workspace</strong>
            <span class="connection-tile-detail">Read-only sample data</span>
            <span class="sample-tile-badge">Default</span>
          </button>
        </article>
        <article
          v-for="connection in savedConnections"
          :key="connection.id"
          class="connection-tile"
        >
          <button
            class="connection-tile-open"
            type="button"
            :disabled="busy"
            @click="emit('reconnect', connection.id)"
          >
            <span class="connection-tile-icon"><AppIcon name="database" :size="20" /></span>
            <strong>{{ connection.name }}</strong>
            <span class="connection-tile-detail">Saved connection</span>
          </button>
          <button
            class="connection-tile-remove icon-button"
            type="button"
            :disabled="busy"
            :aria-label="`Settings for ${connection.name}`"
            title="Connection settings"
            @click="emit('manage', connection.id)"
          >
            <AppIcon name="settings" :size="16" />
          </button>
        </article>
        <article class="connection-tile add-tile">
          <button class="connection-tile-open" type="button" :disabled="busy" @click="emit('add')">
            <span class="connection-tile-icon"><AppIcon name="plus" :size="20" /></span>
            <strong>Add database</strong>
            <span class="connection-tile-detail">Set up a new connection</span>
          </button>
        </article>
      </div>
      <p v-if="busy" class="launcher-status" role="status">Connecting…</p>
    </section>
  </main>
</template>
