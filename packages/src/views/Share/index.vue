<script setup lang="ts">
import { computed, onMounted, ref } from "vue";
import { useRouter } from "vue-router";
import {
  CopyOutlined,
  DeleteOutlined,
  EyeOutlined,
  FileTextOutlined,
  LinkOutlined,
  MoreOutlined,
  ReloadOutlined,
} from "@ant-design/icons-vue";
import type {
  FileShareAccessRecordDTO,
  FileShareDTO,
  PageByUserParams,
} from "@/api/generated/filesys/schemas";
import { getRefactoredFreeFsWithASubjectMatchJavaStyleLayeredArchitectureApi } from "@/api";
import { cancelFileSharesByIds } from "@/api/filesys-commands";
import { customMessage } from "@/utils/message";
import { formatDateTime } from "@/utils/format";

const generatedFilesysApi = getRefactoredFreeFsWithASubjectMatchJavaStyleLayeredArchitectureApi();
type SharePageQuery = PageByUserParams & { keyword?: string };

type ShareMenuAction = "copy" | "detail" | "records" | "cancel";

const router = useRouter();

const loading = ref(false);
const shares = ref<FileShareDTO[]>([]);
const sharesTotal = ref(0);
const sharesPageNo = ref(1);
const sharesPageSize = ref(10);
const searchKeyword = ref("");
const selectedRowKeys = ref<string[]>([]);

const detailVisible = ref(false);
const detailLoading = ref(false);
const currentShare = ref<FileShareDTO | null>(null);
const accessRecords = ref<FileShareAccessRecordDTO[]>([]);

const cancelConfirmVisible = ref(false);
const cancelLoading = ref(false);
const cancelTargets = ref<FileShareDTO[]>([]);

const getShareUrl = (share: FileShareDTO) => {
  if (!share.shareId) return "";
  return `${window.location.origin}/s/${share.shareId}`;
};

const formatShareScope = (scope?: string) => {
  const normalized = (scope || "").toLowerCase();
  if (normalized.includes("download")) return "下载";
  if (normalized.includes("private")) return "私密";
  return "预览";
};

const scopeTagColor = (scope?: string) => {
  const normalized = (scope || "").toLowerCase();
  if (normalized.includes("download")) return "blue";
  if (normalized.includes("private")) return "gold";
  return "default";
};

const selectedShares = computed(() =>
  shares.value.filter((item) => item.shareId && selectedRowKeys.value.includes(item.shareId)),
);

const loadShares = async () => {
  loading.value = true;
  try {
    const params: SharePageQuery = {
      pageNo: sharesPageNo.value,
      pageSize: sharesPageSize.value,
      keyword: searchKeyword.value.trim() || undefined,
    };
    const resp = await generatedFilesysApi.pageFileSharesByUser(params);
    const page = resp;
    shares.value = page.data ?? [];
    sharesTotal.value = page.totalCount ?? 0;
    sharesPageNo.value = page.pageIndex ?? 1;
    sharesPageSize.value = page.pageSize ?? 10;
  } finally {
    loading.value = false;
  }
};

const refresh = async () => {
  await loadShares();
};

const commitSearch = async () => {
  sharesPageNo.value = 1;
  selectedRowKeys.value = [];
  await loadShares();
};

const handleTableChange = async (pagination: { current?: number; pageSize?: number }) => {
  sharesPageNo.value = pagination.current || 1;
  sharesPageSize.value = pagination.pageSize || 10;
  await loadShares();
};

const clearAllShares = async () => {
  if (!sharesTotal.value) {
    customMessage.info("当前没有可清空的分享");
    return;
  }
  await generatedFilesysApi.clearAllFileShares();
  customMessage.success("已清空所有分享");
  selectedRowKeys.value = [];
  await loadShares();
};

const openShareDetail = async (record: FileShareDTO) => {
  if (!record.shareId) return;
  detailVisible.value = true;
  detailLoading.value = true;
  currentShare.value = record;
  try {
    const [detailResp, accessResp] = await Promise.all([
      generatedFilesysApi.getFileShareById(record.shareId),
      generatedFilesysApi.listAccessRecords(record.shareId),
    ]);
    currentShare.value = detailResp.data ?? record;
    accessRecords.value = accessResp.data ?? [];
  } finally {
    detailLoading.value = false;
  }
};

const openAccessRecords = async (record: FileShareDTO) => {
  await openShareDetail(record);
};

const openPublicPage = (shareId?: string) => {
  if (!shareId) return;
  const url = router.resolve({ path: `/s/${shareId}` }).href;
  window.open(url, "_blank", "noopener,noreferrer");
};

const handleQuickCopy = async (share: FileShareDTO) => {
  const content: string[] = [];
  if (share.shareName) content.push(`分享名称: ${share.shareName}`);

  const shareUrl = getShareUrl(share);
  if (shareUrl) content.push(`分享链接: ${shareUrl}`);

  if (share.shareCode) content.push(`提取码: ${share.shareCode}`);

  await navigator.clipboard.writeText(content.join("\n"));
  customMessage.success("已复制");
};

