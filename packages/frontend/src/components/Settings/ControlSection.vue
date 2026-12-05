<script setup lang="ts">
import { storeToRefs } from "pinia";
import Button from "primevue/button";
import { computed } from "vue";

import { useTorStore } from "@/stores";
import type { TorStatus } from "@/types";

const { torStatus } = defineProps<{
  torStatus: TorStatus;
}>();

const torStore = useTorStore();
const { isLoading } = storeToRefs(torStore);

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

async function handleReload() {
  await torStore.reload();
}
</script>

<template>
  <div class="flex flex-col gap-3">
    <div class="text-heading font-bold">Process Control</div>

    <div class="flex items-center gap-2">
      <i v-if="isRunning" class="fas fa-check-circle text-fg-success" />
      <i v-else-if="isStarting" class="fas fa-clock text-fg-warn" />
      <i v-else class="fas fa-times-circle text-fg-danger" />
      <span class="text-fg-default">{{ statusText }}</span>
    </div>

    <div class="flex gap-2">
      <Button
        v-if="!isRunning"
        label="Start"
        icon="fas fa-play"
        :loading="isStarting || isLoading"
        :disabled="isLoading"
        @click="handleStart"
      />
      <Button
        v-else
        label="Stop"
        icon="fas fa-stop"
        severity="danger"
        :loading="isStopping || isLoading"
        :disabled="isLoading"
        @click="handleStop"
      />
      <Button
        label="Reload"
        icon="fas fa-sync"
        severity="contrast"
        :disabled="!isRunning || isLoading"
        @click="handleReload"
      />
    </div>
  </div>
</template>
