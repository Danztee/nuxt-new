<script setup lang="ts">
const email = ref("");
const password = ref("");
const rememberMe = ref(true);
const status = ref<"idle" | "error" | "success">("idle");

const handleSubmit = () => {
  if (!email.value || !password.value) {
    status.value = "error";
    return;
  }
  status.value = "success";
};
</script>

<template>
  <main
    class="relative min-h-screen overflow-hidden bg-slate-950 text-slate-100 [font-family:'Space_Grotesk',sans-serif]"
  >
    <div class="pointer-events-none absolute inset-0">
      <div
        class="absolute -left-24 top-16 h-72 w-72 rounded-full bg-cyan-400/20 blur-3xl blob-float"
      />
      <div
        class="absolute -right-24 bottom-16 h-80 w-80 rounded-full bg-lime-400/20 blur-3xl blob-float-delay"
      />
      <div
        class="absolute left-1/2 top-1/2 h-64 w-64 -translate-x-1/2 -translate-y-1/2 rounded-full bg-fuchsia-400/10 blur-3xl blob-float-fast"
      />
    </div>

    <section
      class="relative mx-auto flex min-h-screen w-full max-w-6xl items-center justify-center p-6"
    >
      <div
        class="grid w-full max-w-4xl overflow-hidden rounded-3xl border border-white/10 bg-white/5 shadow-2xl backdrop-blur-xl md:grid-cols-2"
      >
        <aside
          class="hidden flex-col justify-between bg-white/[0.03] p-10 md:flex"
        >
          <div class="fade-up">
            <p
              class="inline-flex rounded-full border border-cyan-200/30 bg-cyan-300/10 px-3 py-1 text-xs tracking-[0.2em] text-cyan-100"
            >
              DUMMY ACCESS
            </p>
            <h1 class="mt-6 text-4xl font-semibold leading-tight text-white">
              Welcome
              <span class="text-cyan-200">back</span>
            </h1>
            <p class="mt-4 max-w-sm text-sm text-slate-300">
              This is a clean demo login screen built with Nuxt + Tailwind. Hook
              it to your real auth API later.
            </p>
          </div>
          <p class="fade-up-delay text-xs text-slate-400">
            Try any email + password to simulate a login.
          </p>
        </aside>

        <div class="p-8 sm:p-10">
          <div class="fade-up">
            <p class="text-sm uppercase tracking-[0.25em] text-slate-300">
              Sign In
            </p>
            <h2 class="mt-2 text-3xl font-semibold text-white">
              Your workspace
            </h2>
          </div>

          <form
            class="mt-8 space-y-5 fade-up-delay"
            @submit.prevent="handleSubmit"
          >
            <label class="block">
              <span class="mb-2 block text-sm text-slate-300">Email</span>
              <input
                v-model="email"
                type="email"
                placeholder="you@example.com"
                class="w-full rounded-xl border border-white/10 bg-slate-900/70 px-4 py-3 text-sm text-slate-100 outline-none ring-cyan-300 transition placeholder:text-slate-500 focus:border-cyan-300/60 focus:ring-2"
              />
            </label>

            <label class="block">
              <span class="mb-2 block text-sm text-slate-300">Password</span>
              <input
                v-model="password"
                type="password"
                placeholder="••••••••"
                class="w-full rounded-xl border border-white/10 bg-slate-900/70 px-4 py-3 text-sm text-slate-100 outline-none ring-cyan-300 transition placeholder:text-slate-500 focus:border-cyan-300/60 focus:ring-2"
              />
            </label>

            <div class="flex items-center justify-between text-sm">
              <label
                class="inline-flex cursor-pointer items-center gap-2 text-slate-300"
              >
                <input
                  v-model="rememberMe"
                  type="checkbox"
                  class="h-4 w-4 rounded border-white/20 bg-slate-800 text-cyan-300 focus:ring-cyan-300"
                />
                Remember me
              </label>
              <a href="#" class="text-cyan-200 transition hover:text-cyan-100"
                >Forgot password?</a
              >
            </div>

            <button
              type="submit"
              class="w-full rounded-xl bg-cyan-300 px-4 py-3 font-medium text-slate-950 transition hover:-translate-y-0.5 hover:bg-cyan-200"
            >
              Sign In
            </button>

            <p
              v-if="status === 'error'"
              class="rounded-lg border border-rose-300/30 bg-rose-300/10 px-3 py-2 text-sm text-rose-100"
            >
              Enter both email and password.
            </p>
            <p
              v-if="status === 'success'"
              class="rounded-lg border border-lime-300/30 bg-lime-300/10 px-3 py-2 text-sm text-lime-100"
            >
              Login accepted (dummy). You can replace this with real auth.
            </p>
          </form>
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped>
@keyframes float {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-16px);
  }
}

@keyframes revealUp {
  from {
    opacity: 0;
    transform: translateY(18px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.blob-float {
  animation: float 8s ease-in-out infinite;
}

.blob-float-delay {
  animation: float 10s ease-in-out infinite;
  animation-delay: 0.6s;
}

.blob-float-fast {
  animation: float 6.5s ease-in-out infinite;
  animation-delay: 0.2s;
}

.fade-up {
  animation: revealUp 600ms ease forwards;
}

.fade-up-delay {
  opacity: 0;
  animation: revealUp 600ms ease forwards;
  animation-delay: 180ms;
}
</style>
