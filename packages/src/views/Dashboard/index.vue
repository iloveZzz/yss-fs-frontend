<script setup lang="ts">
import { computed, onMounted, ref } from "vue";
import { YEcharts, YCard, YButton } from "@yss-ui/components";
import {
  AppstoreOutlined,
  ArrowRightOutlined,
  AudioOutlined,
  DatabaseOutlined,
  FileTextOutlined,
  PictureOutlined,
  PlayCircleOutlined,
} from "@ant-design/icons-vue";
import type { FileHomeDTO, FileRecordDTO } from "@/api/generated/filesys/schemas";
import { getRefactoredFreeFsWithASubjectMatchJavaStyleLayeredArchitectureApi } from "@/api";
import { useCapacityStore } from "@/store";
import { formatBytes, formatDateTime } from "@/utils/format";

const generatedFilesysApi = getRefactoredFreeFsWithASubjectMatchJavaStyleLayeredArchitectureApi();
const loading = ref(false);
const home = ref<FileHomeDTO>({});
const recentFiles = ref<FileRecordDTO[]>([]);
const capacityStore = useCapacityStore();

const loadDashboard = async () => {
  loading.value = true;
  try {
    const [homeResp, fileResp] = await Promise.all([
      generatedFilesysApi.getFileHomeStats(),
      generatedFilesysApi.search({
        pageNo: 1,
        pageSize: 8,
      }),
    ]);

    home.value = homeResp.data ?? {};
    recentFiles.value = fileResp.data ?? [];
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  void capacityStore.loadCapacity();
  void loadDashboard();
});

const usageBuckets = computed(() => {
  const fallback = [
    { label: "文档", usedBytes: 0 },
    { label: "图片", usedBytes: 0 },
    { label: "视频", usedBytes: 0 },
    { label: "音频", usedBytes: 0 },
    { label: "其他", usedBytes: 0 },
  ];
  const buckets = (home.value.usedBytes ?? []).slice(0, 5);
  return fallback.map((item, index) => buckets[index] ?? item);
});

const topCards = computed(() => [
  {
    label: "文档",
    icon: FileTextOutlined,
    value: formatBytes(usageBuckets.value[0]?.usedBytes ?? 0),
    hint: "文档类文件",
    tone: "tone-doc",
  },
  {
    label: "图片",
    icon: PictureOutlined,
    value: formatBytes(usageBuckets.value[1]?.usedBytes ?? 0),
    hint: "图片类文件",
    tone: "tone-image",
  },
  {
    label: "视频",
    icon: PlayCircleOutlined,
    value: formatBytes(usageBuckets.value[2]?.usedBytes ?? 0),
    hint: "视频类文件",
    tone: "tone-video",
  },
  {
    label: "音频",
    icon: AudioOutlined,
    value: formatBytes(usageBuckets.value[3]?.usedBytes ?? 0),
    hint: "音频类文件",
    tone: "tone-audio",
  },
  {
    label: "其他",
    icon: AppstoreOutlined,
    value: formatBytes(usageBuckets.value[4]?.usedBytes ?? 0),
    hint: "其它资源",
    tone: "tone-other",
  },
]);

const capacityPercent = computed(() => capacityStore.percent);
const capacitySummary = computed(() => {
  const capacity = capacityStore.capacity;
  if (!capacity) return "未获取到容量信息";
  return `当前存储池已使用 ${capacityStore.formatBytes(capacity.usedBytes)} / ${capacityStore.formatBytes(capacity.totalBytes)}。`;
});

const chartOption = computed(() => ({
  tooltip: {
    trigger: "axis",
    backgroundColor: "#fff",
    borderColor: "rgba(15, 23, 42, 0.08)",
    borderWidth: 1,
    textStyle: {
      color: "#0f172a",
    },
    extraCssText: "box-shadow: 0 8px 24px rgba(15, 23, 42, 0.12); border-radius: 8px;",
  },
  grid: {
    left: 8,
    right: 8,
    top: 24,
    bottom: 0,
    containLabel: true,
  },
  xAxis: {
    type: "category",
    boundaryGap: false,
    data: usageBuckets.value.map((item) => item.label),
    axisLine: { lineStyle: { color: "rgba(15, 23, 42, 0.12)" } },
    axisTick: { show: false },
    axisLabel: { color: "rgba(15, 23, 42, 0.55)" },
  },
  yAxis: {
    type: "value",
    splitLine: {
      lineStyle: {
        color: "rgba(15, 23, 42, 0.06)",
      },
    },
    axisLabel: {
      color: "rgba(15, 23, 42, 0.45)",
      formatter: (value: number) => formatBytes(value),
    },
  },
  series: [
    {
      type: "line",
      data: usageBuckets.value.map((item) => item.usedBytes ?? 0),
      smooth: true,
      symbol: "circle",
      symbolSize: 7,
      lineStyle: {
        width: 2.5,
        color: "#1677ff",
      },
      itemStyle: {
        color: "#1677ff",
      },
      areaStyle: {
        color: {
          type: "linear",
          x: 0,
          y: 0,
          x2: 0,
          y2: 1,
          colorStops: [
            { offset: 0, color: "rgba(22, 119, 255, 0.22)" },
            { offset: 1, color: "rgba(22, 119, 255, 0.03)" },
          ],
        },
      },
    },
  ],
}));
</script>

