<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from "vue";
import {
  DeleteOutlined,
  PauseCircleOutlined,
  ReloadOutlined,
  SearchOutlined,
  StopOutlined,
} from "@ant-design/icons-vue";
import { YButton, YCard } from "@yss-ui/components";
import type { FileTransferTaskDTO } from "@/api/generated/filesys/schemas";
import { customMessage } from "@/utils/message";
import { formatBytes } from "@/utils/format";
import { useTransferStore } from "@/store";

type FilterKey = "upload" | "download" | "done";

const transferStore = useTransferStore();
const filter = ref<FilterKey>("upload");
const keyword = ref("");

const loadTasks = async () => {
  await transferStore.syncTasks();
};

const tasks = computed(() => transferStore.getTaskList());
const loading = computed(() => transferStore.loading);

const statusTextMap: Record<string, string> = {
  uploading: "上传中",
  downloading: "下载中",
  completed: "已完成",
  success: "已完成",
  failed: "失败",
  cancel: "已取消",
  cancelled: "已取消",
  waiting: "排队中",
  pending: "排队中",
  initialized: "已初始化",
  checking: "校验中",
  merging: "合并中",
};

const statusColorMap: Record<string, string> = {
  uploading: "#6366f1",
  downloading: "#6366f1",
  completed: "#10b981",
  success: "#10b981",
  failed: "#ef4444",
  cancel: "#64748b",
  cancelled: "#64748b",
  waiting: "#f59e0b",
  pending: "#f59e0b",
  initialized: "#6366f1",
  checking: "#0ea5e9",
  merging: "#8b5cf6",
};

const normalizeStatus = (task: FileTransferTaskDTO) => (task.status || "").toLowerCase();

const isFinished = (task: FileTransferTaskDTO) =>
  ["completed", "done", "success", "failed", "fail", "cancelled", "cancel"].includes(
    normalizeStatus(task),
  );
const isActive = (task: FileTransferTaskDTO) => !isFinished(task);
const isFailed = (task: FileTransferTaskDTO) => ["failed", "fail"].includes(normalizeStatus(task));

const getPercent = (task: FileTransferTaskDTO) => {
  const total = task.totalChunks || 0;
  const done = task.uploadedChunks || 0;
  if (!total) return isFinished(task) ? 100 : 0;
  return Math.min(100, Math.round((done / total) * 100));
};

const getSpeed = (task: FileTransferTaskDTO) => {
  const percent = getPercent(task);
  if (isFinished(task)) return "完成";
  if (isFailed(task)) return "已失败";
  if (task.taskType === "download") return `${percent}%`;
  return `${percent}%`;
};

const getRemainingText = (task: FileTransferTaskDTO) => {
  if (isFinished(task)) return "已完成";
  if (isFailed(task)) return task.errorMsg || "传输失败";
  const remaining = Math.max((task.totalChunks || 0) - (task.uploadedChunks || 0), 0);
  return `剩余 ${remaining} 个分片`;
};

const filteredTasks = computed(() => {
  const nameKeyword = keyword.value.trim().toLowerCase();
  const byKeyword = (item: FileTransferTaskDTO) =>
    !nameKeyword || (item.fileName || "").toLowerCase().includes(nameKeyword);

  const byFilter = (item: FileTransferTaskDTO) => {
    if (filter.value === "upload") return (item.taskType || "upload") === "upload" && isActive(item);
    if (filter.value === "download") return item.taskType === "download" && isActive(item);
    if (filter.value === "done") return isFinished(item);
    return true;
  };

  return tasks.value.filter((item) => byFilter(item) && byKeyword(item));
});

const summary = computed(() => {
  const upload = tasks.value.filter(
    (item) => (item.taskType || "upload") === "upload" && isActive(item),
  ).length;
  const download = tasks.value.filter((item) => item.taskType === "download" && isActive(item)).length;
  const done = tasks.value.filter((item) => isFinished(item)).length;
  return [
    { key: "upload" as const, label: "上传中", value: upload },
    { key: "download" as const, label: "下载中", value: download },
    { key: "done" as const, label: "已完成", value: done },
  ];
});

const totalCount = computed(() => filteredTasks.value.length);

const isDoneFilter = computed(() => filter.value === "done");

const tabs = computed(() => [
  { key: "upload" as const, label: `上传中 (${summary.value[0]?.value ?? 0})` },
  { key: "download" as const, label: `下载中 (${summary.value[1]?.value ?? 0})` },
  { key: "done" as const, label: `已完成 (${summary.value[2]?.value ?? 0})` },
]);

