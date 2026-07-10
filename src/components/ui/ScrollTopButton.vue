<script setup lang="ts">
import { CircleArrowRight, Leaf, ShieldCheck } from '@lucide/vue'
</script>

<script lang="ts">
export default {
  data() {
    return {
      items: [
        {
          number: '02',
          notes: [
            { text: '硫酸系成分・パラベン不使用', icon: ShieldCheck },
            { text: '植物由来成分へのこだわり', icon: Leaf },
          ],
        },
      ],
    }
  },
}
</script>

<template>
  <ul v-if="item.notes" class="space-y-4">
    <li
      v-for="note in item.notes"
      :key="note.text"
      class="flex items-center gap-3 text-base italic text-(--color-text-muted)"
    >
      <span
        class="grid size-8 shrink-0 place-items-center rounded-full bg-(--color-bg-soft) text-(--color-accent-dark) shadow-[0_8px_18px_rgba(140,115,85,0.12)]"
      >
        <component :is="note.icon" :size="18" :stroke-width="1.8" aria-hidden="true" />
      </span>
      <span>{{ note.text }}</span>
    </li>
  </ul>
</template>