<template>
  <div class="dashboard-page">
    <section class="dashboard-top">
      <div class="top-card-grid">
        <YCard
          v-for="item in topCards"
          :key="item.label"
          class="top-card"
          :class="item.tone"
          :bordered="false"
          :padding="20"
        >
          <div class="top-card-head">
            <span>{{ item.label }}</span>
            <ArrowRightOutlined />
          </div>
          <div class="top-card-body">
            <div class="top-card-value">{{ item.value }}</div>
            <div class="top-card-hint">{{ item.hint }}</div>
            <div class="top-card-art">
              <component :is="item.icon" />
            </div>
          </div>
        </YCard>
      </div>

      <div class="dashboard-side-stack">
        <YCard class="hero-summary" :bordered="false" :padding="24">
          <div class="summary-art">
            <DatabaseOutlined />
          </div>
          <div class="summary-value">{{ formatBytes(home.totalBytes) }}</div>
          <YButton theme="primary" block @click="$router.push('/storage')">管理存储空间</YButton>
        </YCard>

        <YCard class="capacity-summary-card" :bordered="false" :padding="20">
          <div class="capacity-summary-head">
            <div>
              <h3>容量使用</h3>
              <p>工作台实时展示当前存储池容量占用。</p>
            </div>
            <strong>{{ capacityStore.loading ? "--" : `${capacityPercent}%` }}</strong>
          </div>
          <a-progress :percent="capacityPercent" :show-info="false" />
          <div class="capacity-summary-text">
            {{ capacityStore.loading ? "正在获取存储容量信息..." : capacitySummary }}
          </div>
        </YCard>
      </div>
    </section>

    <section class="dashboard-section">
      <YCard class="chart-card" :bordered="false" :padding="18">
        <template #title>
          <div class="section-heading-inline">
            <div>
              <h2>存储增长</h2>
            </div>
            <div class="chart-toolbar">
              <YButton>近 3 个月</YButton>
              <YButton>近 30 天</YButton>
              <YButton theme="primary">近 7 天</YButton>
              <a-select
                class="chart-unit"
                size="middle"
                value="MB"
                :options="[{ label: 'MB', value: 'MB' }]"
              />
            </div>
          </div>
        </template>
        <YEcharts :options="chartOption" height="320px" autoresize />
      </YCard>

    </section>

    <section class="dashboard-section">
      <YCard class="table-card" :bordered="false" :padding="18">
        <template #title>
          <div class="section-heading-inline">
            <div>
              <h2>最近文件</h2>
            </div>
            <YButton theme="primary" @click="$router.push('/files')">文件管理</YButton>
          </div>
        </template>

        <a-table
          :data-source="recentFiles"
          :pagination="false"
          :loading="loading"
          row-key="fileId"
          size="small"
        >
          <a-table-column title="名称" data-index="displayName" />
          <a-table-column title="类型" width="120">
            <template #default="{ record }">
              <a-tag color="blue">{{ record.isDir ? "目录" : "文件" }}</a-tag>
            </template>
          </a-table-column>
          <a-table-column title="大小" width="140">
            <template #default="{ record }">{{ formatBytes(record.size) }}</template>
          </a-table-column>
          <a-table-column title="更新时间" width="180">
            <template #default="{ record }">{{ formatDateTime(record.updateTime) }}</template>
          </a-table-column>
        </a-table>
      </YCard>
    </section>
  </div>
</template>

