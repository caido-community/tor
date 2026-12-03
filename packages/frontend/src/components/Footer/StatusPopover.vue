<script setup lang="ts">
import { storeToRefs } from "pinia";
import Button from "primevue/button";
import { computed } from "vue";

import { useSettingsStore, useTorStore } from "@/stores";
import type { TorStatus } from "@/types";

const { torStatus } = defineProps<{
  torStatus: TorStatus;
}>();

const torStore = useTorStore();
const settingsStore = useSettingsStore();
const { isLoading } = storeToRefs(torStore);
const { settings } = storeToRefs(settingsStore);

const isInstalled = computed(() => settings.value.binaryPath !== undefined);

const isRunning = computed(() => torStatus.state === "running");
const isStarting = computed(() => torStatus.state === "starting");
const isStopping = computed(() => torStatus.state === "stopping");

const statusText = computed(() => {
  switch (torStatus.state) {
    case "running":
      return "Process is running";
    case "starting":
      return "Starting...";
    case "stopping":
      return "Stopping...";
    case "error":
      return `Error: ${torStatus.error}`;
    default:
      return "Process is not running";
  }
});

async function handleStart() {
  await torStore.start();
}

async function handleStop() {
  await torStore.stop();
}
</script>

<template>
  <div class="flex flex-col gap-3 min-w-50">
    <div class="text-caption font-medium text-fg-strong">Tor Proxy Status</div>

    <div class="flex flex-col gap-1 text-caption">
      <div class="flex items-center gap-2">
        <i v-if="isRunning" class="fas fa-check-circle text-fg-success" />
        <i v-else-if="isStarting" class="fas fa-clock text-fg-warn" />
        <i v-else class="fas fa-times-circle text-fg-danger" />
        <span class="text-fg-default">{{ statusText }}</span>
      </div>

      <div
        v-if="torStatus.version !== undefined"
        class="flex items-center gap-2"
      >
        <span class="text-fg-muted">Version:</span>
        <span class="text-fg-default">{{ torStatus.version }}</span>
      </div>

      <div
        v-if="torStatus.error !== undefined"
        class="text-caption text-fg-danger"
      >
        {{ torStatus.error }}
      </div>
    </div>

    <div class="flex flex-col gap-2">
      <Button
        v-if="!isRunning"
        label="Start"
        icon="fas fa-play"
        size="small"
        :loading="isStarting || isLoading"
        :disabled="isLoading"
        @click="handleStart"
      />
      <Button
        v-else
        label="Stop"
        icon="fas fa-stop"
        size="small"
        severity="danger"
        :loading="isStopping || isLoading"
        :disabled="isLoading"
        @click="handleStop"
      />
    </div>

    <div
      v-if="
        isInstalled &&
        torStatus.updateAvailable &&
        torStatus.latestVersion !== undefined
      "
      class="text-caption text-fg-info"
    >
      Update available: {{ torStatus.latestVersion }}
    </div>
  </div>
</template>
