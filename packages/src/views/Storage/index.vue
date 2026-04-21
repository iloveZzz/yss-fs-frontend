<script setup lang="ts">
import type { FormInstance } from "ant-design-vue";
import { computed, onMounted, reactive, ref, toRaw, watch } from "vue";
import {
  DatabaseOutlined,
  DeleteOutlined,
  EyeOutlined,
  FilterOutlined,
  InfoCircleOutlined,
  SettingOutlined,
  SyncOutlined,
} from "@ant-design/icons-vue";
import { YButton, YCard } from "@yss-ui/components";
import type {
  StorageFormTemplateDTO,
  StorageSettingDTO,
  StoragePlatformDTO,
  UpsertStorageSettingCommand,
} from "@/api/generated/filesys/schemas";
import { getRefactoredFreeFsWithASubjectMatchJavaStyleLayeredArchitectureApi } from "@/api";
import { anonymousAccount } from "@/constants/anonymousAccount";
import { useThemeStore } from "@/store/theme";
import { customMessage } from "@/utils/message";
import { formatDateTime } from "@/utils/format";

const generatedFilesysApi =
  getRefactoredFreeFsWithASubjectMatchJavaStyleLayeredArchitectureApi();
const themeStore = useThemeStore();

type ModalMode = "create" | "edit" | "view";

type PlatformOption = {
  label: string;
  value: string;
  description: string;
};

type StorageConfigData = Record<string, any>;

interface FormSchemaDetailData {
  formSchema?: StorageSchemaNode;
  formData?: StorageConfigData;
  formDetailOptions?: Record<string, any>;
}

type StorageCardItem = StoragePlatformDTO & {
  config?: StorageConfigData;
  setting?: StorageSettingDTO;
  displayName?: string;
};

interface StorageSchemaNode {
  type?: string
  title?: string
  description?: string
  required?: boolean
  enum?: unknown[]
  default?: unknown
  properties?: Record<string, StorageSchemaNode>
  items?: StorageSchemaNode
  'x-component'?: string
  'x-component-props'?: Record<string, any>
  'x-decorator'?: string
  'x-decorator-props'?: Record<string, any>
  [key: string]: unknown
}

interface RenderField {
  kind: "group" | "field"
  key: string
  path?: string
  title?: string
  description?: string
  required?: boolean
  placeholder?: string
  options?: Array<{ label: string; value: string }>
  inputType?: "input" | "password" | "select" | "switch" | "number" | "textarea"
  gridSpan?: number
  fieldNode?: StorageSchemaNode
}

const fallbackPlatformOptions: PlatformOption[] = [
];

const loading = ref(false);
const detailLoading = ref(false);
const saveLoading = ref(false);
const modalOpen = ref(false);
const modalMode = ref<ModalMode>("create");
const deleteModalOpen = ref(false);
const deleteLoading = ref(false);
const deleteTarget = ref<StorageCardItem | null>(null);
const searchValue = ref("");
const storagePlatforms = ref<StoragePlatformDTO[]>([]);
const templates = ref<StorageFormTemplateDTO[]>([]);
const settings = ref<StorageSettingDTO[]>([]);
const formModel = ref<StorageConfigData>({});
const pendingFormData = ref<StorageConfigData | undefined>();
const activeDetail = reactive<{ detail: FormSchemaDetailData }>({ detail: {} });
const schemaVersion = ref(0);
const configFormRef = ref<FormInstance>();
const isCompactMode = computed(() => themeStore.isCompactMode);
let activeDetailRequestId = 0;
const fieldErrors = reactive<Record<string, string>>({});

const form = reactive({
  id: "",
  platformIdentifier: "",
  remark: "",
  enabled: 1,
});

const platformMap = computed(() => {
  return new Map(storagePlatforms.value.map((item) => [String(item.identifier ?? ""), item]));
});

const platformOptions = computed<PlatformOption[]>(() => {
  const apiOptions = templates.value
    .map((item) => ({
      label: item.name || item.identifier || "",
      value: item.identifier || "",
      description: item.description || "",
    }))
    .filter((item) => item.label && item.value);

  const merged = [...apiOptions];
  fallbackPlatformOptions.forEach((fallback) => {
    if (!merged.some((item) => item.value === fallback.value || item.label === fallback.label)) {
      merged.push(fallback);
    }
  });

  return merged;
});

const storageItems = computed<StorageCardItem[]>(() =>
  settings.value.map((setting) => {
    const platform = platformMap.value.get(String(setting.platformIdentifier ?? ""));
    const config = parseConfigData(setting.configData);
    return {
      ...(platform ?? {}),
      setting,
      config,
      displayName:
        platform?.name ||
        setting.platformIdentifier ||
        setting.id ||
        "未命名平台",
    };
  }),
);

