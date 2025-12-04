<template>
  <div class="message-content" v-html="formattedContent"></div>
</template>

<script setup>
import { computed } from "vue";
import DOMPurify from "dompurify";
import markdownit from 'markdown-it'
const md = markdownit()

const props = defineProps({
  content: {
    type: String,
    required: true,
    default: "",
  },
});

const markdownImageRegex =
  /!\[(.*?)\]\(((https?|ftp|file):\/\/[-A-Z0-9+&@#\/%?=~_|!:,.;]*[-A-Z0-9+&@#\/%=~_|]\.(?:png|jpg|jpeg|gif|webp|bmp|svg))\b\)/gi;
const markdownLinkRegex =
  /\[(.*?)\]\((((https?|ftp|file):\/\/)[-A-Z0-9+&@#\/%?=~_|!:,.;]*[-A-Z0-9+&@#\/%=~_|])\)/gi;
const standaloneImageUrlRegex =
  /(\b(https?|ftp|file):\/\/[-A-Z0-9+&@#\/%?=~_|!:,.;]*[-A-Z0-9+&@#\/%=~_|]\.(?:png|jpg|jpeg|gif|webp|bmp|svg))\b/gi;
const standaloneUrlRegex =
  /(\b(https?|ftp|file):\/\/[-A-Z0-9+&@#\/%?=~_|!:,.;]*[-A-Z0-9+&@#\/%=~_|])(?!.*\.(?:png|jpg|jpeg|gif|webp|bmp|svg)\b)/gi;

const boldRegex = /\*\*(.*?)\*\*/g;

const formattedContent = computed(() => {
  if (!props.content) return "";
  let html = props.content;

  const processedUrls = new Set();

  html = md.render(html)

  const cleanHtml = DOMPurify.sanitize(html, {
    USE_PROFILES: { html: true },
    ADD_TAGS: ["strong", "br", "a", "img", "div"],
    ADD_ATTR: [
      "href",
      "target",
      "rel",
      "src",
      "alt",
      "loading",
      "class",
      "style",
      "onload",
      "onerror",
    ],
  });

  return cleanHtml;
});
</script>

<style scoped>
@tailwind base;
@tailwind components;
@tailwind utilities;
.message-content :deep(a) {
  color: #0078ff;
  text-decoration: underline;
  word-break: break-all;
}

/* .message-content :deep(a:hover) {
  opacity: 0.5;
} */

/* .message-content :deep(.image-container > a:hover) {
  box-shadow: 0 0 5px rgba(0, 0, 0, 0.3);
  opacity: 1;
} */

.message-content :deep(img.chat-image) {
  max-width: 100%;
  border-radius: 8px;
  transition: transform 0.2s ease, filter 0.2s ease;
}

.message-content :deep(.image-container > a:hover img.chat-image) {
  transform: scale(1.03);
  filter: brightness(85%)
}

.message-content :deep(strong) {
  font-weight: 700;
  color: #6E1DDB;
  font-weight: bold;
}

/* Espaciado más limpio */
.message-content :deep(p),
.message-content :deep(br) {
  margin-bottom: 6px;
}

.message-content :deep(img.chat-image) {
  max-width: 100%;
  max-height: 300px;
  height: auto;
  border-radius: 8px;
  margin: 0;
  display: block;
  opacity: 0;
  transition: opacity 0.3s ease-in-out;
  cursor: pointer;
}

.message-content :deep(img.chat-image.loading) {
  min-height: 100px;
  background-color: #f0f0f0;
  opacity: 1;
}

.message-content :deep(img.chat-image.loaded) {
  opacity: 1;
}

.message-content :deep(.image-container) {
  margin: 8px 0;
  max-width: 100%;
  border-radius: 8px;
  overflow: hidden;
}

.message-content :deep(.image-container > a) {
  display: block;
  text-decoration: none;
  border-radius: 8px;
}

.message-content :deep(.link-preview) {
  margin: 8px 0;
  width: 100%;
}

.message-content :deep(.preview-container) {
  display: flex;
  padding: 10px;
  background-color: rgba(0, 0, 0, 0.04);
  border: 1px solid rgba(0, 0, 0, 0.06);
  border-radius: 8px;
  text-decoration: none;
  color: inherit;
  align-items: center;
  gap: 10px;
  transition: background-color 0.2s ease;
}

.message-content :deep(.preview-container:hover) {
  background-color: rgba(0, 0, 0, 0.07);
}

.message-content :deep(.preview-content) {
  flex: 1;
  overflow: hidden;
}

.message-content :deep(.preview-title) {
  font-weight: 600;
  margin-bottom: 4px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.message-content :deep(.preview-url) {
  font-size: 0.9em;
  opacity: 0.7;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  color: #555;
}

.message-content :deep(.preview-icon) {
  flex-shrink: 0;
  opacity: 0.7;
}

.message-content :deep(br) {
  content: "";
  display: block;
  margin-bottom: 0.5em;
}
</style>
