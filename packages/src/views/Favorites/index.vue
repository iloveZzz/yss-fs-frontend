<script setup lang="ts">
import { computed, onMounted, ref } from "vue";
import { useRouter } from "vue-router";
import {
  DownloadOutlined,
  FileOutlined,
  FolderOutlined,
  HeartOutlined,
  ReloadOutlined,
  EyeOutlined,
} from "@ant-design/icons-vue";
import { YButton, YCard } from "@yss-ui/components";
import type { FileRecordDTO } from "@/api/generated/filesys/schemas";
import { getRefactoredFreeFsWithASubjectMatchJavaStyleLayeredArchitectureApi } from "@/api";
import { anonymousAccount } from "@/constants/anonymousAccount";
import { customMessage } from "@/utils/message";
import { formatBytes, formatDateTime } from "@/utils/format";

const router = useRouter();
const generatedFilesysApi =
  getRefactoredFreeFsWithASubjectMatchJavaStyleLayeredArchitectureApi();

const loading = ref(false);
const actionLoading = ref(false);
const searchValue = ref("");
const files = ref<FileRecordDTO[]>([]);
const selectedFileIds = ref<string[]>([]);
const pageNo = ref(1);
const pageSize = ref(20);
const total = ref(0);

const favoriteCount = computed(() => total.value);
const selectableFileIds = computed(() =>
  files.value.map((item) => item.fileId).filter((item): item is string => !!item),
);
const selectedCount = computed(() => selectedFileIds.value.length);
const selectedCountOnPage = computed(() =>
  selectableFileIds.value.filter((fileId) => selectedFileIds.value.includes(fileId)).length,
);
const allVisibleSelected = computed(
  () => selectableFileIds.value.length > 0 && selectedCountOnPage.value === selectableFileIds.value.length,
);
const visibleSelectionIndeterminate = computed(
  () => selectedCountOnPage.value > 0 && selectedCountOnPage.value < selectableFileIds.value.length,
);

const getFileLabel = (record: FileRecordDTO) =>
  record.displayName || record.originalName || record.fileId || "-";

const getFileTone = (record: FileRecordDTO) => {
  if (record.isDir) return "folder";
  const label = getFileLabel(record);
  const ext = (record.suffix || label.split(".").at(-1) || "").toLowerCase();
  if (["pdf"].includes(ext)) return "pdf";
  if (["png", "jpg", "jpeg", "gif", "webp", "bmp"].includes(ext)) return "image";
  if (["txt", "md", "log"].includes(ext)) return "text";
  if (["zip", "rar", "7z", "tar", "gz", "tgz"].includes(ext)) return "archive";
  if (["xls", "xlsx", "csv"].includes(ext)) return "sheet";
  return "file";
};

const getFileExt = (record: FileRecordDTO) => {
  if (record.isDir) return "DIR";
  if (record.suffix) return record.suffix.toUpperCase();
  const label = getFileLabel(record);
  const segments = label.split(".");
  return segments.length > 1 ? (segments.at(-1) || "FILE").toUpperCase() : "FILE";
};

const loadFavorites = async () => {
  loading.value = true;
  try {
    const resp: any = await generatedFilesysApi.search({
      favorite: true,
      deleted: false,
      keyword: searchValue.value.trim() || undefined,
      pageNo: pageNo.value,
      pageSize: pageSize.value,
    });
    files.value = resp.data ?? [];
    total.value = resp.totalCount ?? 0;
  } finally {
    loading.value = false;
  }
};

const handleSearch = async () => {
  pageNo.value = 1;
  selectedFileIds.value = [];
  await loadFavorites();
};

const handlePageChange = async (page: number, size: number) => {
  pageNo.value = page || 1;
  pageSize.value = size || 20;
  selectedFileIds.value = [];
  await loadFavorites();
};

const openPreview = (record: FileRecordDTO) => {
  if (!record.fileId || record.isDir) return;
  const url = router.resolve({
    path: `/preview/${record.fileId}`,
    query: {
      name: record.displayName || record.originalName,
    },
  }).href;
  window.open(url, "_blank", "noopener,noreferrer");
};