const filteredStorageItems = computed(() => {
  const keyword = searchValue.value.trim().toLowerCase();
  if (!keyword) return storageItems.value;

  return storageItems.value.filter((item) => {
    const mergedText = [
      item.displayName,
      item.identifier,
      item.description,
      item.setting?.remark,
      item.setting?.platformIdentifier,
      item.config?.bucket,
      item.config?.endpoint,
      item.setting?.id,
    ]
      .filter(Boolean)
      .join(" ")
      .toLowerCase();
    return mergedText.includes(keyword);
  });
});

const activeSchema = computed(() => {
  const detail = activeDetail.detail.formSchema;
  return detail?.schema ?? detail ?? {};
});

const detailColumns = computed(() => {
  const detail = activeDetail.detail.formDetailOptions ?? {};
  const rawColumns = Number(detail.maxColumns ?? detail.columns ?? 1);
  return Number.isFinite(rawColumns) && rawColumns > 0 ? rawColumns : 1;
});

const renderFields = computed<RenderField[]>(() => {
  const result: RenderField[] = [];
  walkSchema(activeSchema.value as StorageSchemaNode, "", result);
  return result;
});

const clearFieldErrors = () => {
  Object.keys(fieldErrors).forEach((key) => {
    delete fieldErrors[key];
  });
};

const isEmptyFieldValue = (value: unknown) =>
  value === undefined || value === null || value === "";

const validateDynamicFields = () => {
  clearFieldErrors();

  for (const item of renderFields.value) {
    if (item.kind !== "field" || !item.path || !item.required) continue;

    const value = getValueByPath(formModel.value, item.path);
    if (!isEmptyFieldValue(value)) continue;

    fieldErrors[item.path] = `请填写${item.title || "该字段"}`;
  }

  return Object.keys(fieldErrors).length === 0;
};

const loadStorage = async () => {
  loading.value = true;
  try {
    const [platformResp, settingsResp, templateResp] = await Promise.all([
      generatedFilesysApi.listStoragePlatforms(),
      generatedFilesysApi.listStorageSettings(),
      generatedFilesysApi.listStorageFormTemplates(),
    ]);
    storagePlatforms.value = platformResp.data ?? [];
    settings.value = settingsResp.data ?? [];
    templates.value = templateResp.data ?? [];
  } finally {
    loading.value = false;
  }
};

const clearActiveDetail = () => {
  activeDetail.detail = {};
  formModel.value = {};
  pendingFormData.value = undefined;
  clearFieldErrors();
  schemaVersion.value += 1;
};

const loadActiveDetail = async (identifier?: string) => {
  if (!identifier) {
    clearActiveDetail();
    return;
  }

  const requestId = ++activeDetailRequestId;
  detailLoading.value = true;
  try {
    const detailResp = await generatedFilesysApi.getStorageFormTemplateByIdentifier(identifier);
    const detail = detailResp.data;
    if (!detail) {
      clearActiveDetail();
      return;
    }

    if (requestId !== activeDetailRequestId || form.platformIdentifier !== identifier) return;

    await new Promise<void>((resolve) => {
      window.setTimeout(resolve, 500);
    });

    if (requestId !== activeDetailRequestId || form.platformIdentifier !== identifier) return;

    const templateSchema = (detail.formSchema ?? {}) as {
      schema?: StorageSchemaNode
      initialValues?: StorageConfigData
      detailOptions?: Record<string, any>
      gridDefaults?: Record<string, any>
    };
    const schema = templateSchema.schema ?? (detail.formSchema as StorageSchemaNode | undefined) ?? {};
    const initialValues = mergeDeep(
      normalizeStorageConfigData((templateSchema.initialValues ?? detail.initialValues ?? {}) as StorageConfigData),
      pendingFormData.value ?? {},
    );
    activeDetail.detail = {
      formSchema: schema,
      formData: initialValues,
      formDetailOptions: {
        columns: templateSchema.detailOptions?.maxColumns ?? templateSchema.gridDefaults?.maxColumns ?? 1,
        ...(templateSchema.detailOptions ?? {}),
      },
    };
    formModel.value = { ...initialValues };
    pendingFormData.value = undefined;
    clearFieldErrors();
    schemaVersion.value += 1;
    await configFormRef.value?.clearValidate?.();
  } catch {
    if (requestId === activeDetailRequestId && form.platformIdentifier === identifier) {
      clearActiveDetail();
    }
  } finally {
    if (requestId === activeDetailRequestId) {
      detailLoading.value = false;
    }
  }
};

const parseConfigData = (configData?: string) => {
  if (!configData) return {};
  try {
    return normalizeStorageConfigData(JSON.parse(configData) as StorageConfigData);
  } catch {
    return {};
  }
};

const resetForm = () => {
  form.id = "";
  form.platformIdentifier =
    platformOptions.value.find((item) => item.value === "rustfs")?.value ??
    platformOptions.value.find((item) => item.value === "qiniu")?.value ??
    platformOptions.value[0]?.value ??
    "";
  form.remark = "";
  form.enabled = 0;
  formModel.value = {};
  clearFieldErrors();
};

