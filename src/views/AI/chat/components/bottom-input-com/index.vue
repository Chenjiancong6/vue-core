<template>
  <div class="bottom-input-com--wrap">
    <div class="bottom-input-com--container">
      <div class="bottom-input-com--input">
        <div ref="inputRef" class="ask-ai-input-container" contenteditable="true"
          @keydown.enter="handleKeyDown">
        </div>
      </div>
      <div class="bottom-input-com--btn-group">
        <div class="left-btn-group">
          <AIModelList />
          <NewDialogue />
          <!-- 是否开启流式处理切换 -->
          <el-switch
            v-model="hasLLMStream"
            size="large"
            class="stream-switch"
            @change="setSwitchStream"
            inline-prompt
            style="--el-switch-on-color: #13ce66; --el-switch-off-color: #ff4949"
            active-text="开启流式处理"
            inactive-text="非流式"
          />
        </div>
        <div class="right-btn">
          <div class="ai-send" @click="handleSendMsg">
            <svg width="14" height="16" viewBox="0 0 14 16" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path fill-rule="evenodd" clip-rule="evenodd"
                d="M7 16c-.595 0-1.077-.462-1.077-1.032V1.032C5.923.462 6.405 0 7 0s1.077.462 1.077 1.032v13.936C8.077 15.538 7.595 16 7 16z"
                fill="currentColor"></path>
              <path fill-rule="evenodd" clip-rule="evenodd"
                d="M.315 7.44a1.002 1.002 0 0 1 0-1.46L6.238.302a1.11 1.11 0 0 1 1.523 0c.421.403.421 1.057 0 1.46L1.838 7.44a1.11 1.11 0 0 1-1.523 0z"
                fill="currentColor"></path>
              <path fill-rule="evenodd" clip-rule="evenodd"
                d="M13.685 7.44a1.11 1.11 0 0 1-1.523 0L6.238 1.762a1.002 1.002 0 0 1 0-1.46 1.11 1.11 0 0 1 1.523 0l5.924 5.678c.42.403.42 1.056 0 1.46z"
                fill="currentColor"></path>
            </svg>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { sendMessage } from '@/views/AI/chat/no-stream/ai-msg-store';
import { sendStreamMsg } from '@/views/AI/chat/llm-stream/ai-stream-msg-store';
import AIModelList from './components/ai-model-list.vue';
import NewDialogue from './components/new-dialogue.vue';
import { useLLMLocalStorage } from '@/ai-lib/ai-llm/use-llm-localStorage';

const inputRef = ref<HTMLDivElement>();

const hasLLMStream = ref<boolean>(false);

const { setIsllmStream, getIsllmStream } = useLLMLocalStorage();

onMounted(() => {
  hasLLMStream.value = getIsllmStream();
});

const setSwitchStream = (flag: boolean) => {
  setIsllmStream(flag);
}

const handleKeyDown = (e: KeyboardEvent) => {
  if (e.key === 'Enter' && !e.shiftKey && !e.isComposing) {
    e.preventDefault(); // 阻止默认的回车换行行为
    handleSendMsg();    // 调用发送消息函数
  }
}

const handleSendMsg = () => {
  const text = inputRef.value?.textContent?.trim() ?? '';
  if (!text) return;
  if (hasLLMStream.value) {
    // 流式处理
    const flag = sendStreamMsg(text);
    if (!flag) return;
  } else {
    // 非流式处理
    const flag = sendMessage(text);
    if (!flag) return;
  }
  // 清空输入框
  if (inputRef.value) inputRef.value.textContent = '';
}


</script>
<style lang="less" scoped>
.bottom-input-com--wrap {
  position: fixed;
  bottom: 20px;
  left: 60%;
  transform: translateX(-60%);
  width: 60%;
  max-width: 1060px;
}

.bottom-input-com--container {
  display: flex;
  flex-direction: column;
  width: 100%;
  min-height: 110px;
  border: 1px solid #c1c1c1;
  border-radius: 10px;
}

.bottom-input-com--input {
  flex: 1;
  // background: #06db11;
  padding: 10px;

  .bottom-input-com--input-text {
    height: 100%;
    width: 100%;
  }

  .ask-ai-input-container {
    width: 100%;
    min-height: 60px;
    outline: none;
    overflow: auto;
    white-space: pre-wrap;
    word-break: break-word;
    position: relative;
  }

  .ask-ai-input-container:empty::before {
    content: '哈克AI,想你所想，有问题，尽管问';
    color: #999;
    position: absolute;
    top: 0;
    left: 0;
    pointer-events: none;
  }
}

.bottom-input-com--btn-group {
  user-select: none;
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 50px;
  width: 100%;
  // background: #db0606;
}

.left-btn-group {
  cursor: pointer;
  display: flex;
  margin-left: 15px;
}

.right-btn {
  margin-right: 15px;

  .ai-send {
    cursor: pointer;
    display: flex;
    justify-content: center;
    align-items: center;
    width: 35px;
    height: 35px;
    background: #FFF;
    color: #c1c1c1;
    border-radius: 50%;
    &:hover {
      background: #888585;
    }
 }
}
.stream-switch {
  margin-left: 10px;
  padding-bottom: 5px;
}
</style>