<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, reactive, ref, watch } from "vue";
import { useRoute, useRouter } from "vue-router";
import {
  CaretRightOutlined,
  CheckOutlined,
  DeleteOutlined,
  DownloadOutlined,
  EditOutlined,
  EyeOutlined,
  FileOutlined,
  FolderAddOutlined,
  FolderOutlined,
  HomeOutlined,
  HeartOutlined,
  MoreOutlined,
  ReloadOutlined,
  ShareAltOutlined,
  SwapOutlined,
  UploadOutlined,
} from "@ant-design/icons-vue";
import { YButton, YCard } from "@yss-ui/components";
import type {
  CreateDirectoryCommand,
  CreateShareCommand,
  FavoriteFilesCommand,
  FileRecordDTO,
  FileShareDTO,
  PermanentlyDeleteRecycleCommand,
  RenameFileCommand,
  StorageSettingDTO,
} from "@/api/generated/filesys/schemas";
import { getRefactoredFreeFsWithASubjectMatchJavaStyleLayeredArchitectureApi } from "@/api";
import {
  moveToRecycleFiles,
  permanentlyDeleteRecycleFiles,
} from "@/api/filesys-commands";
import { anonymousAccount } from "@/constants/anonymousAccount";
import { customMessage } from "@/utils/message";
import { formatBytes, formatDateTime } from "@/utils/format";
import { useTransferStore } from "@/store";
import { pickDefaultStorageSettingId } from "@/utils/storage";

type ViewMode = "files" | "recycle";
type UploadStatus = "pending" | "uploading" | "success" | "error";

interface UploadQueueItem {
  id: string;
  name: string;
  size: number;
  file: File;
  status: UploadStatus;
  progress: number;
  message?: string;
  taskId?: string;
}

interface SharePreviewFile {
  fileId: string;
  fileName: string;
  fileSize?: string;
  fileKind?: "folder" | "image" | "pdf" | "text" | "archive" | "sheet" | "file";
}

const MAX_UPLOAD_FILES = 10;

const router = useRouter();
const route = useRoute();
const loading = ref(false);
const mode = ref<ViewMode>(route.path === "/recycle" ? "recycle" : "files");
const files = ref<FileRecordDTO[]>([]);
const recycleFiles = ref<FileRecordDTO[]>([]);
const breadcrumb = ref<FileRecordDTO[]>([]);
const storageSettings = ref<StorageSettingDTO[]>([]);
const selectedRowKeys = ref<string[]>([]);
const filePageNo = ref(1);
const filePageSize = ref(20);
const fileTotal = ref(0);
const recyclePageNo = ref(1);
const recyclePageSize = ref(20);
const recycleTotal = ref(0);
const detailVisible = ref(false);
const detailLoading = ref(false);
const currentDetail = ref<FileRecordDTO | null>(null);
const createVisible = ref(false);
const uploadVisible = ref(false);
const renameVisible = ref(false);
const downloadLoading = ref(false);
const recycleActionLoading = ref(false);
const deleteDialogVisible = ref(false);
const deleteActionLoading = ref(false);
const deleteTarget = ref<FileRecordDTO | null>(null);
const renameTarget = ref<FileRecordDTO | null>(null);
const uploadInput = ref<HTMLInputElement | null>(null);
const uploadQueue = ref<UploadQueueItem[]>([]);
const uploadRunning = ref(false);
const uploadSummary = ref<string>("");
const transferStore = useTransferStore();
const moveVisible = ref(false);
const moveLoading = ref(false);
const moveTargets = ref<FileRecordDTO[]>([]);
const moveFolders = ref<FileRecordDTO[]>([]);
const moveBreadcrumb = ref<FileRecordDTO[]>([]);
const moveCurrentParentId = ref<string | undefined>(undefined);
const moveSelectedFolderId = ref<string | undefined>(undefined);
const moveLoadingFolders = ref(false);
const moveFolderPathCache = ref(new Map<string, string[]>());
const shareVisible = ref(false);
const shareStage = ref<"form" | "result">("form");
const shareLoading = ref(false);
const shareCreated = ref<FileShareDTO | null>(null);
const shareFiles = ref<SharePreviewFile[]>([]);
const shareForm = reactive({
  expireType: 1,
  expireTime: "",
  shareType: "PUBLIC",
  permissions: ["preview"],
  maxViewCountMode: "unlimited",
  maxDownloadCountMode: "unlimited",
  maxViewCount: 0,
  maxDownloadCount: 0,
  shareName: "",
});
const createForm = reactive({
  folderName: "",
  storageSettingId: "",
});
const renameForm = reactive({
  fileName: "",
});
const contextMenuVisible = ref(false);
const contextMenuX = ref(0);
const contextMenuY = ref(0);
const contextMenuTarget = ref<FileRecordDTO | null>(null);

const currentParentId = ref<string | undefined>(undefined);
const tableAreaRef = ref<HTMLDivElement>();
const rowClickTimer = ref<number | null>(null);
const uploadRefreshTimer = ref<number | null>(null);
const generatedFilesysApi = getRefactoredFreeFsWithASubjectMatchJavaStyleLayeredArchitectureApi();
const { getDirectoryTreePath } = generatedFilesysApi;


const getPathFileIds = async (fileId: string) => {
  const cached = moveFolderPathCache.value.get(fileId);
  if (cached) return cached;
  const resp = await getDirectoryTreePath(fileId);
  const pathIds = (resp.data ?? [])
    .map((item) => item.fileId)
    .filter((id): id is string => !!id);
  const nextCache = new Map(moveFolderPathCache.value);
  nextCache.set(fileId, pathIds);
  moveFolderPathCache.value = nextCache;
  return pathIds;
};

const getSelectedFolderIds = () =>
  moveTargets.value
    .filter((item) => item.isDir && !!item.fileId)
    .map((item) => item.fileId as string);

const tableData = computed(() => {
  const folderItems = files.value.filter((item) => item.isDir);
  const fileItems = files.value.filter((item) => !item.isDir);
  return [...folderItems, ...fileItems].sort((left, right) => {
    const leftRank = left.isDir ? 0 : 1;
    const rightRank = right.isDir ? 0 : 1;
    if (leftRank !== rightRank) return leftRank - rightRank;
    return (left.displayName || left.originalName || "").localeCompare(
      right.displayName || right.originalName || "",
      "zh-CN",
    );
  });
});

const selectedRows = computed(() =>
  tableData.value.filter((item) => item.fileId && selectedRowKeys.value.includes(item.fileId)),
);

const recycleSelectedRows = computed(() =>
  recycleFiles.value.filter((item) => item.fileId && selectedRowKeys.value.includes(item.fileId)),
);

const selectedCount = computed(() => selectedRowKeys.value.length);
const recycleTableLoading = computed(() => loading.value && recycleFiles.value.length === 0);

const rowKey = (record: FileRecordDTO) =>
  record.fileId || record.displayName || record.originalName || "";

const getFileLabel = (record: FileRecordDTO) => record.displayName || record.originalName || record.fileId || "-";

const getFileExt = (record: FileRecordDTO) => {
  if (record.isDir) return "DIR";
  if (record.suffix) return record.suffix.toUpperCase();
  const label = getFileLabel(record);
  const segments = label.split(".");
  return segments.length > 1 ? (segments.at(-1) || "FILE").toUpperCase() : "FILE";
};

const getFileTone = (record: FileRecordDTO) => {
  if (record.isDir) return "folder";
  const ext = (record.suffix || getFileLabel(record).split(".").at(-1) || "").toLowerCase();
  if (["pdf"].includes(ext)) return "pdf";
  if (["png", "jpg", "jpeg", "gif", "webp", "bmp"].includes(ext)) return "image";
  if (["txt", "md", "log"].includes(ext)) return "text";
  if (["zip", "rar", "7z", "tar", "gz", "tgz"].includes(ext)) return "archive";
  if (["xls", "xlsx", "csv"].includes(ext)) return "sheet";
  return "file";
};

const getUploadStatusLabel = (status: UploadStatus) => {
  if (status === "uploading") return "上传中";
  if (status === "success") return "已完成";
  if (status === "error") return "失败";
  return "等待上传";
};

const getSharePreviewInitial = (file: SharePreviewFile) => {
  if (file.fileKind === "pdf") return "PDF";
  if (file.fileKind === "image") return "IMG";
  if (file.fileKind === "archive") return "ZIP";
  if (file.fileKind === "text") return "TXT";
  if (file.fileKind === "sheet") return "XLS";
  return "目录";
};

const getSharePreviewTone = (file: SharePreviewFile) => {
  if (file.fileKind === "pdf") return "pdf";
  if (file.fileKind === "image") return "image";
  if (file.fileKind === "archive") return "archive";
  if (file.fileKind === "text") return "text";
  if (file.fileKind === "sheet") return "sheet";
  return "folder";
};

const shareSelectedFileIds = computed(() =>
  shareFiles.value.map((item) => item.fileId).filter((item) => item && !item.startsWith("draft-")),
);

