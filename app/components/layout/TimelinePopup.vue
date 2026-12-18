<script setup lang="ts">
import { ref, watch, nextTick, onBeforeUnmount, useId } from "vue";
import { X } from "lucide-vue-next";
import type Project from '~/types/projects';

const props = defineProps<{
  project: Project | null;
}>();

const emit = defineEmits<{
  (e: 'close'): void;
}>();

const titleId = useId();
const dialogRef = ref<HTMLElement | null>(null);
let previouslyFocused: HTMLElement | null = null;

const FOCUSABLE = 'a[href], button:not([disabled]), input:not([disabled]), select:not([disabled]), textarea:not([disabled]), [tabindex]:not([tabindex="-1"])';

const close = () => emit('close');

// Escape zamyka okno, Tab/Shift+Tab nie wychodzi poza okno (focus trap)
const onKeydown = (e: KeyboardEvent) => {
  if (e.key === 'Escape') {
    e.preventDefault();
    close();
    return;
  }
  if (e.key !== 'Tab' || !dialogRef.value) return;

  const focusable = Array.from(dialogRef.value.querySelectorAll<HTMLElement>(FOCUSABLE));
  if (focusable.length === 0) {
    e.preventDefault();
    return;
  }
  const first = focusable[0]!;
  const last = focusable[focusable.length - 1]!;
  const active = document.activeElement;

  if (e.shiftKey && (active === first || active === dialogRef.value)) {
    e.preventDefault();
    last.focus();
  } else if (!e.shiftKey && active === last) {
    e.preventDefault();
    first.focus();
  }
};

const restoreFocus = () => {
  document.body.style.overflow = '';
  previouslyFocused?.focus();
  previouslyFocused = null;
};

watch(
  () => props.project,
  async (project, prev) => {
    if (import.meta.server) return;
    if (project && !prev) {
      previouslyFocused = document.activeElement as HTMLElement | null;
      document.body.style.overflow = 'hidden';
      await nextTick();
      // Fokus na samym oknie: czytnik ogłasza tytuł, strzałki przewijają długi opis
      dialogRef.value?.focus();
    } else if (!project && prev) {
      restoreFocus();
    }
  },
);

onBeforeUnmount(() => {
  if (props.project) restoreFocus();
});
</script>

<template>
  <Teleport to="body">
    <Transition name="fade">
      <div
        v-if="project"
        class="fixed inset-0 z-[60] flex items-center justify-center bg-black/60 backdrop-blur-sm p-4 md:p-8"
        @click.self="close"
        @keydown="onKeydown"
      >
        <div
          ref="dialogRef"
          role="dialog"
          aria-modal="true"
          :aria-labelledby="titleId"
          tabindex="-1"
          class="bg-base rounded-xl w-full max-w-2xl max-h-[90vh] overflow-y-auto shadow-2xl relative border border-border-subtle focus:outline-none"
        >
          <button
            type="button"
            aria-label="Zamknij szczegóły projektu"
            @click="close"
            class="absolute top-4 right-4 p-2 bg-surface-mid rounded-full text-text-main shadow-md hover:bg-border-subtle transition-colors z-10 cursor-pointer focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2"
          >
            <X :size="20" aria-hidden="true" />
          </button>

          <div class="h-64 sm:h-72 w-full bg-white">
            <NuxtImg
              loading="lazy"
              :src="project.image"
              :alt="`Projekt Code for Poznań: ${project.name}`"
              class="w-full h-full object-cover"
            />
          </div>

          <div class="p-6 sm:p-8">
            <h2 :id="titleId" class="font-display text-3xl font-bold text-text-main mb-4">{{ project.name }}</h2>
            <p class="font-body text-text-muted text-sm leading-relaxed whitespace-pre-wrap">{{ project.longDesc }}</p>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<style>
.fade-enter-active, .fade-leave-active { transition: opacity 0.3s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
@media (prefers-reduced-motion: reduce) {
  .fade-enter-active, .fade-leave-active { transition: none; }
}
</style>
