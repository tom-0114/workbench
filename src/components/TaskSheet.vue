<script setup lang="ts">
import { computed, ref, watch } from "vue";
import { useMediaQuery } from "@vueuse/core";
import { useTaskStore } from "@/stores/tasks";
import type { Occurrence, Task } from "@/lib/types";
import { REPEAT_LABELS } from "@/lib/types";
import { lunarText } from "@/lib/lunar";
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogHeader,
  DialogTitle,
} from "@/components/ui/dialog";
import {
  Sheet,
  SheetContent,
  SheetDescription,
  SheetHeader,
  SheetTitle,
} from "@/components/ui/sheet";
import TaskSheetForm from "@/components/TaskSheetForm.vue";

const props = defineProps<{ occurrence: Occurrence | null }>();
const open = defineModel<boolean>("open", { default: false });

const store = useTaskStore();
const untilText = computed(() => {
  const until = props.occurrence?.task.repeatUntil;
  if (!until) return "";
  const [, m, d] = until.split("-").map(Number);
  return `，到${m}月${d}日（${lunarText(until)}）`;
});
const isMobile = useMediaQuery("(max-width: 767px)");

const draft = ref<Task | null>(null);
const tagsInput = ref("");
const saving = ref(false);
const removing = ref(false);
const confirmingDelete = ref(false);
const actionError = ref("");
// 点空白、Esc、右上角关闭：有改动就先保存再关；只有“取消”按钮放弃修改
const guardedOpen = computed({
  get: () => open.value,
  set: (value: boolean) => {
    if (saving.value || removing.value) return;
    if (value || !dirty.value) {
      open.value = value;
      return;
    }
    if (draft.value?.title.trim()) void save();
    else actionError.value = "标题不能为空。填好再关闭，或点“取消”放弃修改。";
  },
});
const original = ref('');
const dirty = computed(() => !!draft.value && JSON.stringify({task:draft.value,tags:tagsInput.value}) !== original.value);
function canSwitch() {
  if (saving.value || removing.value) return false;
  if (dirty.value) {actionError.value='请先保存或取消当前修改，再切换任务。';return false;}
  return true;
}
defineExpose({ canSwitch });

// 勾子任务会联动父任务的完成状态；用户没手动改过“已完成”时，弹窗里的勾选跟着同步
watch(
  () => store.tasks.find((t) => t.id === draft.value?.id)?.completed,
  (completed) => {
    if (completed == null || !draft.value || draft.value.completed === completed) return;
    const base = JSON.parse(original.value) as { task: Task; tags: string };
    if (draft.value.completed !== base.task.completed) return;
    draft.value.completed = completed;
    base.task.completed = completed;
    original.value = JSON.stringify(base);
  },
);

watch(
  () => [props.occurrence, open.value] as const,
  () => {
    if (open.value && props.occurrence) {
      const task = props.occurrence.task;
      draft.value = { ...task, dueTime: task.dueTime ?? "", remindOffset: task.remindOffset ?? null, repeatUntil: task.repeatUntil ?? "", tags: [...task.tags] };
      tagsInput.value = props.occurrence.task.tags.join(", ");
      original.value = JSON.stringify({task:draft.value,tags:tagsInput.value});
      saving.value = false;
      removing.value = false;
      confirmingDelete.value = false;
      actionError.value = "";
    }
  },
  { immediate: true },
);

