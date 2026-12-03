<script setup lang="ts">
import { storeToRefs } from "pinia";
import Button from "primevue/button";
import { computed } from "vue";

import { useTorStore } from "@/stores";

const torStore = useTorStore();
const { status, testResult, isTestingConnection } = storeToRefs(torStore);

const isRunning = computed(() => status.value.state === "running");

async function handleTest() {
  await torStore.testConnection();
}
</script>

<template>
  <div class="flex flex-col gap-3 pb-4">
    <div class="text-heading font-bold">Connection Test</div>

    <div class="text-caption text-fg-muted">
      Test your connection to check.torproject.org to verify Tor is working.
    </div>

    <div
      v-if="testResult !== undefined"
      class="flex flex-col gap-1 text-caption"
    >
      <div class="flex items-center gap-2">
        <i
          :class="[
            'fas',
            testResult.isTor
              ? 'fa-check-circle text-fg-success'
              : 'fa-times-circle text-fg-danger',
          ]"
        />
        <span class="text-fg-default">
          {{
            testResult.isTor
              ? "Connected through Tor"
              : "Not connected through Tor"
          }}
        </span>
      </div>
      <div class="text-caption text-fg-muted">
        IP Address: {{ testResult.ip }}
      </div>
    </div>

    <Button
      label="Test Connection"
      icon="fas fa-bolt"
      :loading="isTestingConnection"
      :disabled="!isRunning"
      @click="handleTest"
    />
  </div>
</template>
