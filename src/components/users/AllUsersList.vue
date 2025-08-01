<script setup>
import { useUserStore } from "@/stores/src/userStore";
const userStore = useUserStore();

const handleAllUsers = async () => {
  await userStore.allUsers();
};
</script>

<template>
  <v-container>
    <v-btn
      @click="handleAllUsers"
      :disabled="userStore.isLoading"
      class="rounded"
    >
      {{ userStore.isLoading ? "Logging in..." : "Click to update users" }}
      ({{ userStore.users.length }})
    </v-btn>
    <v-divider></v-divider>
    <v-list>
      <v-list-item v-for="user in userStore.users" :key="user.id">
        {{ user.name }}
      </v-list-item>
    </v-list>
  </v-container>
</template>