const cancelTask = async (taskId?: string) => {
  if (!taskId) return;
  await transferStore.cancelTask(taskId);
  customMessage.success("任务已取消");
  await loadTasks();
};

const pauseTask = async (taskId?: string) => {
  if (!taskId) return;
  await transferStore.pauseTask(taskId);
  customMessage.success("任务已暂停");
  await loadTasks();
};

const clearAllTasks = async () => {
  await transferStore.clearCompletedTasks();
  customMessage.success("已清空");
  await loadTasks();
};

const getCompletedTime = (task: FileTransferTaskDTO) =>
  task.completeTime || task.startTime || "-";

const onSearch = () => {
  keyword.value = keyword.value.trim();
};

onMounted(async () => {
  await transferStore.initSSE();
});

onBeforeUnmount(() => {
  transferStore.disconnectSSE();
});
</script>

<template>
  <div class="transfer-page">
    <div class="page-header transfer-page-header">
      <div>
        <h1>传输列表</h1>
        <p>任务统一管理。</p>
      </div>
      <div class="page-actions">
        <a-input
          v-model:value="keyword"
          class="search-input"
          allow-clear
          placeholder="搜索"
          @pressEnter="onSearch"
        >
          <template #prefix>
            <SearchOutlined />
          </template>
        </a-input>
        <YButton class="refresh-btn" @click="loadTasks">
          <template #icon>
            <ReloadOutlined />
          </template>
        </YButton>
        <YButton class="danger-btn" theme="danger" @click="clearAllTasks">
          <template #icon>
            <DeleteOutlined />
          </template>
          全部清空
        </YButton>
      </div>
    </div>

    <YCard class="transfer-card" :bordered="false" :padding="0">
      <div class="transfer-summary">
        <span>共 {{ totalCount }} 项</span>
        <span class="transfer-summary-tip">· 任务统一管理</span>
      </div>
      <div class="transfer-toolbar">
        <div class="tab-group">
          <button
            v-for="item in tabs"
            :key="item.key"
            class="tab-pill"
            :class="{ active: filter === item.key }"
            @click="filter = item.key"
          >
            {{ item.label }}
          </button>
        </div>
        <div class="toolbar-meta">共 {{ totalCount }} 项</div>
      </div>

      <div class="transfer-table-shell">
        <a-table
          :data-source="filteredTasks"
          :loading="loading"
          :pagination="false"
          :table-layout="'fixed'"
          row-key="taskId"
          size="small"
        >
          <a-table-column title="文件名称" data-index="fileName" :width="520" />
          <a-table-column title="文件大小" width="170">
            <template #default="{ record }">
              <span>{{ formatBytes(record.fileSize) }}</span>
            </template>
          </a-table-column>
          <a-table-column title="状态" width="120">
            <template #default="{ record }">
              <span
                class="status-badge"
                :style="{
                  backgroundColor: `${statusColorMap[normalizeStatus(record)] || '#6366f1'}18`,
                  color: statusColorMap[normalizeStatus(record)] || '#6366f1'
                }"
              >
                {{ statusTextMap[normalizeStatus(record)] || record.status || "未知" }}
              </span>
            </template>
          </a-table-column>
          <a-table-column title="进度" width="320">
            <template #default="{ record }">
              <div class="progress-cell">
                <a-progress :percent="getPercent(record)" :show-info="false" stroke-color="#6366f1" />
                <div class="progress-meta">
                  <span class="progress-speed" :class="{ done: isFinished(record) }">
                    {{ getSpeed(record) }}
                  </span>
                  <span v-if="!isFinished(record)" class="progress-remaining">
                    {{ getRemainingText(record) }}
                  </span>
                </div>
              </div>
            </template>
          </a-table-column>
          <a-table-column v-if="!isDoneFilter" title="操作" width="180" align="right">
            <template #default="{ record }">
              <div class="action-group">
                <a-button class="op-btn" type="text" @click="pauseTask(record.taskId)">
                  <template #icon>
                    <PauseCircleOutlined />
                  </template>
                  暂停
                </a-button>
                <a-button class="op-btn danger" type="text" @click="cancelTask(record.taskId)">
                  <template #icon>
                    <StopOutlined />
                  </template>
                  取消
                </a-button>
              </div>
            </template>
          </a-table-column>
          <a-table-column v-else title="完成时间" width="220" align="right">
            <template #default="{ record }">
              <span class="finish-time">{{ getCompletedTime(record) }}</span>
            </template>
          </a-table-column>
        </a-table>
      </div>
    </YCard>
  </div>