const openCancelConfirm = (records: FileShareDTO[]) => {
  const targets = records.filter((item) => !!item.shareId);
  if (!targets.length) {
    customMessage.warning("请先选择分享");
    return;
  }
  cancelTargets.value = targets;
  cancelConfirmVisible.value = true;
};

const confirmCancelShare = async () => {
  const shareIds = cancelTargets.value.map((item) => item.shareId).filter(Boolean) as string[];
  if (!shareIds.length) return;
  cancelLoading.value = true;
  try {
    await cancelFileSharesByIds(shareIds);
    customMessage.success("已取消分享");
    cancelConfirmVisible.value = false;
    cancelTargets.value = [];
    selectedRowKeys.value = selectedRowKeys.value.filter((key) => !shareIds.includes(key));
    await loadShares();
  } finally {
    cancelLoading.value = false;
  }
};

const handleShareMenu = async (action: ShareMenuAction, record: FileShareDTO) => {
  switch (action) {
    case "copy":
      await handleQuickCopy(record);
      break;
    case "detail":
      await openShareDetail(record);
      break;
    case "records":
      await openAccessRecords(record);
      break;
    case "cancel":
      openCancelConfirm([record]);
      break;
  }
};

const batchCancelSelected = () => {
  openCancelConfirm(selectedShares.value);
};

const rowSelection = computed(() => ({
  selectedRowKeys: selectedRowKeys.value,
  onChange: (keys: (string | number)[]) => {
    selectedRowKeys.value = keys.map(String);
  },
  getCheckboxProps: (record: FileShareDTO) => ({
    disabled: !record.shareId,
  }),
}));

const batchClearSelection = () => {
  selectedRowKeys.value = [];
};

onMounted(async () => {
  await loadShares();
});
</script>

<template>
  <div class="workspace-section share-page">
    <div class="page-header share-header">
      <div>
        <h1>我的分享</h1>
        <p>支持按名称模糊搜索分享、查看详情和取消分享。</p>
      </div>
      <a-space :size="8">
        <a-input-search
          v-model:value="searchKeyword"
          allow-clear
          placeholder="搜索"
          class="share-search"
          @search="commitSearch"
        />
        <a-button class="icon-button" @click="refresh">
          <ReloadOutlined />
        </a-button>
        <a-button danger :disabled="!sharesTotal" @click="clearAllShares">
          <DeleteOutlined />
          清空所有分享
        </a-button>
      </a-space>
    </div>

    <a-card class="workspace-panel share-panel" :bordered="false" :padding="0">
      <div class="share-summary">
        <span>共 {{ sharesTotal }} 项</span>
        <span class="share-summary-tip">· 支持按名称模糊搜索分享</span>
      </div>

      <a-table
        :data-source="shares"
        :pagination="{
          current: sharesPageNo,
          pageSize: sharesPageSize,
          total: sharesTotal,
          showSizeChanger: true,
        }"
        row-key="shareId"
        :loading="loading"
        :row-selection="rowSelection"
        @change="handleTableChange"
      >
        <a-table-column title="名称" width="520">
          <template #default="{ record }">
            <div class="share-name-cell">
              <div class="share-link-icon">
                <LinkOutlined />
              </div>
              <div class="share-name-text">{{ record.shareName }}</div>
            </div>
          </template>
        </a-table-column>
        <a-table-column title="有效期" width="150">
          <template #default="{ record }">
            {{ record.expireTime ? `${formatDateTime(record.expireTime)} 后到期` : "永久有效" }}
          </template>
        </a-table-column>
        <a-table-column title="查看次数" width="110">
          <template #default="{ record }">{{ record.viewCount || 0 }}</template>
        </a-table-column>
        <a-table-column title="下载次数" width="110">
          <template #default="{ record }">{{ record.downloadCount || 0 }}</template>
        </a-table-column>
        <a-table-column title="分享权限" width="120">
          <template #default="{ record }">
            <a-tag :color="scopeTagColor(record.scope)">{{ formatShareScope(record.scope) }}</a-tag>
          </template>
        </a-table-column>
        <a-table-column title="创建时间" width="180">
          <template #default="{ record }">{{ formatDateTime(record.createdAt) }}</template>
        </a-table-column>
        <a-table-column title="操作" width="110" fixed="right">
          <template #default="{ record }">
            <a-dropdown trigger="click">
              <a-button type="text" class="share-more-btn">
                <MoreOutlined />
              </a-button>
              <template #overlay>
                <a-menu @click="({ key }) => handleShareMenu(key as ShareMenuAction, record)">
                  <a-menu-item key="copy">
                    <CopyOutlined />
                    快捷复制
                  </a-menu-item>
                  <a-menu-item key="detail">
                    <EyeOutlined />
                    查看详情
                  </a-menu-item>
                  <a-menu-item key="records">
                    <FileTextOutlined />
                    访问记录
                  </a-menu-item>
                  <a-menu-divider />
                  <a-menu-item key="cancel" class="danger-menu-item">
                    <DeleteOutlined />
                    取消分享
                  </a-menu-item>
                </a-menu>
              </template>
            </a-dropdown>
          </template>
        </a-table-column>
      </a-table>
    </a-card>

    <div v-if="selectedRowKeys.length > 0" class="batch-toolbar">
      <div class="batch-summary">已选择 {{ selectedRowKeys.length }} 项</div>
      <div class="batch-actions">
        <a-button danger @click="batchCancelSelected">
          <DeleteOutlined />
          取消分享
        </a-button>
        <a-button @click="batchClearSelection">取消选择</a-button>
      </div>
    </div>

    <a-drawer v-model:open="detailVisible" title="分享详情" width="520">
      <a-spin :spinning="detailLoading">
        <a-descriptions bordered :column="1" size="small">
          <a-descriptions-item label="分享ID">{{ currentShare?.shareId }}</a-descriptions-item>
          <a-descriptions-item label="分享名称">{{ currentShare?.shareName }}</a-descriptions-item>
          <a-descriptions-item label="提取码">{{ currentShare?.shareCode || '无需' }}</a-descriptions-item>
          <a-descriptions-item label="文件数">{{ currentShare?.fileIds?.length || 0 }}</a-descriptions-item>
          <a-descriptions-item label="浏览次数">{{ currentShare?.viewCount || 0 }}</a-descriptions-item>
          <a-descriptions-item label="下载次数">{{ currentShare?.downloadCount || 0 }}</a-descriptions-item>
          <a-descriptions-item label="过期时间">{{ formatDateTime(currentShare?.expireTime) }}</a-descriptions-item>
          <a-descriptions-item label="链接">
            <a @click.prevent="openPublicPage(currentShare?.shareId)">
              {{ currentShare ? getShareUrl(currentShare) : "-" }}
            </a>
          </a-descriptions-item>
        </a-descriptions>

        <div style="margin-top: 20px">
          <h3>访问记录</h3>
          <a-table :data-source="accessRecords" :pagination="false" row-key="id" size="small">
            <a-table-column title="时间" width="180">
              <template #default="{ record }">{{ formatDateTime(record.accessTime) }}</template>
            </a-table-column>
            <a-table-column title="IP" data-index="accessIp" />
            <a-table-column title="浏览器" data-index="browser" />
          </a-table>
        </div>
      </a-spin>
    </a-drawer>

    <a-modal
      v-model:open="cancelConfirmVisible"
      title="确认取消分享"
      centered
      :confirm-loading="cancelLoading"
      @ok="confirmCancelShare"
      @cancel="cancelConfirmVisible = false"
    >
      <p>
        确定要取消选中的 {{ cancelTargets.length }} 个分享吗？取消后将无法恢复。
      </p>
    </a-modal>
  </div>