const downloadFile = async (record: FileRecordDTO) => {
  if (!record.fileId || record.isDir) {
    customMessage.info("目录暂不支持下载");
    return;
  }

  const resp = await generatedFilesysApi.downloadFile(record.fileId);
  const blob =
    resp instanceof Blob ? resp : new Blob([resp as BlobPart], { type: "application/octet-stream" });
  const objectUrl = URL.createObjectURL(blob);
  const anchor = document.createElement("a");
  anchor.href = objectUrl;
  anchor.download = getFileLabel(record);
  anchor.rel = "noopener noreferrer";
  document.body.appendChild(anchor);
  anchor.click();
  anchor.remove();
  window.setTimeout(() => URL.revokeObjectURL(objectUrl), 1000);
};

const unfavoriteRecords = async (records: FileRecordDTO[]) => {
  const fileIds = records.map((item) => item.fileId).filter((item): item is string => !!item);
  if (!fileIds.length) {
    customMessage.warning("暂无可取消收藏的文件");
    return;
  }

  actionLoading.value = true;
  try {
    await generatedFilesysApi.unfavorite({
      fileIds,
      userId: anonymousAccount.id,
    });
    customMessage.success("已取消收藏");
    selectedFileIds.value = selectedFileIds.value.filter((item) => !fileIds.includes(item));
    await loadFavorites();
  } finally {
    actionLoading.value = false;
  }
};

const cancelCurrentPageFavorites = async () => {
  await unfavoriteRecords(files.value);
};

const clearSelection = () => {
  selectedFileIds.value = [];
};

const isSelected = (record: FileRecordDTO) =>
  !!record.fileId && selectedFileIds.value.includes(record.fileId);

const toggleFileSelection = (record: FileRecordDTO, checked?: boolean) => {
  if (!record.fileId) return;
  const nextChecked = typeof checked === "boolean" ? checked : !isSelected(record);
  if (nextChecked) {
    if (!selectedFileIds.value.includes(record.fileId)) {
      selectedFileIds.value = [...selectedFileIds.value, record.fileId];
    }
    return;
  }
  selectedFileIds.value = selectedFileIds.value.filter((item) => item !== record.fileId);
};

const handleSelectAllVisible = (checked: boolean) => {
  if (checked) {
    selectedFileIds.value = Array.from(new Set([...selectedFileIds.value, ...selectableFileIds.value]));
    return;
  }
  selectedFileIds.value = selectedFileIds.value.filter((item) => !selectableFileIds.value.includes(item));
};

const handleSelectAllChange = (event: { target?: { checked?: boolean } }) => {
  handleSelectAllVisible(!!event.target?.checked);
};

const handleItemSelectChange = (record: FileRecordDTO, event: { target?: { checked?: boolean } }) => {
  toggleFileSelection(record, !!event.target?.checked);
};

const cancelSelectedFavorites = async () => {
  if (!selectedFileIds.value.length) {
    customMessage.warning("请先选择收藏项");
    return;
  }
  const selectedRecords = files.value.filter((item) => item.fileId && selectedFileIds.value.includes(item.fileId));
  await unfavoriteRecords(selectedRecords);
};

const getToneClass = (record: FileRecordDTO) => {
  if (record.isDir) return "folder";
  return `tone-${getFileTone(record)}`;
};

onMounted(async () => {
  await loadFavorites();
});
</script>

