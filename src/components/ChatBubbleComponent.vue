<!-- <template>
  <div ref="messagesContainer" class="messages-container">
    <div
      v-for="(item, index) in messages"
      :key="index"
      :class="[
        'message',
        item.role === 'user' ? 'message-sent' : 'message-received',
      ]"
      :style="{
        // backgroundColor: item.role === 'user' ? userMessageBackground : botMessageBackground,
        // color: item.role === 'user' ? userMessageTextColor : botMessageTextColor
      }"
      
    >
      <ChatMessageContent :content="item.content" />
    </div>
  </div>
</template> -->

<template>
  <div ref="messagesContainer" class="messages-container scrollbar-hide">
    <div
      v-for="(item, index) in messages"
      :key="index"
      :class="[
        'message',
        item.role === 'user' ? 'message-sent' : 'message-received',
      ]"
      :style="item.role === 'user'
  ? { '--bg': userMessageBackground, '--color': userMessageTextColor }
  : { '--bg': botMessageBackground, '--color': botMessageTextColor }
"     
    >
      <ChatMessageContent :content="item.content" />
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick, watch } from "vue";
import { useChatMessages } from "../composable/useMessages";
import ChatMessageContent from "./ChatMessageContent.vue";

const { messages } = useChatMessages();
const messagesContainer = ref(null);

const props = defineProps({
  userMessageBackground: {
    type: String,
    default: '#9333ea'
  },
  userMessageTextColor: {
    type: String,
    default: '#ffffff'
  },
  botMessageBackground: {
    type: String,
    default: '#f5f5f5'
  },
  botMessageTextColor: {
    type: String,
    default: '#3f3f3f'
  }
});

const scrollToBottom = () => {
  nextTick(() => {
    if (messagesContainer.value) {
      setTimeout(() => {
        messagesContainer.value.scrollTop =
          messagesContainer.value.scrollHeight;
      }, 50);
    }
  });
};

onMounted(scrollToBottom);

// Observa los mensajes para hacer scroll
watch(messages, scrollToBottom, { deep: true });
</script>

<style scoped>
@tailwind base;
@tailwind components;
@tailwind utilities;


/* .message {
  margin: 2px 0;
  padding: 5px 10px;
  border-radius: 12px;
  max-width: 70%;
  min-width: 40px;
  overflow-wrap: break-word;
  word-break: break-word;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  transform: translateY(-4px);
  transition: all 0.2s ease-in-out;
  font-family: "Inter", "Segoe UI", "Open Sans", -apple-system,
    BlinkMacSystemFont, sans-serif;
  font-weight: 400;
  font-size: 16px;
  padding: 0.8rem 1rem;
} */


.message {
  margin: 4px 0;
  padding: 0.9rem 1.1rem;
  border-radius: 16px;
  max-width: 75%;
  min-width: 40px;
  overflow-wrap: break-word;
  word-break: break-word;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  font-family: "Inter", "Segoe UI", sans-serif;
  font-size: 15px;
  transition: all 0.22s ease-in-out;
}

/* .messages-container {
  height: 100%;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  width: 100%;
  box-sizing: border-box;
  padding: 5px;
  background-color: transparent;
} */
.message {
  background: var(--bg) !important;
  color: var(--color) !important;
}

.messages-container {
  height: 100%;
  overflow-y: auto;
  scrollbar-width: none;
  display: flex;
  flex-direction: column;
  width: 100%;
  padding: 6px;
  background-color: transparent;
}

/* .message:hover {
  transform: translateY(-6px);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.07), 0 4px 8px rgba(0, 0, 0, 0.07),
    0 8px 16px rgba(0, 0, 0, 0.07), 0 16px 32px rgba(0, 0, 0, 0.07);
} */

.message:hover {
  transform: translateY(-4px);
  box-shadow: 0 4px 8px rgba(110, 29, 219, 0.15);
}

:deep(a) {
  color: #0078ff;
  font-weight: 500;
  text-decoration: underline;
}
:deep(a:hover) {
  color: #005fcc;
}

/* .message-sent {
  margin-left: auto;
} */

.message-sent {
  margin-left: auto;
  border-bottom-right-radius: 6px;
  border-top-right-radius: 16px;
  background: var(--bg) !important;
  color: var(--color) !important;
}

/* .message-received {
  margin-right: auto;
} */

.message-received {
  margin-right: auto;
  /* border: 1px solid #d9d2ff; moradito suave */
  border-bottom-left-radius: 6px;
  border-top-left-radius: 16px;
  background: var(--bg) !important;
  color: var(--color) !important;

}

.timestamp {
  font-size: 10px;
  margin-top: 5px;
  opacity: 0.7;
  align-self: flex-end;
  color: inherit;
}


/* @media (max-width: 480px) {
  .message {
    max-width: 85%;
  }

  .messages-container {
    padding: 5px;
  }
} */

 @media (max-width: 480px) {
  .message {
    max-width: 85%;
  }

  .messages-container {
    padding: 6px;
  }
}
</style>