const shareSelectedFileCount = computed(() => {
  const count = shareFiles.value.length;
  return count > 0 ? count : 0;
});

const shareSelectedFilePreview = computed(() => shareFiles.value.slice(0, 3));
const sharePreviewSingle = computed(() => shareFiles.value.length === 1);
const shareUrl = computed(() => {
  const shareId = shareCreated.value?.shareId;
  if (!shareId) return "";
  return `${window.location.origin}/s/${shareId}`;
});

const shareExpireText = computed(() => {
  const expireTime = shareCreated.value?.expireTime;
  return expireTime ? formatDateTime(expireTime) : "未设置";
});

const createUploadItemId = (file: File) =>
  `${file.name}-${file.size}-${file.lastModified}-${Math.random().toString(36).slice(2, 8)}`;

const appendUploadFiles = (files: File[]) => {
  if (!files.length) return;

  const existingKeys = new Set(
    uploadQueue.value.map((item) => `${item.name}-${item.size}-${item.file.lastModified}`),
  );
  const limitedFiles = files.slice(0, Math.max(MAX_UPLOAD_FILES - uploadQueue.value.length, 0));

  let addedCount = 0;
  limitedFiles.forEach((file) => {
    const key = `${file.name}-${file.size}-${file.lastModified}`;
    if (existingKeys.has(key)) return;
    existingKeys.add(key);
    uploadQueue.value.push({
      id: createUploadItemId(file),
      name: file.name,
      size: file.size,
      file,
      status: "pending",
      progress: 0,
    });
    addedCount += 1;
  });

  if (addedCount === 0) {
    customMessage.info("没有可添加的新文件");
    return;
  }

  if (uploadQueue.value.length > MAX_UPLOAD_FILES) {
    uploadQueue.value = uploadQueue.value.slice(0, MAX_UPLOAD_FILES);
  }

  if (files.length > addedCount) {
    customMessage.warning(`单次最多支持 ${MAX_UPLOAD_FILES} 个文件，超出的已忽略`);
  }

  uploadVisible.value = true;
};

const loadStorageSettings = async () => {
  const resp = await generatedFilesysApi.listStorageSettings();
  storageSettings.value = resp.data ?? [];
  if (!createForm.storageSettingId) {
    createForm.storageSettingId = pickDefaultStorageSettingId(storageSettings.value);
  }
};

const loadMoveFolders = async (parentId?: string) => {
  moveLoadingFolders.value = true;
  try {
    const [fileResp, pathResp] = await Promise.all([
      generatedFilesysApi.search({
        parentId,
        deleted: false,
        favorite: false,
        pageNo: 1,
        pageSize: 100,
      }),
      parentId ? generatedFilesysApi.getDirectoryTreePath(parentId) : Promise.resolve(null),
    ]);
    const selectedFolderIds = new Set(getSelectedFolderIds());
    const currentBreadcrumbIds = (pathResp?.data ?? [])
      .map((item) => item.fileId)
      .filter((id): id is string => !!id);

    const folderCandidates = (fileResp.data ?? []).filter((item) => item.isDir);
    const visibleFolders = await Promise.all(
      folderCandidates.map(async (folder) => {
        if (!folder.fileId) return null;
        if (selectedFolderIds.has(folder.fileId)) return null;

        const pathIds = await getPathFileIds(folder.fileId);
        const isInsideSelectedFolder = pathIds.some((id) => selectedFolderIds.has(id));
        if (isInsideSelectedFolder) return null;

        const isCurrentSelectedAncestor = currentBreadcrumbIds.some((id) => selectedFolderIds.has(id));
        if (isCurrentSelectedAncestor) return null;

        return folder;
      }),
    );

    moveFolders.value = visibleFolders.filter((item): item is FileRecordDTO => !!item);
    moveBreadcrumb.value = pathResp?.data ?? [];
  } finally {
    moveLoadingFolders.value = false;
  }
};

const loadFileData = async () => {
  loading.value = true;
  try {
    const [fileResp, pathResp] = await Promise.all([
      generatedFilesysApi.search({
        parentId: currentParentId.value,
        deleted: false,
        favorite: false,
        pageNo: filePageNo.value,
        pageSize: filePageSize.value,
      }),
      currentParentId.value
        ? generatedFilesysApi.getDirectoryTreePath(currentParentId.value)
        : Promise.resolve(null),
    ]);

    const page = fileResp;
    files.value = page.data ?? [];
    fileTotal.value = page.totalCount ?? 0;
    breadcrumb.value = pathResp?.data ?? [];
  } finally {
    loading.value = false;
  }
};

const loadRecycleData = async () => {
  loading.value = true;
  try {
    const resp = await generatedFilesysApi.listRecycleFiles({
      pageNo: recyclePageNo.value,
      pageSize: recyclePageSize.value,
    });
    const recyclePage = resp;
    recycleFiles.value = recyclePage.data ?? [];
    recycleTotal.value = recyclePage.totalCount ?? 0;
  } finally {
    loading.value = false;
  }
};

const handleFileTableChange = async (pagination: { current?: number; pageSize?: number }) => {
  filePageNo.value = pagination.current || 1;
  filePageSize.value = pagination.pageSize || 20;
  selectedRowKeys.value = [];
  await loadFileData();
};

const reload = async () => {
  selectedRowKeys.value = [];
  if (mode.value === "recycle") {
    await loadRecycleData();
    return;
  }
  await loadStorageSettings();
  await loadFileData();
};

const openDetail = async (record: FileRecordDTO) => {
  if (!record.fileId) return;
  detailVisible.value = true;
  detailLoading.value = true;
  currentDetail.value = record;
  try {
    const resp = await generatedFilesysApi.getFileById(record.fileId);
    currentDetail.value = {
      ...record,
      ...(resp.data ?? {}),
    };
  } finally {
    detailLoading.value = false;
  }
};

const openContextMenu = (event: MouseEvent, record: FileRecordDTO) => {
  if (mode.value !== "files") return;
  event.preventDefault();
  const key = rowKey(record);
  if (key && !selectedRowKeys.value.includes(key)) {
    selectedRowKeys.value = [key];
  }
  contextMenuTarget.value = record;
  contextMenuX.value = Math.min(event.clientX, window.innerWidth - 240);
  contextMenuY.value = Math.min(event.clientY, window.innerHeight - 360);
  contextMenuVisible.value = true;
};

const closeContextMenu = () => {
  contextMenuVisible.value = false;
  contextMenuTarget.value = null;
};

const openMoveModal = (record?: FileRecordDTO) => {
  const target = record ?? contextMenuTarget.value;
  if (!target?.fileId) return;
  moveTargets.value = [target];
  moveCurrentParentId.value = undefined;
  moveSelectedFolderId.value = undefined;
  moveFolderPathCache.value = new Map();
  moveVisible.value = true;
  void loadMoveFolders(undefined);
  closeContextMenu();
};

const openBatchMoveModal = (records: FileRecordDTO[]) => {
  if (!records.length) return;
  moveTargets.value = records;
  moveCurrentParentId.value = undefined;
  moveSelectedFolderId.value = undefined;
  moveFolderPathCache.value = new Map();
  moveVisible.value = true;
  void loadMoveFolders(undefined);
};

const openRenameModal = (record?: FileRecordDTO | null) => {
  const target = record ?? contextMenuTarget.value;
  if (!target?.fileId) return;
  renameTarget.value = target;
  renameForm.fileName = getFileLabel(target);
  renameVisible.value = true;
  closeContextMenu();
};

const recycleRecords = async (records: FileRecordDTO[]) => {
  const fileIds = records
    .map((item) => item.fileId)
    .filter((item): item is string => !!item);
  if (!fileIds.length) {
    customMessage.warning("请先选择文件");
    return;
  }

  await moveToRecycleFiles({ fileIds });
  customMessage.success("已放入回收站");
  selectedRowKeys.value = selectedRowKeys.value.filter((key) => !fileIds.includes(key));
  await reload();
};

const openRecycleAction = async (record?: FileRecordDTO | null) => {
  const target = record ?? contextMenuTarget.value;
  if (!target?.fileId) return;
  await recycleRecords([target]);
  closeContextMenu();
};

const normalizeShareFiles = (records: FileRecordDTO[]): SharePreviewFile[] =>
  records.map((item) => ({
    fileId: item.fileId || item.displayName || item.originalName || `draft-${Math.random().toString(36).slice(2, 8)}`,
    fileName: getFileLabel(item),
    fileSize: item.size ? formatBytes(item.size) : undefined,
    fileKind: item.isDir
      ? "folder"
      : getFileTone(item) === "sheet"
        ? "sheet"
        : getFileTone(item) === "pdf"
          ? "pdf"
          : getFileTone(item) === "image"
            ? "image"
            : getFileTone(item) === "archive"
              ? "archive"
              : getFileTone(item) === "text"
                ? "text"
                : "file",
  }));