<template>
  <div class="favorites-page">
    <div class="page-header">
      <div class="page-title">
        <div class="page-title-icon">
          <HeartOutlined />
        </div>
        <div>
          <h1>收藏</h1>
          <p>查看你收藏的文件和文件夹</p>
        </div>
      </div>

      <div class="page-actions">
        <a-input-search
          v-model:value="searchValue"
          class="favorites-search"
          allow-clear
          placeholder="搜索收藏内容..."
          @search="handleSearch"
        />
        <YButton class="primary-ghost" @click="router.push('/files')">
          收藏更多
        </YButton>
        <a-popconfirm
          title="确认取消当前页收藏？"
          ok-text="确认"
          cancel-text="取消"
          @confirm="cancelCurrentPageFavorites"
        >
          <template #default>
            <YButton theme="danger" :loading="actionLoading">取消当前页收藏</YButton>
          </template>
        </a-popconfirm>
        <a-button class="icon-btn" type="default" @click="loadFavorites">
          <template #icon>
            <ReloadOutlined />
          </template>
        </a-button>
      </div>
    </div>

      <div class="favorites-summary">
      <span>已收藏 {{ favoriteCount }} 项</span>
      <a-checkbox
        v-if="files.length"
        :checked="allVisibleSelected"
        :indeterminate="visibleSelectionIndeterminate"
        @change="handleSelectAllChange"
      >
        全选本页
      </a-checkbox>
    </div>

    <div v-if="selectedCount > 0" class="favorites-batch-toolbar">
      <div class="batch-summary">已选择 {{ selectedCount }} 项</div>
      <div class="batch-actions">
        <YButton theme="danger" :loading="actionLoading" @click="cancelSelectedFavorites">
          取消收藏
        </YButton>
        <YButton class="primary-ghost" @click="clearSelection">清空选择</YButton>
      </div>
    </div>

    <div v-if="loading" class="favorites-loading">
      <a-spin />
    </div>

    <template v-else>
      <div v-if="files.length" class="favorites-grid">
        <div
          v-for="item in files"
          :key="item.fileId || item.displayName || item.originalName"
          class="favorite-card-shell"
          :class="[
            item.isDir ? 'is-dir' : '',
            item.isFavorite ? 'is-favorite' : '',
            getToneClass(item),
            isSelected(item) ? 'is-selected' : '',
          ]"
        >
          <a-checkbox
            class="favorite-card-checkbox"
            :checked="isSelected(item)"
            @change="(event) => handleItemSelectChange(item, event)"
          />
          <YCard
            class="favorite-card"
            :bordered="false"
            :padding="16"
          >
            <div class="favorite-top">
              <div class="favorite-icon">
                <FolderOutlined v-if="item.isDir" />
                <FileOutlined v-else />
              </div>
            </div>

            <div class="favorite-title">
              <h3>{{ getFileLabel(item) }}</h3>
            </div>

            <p class="favorite-desc">
              {{ item.isDir ? "文件夹" : `${getFileExt(item)} · ${formatBytes(item.size)}` }}
            </p>

            <div class="favorite-meta">
              <div>
                <span>更新时间</span>
                <strong>{{ formatDateTime(item.updateTime || item.uploadTime) }}</strong>
              </div>
              <div>
                <span>文件ID</span>
                <strong>{{ item.fileId || "-" }}</strong>
              </div>
            </div>

            <div class="favorite-actions">
              <YButton
                v-if="!item.isDir"
                theme="primary"
                class="action-btn"
                @click="openPreview(item)"
              >
                <template #icon>
                  <EyeOutlined />
                </template>
                预览
              </YButton>
              <YButton
                v-if="!item.isDir"
                class="action-btn"
                @click="downloadFile(item)"
              >
                <template #icon>
                  <DownloadOutlined />
                </template>
                下载
              </YButton>
              <YButton
                theme="danger"
                class="action-btn"
                :loading="actionLoading"
                @click="unfavoriteRecords([item])"
              >
                <template #icon>
                  <HeartOutlined />
                </template>
                取消收藏
              </YButton>
            </div>
          </YCard>
        </div>
      </div>

      <div v-else class="favorites-empty">
        <a-empty description="暂无收藏内容" />
      </div>
    </template>

    <div v-if="files.length" class="favorites-pagination">
      <a-pagination
        :current="pageNo"
        :page-size="pageSize"
        :total="total"
        show-size-changer
        @change="handlePageChange"
        @showSizeChange="handlePageChange"
      />
    </div>
  </div>
</template>

<style scoped lang="less">
.favorites-page {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.page-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding-bottom: 16px;
  border-bottom: 1px solid var(--app-border);
}

.page-title {
  display: flex;
  align-items: center;
  gap: 12px;
}

