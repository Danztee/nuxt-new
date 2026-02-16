<script setup lang="ts">
const email = ref("");
const password = ref("");
const message = ref("");

const handleSubmit = () => {
  if (!email.value || !password.value) {
    message.value = "Please enter email and password.";
    return;
  }
  message.value = "Dummy login successful.";
};
</script>

<template>
  <main class="grid min-h-screen place-items-center bg-white p-4">
    <Card class="w-full max-w-[420px]">
      <template #title>Login</template>
      <template #content>
        <form class="grid gap-4" @submit.prevent="handleSubmit">
          <div class="grid gap-2">
            <label for="email" class="text-sm">Email</label>
            <InputText
              id="email"
              v-model="email"
              type="email"
              placeholder="you@example.com"
              fluid
            />
          </div>

          <div class="grid gap-2">
            <label for="password" class="text-sm">Password</label>
            <Password
              id="password"
              v-model="password"
              placeholder="password"
              :feedback="false"
              toggle-mask
              fluid
            />
          </div>

          <Button label="Login" type="submit" class="mt-1" />
        </form>

        <p v-if="message" class="mt-4 text-center text-sm">{{ message }}</p>
      </template>
    </Card>
  </main>
</template>