const openShareModal = (records: FileRecordDTO[]) => {
  if (!records.length) {
    customMessage.warning("请先选择文件");
    return;
  }
  shareFiles.value = normalizeShareFiles(records);
  shareForm.shareName = getFileLabel(records[0]);
  shareForm.expireType = 1;
  shareForm.expireTime = "";
  shareForm.shareType = "PUBLIC";
  shareForm.permissions = ["preview"];
  shareForm.maxViewCountMode = "unlimited";
  shareForm.maxDownloadCountMode = "unlimited";
  shareForm.maxViewCount = 0;
  shareForm.maxDownloadCount = 0;
  shareVisible.value = true;
  shareStage.value = "form";
  shareCreated.value = null;
};

const recycleSelected = async () => {
  await recycleRecords(selectedRows.value);
};

const createFolder = async () => {
  if (!createForm.folderName || !createForm.storageSettingId) {
    customMessage.warning("请填写文件夹名称并选择存储配置");
    return;
  }

  const payload: CreateDirectoryCommand = {
    folderName: createForm.folderName,
    storageSettingId: createForm.storageSettingId,
    parentId: currentParentId.value,
    userId: anonymousAccount.id,
  };

  await generatedFilesysApi.createDirectory(payload);
  createVisible.value = false;
  createForm.folderName = "";
  await loadFileData();
};

const renameFile = async () => {
  if (!renameTarget.value?.fileId || !renameForm.fileName) return;
  const payload: RenameFileCommand = {
    fileName: renameForm.fileName,
    userId: anonymousAccount.id,
  };
  await generatedFilesysApi.renameFile(renameTarget.value.fileId, payload);
  renameVisible.value = false;
  renameTarget.value = null;
  await loadFileData();
};

const clearRecycle = async () => {
  recycleActionLoading.value = true;
  try {
    await generatedFilesysApi.clearRecycle();
    recyclePageNo.value = 1;
    await loadRecycleData();
  } finally {
    recycleActionLoading.value = false;
  }
};

const restoreRecord = async (record: FileRecordDTO) => {
  if (!record.fileId) return;
  await generatedFilesysApi.restore({ fileIds: [record.fileId], userId: anonymousAccount.id });
  customMessage.success("已恢复");
  selectedRowKeys.value = selectedRowKeys.value.filter((key) => key !== record.fileId);
  await loadRecycleData();
};

const deleteRecord = async (record: FileRecordDTO) => {
  if (!record.fileId) return;
  deleteTarget.value = record;
  deleteDialogVisible.value = true;
};

const openBatchDeleteDialog = () => {
  if (!selectedCount.value) {
    customMessage.warning("请先选择文件");
    return;
  }
  deleteTarget.value = null;
  deleteDialogVisible.value = true;
};

const closeDeleteDialog = () => {
  deleteDialogVisible.value = false;
  deleteTarget.value = null;
};

const confirmDeleteRecord = async () => {
  const fileIds = deleteTarget.value?.fileId
    ? [deleteTarget.value.fileId]
    : recycleSelectedRows.value.map((item) => item.fileId).filter((item): item is string => !!item);
  if (!fileIds.length) return;

  deleteActionLoading.value = true;
  try {
    const payload: PermanentlyDeleteRecycleCommand = {
      fileIds,
      userId: anonymousAccount.id,
    };
      await permanentlyDeleteRecycleFiles(payload);
    customMessage.success("已彻底删除");
    selectedRowKeys.value = selectedRowKeys.value.filter((key) => !fileIds.includes(key));
    closeDeleteDialog();
    await loadRecycleData();
  } finally {
    deleteActionLoading.value = false;
  }
};

const handleRecycleTableChange = async (pagination: { current?: number; pageSize?: number }) => {
  recyclePageNo.value = pagination.current || 1;
  recyclePageSize.value = pagination.pageSize || 20;
  selectedRowKeys.value = [];
  await loadRecycleData();
};

const openPreview = async (record: FileRecordDTO) => {
  if (!record.fileId || record.isDir) return;
  const url = router.resolve({
    path: `/preview/${record.fileId}`,
    query: {
      name: record.displayName,
    },
  }).href;
  window.open(url, "_blank", "noopener,noreferrer");
};

const openDownload = async (record: FileRecordDTO) => {
  if (!record.fileId || record.isDir) return;
  const resp = await generatedFilesysApi.downloadFile(record.fileId);
  const blob =
    resp instanceof Blob ? resp : new Blob([resp as BlobPart], { type: "application/octet-stream" });
  downloadBlob(blob, getFileLabel(record));
};

const downloadBlob = (blob: Blob, fileName: string) => {
  const objectUrl = URL.createObjectURL(blob);
  const anchor = document.createElement("a");
  anchor.href = objectUrl;
  anchor.download = fileName;
  anchor.rel = "noopener noreferrer";
  document.body.appendChild(anchor);
  anchor.click();
  anchor.remove();
  window.setTimeout(() => URL.revokeObjectURL(objectUrl), 1000);
};

const triggerUpload = () => {
  uploadVisible.value = true;
};

const handleUploadPick = (event: Event) => {
  const input = event.target as HTMLInputElement;
  if (!input.files?.length) return;
  appendUploadFiles(Array.from(input.files));
  input.value = "";
};

const openUploadPicker = () => {
  if (uploadRunning.value) {
    customMessage.warning("上传任务进行中，请等待完成");
    return;
  }
  uploadInput.value?.click();
};

const handleUploadDrop = (event: DragEvent) => {
  event.preventDefault();
  if (!event.dataTransfer?.files?.length) return;
  if (uploadRunning.value) {
    customMessage.warning("上传任务进行中，请等待完成");
    return;
  }
  appendUploadFiles(Array.from(event.dataTransfer.files));
};

const clearUploadQueue = () => {
  if (uploadRunning.value) {
    customMessage.warning("上传中不允许清空列表");
    return;
  }
  uploadQueue.value = [];
};

const closeUploadModal = () => {
  uploadVisible.value = false;
  uploadQueue.value = [];
  uploadSummary.value = "";
};

const confirmUploadQueue = async () => {
  if (!uploadQueue.value.length) {
    customMessage.warning("请先选择文件");
    return;
  }

  if (uploadRunning.value) {
    customMessage.warning("文件已在上传队列中");
    return;
  }
  uploadRunning.value = true;
  uploadSummary.value = "";

  try {
    await transferStore.ensureStorageSettingId();
    transferStore.startUploadSession();
    const results = await Promise.allSettled(
      uploadQueue.value.map((item) => transferStore.createTask(item.file, currentParentId.value)),
    );
    const successCount = results.filter((result) => result.status === "fulfilled").length;
    const failureCount = results.length - successCount;
    const firstFailure = results.find(
      (result): result is PromiseRejectedResult => result.status === "rejected",
    );
    const failureReason = firstFailure?.reason instanceof Error
      ? firstFailure.reason.message
      : typeof firstFailure?.reason === "string"
        ? firstFailure.reason
        : "";

    if (failureCount === 0) {
      customMessage.success(`已添加 ${successCount} 个文件到上传列表`);
    } else {
      customMessage.warning(
        failureReason
          ? `已添加 ${successCount} 个文件到上传列表，${failureCount} 个文件失败：${failureReason}`
          : `已添加 ${successCount} 个文件到上传列表，${failureCount} 个文件失败`,
      );
    }

    await loadFileData();
  } catch (error) {
    const message = error instanceof Error ? error.message : "上传失败，请检查存储配置后重试";
    customMessage.error(message);
  } finally {
    uploadRunning.value = false;
    closeUploadModal();
  }
};

const shareSelected = () => {
  if (!selectedRows.value.length) {
    customMessage.warning("请先选择文件");
    return;
  }
  openShareModal(selectedRows.value);
};

const favoriteSelected = async () => {
  if (!selectedRows.value.length) {
    customMessage.warning("请先选择文件");
    return;
  }

  const payload: FavoriteFilesCommand = {
    fileIds: selectedRows.value.map((item) => item.fileId).filter(Boolean) as string[],
    userId: anonymousAccount.id,
  };
  await generatedFilesysApi.favorite(payload);
  customMessage.success("已加入收藏");
  await loadFileData();
};

const shareRecord = (record?: FileRecordDTO | null) => {
  const target = record ?? contextMenuTarget.value;
  if (!target?.fileId) {
    customMessage.warning("请先选择文件");
    return;
  }
  openShareModal([target]);
};

const favoriteRecord = async (record?: FileRecordDTO | null) => {
  const target = record ?? contextMenuTarget.value;
  if (!target?.fileId) {
    customMessage.warning("请先选择文件");
    return;
  }

  await generatedFilesysApi.favorite({ fileIds: [target.fileId], userId: anonymousAccount.id });
  customMessage.success("已加入收藏");
  await loadFileData();
};

