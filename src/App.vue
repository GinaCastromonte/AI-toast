<script setup>
import { ref } from "vue";

const toastCopy = {
  success: {
    title: "Cabana claimed by a crab",
    message: "Good news: he accepts your reservation. Bad news: he wants snacks.",
  },
  error: {
    title: "Seagull intercepted it",
    message: "Your message was last seen flying toward the french fries.",
  },
  info: {
    title: "Tide is being dramatic",
    message: "It left, came back, and now refuses to explain itself.",
  },
};

const nextToastId = ref(1);
const toasts = ref([]);

function showToast(variant) {
  const id = nextToastId.value;

  toasts.value.unshift({
    id,
    variant,
    ...toastCopy[variant],
  });

  nextToastId.value += 1;

  window.setTimeout(() => {
    closeToast(id);
  }, 6000);
}

function closeToast(id) {
  toasts.value = toasts.value.filter((toast) => toast.id !== id);
}

function iconFor(variant) {
  return {
    success: "✓",
    error: "!",
    info: "i",
  }[variant];
}
</script>

<template>
  <main class="page-shell">
    <div class="ambient" aria-hidden="true">
      <div class="sun-disc"></div>
      <div class="horizon-line"></div>
      <div class="shore-glow"></div>
    </div>

    <section class="showcase" aria-labelledby="page-title">
      <div class="hero">
        <p class="eyebrow">Beach Toast Lab</p>
        <h1 id="page-title">Absurd little beach alerts</h1>
        <p class="hero-copy">
          A warm Vue toast component for highly unserious seaside emergencies:
          crab reservations, seagull crimes, and tides with main-character energy.
        </p>

        <div class="actions" aria-label="Toast demo controls">
          <button class="demo-button success" @click="showToast('success')">
            Ask the crab
          </button>
          <button class="demo-button error" @click="showToast('error')">
            Blame seagull
          </button>
          <button class="demo-button info" @click="showToast('info')">
            Check tide drama
          </button>
        </div>
      </div>
    </section>
  </main>

  <TransitionGroup
    class="toast-region"
    name="toast"
    tag="section"
    aria-live="polite"
    aria-label="Notifications"
  >
    <article
      v-for="toast in toasts"
      :key="toast.id"
      class="toast"
      :class="toast.variant"
      role="status"
    >
      <div class="toast-wave" aria-hidden="true"></div>
      <div class="toast-icon" aria-hidden="true">
        {{ iconFor(toast.variant) }}
      </div>
      <div class="toast-content">
        <span class="toast-kicker">Beach nonsense</span>
        <h2>{{ toast.title }}</h2>
        <p>{{ toast.message }}</p>
      </div>
      <button
        class="close-button"
        type="button"
        :aria-label="`Close ${toast.title} notification`"
        @click="closeToast(toast.id)"
      >
        ×
      </button>
    </article>
  </TransitionGroup>
</template>
