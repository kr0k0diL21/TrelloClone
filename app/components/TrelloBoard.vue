<script setup lang="ts">
import type { Column, Task } from '~/types'
import { nanoid } from "nanoid"
import TrellorBoardTask from './TrellorBoardTask.vue'
import draggable from "vuedraggable"
import DragHandle from './DragHandle.vue'

const columns = ref<Column[]>([
  {
    id: nanoid(),
    title: "Backlog",
    tasks: [
      { id: nanoid(), title: "Create marketing landing page", createdAt: new Date() },
      { id: nanoid(), title: "Develop cool new features", createdAt: new Date() },
      { id: nanoid(), title: "Fix page nav bug", createdAt: new Date() },
    ],
  },
  { id: nanoid(), title: "Selected for Dev", tasks: [] },
  { id: nanoid(), title: "In Progress", tasks: [] },
  { id: nanoid(), title: "QA", tasks: [] },
  { id: nanoid(), title: "Complete", tasks: [] },
])
const alt = useKeyModifier("Alt")

function createColumn(){
  const column:Column ={
    id: nanoid(),
    title: "",
    tasks:[],
  }
  columns.value.push(column);
  nextTick(() =>{
  (document.querySelector(".column:last-of-type .type-input")as HTMLInputElement).focus()
  })
}
</script>

<template>
  <div class="flex items-start overflow-x-auto gap-4">
    <draggable
      v-model="columns"
      group="columns"
      item-key="id"
      :animation="150"
      handle=".drag-handle"
      :force-fallback="true"
      class="flex gap-4 pb-8 flex-shrink-0 items-start"
    >
      <template #item="{ element: column }">
        <div class="bg-gray-200 p-5 rounded min-w-[250px] max-w-[250px]">
          <header class="font-bold mb-4 text-gray-800 flex items-center">
            <input 
              class="type-input break-words flex-1 bg-transparent focus:bg-white rounded px-1 w-4/5"
              @keyup.enter="($event.target as HTMLInputElement).blur()"
              type="text"
              v-modle="column.title"
            />
            <DragHandle />
          </header>

          <draggable
            v-model="column.tasks"
            :group="{name:'tasks', pull: alt? 'clone': true}"
            item-key="id"
            :animation="150"
            handle=".drag-handle"
            :force-fallback="true"
          >
            <template #item="{ element: task }">
              <div class="mb-2 last:mb-0">
                <TrellorBoardTask class="px-3" :task="task" @delete="column.tasks =column.tasks.filter((t:Task)=>t.id!==$event)"/>
              </div>
              
            </template>
          </draggable>

          <footer class="mt-4">
            <NewTask @add="column.tasks.push($event)"/>
          </footer>
        </div>
      </template>
    </draggable>
    <button 
      @click="createColumn"
      class="bg-gray-200 whitespace-nowrap p-2 rounded opacity-50"
    >
        + Add Another Column
    </button>
  </div>
</template>