</template>

<style scoped lang="less">
.transfer-page {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.transfer-page-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.transfer-page-header h1 {
  margin: 0;
  color: #0f172a;
  font-size: 18px;
  font-weight: 700;
}

.transfer-page-header p {
  margin: 4px 0 0;
  color: #64748b;
  font-size: 13px;
}

.refresh-btn {
  width: 36px;
  height: 36px;
  padding: 0;
  border-radius: 10px;
}

.page-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}

.search-input {
  width: 220px;
}

.danger-btn {
  height: 36px;
  border-radius: 10px;
}

.transfer-card {
  display: flex;
  flex-direction: column;
  min-height: calc(100vh - 190px);
  border-radius: 12px;
  border: 1px solid rgba(15, 23, 42, 0.08);
  background: #fff;
  box-shadow: 0 1px 3px rgba(15, 23, 42, 0.06);
  overflow: hidden;
}

.transfer-summary {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 12px 16px 10px;
  color: #475569;
  font-size: 13px;
  border-bottom: 1px solid rgba(15, 23, 42, 0.06);
  background: #fff;
}

.transfer-summary-tip {
  color: #94a3b8;
}

.transfer-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin: 0 8px 8px;
  padding: 10px 8px;
  border-bottom: 1px solid rgba(15, 23, 42, 0.06);
}

.tab-group {
  display: inline-flex;
  gap: 4px;
  padding: 3px;
  border-radius: 10px;
  background: #f5f5f5;
}

.tab-pill {
  height: 28px;
  padding: 0 12px;
  border: 0;
  border-radius: 6px;
  background: transparent;
  color: #475569;
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
}

.tab-pill.active {
  background: #fff;
  color: #1677ff;
  box-shadow: 0 2px 8px rgba(15, 23, 42, 0.08);
}

.toolbar-meta {
  color: #64748b;
  font-size: 12px;
}

.transfer-table-shell {
  flex: 1;
  min-height: 0;
}

.transfer-table-shell :deep(.ant-table-wrapper) {
  padding: 0 8px 8px;
}

.transfer-table-shell :deep(.ant-table) {
  background: transparent;
}

.transfer-table-shell :deep(.ant-table-thead > tr > th) {
  color: rgba(15, 23, 42, 0.55);
  font-size: 12px;
  font-weight: 600;
  background: transparent;
  border-bottom: 1px solid rgba(15, 23, 42, 0.06);
}

.transfer-table-shell :deep(.ant-table-tbody > tr > td) {
  padding-top: 8px;
  padding-bottom: 8px;
  border-bottom: 1px solid rgba(15, 23, 42, 0.05);
}

.transfer-table-shell :deep(.ant-table-tbody > tr:hover > td) {
  background: rgba(22, 119, 255, 0.03) !important;
}

.transfer-table-shell :deep(.ant-table-tbody > tr:last-child > td) {
  border-bottom: 0;
}

.status-badge {
  display: inline-flex;
  align-items: center;
  height: 22px;
  padding: 0 8px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 700;
}

.progress-cell {
  display: flex;
  align-items: center;
  gap: 12px;
}

.progress-cell :deep(.ant-progress) {
  flex: 1;
  margin-bottom: 0;
}

.progress-meta {
  display: flex;
  align-items: center;
  gap: 8px;
  min-width: 110px;
  justify-content: flex-end;
}

.progress-speed {
  color: #0f172a;
  font-size: 12px;
  font-weight: 700;
  white-space: nowrap;
}

.progress-speed.done {
  color: #16a34a;
}

.progress-remaining {
  color: #94a3b8;
  font-size: 12px;
  white-space: nowrap;
}

.action-group {
  display: inline-flex;
  align-items: center;
  gap: 4px;
}

.op-btn {
  height: 28px;
  padding: 0 8px;
  color: #334155;
}

.op-btn.danger {
  color: #ef4444;
}

.finish-time {
  color: #64748b;
  font-size: 12px;
}

@media (max-width: 768px) {
  .transfer-toolbar {
    flex-direction: column;
    align-items: stretch;
  }

  .progress-cell {
    flex-direction: column;
    align-items: flex-start;
  }

  .progress-meta {
    justify-content: flex-start;
  }
}
</style>
