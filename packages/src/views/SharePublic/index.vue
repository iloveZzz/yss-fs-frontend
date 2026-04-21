<script setup lang="ts">
import { computed, onMounted, ref, watch } from "vue";
import { useRoute } from "vue-router";
import type {
  FileRecordDTO,
  FileShareThinDTO,
  VerifyShareCodeCommand,
} from "@/api/generated/filesys/schemas";
import { getRefactoredFreeFsWithASubjectMatchJavaStyleLayeredArchitectureApi } from "@/api";
import { customMessage } from "@/utils/message";
import { formatBytes, formatDateTime } from "@/utils/format";

const generatedFilesysApi = getRefactoredFreeFsWithASubjectMatchJavaStyleLayeredArchitectureApi();
const route = useRoute();
const loading = ref(false);
const shareInfo = ref<FileShareThinDTO | null>(null);
const shareFiles = ref<FileRecordDTO[]>([]);
const accessRecords = ref<any[]>([]);
const inputShareCode = ref("");
const verified = ref(false);
const shareId = computed(() => String(route.params.shareId || ""));

const loadShare = async () => {
  if (!shareId.value) return;
  loading.value = true;
  try {
    const shareResp = await generatedFilesysApi.getShareInfo(shareId.value);
    shareInfo.value = shareResp.data ?? null;
    if (!shareInfo.value?.hasCheckCode || verified.value || inputShareCode.value) {
      await loadFiles();
    }
  } finally {
    loading.value = false;
  }
};

const loadFiles = async () => {
  if (!shareId.value) return;
  const [filesResp, accessResp] = await Promise.all([
    generatedFilesysApi.listShareFiles(shareId.value, {
      shareCode: inputShareCode.value || undefined,
    }),
    generatedFilesysApi.listAccessRecords(shareId.value),
  ]);
  shareFiles.value = filesResp.data ?? [];
  accessRecords.value = accessResp.data ?? [];
};

const verifyCode = async () => {
  if (!shareId.value || !inputShareCode.value) {
    customMessage.warning("请输入提取码");
    return;
  }
  const payload: VerifyShareCodeCommand = {
    shareId: shareId.value,
    shareCode: inputShareCode.value,
  };
  const resp = await generatedFilesysApi.verifyShareCode(shareId.value, payload);
  if (resp.data) {
    verified.value = true;
    await generatedFilesysApi.recordAccess(shareId.value, {
      shareId: shareId.value,
    });
    await loadFiles();
  } else {
    customMessage.error(resp.message || "提取码验证失败");
  }
};

onMounted(async () => {
  await loadShare();
});

watch(shareId, async (value) => {
  if (value) await loadShare();
});
</script>

<template>
  <div class="public-page">
    <a-card class="workspace-panel" :bordered="false">
      <a-page-header title="公开分享" :sub-title="shareId" />
      <a-spin :spinning="loading">
        <a-descriptions bordered :column="1" size="small">
          <a-descriptions-item label="名称">{{ shareInfo?.shareName || "-" }}</a-descriptions-item>
          <a-descriptions-item label="文件数">{{ shareInfo?.fileCount || 0 }}</a-descriptions-item>
          <a-descriptions-item label="浏览次数">{{ shareInfo?.viewCount || 0 }}</a-descriptions-item>
          <a-descriptions-item label="下载次数">{{ shareInfo?.downloadCount || 0 }}</a-descriptions-item>
          <a-descriptions-item label="过期">{{ shareInfo?.isExpire ? "已过期" : "未过期" }}</a-descriptions-item>
        </a-descriptions>

        <a-space v-if="shareInfo?.hasCheckCode" direction="vertical" style="width: 100%; margin-top: 16px">
          <a-input v-model:value="inputShareCode" placeholder="提取码" />
          <a-button type="primary" @click="verifyCode">验证提取码</a-button>
        </a-space>

        <div style="margin-top: 24px">
          <h3>文件列表</h3>
          <a-table :data-source="shareFiles" :pagination="false" row-key="fileId" size="small">
            <a-table-column title="名称" data-index="displayName" />
            <a-table-column title="类型" width="100">
              <template #default="{ record }">
                <a-tag>{{ record.isDir ? '目录' : '文件' }}</a-tag>
              </template>
            </a-table-column>
            <a-table-column title="大小" width="120">
              <template #default="{ record }">{{ formatBytes(record.size) }}</template>
            </a-table-column>
            <a-table-column title="更新时间" width="180">
              <template #default="{ record }">{{ formatDateTime(record.updateTime) }}</template>
            </a-table-column>
          </a-table>
        </div>

        <div style="margin-top: 24px">
          <h3>访问记录</h3>
          <a-table :data-source="accessRecords" :pagination="false" row-key="id" size="small">
            <a-table-column title="时间" width="180">
              <template #default="{ record }">{{ formatDateTime(record.accessTime) }}</template>
            </a-table-column>
            <a-table-column title="IP" data-index="accessIp" />
            <a-table-column title="浏览器" data-index="browser" />
            <a-table-column title="系统" data-index="os" />
          </a-table>
        </div>
      </a-spin>
    </a-card>
  </div>
</template>

<style scoped lang="less">
.public-page {
  min-height: 100vh;
  padding: 24px;
  background: var(--app-bg);
}
</style>