async function save() {
  if (!draft.value || saving.value || removing.value) return;
  if (!draft.value.title.trim()) return; // 标题为空时 Enter 不触发保存
  draft.value.tags = tagsInput.value
    .split(/[,，]/)
    .map((s) => s.trim())
    .filter(Boolean);
  if (!draft.value.dueDate) draft.value.repeatRule = "none"; // 无日期无法重复
  if (draft.value.repeatUntil && draft.value.repeatUntil < draft.value.dueDate) {
    actionError.value = "重复截止日期不能早于开始日期。";
    return;
  }
  saving.value = true;
  actionError.value = "";
  try {
    const latest = store.tasks.find(task => task.id === draft.value?.id);
    // Completion may change in the list while the detail panel is open.
    const completionWasEdited = draft.value.completed !== props.occurrence?.task.completed;
    await store.updateTask({ ...draft.value, completed:completionWasEdited ? draft.value.completed : (latest?.completed ?? draft.value.completed) });
    open.value = false;
  } catch {
    actionError.value = "没有保存成功，请检查网络后重试。";
  } finally {
    saving.value = false;
  }
}

// 手机上打开抽屉不自动聚焦标题，否则键盘立刻弹出挡住半屏；焦点落在抽屉本身
function focusSheetOnly(event: Event) {
  event.preventDefault();
  (event.target as HTMLElement | null)?.focus();
}

async function remove() {
  if (!draft.value || saving.value || removing.value) return;
  if (!confirmingDelete.value) {
    confirmingDelete.value = true;
    return;
  }
  removing.value = true;
  actionError.value = "";
  try {
    await store.deleteTask(draft.value.id);
    open.value = false;
  } catch {
    actionError.value = "没有删除成功，请检查网络后重试。";
  } finally {
    removing.value = false;
  }
}
</script>

<template>
  <!-- 桌面用对话框，手机用底部抽屉 -->
  <Dialog v-if="!isMobile" v-model:open="guardedOpen">
    <DialogContent
      v-if="draft"
      class="wb-task-dialog flex max-h-[min(760px,calc(100dvh-32px))] flex-col gap-0 overflow-hidden p-0 sm:max-w-[560px]"
    >
      <DialogHeader class="border-b px-6 py-5 pr-14 text-left">
        <DialogTitle>编辑事项</DialogTitle>
        <DialogDescription v-if="draft.repeatRule !== 'none'">
          重复任务（{{ REPEAT_LABELS[draft.repeatRule] }}{{ untilText }}）：编辑将作用于整个系列
        </DialogDescription>
        <DialogDescription v-else class="sr-only">编辑任务标题、日期和备注。</DialogDescription>
      </DialogHeader>

      <TaskSheetForm
        v-model:tags-input="tagsInput"
        :draft="draft"
        :occurrence-date="occurrence?.date ?? ''"
        :saving="saving"
        :removing="removing"
        :confirming-delete="confirmingDelete"
        :action-error="actionError"
        @save="save"
        @remove="remove"
        @cancel="open = false"
      />
    </DialogContent>
  </Dialog>

  <!-- 移动端：底部抽屉（shadcn Sheet） -->
  <Sheet v-else v-model:open="guardedOpen">
    <SheetContent
      v-if="draft"
      side="bottom"
      class="wb-task-sheet gap-0 p-0"
      @open-auto-focus="focusSheetOnly"
    >
      <div class="mx-auto mt-2.5 h-1 w-9 flex-none rounded-full" style="background: var(--border-subtle)" aria-hidden="true" />
      <SheetHeader class="border-b px-5 pb-3 pt-2 text-left">
        <SheetTitle>编辑事项</SheetTitle>
        <SheetDescription v-if="draft.repeatRule !== 'none'">
          重复任务（{{ REPEAT_LABELS[draft.repeatRule] }}{{ untilText }}）：编辑将作用于整个系列
        </SheetDescription>
        <SheetDescription v-else class="sr-only">编辑任务标题、日期和备注。</SheetDescription>
      </SheetHeader>

      <TaskSheetForm
        v-model:tags-input="tagsInput"
        :draft="draft"
        :occurrence-date="occurrence?.date ?? ''"
        :saving="saving"
        :removing="removing"
        :confirming-delete="confirmingDelete"
        :action-error="actionError"
        compact
        @save="save"
        @remove="remove"
        @cancel="open = false"
      />
    </SheetContent>
  </Sheet>
</template>