const fillForm = (record: StorageCardItem, mode: ModalMode) => {
  if (isProtectedStorage(record)) {
    customMessage.info("本地存储配置不支持查看或编辑");
    return;
  }

  const config = record.config ?? parseConfigData(record.setting?.configData);
  modalMode.value = mode;
  form.id = record.setting?.id ?? "";
  form.platformIdentifier = record.setting?.platformIdentifier ?? record.identifier ?? "";
  form.remark = record.setting?.remark ?? "";
  form.enabled = record.setting?.enabled ?? 1;
  formModel.value = { ...config };
  pendingFormData.value = { ...config };
  clearFieldErrors();
  modalOpen.value = true;
};

const openCreate = () => {
  modalMode.value = "create";
  pendingFormData.value = undefined;
  resetForm();
  modalOpen.value = true;
};

const openEdit = (record: StorageCardItem) => {
  fillForm(record, "edit");
};

const openView = (record: StorageCardItem) => {
  fillForm(record, "view");
};

const saveSetting = async () => {
  if (!form.platformIdentifier) {
    customMessage.warning("请选择存储平台");
    return;
  }

  if (!validateDynamicFields()) {
    return;
  }

  saveLoading.value = true;
  try {
    const payload: UpsertStorageSettingCommand = {
      id: form.id || undefined,
      platformIdentifier: form.platformIdentifier,
      remark: form.remark || undefined,
      enabled: form.enabled,
      userId: anonymousAccount.id,
      configData: JSON.stringify(normalizeStorageConfigData(formModel.value ?? {}), null, 2),
    };
    await generatedFilesysApi.upsertStorageSetting(payload);
    customMessage.success("存储配置已保存");
    modalOpen.value = false;
    await loadStorage();
  } finally {
    saveLoading.value = false;
  }
};

const toggleStatus = async (record: StorageCardItem) => {
  if (isProtectedStorage(record)) {
    customMessage.info("本地存储配置不支持停用或启用");
    return;
  }

  const settingId = record.setting?.id;
  const enabled = record.setting?.enabled;
  if (!settingId || enabled === undefined) return;

  const nextEnabled = enabled ? 0 : 1;
  if (nextEnabled === 1) {
    const disableTargets = settings.value.filter(
      (item) => item.id && item.id !== settingId && item.enabled === 1,
    );
    await Promise.all(
      disableTargets.map((item) => generatedFilesysApi.updateStorageSettingStatus(item.id!, 0, {})),
    );
  }

  await generatedFilesysApi.updateStorageSettingStatus(settingId, nextEnabled, {});
  await loadStorage();
};

const openDelete = (record: StorageCardItem) => {
  if (isProtectedStorage(record)) {
    customMessage.info("本地存储配置不支持删除");
    return;
  }

  if (record.setting?.enabled) {
    customMessage.info("已启用的存储不支持删除");
    return;
  }
  deleteTarget.value = record;
  deleteModalOpen.value = true;
};

const confirmDelete = async () => {
  const settingId = deleteTarget.value?.setting?.id;
  if (!settingId) {
    customMessage.warning("请选择要删除的存储配置");
    return;
  }

  if (deleteTarget.value?.setting?.enabled) {
    customMessage.info("已启用的存储不支持删除");
    return;
  }

  deleteLoading.value = true;
  try {
    await generatedFilesysApi.deleteStorageSetting(settingId);
    customMessage.success("存储配置已删除");
    deleteModalOpen.value = false;
    deleteTarget.value = null;
    await loadStorage();
  } finally {
    deleteLoading.value = false;
  }
};

const closeDeleteModal = () => {
  deleteModalOpen.value = false;
  deleteTarget.value = null;
};

const selectedPlatform = computed(() =>
  platformOptions.value.find((item) => item.value === form.platformIdentifier) ??
  platformOptions.value[0],
);

const currentStatus = computed(() => (form.enabled ? "已启用" : "未启用"));

const getStatusTagColor = (enabled?: number) => (enabled ? "green" : "default");

const getStatusLabel = (enabled?: number) => (enabled ? "已启用" : "未启用");

const getToggleLabel = (enabled?: number) => (enabled ? "停用" : "启用");

const getToggleTheme = (enabled?: number) => (enabled ? "danger" : "primary");

const isProtectedStorage = (record: StorageCardItem) =>
  String(record.setting?.platformIdentifier ?? record.identifier ?? "").toLowerCase() === "local";

watch(
  [modalOpen, () => form.platformIdentifier],
  ([visible, identifier]) => {
    if (!visible) {
      clearActiveDetail();
      return;
    }

    void loadActiveDetail(identifier);
  },
  { immediate: false },
);

watch(
  platformOptions,
  (options) => {
    if (
      !modalOpen.value ||
      modalMode.value !== "create" ||
      form.platformIdentifier ||
      options.length === 0
    ) {
      return;
    }

    form.platformIdentifier = options[0].value;
  },
  { immediate: true },
);

onMounted(async () => {
  await loadStorage();
});

