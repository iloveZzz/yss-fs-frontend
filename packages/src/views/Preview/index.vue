<script setup lang="ts">
import { computed, onMounted, ref, watch } from "vue";
import { useRoute } from "vue-router";
import { getRefactoredFreeFsWithASubjectMatchJavaStyleLayeredArchitectureApi } from "@/api";
import type { FilePreviewDTO } from "@/api/generated/filesys/schemas";
import { formatBytes } from "@/utils/format";

const generatedFilesysApi = getRefactoredFreeFsWithASubjectMatchJavaStyleLayeredArchitectureApi();
const route = useRoute();
const loading = ref(false);
const previewData = ref<FilePreviewDTO>({} as FilePreviewDTO);

const fileId = computed(() => String(route.params.fileId || ""));

const loadPreview = async () => {
  if (!fileId.value) return;
  loading.value = true;
  try {
    const tokenResp = await generatedFilesysApi.issueFilePreviewToken(fileId.value);
    const token = tokenResp.data;
    if (!token) {
      previewData.value = {} as FilePreviewDTO;
      return;
    }
    const resp = await generatedFilesysApi.getFilePreviewInfo(fileId.value, {
      previewToken: token,
    });
    previewData.value = resp.data ?? ({} as FilePreviewDTO);
  } finally {
    loading.value = false;
  }
};

watch(fileId, async (value) => {
  if (value) await loadPreview();
});

onMounted(async () => {
  await loadPreview();
});
</script>

<template>
  <div class="preview-page">
    <a-card class="workspace-panel" :bordered="false">
      <a-space direction="vertical" style="width: 100%">
        <a-page-header title="文件预览" :sub-title="fileId" />
        <a-spin :spinning="loading">
          <a-descriptions bordered :column="1" size="small">
            <a-descriptions-item label="文件ID">{{ previewData.fileId || fileId }}</a-descriptions-item>
            <a-descriptions-item label="文件名">{{ previewData.fileName || "-" }}</a-descriptions-item>
            <a-descriptions-item label="类型">{{ previewData.previewType || "-" }}</a-descriptions-item>
            <a-descriptions-item label="大小">{{ formatBytes((previewData.fileSize as number) || undefined) }}</a-descriptions-item>
            <a-descriptions-item label="流式地址">{{ previewData.streamUrl || "-" }}</a-descriptions-item>
          </a-descriptions>
        </a-spin>
      </a-space>
    </a-card>
  </div>
</template>

<style scoped lang="less">
.preview-page {
  min-height: 100vh;
  padding: 24px;
  background: var(--app-bg);
}
</style>
