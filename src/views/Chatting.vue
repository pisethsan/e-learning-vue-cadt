<template>
  <div class="bg-gray-100 flex items-center justify-center min-h-screen">
    <div class="bg-white p-4 rounded-lg shadow-md w-80">
      <h2 class="text-lg font-bold mb-3">Socket.IO Chat</h2>
      <div class="border border-gray-300 rounded p-2 h-48 overflow-y-auto mb-3">
        <div v-for="(msg, index) in messages" :key="index" class="mb-1">
          <span><strong>{{ msg.user }}:</strong> {{ msg.text }}</span>
        </div>
      </div>
      <input
        v-model="inputMessage"
        @keyup.enter="sendMessage"
        placeholder="Type a message..."
        class="border border-gray-300 rounded px-2 py-1 w-full mb-2"
      />
      <button
        @click="sendMessage"
        class="bg-blue-500 text-white px-3 py-1 rounded w-full hover:bg-blue-600"
      >
        Send
      </button>
    </div>
  </div>
</template>

<script>
import { onMounted, ref } from 'vue';
import { io } from 'socket.io-client';

export default {
  setup() {
    const inputMessage = ref('');
    const messages = ref([]);
    const socket = io(import.meta.env.VITE_SOCKET_URL);

    const sendMessage = () => {
      if (inputMessage.value.trim() !== '') {
        const messagePayload = {
          text: inputMessage.value,
          user: 'User',
        };
        socket.emit('message', messagePayload);
        inputMessage.value = '';
      }
    };

    onMounted(() => {
      // Listen for incoming messages
      socket.on('message', (msg) => {
        messages.value.push(msg);
      });

      // Listen for the initial batch of messages
      socket.on('previous messages', (msgs) => {
        messages.value = msgs;
      });
    });

    return {
      inputMessage,
      messages,
      sendMessage,
    };
  },
};
</script>

<style scoped>
/* You can add component-specific styles here if needed.
   The provided example uses Tailwind CSS, so no custom styles are necessary
   unless you want to add more styling outside of what Tailwind offers. */
</style>