function isPlainObject(value: unknown): value is Record<string, any> {
  return !!value && typeof value === "object" && !Array.isArray(value);
}

function cloneValue<T>(value: T): T {
  if (typeof structuredClone === "function") {
    try {
      return structuredClone(isPlainObject(value) || Array.isArray(value) ? toRaw(value as T) : value);
    } catch {
      // Fall through to JSON cloning for proxy objects or unsupported values.
    }
  }
  return JSON.parse(JSON.stringify(value ?? null)) as T;
}

function mergeDeep(base: StorageConfigData, patch: StorageConfigData): StorageConfigData {
  const output = cloneValue(base);
  Object.entries(patch).forEach(([key, value]) => {
    const current = output[key];
    if (isPlainObject(current) && isPlainObject(value)) {
      output[key] = mergeDeep(current, value);
      return;
    }
    output[key] = cloneValue(value);
  });
  return output;
}

function normalizeStorageConfigData(value: StorageConfigData): StorageConfigData {
  if (!isPlainObject(value)) return value;

  const output = cloneValue(value);
  const layout = isPlainObject(output.layout) ? output.layout : undefined;
  const grid = layout && isPlainObject(layout.grid) ? layout.grid : undefined;

  if (!grid) {
    return output;
  }

  const flattened: StorageConfigData = {
    ...grid,
  };

  Object.entries(output).forEach(([key, item]) => {
    if (key === "layout") return;
    if (key === "grid" && isPlainObject(item)) return;
    flattened[key] = item;
  });

  delete flattened.layout;
  delete flattened.grid;
  return flattened;
}

function prettifyKey(key: string) {
  return key
    .replace(/([a-z0-9])([A-Z])/g, "$1 $2")
    .replace(/[-_]/g, " ")
    .trim()
    .replace(/^\w/, (match) => match.toUpperCase());
}

function normalizeOptions(node: StorageSchemaNode): Array<{ label: string; value: string }> {
  const enumValues = Array.isArray(node.enum) ? node.enum : [];
  if (enumValues.length > 0) {
    return enumValues.map((item) => {
      if (isPlainObject(item)) {
        const rawValue = item.value ?? item.label ?? item.name ?? item.title ?? JSON.stringify(item);
        return {
          label: String(item.label ?? item.name ?? item.title ?? rawValue),
          value: String(rawValue),
        };
      }
      return { label: String(item), value: String(item) };
    });
  }

  const componentProps = node["x-component-props"];
  if (isPlainObject(componentProps) && Array.isArray(componentProps.options)) {
    return componentProps.options.map((item) => {
      if (isPlainObject(item)) {
        const rawValue = item.value ?? item.label ?? item.name ?? item.title ?? JSON.stringify(item);
        return {
          label: String(item.label ?? item.name ?? item.title ?? rawValue),
          value: String(rawValue),
        };
      }
      return { label: String(item), value: String(item) };
    });
  }

  return [];
}

function isFieldRequired(node: StorageSchemaNode) {
  return Boolean(
    node.required ||
      (isPlainObject(node["x-decorator-props"]) && Boolean(node["x-decorator-props"].required)) ||
      (isPlainObject(node["x-component-props"]) && Boolean(node["x-component-props"].required)),
  );
}

function resolveInputType(node: StorageSchemaNode): RenderField["inputType"] {
  const component = String(node["x-component"] ?? "").toLowerCase();
  const type = String(node.type ?? "").toLowerCase();
  const options = normalizeOptions(node);

  if (component.includes("textarea") || component.includes("text-area")) return "textarea";
  if (component.includes("password") || type === "password") return "password";
  if (component.includes("switch") || type === "boolean") return "switch";
  if (component.includes("select") || options.length > 0) return "select";
  if (component.includes("number") || type === "number" || type === "integer") return "number";
  return "input";
}

function walkSchema(node: StorageSchemaNode, path: string, target: RenderField[]) {
  const properties = node.properties ?? {};
  const component = String(node["x-component"] ?? "");
  const isGroupHeader = component.toLowerCase().includes("groupheader");
  const hasChildren = Object.keys(properties).length > 0;
  const isTransparentWrapper = String(node.type ?? "").toLowerCase() === "void" && !isGroupHeader;

  if (isGroupHeader) {
    target.push({
      kind: "group",
      key: path || `group-${target.length}`,
      title:
        String(node["x-component-props"]?.title ?? node.title ?? node.description ?? "分组") ||
        "分组",
      description: node.description ? String(node.description) : undefined,
    });
    return;
  }

  if (hasChildren) {
    Object.entries(properties).forEach(([key, child]) => {
      const childIsTransparentWrapper =
        String(child.type ?? "").toLowerCase() === "void" &&
        !String(child["x-component"] ?? "").toLowerCase().includes("groupheader");
      const nextPath = childIsTransparentWrapper ? path : path ? `${path}.${key}` : key;
      walkSchema(child, nextPath, target);
    });
    return;
  }

  if (isTransparentWrapper) {
    return;
  }

  const title = String(node.title ?? prettifyKey(path.split(".").at(-1) ?? path));
  const options = normalizeOptions(node);
  const gridSpan = Number(node["x-decorator-props"]?.gridSpan ?? 1);
  target.push({
    kind: "field",
    key: path || `field-${target.length}`,
    path,
    title,
    description: node.description ? String(node.description) : undefined,
    required: isFieldRequired(node),
    placeholder: String(
      node["x-component-props"]?.placeholder ??
        (resolveInputType(node) === "select"
          ? `请选择${title}`
          : resolveInputType(node) === "switch"
            ? ""
            : `请输入${title}`),
    ),
    options,
    inputType: resolveInputType(node),
    gridSpan,
    fieldNode: node,
  });
}