.page-title-icon {
  width: 44px;
  height: 44px;
  display: grid;
  place-items: center;
  border-radius: 12px;
  color: #ef4444;
  background: color-mix(in srgb, #ef4444 10%, var(--app-surface-strong));
}

.page-title h1 {
  margin: 0;
  font-size: 22px;
  line-height: 1.2;
  color: var(--app-text);
}

.page-title p {
  margin: 4px 0 0;
  color: var(--app-text-secondary);
  font-size: 13px;
}

.page-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

.favorites-search {
  width: 240px;
}

.icon-btn {
  width: 40px;
  height: 40px;
  border-radius: 12px;
  color: var(--app-text);
  background: var(--app-surface-strong);
  box-shadow: 0 8px 18px rgba(15, 23, 42, 0.04);
}

.favorites-summary {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  color: var(--app-text-secondary);
  font-size: 13px;
}

.favorites-batch-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 16px;
  border: 1px solid color-mix(in srgb, #ef4444 18%, var(--app-border));
  border-radius: 14px;
  background: color-mix(in srgb, #ef4444 6%, var(--app-surface-strong));
}

.batch-summary {
  color: var(--app-text);
  font-size: 13px;
  font-weight: 600;
}

.batch-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}

.favorites-loading,
.favorites-empty {
  min-height: 280px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.favorites-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
}

.favorite-card-shell {
  position: relative;
}

.favorite-card-shell.is-selected .favorite-card {
  border-color: color-mix(in srgb, #ef4444 34%, var(--app-border));
  box-shadow: 0 10px 22px rgba(239, 68, 68, 0.12);
}

.favorite-card-checkbox {
  position: absolute;
  top: 12px;
  right: 12px;
  z-index: 2;
  padding: 6px;
  border-radius: 999px;
  background: color-mix(in srgb, #fff 78%, var(--app-surface-strong));
  box-shadow: 0 8px 18px rgba(15, 23, 42, 0.08);
}

.favorite-card {
  min-height: 190px;
  border-radius: 12px;
  border: 1px solid var(--app-border);
  background: linear-gradient(180deg, var(--app-surface-strong), var(--app-surface));
  box-shadow: 0 4px 14px rgba(15, 23, 42, 0.04);
  transition:
    border-color 0.18s ease,
    box-shadow 0.18s ease,
    transform 0.18s ease;
}

.favorite-card.is-favorite {
  border-color: color-mix(in srgb, #ef4444 28%, var(--app-border));
}

.favorite-card.is-dir {
  opacity: 0.96;
}

.favorite-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
}

.favorite-icon {
  width: 40px;
  height: 40px;
  display: grid;
  place-items: center;
  border-radius: 10px;
  color: #ef4444;
  background: color-mix(in srgb, #ef4444 10%, var(--app-sidebar-soft));
}

.favorite-tag {
  margin: 0;
  border-radius: 999px;
  font-weight: 700;
}

.favorite-title {
  margin-top: 14px;
}

.favorite-title h3 {
  margin: 0;
  color: var(--app-text);
  font-size: 16px;
  font-weight: 700;
  line-height: 1.3;
  word-break: break-all;
}

.favorite-desc {
  margin: 10px 0 0;
  min-height: 42px;
  color: var(--app-text-secondary);
  font-size: 12px;
  line-height: 1.6;
}

.favorite-meta {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 8px 12px;
  margin-top: 12px;
}

.favorite-meta div {
  min-width: 0;
}

.favorite-meta span {
  display: block;
  color: var(--app-text-secondary);
  font-size: 12px;
}

.favorite-meta strong {
  display: block;
  margin-top: 4px;
  color: var(--app-text);
  font-size: 13px;
  font-weight: 600;
  word-break: break-all;
}

.favorite-actions {
  display: flex;
  gap: 8px;
  margin-top: 14px;
  flex-wrap: wrap;
}

.action-btn {
  min-width: 84px;
}

.favorites-pagination {
  display: flex;
  justify-content: flex-end;
}

@media (max-width: 1200px) {
  .favorites-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 768px) {
  .page-header {
    flex-direction: column;
    align-items: stretch;
  }

  .page-actions {
    justify-content: flex-end;
  }

  .favorites-search {
    width: 100%;
  }

  .favorites-grid,
  .favorite-meta {
    grid-template-columns: 1fr;
  }

  .favorites-pagination {
    justify-content: center;
  }
}
</style>