</template>

<style scoped lang="less">
.share-page {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.share-header {
  align-items: center;
}

.share-search {
  width: 220px;
}

.icon-button {
  min-width: 36px;
  padding-inline: 10px;
}

.share-panel {
  display: flex;
  flex-direction: column;
  min-height: calc(100vh - 190px);
  padding: 0;
  overflow: hidden;
  border-radius: 12px;
  border: 1px solid rgba(15, 23, 42, 0.08);
  background: #fff;
  box-shadow: 0 1px 3px rgba(15, 23, 42, 0.06);
}

.share-summary {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 12px 16px 10px;
  color: #475569;
  font-size: 13px;
  border-bottom: 1px solid rgba(15, 23, 42, 0.06);
  background: #fff;
}

.share-summary-tip {
  color: #94a3b8;
}

.share-name-cell {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 0;
}

.share-link-icon {
  width: 24px;
  height: 24px;
  display: grid;
  place-items: center;
  flex: 0 0 auto;
  color: #5165ff;
  background: rgba(81, 101, 255, 0.08);
  border-radius: 999px;
}

.share-name-text {
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.share-more-btn {
  width: 32px;
  height: 32px;
  padding: 0;
  border-radius: 8px;
  background: transparent;
  color: #64748b;
}

:deep(.ant-table-wrapper) {
  padding: 0 8px 8px;
}

:deep(.ant-table-thead > tr > th) {
  color: rgba(15, 23, 42, 0.55);
  font-size: 12px;
  font-weight: 600;
  background: transparent;
  border-bottom: 1px solid rgba(15, 23, 42, 0.06);
}

:deep(.ant-table-tbody > tr > td) {
  padding-top: 8px;
  padding-bottom: 8px;
  border-bottom: 1px solid rgba(15, 23, 42, 0.05);
}

:deep(.ant-table-tbody > tr:hover > td) {
  background: rgba(22, 119, 255, 0.03) !important;
}

.danger-menu-item {
  color: #ef4444;
}

.batch-toolbar {
  position: fixed;
  right: 0;
  bottom: 40px;
  left: 0;
  z-index: 4;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  width: fit-content;
  margin: 0 auto;
  padding: 10px 14px;
  border: 1px solid rgba(15, 23, 42, 0.08);
  border-radius: 12px;
  background: #fff;
  box-shadow: 0 8px 24px rgba(15, 23, 42, 0.08);
}

.batch-summary {
  color: #6366f1;
  font-size: 13px;
  font-weight: 700;
}

.batch-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}
</style>