function getValueByPath(source: StorageConfigData, path?: string): any {
  if (!path) return source;
  return path.split(".").reduce<unknown>((acc, segment) => {
    if (!isPlainObject(acc)) return undefined;
    return acc[segment];
  }, source);
}

function setValueByPath(source: StorageConfigData, path: string, value: unknown) {
  const segments = path.split(".").filter(Boolean);
  if (!segments.length) return source;

  let cursor: StorageConfigData = source;
  segments.forEach((segment, index) => {
    const isLast = index === segments.length - 1;
    if (isLast) {
      cursor[segment] = value;
      return;
    }

    const existing = cursor[segment];
    if (!isPlainObject(existing)) {
      cursor[segment] = {};
    }
    cursor = cursor[segment] as StorageConfigData;
  });

  return source;
}

function updateFieldValue(path: string, value: unknown) {
  if (!formModel.value) {
    formModel.value = {};
  }
  setValueByPath(formModel.value, path, value);
  if (fieldErrors[path]) {
    delete fieldErrors[path];
  }
}

function getNamePath(path?: string) {
  if (!path) return [];
  return path.split(".").filter(Boolean);
}
</script>

<template>
  <div class="storage-page" :class="{ 'is-compact': isCompactMode }">
    <div class="page-toolbar">
      <a-input
        v-model:value="searchValue"
        class="storage-search"
        allow-clear
        placeholder="搜索存储配置..."
      />

      <div class="toolbar-actions">
        <a-button class="icon-btn" type="default">
          <template #icon>
            <FilterOutlined />
          </template>
        </a-button>
        <a-button class="icon-btn" type="default" @click="loadStorage">
          <template #icon>
            <SyncOutlined />
          </template>
        </a-button>
        <YButton theme="primary" @click="openCreate">
          <template #icon>
            <span class="plus-mark">+</span>
          </template>
          添加存储
        </YButton>
      </div>
    </div>

    <div v-if="loading" class="storage-empty">
      <a-spin />
    </div>
    <div v-else class="storage-grid">
      <YCard
        v-for="item in filteredStorageItems"
        :key="item.setting?.id || item.setting?.platformIdentifier || item.displayName"
        class="storage-card"
        :class="{ 'is-enabled': item.setting?.enabled, 'is-disabled': !item.setting?.enabled }"
        :bordered="false"
        :padding="16"
      >
        <div class="storage-top">
          <div class="storage-icon">
            <DatabaseOutlined />
          </div>
          <div class="storage-top-right">
            <a-tag v-if="item.setting?.enabled" color="blue" class="active-badge">
              当前启用
            </a-tag>
            <a-tag :color="getStatusTagColor(item.setting?.enabled)" class="status-tag">
              {{ getStatusLabel(item.setting?.enabled) }}
            </a-tag>
          </div>
        </div>

        <div class="storage-title">
          <h3>{{ item.displayName || "未命名平台" }}</h3>
        </div>

        <p class="storage-desc">
          {{ item.description || item.setting?.remark || "存储平台配置" }}
        </p>

        <div class="storage-meta">
          <div>
            <span>更新时间</span>
            <strong>{{ formatDateTime(item.setting?.updatedAt || item.setting?.createdAt) }}</strong>
          </div>
          <div>
            <span>Bucket</span>
            <strong>{{ item.config?.bucket || "未配置" }}</strong>
          </div>
          <div class="storage-meta-wide">
            <span>Endpoint</span>
            <strong>{{ item.config?.endpoint || "未配置" }}</strong>
          </div>
        </div>

        <div class="storage-actions">
          <YButton
            :disabled="isProtectedStorage(item)"
            :theme="getToggleTheme(item.setting?.enabled)"
            :class="{ 'action-primary': true }"
            @click="toggleStatus(item)"
          >
            {{ getToggleLabel(item.setting?.enabled) }}
          </YButton>
          <YButton class="action-btn" :disabled="isProtectedStorage(item)" @click="openView(item)">
            <template #icon>
              <EyeOutlined />
            </template>
            查看
          </YButton>
          <YButton
            class="action-btn"
            :disabled="!!item.setting?.enabled || isProtectedStorage(item)"
            @click="openEdit(item)"
          >
            <template #icon>
              <SettingOutlined />
            </template>
            编辑
          </YButton>
          <YButton
            class="action-danger"
            :disabled="!!item.setting?.enabled || isProtectedStorage(item)"
            @click="openDelete(item)"
          >
            <template #icon>
              <DeleteOutlined />
            </template>
            删除
          </YButton>
        </div>
      </YCard>
    </div>

    <a-modal
      v-model:open="modalOpen"
      :title="
        modalMode === 'view'
          ? '查看存储平台配置'
          : form.id
            ? '编辑存储平台配置'
            : '添加存储平台配置'
      "
      :width="880"
      :footer="null"
      centered
      destroy-on-close
      wrap-class-name="storage-modal-wrap"
      class="storage-modal"
    >
      <div class="storage-modal-body" :class="{ 'is-compact': isCompactMode }">
        <a-form
          ref="configFormRef"
          :key="`${form.platformIdentifier}-${modalMode}-${schemaVersion}`"
          :model="formModel"
          layout="vertical"
          size="small"
        >
          <div class="modal-header-copy">
            <p>配置您的对象存储平台，支持 MinIO、阿里云 OSS、腾讯云 COS 等</p>
          </div>

          <a-form-item label="选择存储平台" required>
            <a-select
              v-model:value="form.platformIdentifier"
              placeholder="请选择存储平台"
              :options="platformOptions.map((item) => ({ label: item.label, value: item.value }))"
              :disabled="modalMode === 'view'"
              size="small"
            />
          </a-form-item>

          <div class="platform-note">
            <div class="platform-note-label">
              <strong>当前平台</strong>
              <span>{{ selectedPlatform?.description || "请选择平台以查看说明" }}</span>
            </div>
            <a-tag v-if="selectedPlatform?.label" color="blue">
              {{ selectedPlatform.label }}
            </a-tag>
          </div>

          <div class="status-note">
            <span>当前状态</span>
            <a-tag :color="form.enabled ? 'green' : 'default'">{{ currentStatus }}</a-tag>
          </div>

          <div class="schema-shell">
            <div
              v-if="detailLoading"
              class="schema-loading"
              :style="{ minHeight: `${Math.max(220, renderFields.length * 44)}px` }"
            >
              <a-skeleton
                active
                title
                :paragraph="{ rows: Math.max(4, Math.min(8, renderFields.length || 4)) }"
              />
            </div>
            <div
              v-else
              class="schema-grid"
              :style="{ gridTemplateColumns: `repeat(${detailColumns}, minmax(0, 1fr))` }"
            >
              <template v-for="item in renderFields" :key="item.key">
                <div v-if="item.kind === 'group'" class="schema-group">
                  <div class="schema-group__title">{{ item.title }}</div>
                  <div v-if="item.description" class="schema-group__desc">{{ item.description }}</div>
                </div>

                <a-form-item
                  v-else
                  :name="getNamePath(item.path)"
                  :label="item.title"
                  :required="item.required"
                  :validate-status="fieldErrors[item.path || ''] ? 'error' : ''"
                  :help="fieldErrors[item.path || '']"
                  :style="{
                    gridColumn: item.gridSpan && item.gridSpan > 1 ? `span ${Math.min(item.gridSpan, detailColumns)}` : 'auto',
                  }"
                >
                  <a-input
                    v-if="item.inputType === 'input'"
                    :value="String(getValueByPath(formModel, item.path) ?? '')"
                    :placeholder="item.placeholder"
                    :disabled="modalMode === 'view'"
                    size="small"
                    @update:value="(value) => updateFieldValue(item.path || '', value)"
                  />

                  <a-input-password
                    v-else-if="item.inputType === 'password'"
                    :value="String(getValueByPath(formModel, item.path) ?? '')"
                    :placeholder="item.placeholder"
                    :disabled="modalMode === 'view'"
                    size="small"
                    @update:value="(value) => updateFieldValue(item.path || '', value)"
                  />

                  <a-input-number
                    v-else-if="item.inputType === 'number'"
                    :value="getValueByPath(formModel, item.path)"
                    :placeholder="item.placeholder"
                    :disabled="modalMode === 'view'"
                    class="w-full"
                    size="small"
                    @update:value="(value) => updateFieldValue(item.path || '', value)"
                  />

                  <a-select
                    v-else-if="item.inputType === 'select'"
                    :value="getValueByPath(formModel, item.path)"
                    :placeholder="item.placeholder"
                    :options="item.options"
                    :disabled="modalMode === 'view'"
                    size="small"
                    @update:value="(value) => updateFieldValue(item.path || '', value)"
                  />

                  <a-switch
                    v-else-if="item.inputType === 'switch'"
                    :checked="Boolean(getValueByPath(formModel, item.path))"
                    :disabled="modalMode === 'view'"
                    checked-children="开启"
                    un-checked-children="关闭"
                    @update:checked="(value) => updateFieldValue(item.path || '', value)"
                  />

                  <a-textarea
                    v-else-if="item.inputType === 'textarea'"
                    :value="String(getValueByPath(formModel, item.path) ?? '')"
                    :placeholder="item.placeholder"
                    :disabled="modalMode === 'view'"
                    :auto-size="{ minRows: 3, maxRows: 8 }"
                    @update:value="(value) => updateFieldValue(item.path || '', value)"
                  />
                </a-form-item>
              </template>
            </div>
          </div>

          <div class="hint-line">
            <InfoCircleOutlined />
            <span>强烈建议添加备注（如“生产环境”、“测试环境”），便于在切换时快速识别</span>
          </div>

          <a-alert
            class="platform-warning"
            type="warning"
            show-icon
            :message="`您已配置过 ${selectedPlatform?.label || '该平台'}，强烈建议填写备注以便区分！`"
          />

          <div class="modal-footer" :class="{ 'modal-footer-view': modalMode === 'view' }">
            <a-button size="small" @click="modalOpen = false">取消</a-button>
            <YButton
              v-if="modalMode !== 'view'"
              theme="primary"
              :loading="saveLoading"
              @click="saveSetting"
            >
              保存配置
            </YButton>
          </div>
        </a-form>
      </div>
    </a-modal>

    <a-modal
      v-model:open="deleteModalOpen"
      title="确认删除存储配置"
      ok-text="删除"
      cancel-text="取消"
      :confirm-loading="deleteLoading"
      centered
      destroy-on-close
      @ok="confirmDelete"
      @cancel="closeDeleteModal"
    >
      <p class="delete-confirm-text">
        删除后将移除该存储平台配置，相关文件不会被立即删除，但后续操作将无法继续使用该配置。
      </p>
      <a-alert
        v-if="deleteTarget?.setting?.enabled"
        type="warning"
        show-icon
        message="当前配置已启用，不能删除"
      />
      <div v-else class="delete-confirm-meta">
        <div>
          <span>平台</span>
          <strong>{{ deleteTarget?.displayName || "未命名平台" }}</strong>
        </div>
        <div>
          <span>备注</span>
          <strong>{{ deleteTarget?.setting?.remark || "无" }}</strong>
        </div>
      </div>
    </a-modal>
  </div>