const downloadSelected = async () => {
  if (!selectedRows.value.length) {
    customMessage.warning("请先选择文件");
    return;
  }

  if (selectedRows.value.length === 1) {
    await openDownload(selectedRows.value[0]);
    return;
  }

  const fileIds = selectedRows.value
    .filter((item) => !item.isDir)
    .map((item) => item.fileId)
    .filter((item): item is string => !!item);
  if (!fileIds.length) {
    customMessage.warning("已选内容均为目录，暂不支持批量下载");
    return;
  }

  downloadLoading.value = true;
  try {
    const resp = await generatedFilesysApi.downloadFilesBatch(fileIds);
    const blob =
      resp instanceof Blob ? resp : new Blob([resp as BlobPart], { type: "application/zip" });
    downloadBlob(blob, `批量下载-${new Date().toISOString().slice(0, 19).replace(/[:T]/g, "-")}.zip`);
  } finally {
    downloadLoading.value = false;
  }
};

const openFolder = async (record: FileRecordDTO) => {
  if (!record.fileId || !record.isDir) return;
  currentParentId.value = record.fileId;
  filePageNo.value = 1;
  selectedRowKeys.value = [];
  await loadFileData();
};

const copyShareLink = async () => {
  if (!shareUrl.value) return;
  await navigator.clipboard.writeText(shareUrl.value);
  customMessage.success("分享链接已复制");
};

const handleFileUploadComplete = (event: Event) => {
  const detail = (event as CustomEvent<{ parentId?: string } | undefined>).detail;
  if (mode.value !== "files") return;
  if ((detail?.parentId || undefined) !== (currentParentId.value || undefined)) return;

  if (uploadRefreshTimer.value) {
    window.clearTimeout(uploadRefreshTimer.value);
  }

  uploadRefreshTimer.value = window.setTimeout(() => {
    uploadRefreshTimer.value = null;
    void loadFileData();
  }, 200);
};

const createShareLink = async () => {
  const fileIds = shareSelectedFileIds.value;
  if (!fileIds.length) {
    customMessage.warning("请至少选择一个文件");
    return;
  }

  shareLoading.value = true;
  try {
    const payload: CreateShareCommand = {
      shareName: shareForm.shareName || shareFiles.value[0]?.fileName || undefined,
      fileIds,
      needShareCode: true,
      expireType: shareForm.expireType,
      expireTime: shareForm.expireType === 3 ? shareForm.expireTime || undefined : undefined,
      maxViewCount:
        shareForm.maxViewCountMode === "custom" ? shareForm.maxViewCount || undefined : undefined,
      maxDownloadCount:
        shareForm.maxDownloadCountMode === "custom"
          ? shareForm.maxDownloadCount || undefined
          : undefined,
      scope: shareForm.shareType,
      userId: anonymousAccount.id,
    };

    const resp = await generatedFilesysApi.createFileShare(payload);
    shareCreated.value = resp.data ?? null;
    shareStage.value = "result";
    customMessage.success("分享创建成功");
    await loadFileData();
  } finally {
    shareLoading.value = false;
  }
};

const closeShareModal = () => {
  shareVisible.value = false;
  shareStage.value = "form";
  shareCreated.value = null;
  shareFiles.value = [];
  shareForm.expireType = 1;
  shareForm.expireTime = "";
  shareForm.shareType = "PUBLIC";
  shareForm.permissions = ["preview"];
  shareForm.maxViewCountMode = "unlimited";
  shareForm.maxDownloadCountMode = "unlimited";
  shareForm.maxViewCount = 0;
  shareForm.maxDownloadCount = 0;
  shareForm.shareName = "";
};
const tableRowSelection = computed(() =>
  mode.value === "files"
    ? {
        type: "checkbox" as const,
        selectedRowKeys: selectedRowKeys.value,
        onChange: (keys: (string | number)[]) => {
          selectedRowKeys.value = keys.map(String);
        },
        getCheckboxProps: (record: FileRecordDTO) => ({
          disabled: !record.fileId,
        }),
      }
    : undefined,
);

const onTableRow = (record: FileRecordDTO) => ({
  onClick: () => {
    if (mode.value !== "files") return;
    if (rowClickTimer.value) {
      window.clearTimeout(rowClickTimer.value);
      rowClickTimer.value = null;
    }
    rowClickTimer.value = window.setTimeout(() => {
      const key = rowKey(record);
      if (!key) return;
      if (selectedRowKeys.value.includes(key)) {
        selectedRowKeys.value = selectedRowKeys.value.filter((item) => item !== key);
        return;
      }
      selectedRowKeys.value = [...selectedRowKeys.value, key];
      rowClickTimer.value = null;
    }, 180);
  },
  onDblclick: () => {
    if (mode.value !== "files" || !record.isDir) return;
    if (rowClickTimer.value) {
      window.clearTimeout(rowClickTimer.value);
      rowClickTimer.value = null;
    }
    void openFolder(record);
  },
  onContextmenu: (event: MouseEvent) => openContextMenu(event, record),
});

const enterMoveFolder = async (folder: FileRecordDTO) => {
  if (!folder.fileId || !folder.isDir) return;
  moveCurrentParentId.value = folder.fileId;
  moveSelectedFolderId.value = undefined;
  await loadMoveFolders(folder.fileId);
};

const navigateMoveBreadcrumb = async (index: number) => {
  if (index === -1) {
    moveCurrentParentId.value = undefined;
    moveSelectedFolderId.value = undefined;
    await loadMoveFolders(undefined);
    return;
  }
  const target = moveBreadcrumb.value[index];
  if (!target?.fileId) return;
  moveCurrentParentId.value = target.fileId;
  moveSelectedFolderId.value = undefined;
  await loadMoveFolders(target.fileId);
};

const confirmMove = async () => {
  const targetDirId = moveSelectedFolderId.value || moveCurrentParentId.value;
  if (!moveTargets.value.length) return;
  const sameDirectory = moveTargets.value.every((file) => (file.parentId || undefined) === targetDirId);
  if (sameDirectory) {
    customMessage.warning("文件已在当前目录，无需移动");
    return;
  }
  moveLoading.value = true;
  try {
    await Promise.all(
      moveTargets.value.map((file) =>
        generatedFilesysApi.moveFile({
          fileId: file.fileId as string,
          targetParentId: targetDirId,
          userId: anonymousAccount.id,
        }),
      ),
    );
    customMessage.success("移动成功");
    moveVisible.value = false;
    moveTargets.value = [];
    moveSelectedFolderId.value = undefined;
    moveCurrentParentId.value = undefined;
    moveBreadcrumb.value = [];
    moveFolders.value = [];
    selectedRowKeys.value = [];
    await loadFileData();
  } finally {
    moveLoading.value = false;
  }
};

onMounted(async () => {
  window.addEventListener("file-upload-complete", handleFileUploadComplete);
  await reload();
});

onBeforeUnmount(() => {
  window.removeEventListener("file-upload-complete", handleFileUploadComplete);
  if (uploadRefreshTimer.value) {
    window.clearTimeout(uploadRefreshTimer.value);
    uploadRefreshTimer.value = null;
  }
});

watch(
  () => route.path,
  async (path) => {
    mode.value = path === "/recycle" ? "recycle" : "files";
    await reload();
  },
);
</script>

