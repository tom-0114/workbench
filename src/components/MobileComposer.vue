<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from "vue";
import { ArrowUp, Flag } from "lucide-vue-next";
import type { NewTask, Priority } from "@/lib/types";
import { PRIORITY_LABELS } from "@/lib/types";
import { useTaskStore } from "@/stores/tasks";
import { addDays, parseDate } from "@/lib/date";
import { parseQuickAdd } from "@/lib/nl-parse";

/** 手机上统一的新建面板：贴在键盘上沿，下面一排日期和优先级的快捷按钮 */
const props = defineProps<{ defaultDate: string; busy: boolean }>();
const emit = defineEmits<{
  (e: "create", task: Pick<NewTask, "title" | "dueDate" | "dueTime" | "repeatRule" | "repeatUntil" | "priority">): void;
  (e: "close"): void;
}>();
const store = useTaskStore();

const text = ref("");
const date = ref(props.defaultDate);
const priority = ref<Priority>(0);
const inputEl = ref<HTMLInputElement>();

const parsed = computed(() => parseQuickAdd(text.value, parseDate(store.currentDate)));
const dateChips = computed(() => {
  const chips = [
    { value: store.currentDate, label: "今天" },
    { value: addDays(store.currentDate, 1), label: "明天" },
    { value: addDays(store.currentDate, 2), label: "后天" },
    { value: "", label: "不设日期" },
  ];
  // 从日历某一天点进来时，那天排在最前
  if (props.defaultDate && !chips.some((c) => c.value === props.defaultDate)) {
    const d = parseDate(props.defaultDate);
    chips.unshift({ value: props.defaultDate, label: `${d.getMonth() + 1}月${d.getDate()}日` });
  }
  return chips;
});

function submit() {
  const title = parsed.value.title.trim();
  if (!title || props.busy) return;
  emit("create", {
    title,
    // 标题里写了日期以标题为准；只写了时间没写日期，按今天
    dueDate: parsed.value.dueDate ?? (date.value || (parsed.value.dueTime ? store.currentDate : "")),
    dueTime: parsed.value.dueTime ?? "",
    repeatRule: parsed.value.repeatRule ?? "none",
    repeatUntil: parsed.value.repeatUntil ?? "",
    priority: priority.value,
  });
}
/** 父组件创建成功后调用：清空继续记下一条 */
function reset() {
  text.value = "";
  inputEl.value?.focus();
}
defineExpose({ reset });

// iOS 弹出键盘时布局高度不变，fixed 在底部的元素会被键盘盖住；按可视区域算出键盘高度把面板顶上去
const keyboardInset = ref(0);
function trackKeyboard() {
  const vv = window.visualViewport;
  if (vv) keyboardInset.value = Math.max(0, Math.round(window.innerHeight - vv.height - vv.offsetTop));
}
onMounted(() => {
  inputEl.value?.focus();
  window.visualViewport?.addEventListener("resize", trackKeyboard);
  window.visualViewport?.addEventListener("scroll", trackKeyboard);
  trackKeyboard();
});
onBeforeUnmount(() => {
  window.visualViewport?.removeEventListener("resize", trackKeyboard);
  window.visualViewport?.removeEventListener("scroll", trackKeyboard);
});
</script>

<template>
  <Teleport to="body">
    <div class="wb-composer-backdrop" @click="emit('close')" />
    <form
      class="wb-composer"
      role="dialog"
      aria-label="新建任务"
      :style="{ bottom: keyboardInset + 'px' }"
      :class="{ 'has-keyboard': keyboardInset > 0 }"
      @submit.prevent="submit"
      @keydown.esc="emit('close')"
    >
      <div class="wb-composer-input">
        <input
          ref="inputEl"
          v-model="text"
          aria-label="添加任务"
          placeholder="准备做什么？试试“明天下午3点开会”"
          enterkeyhint="done"
          autocomplete="off"
          :disabled="busy"
          @keydown.enter="($event as KeyboardEvent).isComposing && $event.preventDefault()"
        />
        <button type="submit" aria-label="添加" :disabled="busy || !parsed.title.trim()"><ArrowUp aria-hidden="true" /></button>
      </div>
      <p v-if="parsed.hint" class="wb-composer-hint">{{ parsed.hint }}</p>
      <!-- mousedown.prevent：点快捷按钮时输入框不失焦，键盘不会收起 -->
      <div class="wb-composer-chips" @mousedown.prevent>
        <div role="radiogroup" aria-label="日期">
          <button
            v-for="chip in dateChips"
            :key="chip.value"
            type="button"
            role="radio"
            :aria-checked="!parsed.dueDate && date === chip.value"
            :class="{ 'is-current': !parsed.dueDate && date === chip.value }"
            :disabled="!!parsed.dueDate"
            @click="date = chip.value"
          >
            {{ chip.label }}
          </button>
        </div>
        <button
          type="button"
          class="wb-composer-priority"
          :class="`is-pri-${priority}`"
          :aria-label="`优先级：${PRIORITY_LABELS[priority]}，点击切换`"
          @click="priority = ((priority + 1) % 4) as Priority"
        >
          <Flag aria-hidden="true" />{{ priority ? PRIORITY_LABELS[priority] : "优先级" }}
        </button>
      </div>
    </form>
  </Teleport>
</template>