</template>

<style scoped lang="less">
.storage-page {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.page-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding-bottom: 16px;
  border-bottom: 1px solid var(--app-border);
}

.storage-search {
  width: 188px;
}

.toolbar-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

.icon-btn {
  width: 40px;
  height: 40px;
  border-radius: 12px;
  color: var(--app-text);
  background: var(--app-surface-strong);
  box-shadow: 0 8px 18px rgba(15, 23, 42, 0.04);
}

.plus-mark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 14px;
  height: 14px;
  font-size: 18px;
  line-height: 1;
}

.storage-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
}

.storage-card {
  min-height: 196px;
  border-radius: 12px;
  border: 1px solid var(--app-border);
  background: linear-gradient(180deg, var(--app-surface-strong), var(--app-surface));
  box-shadow: 0 4px 14px rgba(15, 23, 42, 0.04);
}

.storage-card.is-enabled {
  border-color: color-mix(in srgb, var(--app-accent) 36%, var(--app-border));
  background: linear-gradient(180deg, color-mix(in srgb, var(--app-accent) 4%, var(--app-surface-strong)), var(--app-surface));
  box-shadow: 0 10px 28px rgba(15, 23, 42, 0.08);
}

.storage-card.is-disabled {
  opacity: 0.78;
  background: linear-gradient(180deg, color-mix(in srgb, var(--app-sidebar-soft) 55%, var(--app-surface-strong)), var(--app-surface));
}