<template>
  <div class="workspace-section file-page">
    <div class="page-header file-page-header">
      <div>
        <h1>{{ mode === "files" ? "全部文件" : "回收站" }}</h1>
        <p v-if="mode === 'files'">目录浏览、重命名、预览、下载、分享和批量操作。</p>
        <p v-else>回收站文件支持恢复和清空。</p>
      </div>
      <div class="page-actions">
        <YButton class="icon-button" @click="reload">
          <ReloadOutlined />
        </YButton>
        <template v-if="mode === 'files'">
          <YButton theme="primary" @click="triggerUpload">
            <UploadOutlined />
            上传文件
          </YButton>
          <YButton class="primary-ghost" @click="createVisible = true">
            <FolderAddOutlined />
            新建文件夹
          </YButton>
        </template>
        <template v-else>
          <YButton theme="danger" @click="clearRecycle">
            <DeleteOutlined />
            清空回收站
          </YButton>
        </template>
      </div>
    </div>

    <YCard class="workspace-panel file-panel" :bordered="false" :padding="0">
      <div class="panel-header">
        <div class="panel-title">
          <span>我的文件</span>
          <span v-if="mode === 'files' && breadcrumb.length" class="panel-path">
            /
            <a @click.prevent="currentParentId = undefined; filePageNo = 1; reload()">全部文件</a>
            <template v-for="item in breadcrumb" :key="item.fileId">
              <span>/</span>
              <a
                @click.prevent="
                  currentParentId = item.fileId;
                  filePageNo = 1;
                  reload();
                "
              >
                {{ item.displayName }}
              </a>
            </template>
          </span>
        </div>
        <div v-if="mode === 'files' && selectedCount > 0" class="panel-selected">
          已选 {{ selectedCount }} 项
        </div>
        <div v-else-if="mode === 'recycle'" class="panel-selected recycle-tip">
          共 {{ recycleTotal }} 项 · 回收站内容保存 7 天，删除后自动清理
        </div>
      </div>

      <template v-if="mode === 'files'">
        <div ref="tableAreaRef" class="table-shell" @click="closeContextMenu" @contextmenu="closeContextMenu">
          <template v-if="tableData.length">
            <a-table
              class="file-table"
              :data-source="tableData"
              :custom-row="onTableRow"
              :row-key="rowKey"
              :row-selection="tableRowSelection"
              :pagination="{
                current: filePageNo,
                pageSize: filePageSize,
                total: fileTotal,
                showSizeChanger: true,
              }"
              size="middle"
              @change="handleFileTableChange"
            >
              <a-table-column title="文件名" :width="640">
                <template #default="{ record }">
                  <div class="file-name-cell">
                    <div class="file-icon" :class="`tone-${getFileTone(record)}`">
                      <FolderOutlined v-if="record.isDir" />
                      <span v-else>{{ getFileExt(record) }}</span>
                    </div>
                    <div class="file-name-meta">
                      <strong>{{ getFileLabel(record) }}</strong>
                      <span v-if="record.isDir">目录</span>
                    </div>
                  </div>
                </template>
              </a-table-column>
              <a-table-column title="大小" width="140">
                <template #default="{ record }">
                  {{ record.isDir ? "-" : formatBytes(record.size) }}
                </template>
              </a-table-column>
              <a-table-column title="修改时间" width="200">
                <template #default="{ record }">{{ formatDateTime(record.updateTime) }}</template>
              </a-table-column>
              <a-table-column title="操作" width="260" fixed="right">
                <template #default="{ record }">
                  <a-space class="row-actions" size="middle">
                    <a-button type="text" size="small" class="row-more" @click.stop="openContextMenu($event, record)">
                      <MoreOutlined />
                    </a-button>
                  </a-space>
                </template>
              </a-table-column>
            </a-table>
          </template>

          <div v-else class="file-empty-state">
            <div class="file-empty-icon">
              <FileOutlined />
            </div>
            <strong>暂无文件</strong>
            <p>上传文件或创建文件夹开始使用</p>
            <div class="file-empty-actions">
              <YButton theme="primary" @click="triggerUpload">
                <UploadOutlined />
                上传文件
              </YButton>
              <YButton class="primary-ghost" @click="createVisible = true">
                <FolderAddOutlined />
                新建文件夹
              </YButton>
            </div>
          </div>
        </div>

        <div v-if="selectedCount > 0" class="batch-toolbar">
          <div class="batch-summary">已选择 {{ selectedCount }} 项</div>
          <div class="batch-actions">
            <YButton theme="primary" @click="shareSelected">
              <ShareAltOutlined />
              分享
            </YButton>
            <YButton @click="favoriteSelected">
              <HeartOutlined />
              收藏
            </YButton>
            <YButton :loading="downloadLoading" @click="downloadSelected">
              <DownloadOutlined />
              下载
            </YButton>
            <YButton @click="selectedRows.length ? openBatchMoveModal(selectedRows) : customMessage.warning('请先选择文件')">
              <SwapOutlined />
              移动
            </YButton>
            <YButton class="danger" @click="recycleSelected">
              <DeleteOutlined />
              放入回收站
            </YButton>
            <YButton class="danger" @click="selectedRowKeys = []">取消</YButton>
          </div>
        </div>
      </template>

      <template v-else>
        <div ref="tableAreaRef" class="table-shell recycle-shell">
          <template v-if="recycleFiles.length">
            <a-table
              v-model:selected-row-keys="selectedRowKeys"
              :data-source="recycleFiles"
              :loading="recycleTableLoading"
              :pagination="{
                current: recyclePageNo,
                pageSize: recyclePageSize,
                total: recycleTotal,
                showSizeChanger: true,
              }"
              :row-selection="{ type: 'checkbox' }"
              row-key="fileId"
              size="middle"
              @change="handleRecycleTableChange"
            >
              <a-table-column title="文件名" :width="620">
                <template #default="{ record }">
                  <div class="file-name-cell">
                    <div class="file-icon" :class="`tone-${getFileTone(record)}`">
                      <FolderOutlined v-if="record.isDir" />
                      <span v-else>{{ getFileExt(record) }}</span>
                    </div>
                    <div class="file-name-meta">
                      <strong>{{ getFileLabel(record) }}</strong>
                      <span>{{ record.isDir ? "目录" : "文件" }}</span>
                    </div>
                  </div>
                </template>
              </a-table-column>
              <a-table-column title="大小" width="160">
                <template #default="{ record }">
                  {{ record.isDir ? "-" : formatBytes(record.size) }}
                </template>
              </a-table-column>
              <a-table-column title="删除时间" width="200">
                <template #default="{ record }">{{ formatDateTime(record.updateTime) }}</template>
              </a-table-column>
              <a-table-column title="操作" width="180" fixed="right">
                <template #default="{ record }">
                  <a-space size="middle">
                    <a-button type="text" size="small" @click="restoreRecord(record)">恢复</a-button>
                    <a-button type="text" size="small" danger @click="deleteRecord(record)">删除</a-button>
                  </a-space>
                </template>
              </a-table-column>
            </a-table>
          </template>

          <div v-else class="file-empty-state recycle-empty-state">
            <div class="file-empty-icon">
              <DeleteOutlined />
            </div>
            <strong>回收站为空</strong>
            <p>删除的文件会在这里保留 7 天</p>
          </div>
        </div>

        <div v-if="mode === 'recycle' && selectedCount > 0" class="batch-toolbar">
          <div class="batch-summary">已选择 {{ selectedCount }} 项</div>
          <div class="batch-actions">
            <YButton class="danger" @click="openBatchDeleteDialog">
              <DeleteOutlined />
              永久删除
            </YButton>
            <YButton class="danger" @click="selectedRowKeys = []">取消</YButton>
          </div>
        </div>
      </template>
    </YCard>

    <a-drawer v-model:open="detailVisible" title="文件详情" width="480">
      <a-spin :spinning="detailLoading">
        <a-descriptions bordered :column="1" size="small">
          <a-descriptions-item label="名称">{{ currentDetail?.displayName || currentDetail?.originalName }}</a-descriptions-item>
          <a-descriptions-item label="文件ID">{{ currentDetail?.fileId }}</a-descriptions-item>
          <a-descriptions-item label="目录">{{ currentDetail?.isDir ? "是" : "否" }}</a-descriptions-item>
          <a-descriptions-item label="大小">{{ formatBytes(currentDetail?.size) }}</a-descriptions-item>
          <a-descriptions-item label="更新时间">{{ formatDateTime(currentDetail?.updateTime) }}</a-descriptions-item>
          <a-descriptions-item label="上传时间">{{ formatDateTime(currentDetail?.uploadTime) }}</a-descriptions-item>
        </a-descriptions>
      </a-spin>
    </a-drawer>

    <a-modal
      v-model:open="deleteDialogVisible"
      title="确认彻底删除"
      ok-text="删除"
      cancel-text="取消"
      ok-type="danger"
      :confirm-loading="deleteActionLoading"
      @ok="confirmDeleteRecord"
      @cancel="closeDeleteDialog"
    >
      <p class="delete-dialog-text">
        {{
          deleteTarget
            ? `确定要彻底删除「${getFileLabel(deleteTarget)}」吗？删除后将无法恢复。`
            : `确定要彻底删除选中的 ${recycleSelectedRows.length} 个文件吗？删除后将无法恢复。`
        }}
      </p>
    </a-modal>

    <a-modal v-model:open="createVisible" title="新建文件夹" :z-index="2100" @ok="createFolder">
      <a-space direction="vertical" style="width: 100%">
        <a-input v-model:value="createForm.folderName" placeholder="文件夹名称" />
        <a-select
          v-model:value="createForm.storageSettingId"
          :options="
            storageSettings.map((item: StorageSettingDTO) => ({
              label: item.remark || item.id || item.platformIdentifier,
              value: item.id,
            }))
          "
          placeholder="选择存储配置"
        />
      </a-space>
    </a-modal>

    <a-modal v-model:open="renameVisible" title="重命名文件" @ok="renameFile">
      <a-input v-model:value="renameForm.fileName" placeholder="新文件名" />
    </a-modal>

    <a-modal
      v-model:open="uploadVisible"
      class="upload-modal"
      title="上传文件"
      centered
      :mask-closable="!uploadRunning"
      :keyboard="!uploadRunning"
      :footer="null"
      width="980px"
      @cancel="closeUploadModal"
    >
      <div class="upload-modal-body">
        <div class="upload-list">
          <div class="upload-list-header">
            <span>上传列表</span>
            <span class="upload-list-hint">
              <template v-if="uploadRunning">正在执行上传任务队列</template>
              <template v-else>支持同时上传多个文件，单次最多 10 个</template>
            </span>
            <a-button v-if="!uploadRunning" type="text" size="small" @click="clearUploadQueue">清空</a-button>
          </div>

          <div
            v-if="!uploadRunning"
            class="upload-dropzone"
            @click="openUploadPicker"
            @dragover.prevent
            @drop.prevent="handleUploadDrop"
          >
            <UploadOutlined class="upload-drop-icon" />
            <strong>点击或拖拽文件到此处上传</strong>
            <span>支持同时上传多个文件，单次最多 10 个</span>
          </div>

          <div v-if="uploadQueue.length" class="upload-list-items">
            <div v-for="item in uploadQueue" :key="item.id" class="upload-list-item">
              <div class="upload-item-icon" :class="`state-${item.status}`">
                <FileOutlined v-if="item.status !== 'success'" />
                <CheckOutlined v-else />
              </div>
              <div class="upload-item-meta">
                <strong>{{ item.name }}</strong>
                <span>{{ formatBytes(item.size) }}</span>
                <div class="upload-item-status" :class="`state-${item.status}`">
                  <span>{{ getUploadStatusLabel(item.status) }}</span>
                  <span v-if="item.message && item.status === 'error'">· {{ item.message }}</span>
                </div>
                <a-progress
                  v-if="item.status !== 'pending'"
                  class="upload-item-progress"
                  :percent="item.progress"
                  :show-info="false"
                />
              </div>
            </div>
          </div>

          <div v-else class="upload-empty">
            请选择文件后，将自动加入上传列表
          </div>
        </div>

        <div v-if="uploadSummary" class="upload-summary">
          {{ uploadSummary }}
        </div>

        <div class="upload-footer">
          <a-button :disabled="uploadRunning" @click="closeUploadModal">取消</a-button>
          <a-button type="primary" :loading="uploadRunning" :disabled="!uploadQueue.length" @click="confirmUploadQueue">
            {{ uploadRunning ? "上传中" : "添加到上传列表" }}
          </a-button>
        </div>
      </div>
    </a-modal>

    <a-modal
      v-model:open="shareVisible"
      class="share-modal"
      :title="shareStage === 'result' ? '分享文件' : '分享文件'"
      centered
      :confirm-loading="shareLoading"
      :footer="null"
      width="980px"
      @cancel="closeShareModal"
    >
      <div v-if="shareStage === 'form'" class="share-modal-body">
        <div class="share-preview-card" :class="{ single: sharePreviewSingle }">
          <template v-if="sharePreviewSingle">
            <div class="share-preview-single">
              <div
                class="share-preview-icon large"
                :class="`tone-${getSharePreviewTone(shareSelectedFilePreview[0] || shareFiles[0])}`"
              >
                <span>{{ getSharePreviewInitial(shareSelectedFilePreview[0] || shareFiles[0]) }}</span>
              </div>
              <div class="share-preview-name large-name">
                {{ shareSelectedFilePreview[0]?.fileName || shareFiles[0]?.fileName || "已选择文件" }}
              </div>
            </div>
          </template>
          <template v-else>
            <div class="share-preview-inner">
              <div
                v-for="(item, index) in shareSelectedFilePreview"
                :key="`${item.fileId}-${index}`"
                class="share-preview-item"
              >
                <div class="share-preview-icon" :class="`tone-${getSharePreviewTone(item)}`">
                  <span>{{ getSharePreviewInitial(item) }}</span>
                </div>
                <div class="share-preview-name">{{ item.fileName }}</div>
              </div>
            </div>
          </template>
          <div class="share-preview-count">共 {{ shareSelectedFileCount }} 个文件</div>
        </div>

        <a-divider />

        <div class="setting-block">
          <div class="setting-label">有效期</div>
          <a-radio-group v-model:value="shareForm.expireType">
            <a-radio :value="1">7天</a-radio>
            <a-radio :value="2">30天</a-radio>
            <a-radio :value="3">自定义</a-radio>
            <a-radio :value="4">永久有效</a-radio>
          </a-radio-group>
          <a-input
            v-if="shareForm.expireType === 3"
            v-model:value="shareForm.expireTime"
            class="setting-input"
            placeholder="请输入过期时间"
          />
        </div>

        <div class="setting-block">
          <div class="setting-label">分享类型</div>
          <a-radio-group v-model:value="shareForm.shareType">
            <a-radio value="PUBLIC">公开分享</a-radio>
            <a-radio value="PRIVATE">私密分享</a-radio>
          </a-radio-group>
        </div>

        <div class="setting-block">
          <div class="setting-label">分享权限</div>
          <a-checkbox-group v-model:value="shareForm.permissions">
            <a-checkbox value="preview">预览</a-checkbox>
            <a-checkbox value="download">下载</a-checkbox>
          </a-checkbox-group>
        </div>

        <div class="setting-block">
          <div class="setting-label">最大查看次数</div>
          <a-radio-group v-model:value="shareForm.maxViewCountMode">
            <a-radio value="unlimited">不限制</a-radio>
            <a-radio value="custom">自定义</a-radio>
          </a-radio-group>
          <a-input-number
            v-if="shareForm.maxViewCountMode === 'custom'"
            v-model:value="shareForm.maxViewCount"
            :min="1"
            class="setting-number"
            placeholder="请输入次数"
          />
        </div>

        <div class="setting-block">
          <div class="setting-label">最大下载次数</div>
          <a-radio-group v-model:value="shareForm.maxDownloadCountMode">
            <a-radio value="unlimited">不限制</a-radio>
            <a-radio value="custom">自定义</a-radio>
          </a-radio-group>
          <a-input-number
            v-if="shareForm.maxDownloadCountMode === 'custom'"
            v-model:value="shareForm.maxDownloadCount"
            :min="1"
            class="setting-number"
            placeholder="请输入次数"
          />
        </div>

        <div class="create-footer">
          <a-button @click="closeShareModal">取消</a-button>
          <a-button type="primary" :loading="shareLoading" @click="createShareLink">生成分享链接</a-button>
        </div>
      </div>

      <div v-else class="share-result-panel">
        <div class="share-file-card">
          <div class="share-file-icon">
            <span>分享</span>
          </div>
          <div class="share-file-meta">
            <strong>{{ shareCreated?.shareName || "文件分享" }}</strong>
            <span>{{ shareCreated?.fileIds?.[0] || "已选择文件" }}</span>
          </div>
        </div>

        <a-divider />

        <a-alert class="share-success" type="success" show-icon message="分享链接已生成" />

        <div class="share-link-card">
          <div class="share-link-text">{{ shareUrl || "-" }}</div>
          <div class="share-code-text">提取码：{{ shareCreated?.shareCode || "无需" }}</div>
        </div>

        <div class="share-expire">
          分享链接将于 {{ shareExpireText }} 后失效
        </div>

        <div class="create-footer result-footer">
          <a-button @click="closeShareModal">取消</a-button>
          <a-button type="primary" @click="copyShareLink">复制链接</a-button>
        </div>
      </div>
    </a-modal>

    <a-modal
      v-model:open="moveVisible"
      class="move-modal"
      title="移动到"
      centered
      :confirm-loading="moveLoading"
      :footer="null"
      :z-index="2000"
      width="620px"
      @cancel="moveVisible = false"
    >
      <div class="move-modal-body">
        <div class="move-breadcrumb">
          <span class="move-root" @click="navigateMoveBreadcrumb(-1)">
            <HomeOutlined />
            全部文件
          </span>
          <span v-for="(item, index) in moveBreadcrumb" :key="item.fileId">
            /
            <span
              class="move-breadcrumb-item"
              :class="{ active: index === moveBreadcrumb.length - 1 }"
              @click="index < moveBreadcrumb.length - 1 && navigateMoveBreadcrumb(index)"
            >
              <FolderOutlined />
              {{ getFileLabel(item) }}
            </span>
          </span>
        </div>

        <div class="move-list">
          <div
            class="move-item move-item-root"
            :class="{ active: moveSelectedFolderId === undefined && !moveCurrentParentId }"
            @click="moveSelectedFolderId = undefined"
          >
            <HomeOutlined class="move-item-icon" />
            <span>全部文件</span>
          </div>

          <div v-if="moveLoadingFolders" class="move-loading">加载中...</div>
          <template v-else>
            <div
              v-for="folder in moveFolders"
              :key="folder.fileId"
              class="move-item"
              :class="{ active: moveSelectedFolderId === folder.fileId }"
              @click="moveSelectedFolderId = folder.fileId"
              @dblclick.stop="enterMoveFolder(folder)"
            >
              <FolderOutlined class="move-item-icon" />
              <span>{{ getFileLabel(folder) }}</span>
              <CaretRightOutlined class="move-item-arrow" />
            </div>
            <div v-if="!moveFolders.length" class="move-empty">
              当前目录下没有子文件夹
            </div>
          </template>
        </div>

        <a-alert class="move-warning" type="info" show-icon message="提示：单击选择目标文件夹，双击进入该文件夹" />

        <div class="move-footer-bar">
          <a-button type="text" class="create-folder-btn" @click="createVisible = true">
            <FolderAddOutlined />
            新建文件夹
          </a-button>

          <div class="move-footer-actions">
            <a-button @click="moveVisible = false">取消</a-button>
            <a-button type="primary" :loading="moveLoading" @click="confirmMove">移动到此处</a-button>
          </div>
        </div>
      </div>
    </a-modal>

    <input ref="uploadInput" class="hidden-upload-input" type="file" multiple @change="handleUploadPick" />

    <div
      v-if="contextMenuVisible"
      class="file-context-menu"
      :style="{ left: `${contextMenuX}px`, top: `${contextMenuY}px` }"
      @click.stop
    >
      <button
        class="menu-item"
        :disabled="!!contextMenuTarget?.isDir"
        @click="contextMenuTarget && openPreview(contextMenuTarget); closeContextMenu()"
      >
        <EyeOutlined />
        <span>预览</span>
      </button>
      <button class="menu-item" @click="shareRecord(); closeContextMenu()">
        <ShareAltOutlined />
        <span>分享</span>
      </button>
      <button class="menu-item" @click="favoriteRecord(); closeContextMenu()">
        <HeartOutlined />
        <span>收藏</span>
      </button>
      <button class="menu-item" :disabled="!!contextMenuTarget?.isDir" @click="contextMenuTarget && openDownload(contextMenuTarget); closeContextMenu()">
        <DownloadOutlined />
        <span>下载</span>
      </button>
      <div class="menu-divider"></div>
      <button class="menu-item" @click="openRenameModal()">
        <EditOutlined />
        <span>重命名</span>
      </button>
      <button class="menu-item" @click="contextMenuTarget && openMoveModal(contextMenuTarget)">
        <SwapOutlined />
        <span>移动到</span>
      </button>
      <button class="menu-item" @click="contextMenuTarget && openDetail(contextMenuTarget); closeContextMenu()">
        <FileOutlined />
        <span>详细信息</span>
      </button>
      <div class="menu-divider"></div>
      <button class="menu-item danger" :disabled="!contextMenuTarget?.fileId" @click="openRecycleAction()">
        <DeleteOutlined />
        <span>放入回收站</span>
      </button>
    </div>
  </div>