<style scoped lang="less">
.dashboard-page {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.dashboard-top {
  display: grid;
  grid-template-columns: minmax(0, 1.8fr) minmax(320px, 0.62fr);
  gap: 14px;
}

.dashboard-side-stack {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.top-card-grid {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 12px;
}

.top-card,
.hero-summary,
.capacity-summary-card,
.chart-card,
.side-card,
.table-card {
  border-radius: 12px;
  background: #fff;
  border: 1px solid rgba(15, 23, 42, 0.08);
  box-shadow: 0 1px 3px rgba(15, 23, 42, 0.06);
}

.top-card {
  position: relative;
  min-height: 192px;
  overflow: hidden;
}

.top-card-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: #0f172a;
  font-size: 13px;
  font-weight: 700;
}

.top-card-body {
  position: relative;
  height: 124px;
  margin-top: 12px;
}

.top-card-value {
  position: relative;
  z-index: 1;
  margin-top: 4px;
  color: #1677ff;
  font-size: 24px;
  font-weight: 700;
  letter-spacing: -0.04em;
}

.top-card-hint {
  position: relative;
  z-index: 1;
  margin-top: 6px;
  color: rgba(15, 23, 42, 0.55);
  font-size: 12px;
}

.top-card-art {
  position: absolute;
  right: 8px;
  bottom: 0;
  color: rgba(22, 119, 255, 0.16);
  font-size: 62px;
  line-height: 1;
}

.top-card.tone-doc {
  border-top: 3px solid rgba(22, 119, 255, 0.35);
}

.top-card.tone-image {
  border-top: 3px solid rgba(14, 165, 233, 0.35);
}

.top-card.tone-video {
  border-top: 3px solid rgba(99, 102, 241, 0.35);
}

.top-card.tone-audio {
  border-top: 3px solid rgba(168, 85, 247, 0.35);
}

.top-card.tone-other {
  border-top: 3px solid rgba(100, 116, 139, 0.28);
}

.hero-summary {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  border: 1px solid rgba(99, 102, 241, 0.12);
  text-align: center;
}

.capacity-summary-card {
  display: flex;
  flex-direction: column;
  gap: 14px;
  border: 1px solid rgba(99, 102, 241, 0.12);
}

.capacity-summary-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
}

.capacity-summary-head h3 {
  margin: 0;
  color: #0f172a;
  font-size: 16px;
  font-weight: 700;
}

.capacity-summary-head p {
  margin: 4px 0 0;
  color: var(--color-primary);
  font-size: 12px;
}

.capacity-summary-head strong {
  color: #1677ff;
  font-size: 28px;
  font-weight: 800;
  letter-spacing: -0.04em;
}

.capacity-summary-text {
  color: #1677ff;
  font-size: 13px;
  line-height: 1.7;
}

.summary-art {
  width: 96px;
  height: 96px;
  display: grid;
  place-items: center;
  margin-top: 6px;
  border-radius: 50%;
  color: #6366f1;
  font-size: 38px;
  background: rgba(22, 119, 255, 0.08);
}

.summary-value {
  margin-top: 14px;
  color: #1677ff;
  font-size: 28px;
  font-weight: 700;
  letter-spacing: -0.04em;
}

.summary-caption {
  color: var(--app-text-secondary);
  font-size: 13px;
}

.summary-flag {
  margin: 18px 0 20px;
  color: var(--app-text-secondary);
  font-size: 12px;
}

.dashboard-section {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.section-heading-inline {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.section-heading-inline h2,
.side-card-title {
  margin: 0;
  font-size: 16px;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.section-heading-inline p {
  margin: 4px 0 0;
  color: var(--app-text-secondary);
  font-size: 13px;
}

.chart-toolbar {
  display: flex;
  align-items: center;
  gap: 8px;
}

.chart-unit {
  width: 78px;
}

.dashboard-subgrid {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(300px, 0.52fr);
  gap: 16px;
}

.open-source-desc {
  margin: 6px 0 12px;
  color: var(--app-text-secondary);
  line-height: 1.8;
}

.open-source-links {
  display: grid;
  gap: 12px;
}

.meta-list {
  display: grid;
  gap: 12px;
  margin-top: 6px;
}

.meta-row {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  padding: 10px 12px;
  border-radius: 12px;
  background: rgba(22, 119, 255, 0.04);
}

.meta-row span {
  color: var(--app-text-secondary);
}

.meta-row strong {
  color: #0f172a;
}

:deep(.yss-button) {
  min-width: 84px;
}

@media (max-width: 1200px) {
  .dashboard-top,
  .dashboard-subgrid {
    grid-template-columns: 1fr;
  }

  .top-card-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 768px) {
  .top-card-grid {
    grid-template-columns: 1fr;
  }

  .chart-toolbar {
    flex-wrap: wrap;
  }
}
</style>