.storage-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
}

.storage-top-right {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
  justify-content: flex-end;
}

.storage-icon {
  width: 40px;
  height: 40px;
  display: grid;
  place-items: center;
  border-radius: 10px;
  color: var(--app-text);
  background: var(--app-sidebar-soft);
}

.storage-card.is-enabled .storage-icon {
  color: var(--app-accent);
  background: color-mix(in srgb, var(--app-accent) 12%, var(--app-sidebar-soft));
}

.storage-card.is-disabled .storage-icon {
  color: var(--app-text-secondary);
}

.status-tag {
  margin: 0;
  border-radius: 6px;
  font-weight: 700;
}

.active-badge {
  margin: 0;
  border-radius: 999px;
  font-weight: 700;
}

.storage-card.is-enabled .status-tag {
  box-shadow: 0 0 0 1px color-mix(in srgb, var(--app-accent) 20%, transparent);
}

.storage-title {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 14px;
}

.storage-title h3 {
  margin: 0;
  color: var(--app-text);
  font-size: 16px;
  font-weight: 700;
  line-height: 1.3;
}

.storage-desc {
  margin: 10px 0 0;
  min-height: 48px;
  color: var(--app-text-secondary);
  font-size: 12px;
  line-height: 1.6;
}

.storage-meta {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 8px 12px;
  margin-top: 12px;
}