</template>

<style scoped lang="less">
.file-page {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.file-page-header {
  align-items: center;
}

.page-actions {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.icon-button {
  min-width: 36px;
  padding-inline: 10px;
}

.primary-ghost {
  border: 1px solid rgba(99, 102, 241, 0.16);
  background: #fff;
}

.upload-modal-body {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.upload-dropzone {
  min-height: 336px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 14px;
  border: 2px dashed #d4d8e3;
  border-radius: 18px;
  background: #fff;
  cursor: pointer;
}

.upload-drop-icon {
  color: #6366f1;
  font-size: 56px;
}

.upload-dropzone strong {
  color: #0f172a;
  font-size: 20px;
  font-weight: 700;
}

.upload-dropzone span {
  color: #6b7280;
  font-size: 16px;
}

.upload-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.upload-list-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: #0f172a;
  font-size: 14px;
  font-weight: 700;
}

.upload-list-hint {
  color: #6b7280;
  font-size: 12px;
  font-weight: 500;
}

.upload-list-items {
  display: flex;
  flex-direction: column;
  gap: 10px;
  max-height: 220px;
  overflow: auto;
}

.upload-list-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 14px;
  border: 1px solid rgba(99, 102, 241, 0.12);
  border-radius: 14px;
  background: #fbfcff;
}

.upload-item-icon {
  width: 38px;
  height: 38px;
  display: grid;
  place-items: center;
  border-radius: 12px;
  color: #fff;
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
}

.upload-item-meta {
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-width: 0;
  flex: 1;
}

.upload-item-meta strong {
  color: #0f172a;
  font-size: 14px;
  font-weight: 600;
}

.upload-item-meta span {
  color: #6b7280;
  font-size: 12px;
}

.upload-item-status {
  display: flex;
  align-items: center;
  gap: 6px;
  color: #6b7280;
  font-size: 12px;
}

.upload-item-status.state-uploading {
  color: #6366f1;
}

.upload-item-status.state-success {
  color: #16a34a;
}

.upload-item-status.state-error {
  color: #ef4444;
}

.upload-item-progress {
  margin-top: 2px;
}

.upload-item-icon.state-pending {
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
}

.upload-item-icon.state-uploading {
  background: linear-gradient(135deg, #2563eb, #6366f1);
}

.upload-item-icon.state-success {
  background: linear-gradient(135deg, #16a34a, #22c55e);
}

.upload-item-icon.state-error {
  background: linear-gradient(135deg, #ef4444, #fb7185);
}

.upload-empty {
  min-height: 88px;
  display: grid;
  place-items: center;
  color: #6b7280;
  font-size: 13px;
  border-radius: 14px;
  background: #f8faff;
}

.upload-summary {
  padding: 10px 12px;
  color: #6366f1;
  font-size: 12px;
  font-weight: 600;
  border: 1px solid rgba(99, 102, 241, 0.14);
  border-radius: 12px;
  background: rgba(99, 102, 241, 0.06);
}

.upload-footer {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  padding-top: 6px;
}

.share-modal-body {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.share-preview-card {
}

.share-preview-inner {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 18px;
  min-height: 150px;
  padding: 12px;
  background: #fbfcff;
  border-radius: 18px;
}

.share-preview-card.single .share-preview-inner {
  justify-content: center;
}

.share-preview-single {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 14px;
  min-height: 150px;
  padding: 18px 24px 6px;
  background: #fbfcff;
  border-radius: 18px;
}

.share-preview-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  width: 120px;
  text-align: center;
}

.share-preview-icon {
  width: 52px;
  height: 52px;
  display: grid;
  place-items: center;
  border-radius: 12px;
  color: #fff;
  font-size: 12px;
  font-weight: 700;
  box-shadow: 0 10px 24px rgba(91, 94, 255, 0.16);
}

.share-preview-icon.large {
  width: 98px;
  height: 98px;
  border-radius: 18px;
  font-size: 18px;
  box-shadow: 0 18px 36px rgba(91, 94, 255, 0.18);
}

.share-preview-icon.tone-folder {
  background: linear-gradient(135deg, #6d79ff, #7f5cff);
}

.share-preview-icon.tone-image {
  background: linear-gradient(135deg, #7a74ff, #5d8bff);
}

.share-preview-icon.tone-pdf {
  background: linear-gradient(135deg, #f15b4e, #f87363);
}

.share-preview-icon.tone-text {
  background: linear-gradient(135deg, #1f8af1, #56b8ff);
}

.share-preview-icon.tone-sheet {
  background: linear-gradient(135deg, #20b26c, #53d28e);
}

.share-preview-icon.tone-archive {
  background: linear-gradient(135deg, #f39b2d, #f4bc55);
}

.share-preview-name {
  color: #475569;
  font-size: 12px;
  line-height: 1.35;
  max-width: 100%;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.large-name {
  color: #475569;
  font-size: 16px;
  font-weight: 600;
  max-width: 420px;
}

.share-preview-count {
  margin-top: 12px;
  color: #64748b;
  font-size: 14px;
  text-align: center;
}

.setting-block {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-top: 16px;
  .ant-checkbox-group {
    align-self:flex-start
  }
}

.setting-label {
  color: #1f2937;
  font-size: 14px;
  font-weight: 600;
}

.setting-input,
.setting-number {
  width: 100%;
}

.share-form-defaults {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}

.create-footer {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 10px;
}

.share-result-panel {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.share-file-card,
.share-link-card {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 18px;
  border-radius: 10px;
  background: #f8fafc;
}

.share-file-icon {
  width: 56px;
  height: 56px;
  display: grid;
  place-items: center;
  border-radius: 12px;
  color: #fff;
  font-weight: 700;
  background: linear-gradient(135deg, #ec4899, #f472b6);
}

.share-file-meta {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.share-file-meta strong {
  color: #0f172a;
  font-size: 16px;
  font-weight: 700;
}

.share-file-meta span {
  color: #64748b;
}

.share-success {
  border-radius: 10px;
}

.share-link-card {
  flex-direction: column;
  align-items: flex-start;
  background: #f5f7fb;
}

.share-link-text {
  color: #334155;
  font-size: 18px;
  line-height: 1.5;
  word-break: break-all;
}

.share-code-text {
  margin-top: 8px;
  color: #334155;
  font-size: 14px;
  font-weight: 600;
}

.share-expire {
  color: #64748b;
  text-align: center;
}

.result-footer {
  margin-top: 20px;
}

.file-panel {
  display: flex;
  flex-direction: column;
  min-height: calc(100vh - 190px);
  padding: 0;
  overflow: hidden;
  border-radius: 12px;
  border: 1px solid rgba(15, 23, 42, 0.08);
  background: #fff;
  box-shadow: 0 2px 8px rgba(15, 23, 42, 0.04);
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  padding: 12px 16px 10px;
  border-bottom: 1px solid rgba(15, 23, 42, 0.06);
  background: #fff;
}

.panel-title {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #0f172a;
  font-size: 15px;
  font-weight: 700;
}

.panel-path {
  display: flex;
  align-items: center;
  gap: 8px;
  color: rgba(15, 23, 42, 0.58);
  font-size: 12px;
  font-weight: 500;
}

.panel-selected {
  color: #6366f1;
  font-size: 12px;
  font-weight: 600;
}

.table-shell {
  flex: 0 0 auto;
  padding: 4px 8px 12px;
  overflow: visible;
}

.recycle-shell {
  flex: 0 0 auto;
}

.table-pagination {
  display: flex;
  justify-content: flex-end;
  padding: 4px 16px 12px;
}

.file-table :deep(.ant-table) {
  color: #0f172a;
}

.file-table :deep(.ant-table-thead > tr > th) {
  color: rgba(15, 23, 42, 0.55);
  font-size: 12px;
  font-weight: 600;
  background: transparent;
  border-bottom: 1px solid rgba(15, 23, 42, 0.06);
}

.file-table :deep(.ant-table-tbody > tr > td) {
  padding-top: 8px;
  padding-bottom: 8px;
  border-bottom: 1px solid rgba(15, 23, 42, 0.05);
}

.file-table :deep(.ant-table-tbody > tr.ant-table-row-selected > td) {
  background: rgba(22, 119, 255, 0.06) !important;
}

.file-table :deep(.ant-table-tbody > tr:hover > td) {
  background: rgba(22, 119, 255, 0.03) !important;
}

.file-name-cell {
  display: flex;
  align-items: center;
  gap: 16px;
}

.file-icon {
  position: relative;
  width: 56px;
  height: 56px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 16px;
  overflow: hidden;
  flex: 0 0 auto;
}

.file-icon :deep(svg) {
  position: relative;
  z-index: 1;
  font-size: 24px;
}

.file-icon span {
  position: relative;
  z-index: 1;
  color: #fff;
  font-size: 15px;
  font-weight: 800;
  letter-spacing: 0.02em;
}

.file-icon::before {
  position: absolute;
  inset: 0;
  content: "";
}

.tone-folder {
  background: linear-gradient(180deg, #ffd66f 0%, #f7bc3a 100%);
  box-shadow:
    inset 0 0 0 1px rgba(255, 255, 255, 0.18),
    0 10px 24px rgba(247, 188, 58, 0.2);
}

.tone-folder::before {
  border-radius: 16px;
  box-shadow: inset 0 0 0 2px rgba(255, 255, 255, 0.14);
}

.tone-folder::after {
  position: absolute;
  top: 8px;
  left: 8px;
  width: 18px;
  height: 6px;
  border-radius: 5px 5px 0 0;
  background: rgba(255, 255, 255, 0.45);
  content: "";
}

.tone-file {
  background: linear-gradient(180deg, #7a72ff 0%, #6359f7 100%);
  box-shadow:
    inset 0 0 0 1px rgba(255, 255, 255, 0.16),
    0 10px 24px rgba(99, 102, 241, 0.18);
}

.tone-file::before {
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.06);
}

.tone-pdf {
  background: linear-gradient(180deg, #f66b5b 0%, #ef4a44 100%);
  box-shadow:
    inset 0 0 0 1px rgba(255, 255, 255, 0.18),
    0 10px 24px rgba(239, 74, 68, 0.18);
}

.tone-pdf::before {
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.06);
}

.tone-image {
  background: linear-gradient(180deg, #6e78ff 0%, #5368f7 100%);
  box-shadow:
    inset 0 0 0 1px rgba(255, 255, 255, 0.16),
    0 10px 24px rgba(83, 104, 247, 0.18);
}

.tone-image::before {
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.06);
}

.tone-text {
  background: linear-gradient(180deg, #6c79ff 0%, #5a65ef 100%);
  box-shadow:
    inset 0 0 0 1px rgba(255, 255, 255, 0.16),
    0 10px 24px rgba(90, 101, 239, 0.18);
}

.tone-text::before {
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.06);
}

.tone-archive {
  background: linear-gradient(180deg, #f3a63a 0%, #ea8f1f 100%);
  box-shadow:
    inset 0 0 0 1px rgba(255, 255, 255, 0.16),
    0 10px 24px rgba(234, 143, 31, 0.18);
}

.tone-archive::before {
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.06);
}

.tone-sheet {
  background: linear-gradient(180deg, #20b26c 0%, #16a34a 100%);
  box-shadow:
    inset 0 0 0 1px rgba(255, 255, 255, 0.16),
    0 10px 24px rgba(22, 163, 74, 0.18);
}

.tone-sheet::before {
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.06);
}

.file-name-meta {
  display: flex;
  flex-direction: column;
  gap: 3px;
  min-width: 0;
  cursor: pointer;
}

.file-name-meta strong {
  color: #2b3140;
  font-size: 16px;
  font-weight: 600;
  line-height: 1.2;
}

.file-name-meta span {
  color: rgba(15, 23, 42, 0.46);
  font-size: 12px;
}

.row-actions {
  color: rgba(15, 23, 42, 0.72);
}

.row-more {
  display: inline-flex;
  align-items: center;
  color: rgba(15, 23, 42, 0.72);
  border-radius: 8px;
  background: rgba(15, 23, 42, 0.03);
}

.file-empty-state {
  min-height: 420px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  color: #64748b;
}

.file-empty-icon {
  width: 44px;
  height: 44px;
  display: grid;
  place-items: center;
  border-radius: 12px;
  color: #334155;
  background: #f1f5f9;
  font-size: 22px;
}

.file-empty-state strong {
  color: #0f172a;
  font-size: 16px;
  font-weight: 700;
}

.file-empty-state p {
  margin: 0;
  color: #94a3b8;
  font-size: 13px;
}

.file-empty-actions {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 8px;
}

.batch-toolbar {
  position: fixed;
  right: 0;
  bottom: 48px;
  left: 0;
  z-index: 4;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  width: fit-content;
  margin: 0 auto;
  padding: 8px 12px;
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

.danger {
  color: #ef4444;
}

.hidden-upload-input {
  display: none;
}

.file-context-menu {
  position: fixed;
  z-index: 2000;
  display: flex;
  flex-direction: column;
  min-width: 182px;
  padding: 6px 0;
  border: 1px solid rgba(15, 23, 42, 0.08);
  border-radius: 14px;
  background: #fff;
  box-shadow: 0 18px 44px rgba(15, 23, 42, 0.16);
}

.menu-item {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  padding: 10px 16px;
  color: #111827;
  font-size: 14px;
  line-height: 1;
  background: transparent;
  border: 0;
  cursor: pointer;
  transition: background-color 0.18s ease;
}

.menu-item:hover:not(:disabled) {
  background: rgba(99, 102, 241, 0.08);
}

.menu-item:disabled {
  color: rgba(17, 24, 39, 0.32);
  cursor: not-allowed;
}

.menu-item.danger {
  color: #ef4444;
}

.menu-divider {
  height: 1px;
  margin: 6px 10px;
  background: rgba(15, 23, 42, 0.08);
}

.move-modal-body {
  display: flex;
  flex-direction: column;
  gap: 14px;
  min-height: 420px;
}

.move-breadcrumb {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #111827;
  font-size: 13px;
  font-weight: 600;
}

.move-root {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 2px 0;
  cursor: pointer;
}

.move-breadcrumb-item {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  color: #334155;
  cursor: pointer;
}

.move-breadcrumb-item.active {
  color: #111827;
  cursor: default;
}

.move-list {
  flex: 1;
  padding: 12px;
  border-radius: 16px;
  background: #f8f9fd;
  overflow: auto;
}

.move-item {
  display: flex;
  align-items: center;
  gap: 10px;
  width: 100%;
  padding: 11px 16px;
  color: #111827;
  font-size: 14px;
  text-align: left;
  border-radius: 12px;
  cursor: pointer;
}

.move-item:hover {
  background: rgba(22, 119, 255, 0.06);
}

.move-item.active {
  background: rgba(22, 119, 255, 0.12);
}

.move-item-icon {
  color: #6d79ff;
}

.move-item-arrow {
  margin-left: auto;
  color: rgba(17, 24, 39, 0.42);
}

.move-item-root {
  margin-bottom: 10px;
  background: rgba(255, 255, 255, 0.7);
}

.move-loading,
.move-empty {
  min-height: 220px;
  display: grid;
  place-items: center;
  color: #94a3b8;
  font-size: 13px;
}

.move-warning {
  border-radius: 12px;
}

.move-footer-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding-top: 2px;
}

.create-folder-btn {
  color: #111827;
  padding-inline: 0;
}

.move-footer-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

@media (max-width: 1200px) {
  .file-panel {
    min-height: calc(100vh - 180px);
  }
}

@media (max-width: 768px) {
  .page-actions {
    width: 100%;
  }

  .batch-toolbar {
    flex-direction: column;
    align-items: flex-start;
    width: 100%;
  }

  .batch-actions {
    flex-wrap: wrap;
  }
}
</style>
