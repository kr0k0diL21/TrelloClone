<!-- TrellorBoardTask.vue -->
<script setup lang="ts">
import type { Task, ID } from '~/types'
import DragHandle from './DragHandle.vue'

const props = defineProps<{
  task: Task
}>()

const emit =defineEmits<{
  (e:"delete",payload: ID):void;
}>();

const focused = ref(false);

onKeyStroke("Backspace", (e)=>{
  if(focused.value) emit("delete", props.task.id)
});
</script>

<template>
  <div
    :title="task.createdAt.toLocaleDateString()"
    class="task bg-white p-4 rounded shadow-md select-none relative break-words"
    @focus="focused = true"
    @blur="focused = false"
    tabindex="0"
  >
    <!-- Task-Titel -->
    <div class="pr-8 break-words">
      {{ task.title }}
    </div>

    <!-- Drag-Handle unten rechts -->
    <div class="absolute top-2 right-3">
      <DragHandle/>
    </div>
  </div>
</template>


<style>
.sortable-drag .task {
  transform: rotate(2deg);
}

.sortable-ghost .task {
  position: relative;
}
.sortable-ghost .task::after{
  content:"";
  @apply absolute top-0 bottom-0 left-0 right-0 bg-slate-300 rounded;
}
.task:focus,
.task:focus-visible{
  @apply outline-gray-400 !important;
  outline: gray auto 1px;
}


</style>