.storage-meta div {
  min-width: 0;
}

.storage-meta-wide {
  grid-column: 1 / -1;
}

.storage-meta span {
  display: block;
  color: var(--app-text-secondary);
  font-size: 12px;
}

.storage-meta strong {
  display: block;
  margin-top: 4px;
  color: var(--app-text);
  font-size: 13px;
  font-weight: 600;
  word-break: break-all;
}

.storage-actions {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 14px;
  flex-wrap: wrap;
}

.action-primary {
  min-width: 56px;
}

.action-btn,
.action-danger {
  min-width: 92px;
  box-shadow: 0 6px 12px rgba(15, 23, 42, 0.04);
}

.action-danger {
  color: #ef4444;
}

.storage-empty {
  min-height: 240px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.storage-modal :deep(.ant-modal-content) {
  overflow: hidden;
  display: flex;
  flex-direction: column;
  height: 80vh;
  border-radius: 14px;
  background: var(--app-surface-strong);
  box-shadow: 0 24px 60px rgba(15, 23, 42, 0.18);
}

.storage-modal :deep(.ant-modal-body) {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  padding: 20px 22px 18px;
}

.storage-modal-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-height: 0;
}

.modal-header-copy {
  margin-bottom: 14px;
}

.modal-header-copy p {
  margin: 10px 0 0;
  color: var(--app-text-secondary);
  font-size: 13px;
  line-height: 1.5;
}

.storage-form :deep(.ant-form-item) {
  margin-bottom: 12px;
}

.storage-form :deep(.ant-form-item-label > label) {
  color: var(--app-text);
  font-weight: 700;
  font-size: 12px;
}

.storage-form :deep(.ant-form-item-required::before) {
  color: #ef4444;
}

.storage-form :deep(.ant-select-selector),
.storage-form :deep(.ant-input),
.storage-form :deep(.ant-input-number) {
  min-height: 34px;
  border-radius: 8px;
}

.storage-form :deep(.ant-input-affix-wrapper),
.storage-form :deep(.ant-select-selector),
.storage-form :deep(.ant-input-number) {
  border-radius: 8px;
}

.platform-note {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin: 0 0 10px;
  padding: 0 2px;
}

.platform-note-label {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.platform-note-label strong {
  color: var(--app-text);
  font-size: 12px;
  font-weight: 700;
}

.platform-note-label span {
  color: var(--app-text-secondary);
  font-size: 12px;
  line-height: 1.5;
}

.platform-note :deep(.ant-tag) {
  margin-right: 0;
  border-radius: 999px;
  padding-inline: 10px;
  height: 28px;
  display: inline-flex;
  align-items: center;
}

.status-note {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin: 0 0 10px;
  padding: 0 2px;
}

.status-note span {
  color: var(--app-text-secondary);
  font-size: 12px;
}

.schema-grid {
  display: grid;
  gap: 12px;
  flex: 1;
  min-height: 0;
  overflow: auto;
}

.schema-shell {
  position: relative;
  flex: 1;
  min-height: 0;
}

.schema-loading {
  display: flex;
  align-items: flex-start;
  justify-content: center;
  padding: 8px 2px 0;
  height: 100%;
  overflow: auto;
}

.schema-group {
  grid-column: 1 / -1;
  margin-bottom: -2px;
  padding: 10px 12px;
  border: 1px solid var(--app-border);
  border-radius: 10px;
  background: var(--app-sidebar-soft);
}

.schema-group__title {
  color: var(--app-text);
  font-size: 13px;
  font-weight: 700;
}

.schema-group__desc {
  margin-top: 4px;
  color: var(--app-text-secondary);
  font-size: 12px;
  line-height: 1.5;
}

.hint-line {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  margin-top: 2px;
  color: var(--app-accent);
  font-size: 12px;
  line-height: 1.6;
}

.hint-line :deep(svg) {
  flex: none;
  margin-top: 2px;
}

.platform-warning {
  margin-top: 14px;
  border-radius: 10px;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 14px;
  flex: none;
}

.modal-footer :deep(.ant-btn) {
  min-width: 72px;
  height: 36px;
  border-radius: 8px;
}

.storage-page.is-compact .storage-card {
  min-height: 184px;
}

.storage-page.is-compact .storage-desc {
  min-height: 40px;
}

.storage-page.is-compact .storage-modal :deep(.ant-modal-body) {
  padding: 18px 20px 16px;
}

.storage-page.is-compact .storage-form :deep(.ant-form-item) {
  margin-bottom: 10px;
}

.storage-page.is-compact .schema-grid {
  gap: 10px;
}

@media (max-width: 1200px) {
  .storage-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 768px) {
  .page-toolbar {
    flex-direction: column;
    align-items: stretch;
  }

  .toolbar-actions {
    justify-content: flex-end;
  }

  .storage-search {
    width: 100%;
  }

  .storage-grid,
  .storage-meta {
    grid-template-columns: 1fr;
  }

  .platform-note {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>
