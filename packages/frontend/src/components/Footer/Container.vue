<script setup lang="ts">
import { storeToRefs } from "pinia";
import Popover from "primevue/popover";
import { computed, ref } from "vue";

import StatusPopover from "./StatusPopover.vue";

import { useSettingsStore, useTorStore } from "@/stores";

const torStore = useTorStore();
const settingsStore = useSettingsStore();
const { status } = storeToRefs(torStore);
const { settings } = storeToRefs(settingsStore);

const isInstalled = computed(() => settings.value.binaryPath !== undefined);

const popoverRef = ref();

const statusIcon = computed(() => {
  switch (status.value.state) {
    case "running":
      return "bg-fill-success";
    case "starting":
    case "stopping":
      return "bg-fill-warn";
    case "error":
      return "bg-fill-danger";
    default:
      return "bg-fill-neutral";
  }
});

const statusTitle = computed(() => {
  switch (status.value.state) {
    case "running":
      return "Tor: Running";
    case "starting":
      return "Tor: Starting...";
    case "stopping":
      return "Tor: Stopping...";
    case "error":
      return "Tor: Error";
    default:
      return "Tor: Stopped";
  }
});

function togglePopover(event: MouseEvent) {
  popoverRef.value?.toggle(event);
}
</script>

<template>
  <div class="flex items-center gap-1">
    <button
      class="flex items-center gap-1 px-2 py-1 rounded hover:bg-surface-hover transition-colors"
      :title="statusTitle"
      @click="togglePopover"
    >
      <span
        class="inline-block size-2 shrink-0 rounded-full"
        :class="statusIcon"
      />
      <span class="text-caption text-fg-default">Tor</span>
      <i
        v-if="isInstalled && status.updateAvailable"
        class="fas fa-circle-up text-fg-info text-caption ml-1"
        title="Update available"
      />
    </button>

    <Popover ref="popoverRef">
      <StatusPopover :tor-status="status" />
    </Popover>
  </div>
</template>
