<script setup lang="ts">
import { ref } from 'vue'

interface FileInfo {
  name: string
  size: string
  progress: number
  status: 'uploading' | 'success' | 'error'
}

const isDragging = ref(false)
const files = ref<FileInfo[]>([])

const handleDragEnter = () => {
  isDragging.value = true
}

const handleDragLeave = () => {
  isDragging.value = false
}

const handleDrop = (e: DragEvent) => {
  e.preventDefault()
  isDragging.value = false

  const droppedFiles = e.dataTransfer?.files
  if (droppedFiles && droppedFiles.length > 0) {
    handleFiles(droppedFiles)
  }
}

const handleFileInput = (e: Event) => {
  const selectedFiles = (e.target as HTMLInputElement).files
  if (selectedFiles && selectedFiles.length > 0) {
    handleFiles(selectedFiles)
  }
}

const handleFiles = (fileList: FileList) => {
  for (let i = 0; i < fileList.length; i++) {
    const file = fileList[i]
    const fileInfo: FileInfo = {
      name: file.name,
      size: formatFileSize(file.size),
      progress: 0,
      status: 'uploading',
    }

    files.value.push(fileInfo)
    simulateUpload(files.value.length - 1)
  }
}

const formatFileSize = (bytes: number): string => {
  if (bytes === 0) return '0 Bytes'
  const k = 1024
  const sizes = ['Bytes', 'KB', 'MB', 'GB']
  const i = Math.floor(Math.log(bytes) / Math.log(k))
  return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i]
}

const simulateUpload = (index: number) => {
  const interval = setInterval(() => {
    if (files.value[index].progress < 100) {
      files.value[index].progress += Math.floor(Math.random() * 10) + 1
      if (files.value[index].progress >= 100) {
        files.value[index].progress = 100
        files.value[index].status = 'success'
        clearInterval(interval)
      }
    }
  }, 200)
}

const removeFile = (index: number) => {
  files.value.splice(index, 1)
}

const triggerFileInput = () => {
  const fileInput = document.getElementById('file-input') as HTMLInputElement
  fileInput?.click()
}
</script>

<template>
  <div class="file-uploader-container">
    <div
      class="upload-area"
      :class="{ dragging: isDragging }"
      @dragenter.prevent="handleDragEnter"
      @dragover.prevent
      @dragleave="handleDragLeave"
      @drop.prevent="handleDrop"
      @click="triggerFileInput"
    >
      <div class="upload-content">
        <div class="upload-icon">
          <svg
            width="60"
            height="60"
            viewBox="0 0 60 60"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
          >
            <path
              d="M17.5 37.5V45H42.5V37.5"
              stroke="#5046FA"
              stroke-width="1.5"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
            <path
              d="M20 25L30 15L40 25"
              stroke="#5046FA"
              stroke-width="1.5"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
            <path
              d="M30 15V35"
              stroke="#5046FA"
              stroke-width="1.5"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
            <path
              d="M20 45H40C41.3807 45 42.5 43.8807 42.5 42.5V37.5C42.5 36.1193 41.3807 35 40 35H20C18.6193 35 17.5 36.1193 17.5 37.5V42.5C17.5 43.8807 18.6193 45 20 45Z"
              stroke="#5046FA"
              stroke-width="1.5"
            />
          </svg>
        </div>
        <h3 class="upload-title">上传文件</h3>
        <p class="upload-description">将文件拖放到此处或点击浏览</p>
        <p class="upload-hint">支持 PDF, DOC, DOCX, JPG, PNG (最大 10MB)</p>
      </div>

      <input id="file-input" type="file" multiple @change="handleFileInput" style="display: none" />
    </div>

    <div class="file-list" v-if="files.length > 0">
      <div class="file-item" v-for="(file, index) in files" :key="index">
        <div class="file-info">
          <div class="file-icon">
            <svg
              width="40"
              height="48"
              viewBox="0 0 40 48"
              fill="none"
              xmlns="http://www.w3.org/2000/svg"
            >
              <path
                d="M25 2H10C7.23858 2 5 4.23858 5 7V41C5 43.7614 7.23858 46 10 46H30C32.7614 46 35 43.7614 35 41V17L25 2Z"
                fill="#5046FA"
                stroke="#5046FA"
                stroke-width="1.5"
              />
              <path d="M25 2V12C25 14.7614 27.2386 17 30 17H35" stroke="white" stroke-width="1.5" />
            </svg>
          </div>

          <div class="file-details">
            <div class="file-name">{{ file.name }}</div>
            <div class="file-meta">
              <span class="file-size">{{ file.size }}</span>
              <span v-if="file.status === 'uploading'" class="file-progress"
                >{{ file.progress }}%</span
              >
              <span v-else-if="file.status === 'success'" class="file-success">上传成功</span>
              <span v-else-if="file.status === 'error'" class="file-error">上传失败</span>
            </div>

            <div class="progress-bar" v-if="file.status === 'uploading'">
              <div class="progress-fill" :style="{ width: file.progress + '%' }"></div>
            </div>
          </div>
        </div>

        <button class="remove-btn" @click="removeFile(index)">
          <svg
            width="20"
            height="20"
            viewBox="0 0 20 20"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
          >
            <path d="M2.5 5H17.5" stroke="#2E3037" stroke-width="1.5" stroke-linecap="round" />
            <path
              d="M7.5 5V2.5C7.5 2.22386 7.72386 2 8 2H12C12.2761 2 12.5 2.22386 12.5 2.5V5M15.8333 5V16.6667C15.8333 17.5872 15.0872 18.3333 14.1667 18.3333H5.83333C4.91286 18.3333 4.16667 17.5872 4.16667 16.6667V5H15.8333Z"
              stroke="#2E3037"
              stroke-width="1.5"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
            <path
              d="M8.33333 9.16669V14.1667"
              stroke="#2E3037"
              stroke-width="1.5"
              stroke-linecap="round"
            />
            <path
              d="M11.6667 9.16669V14.1667"
              stroke="#2E3037"
              stroke-width="1.5"
              stroke-linecap="round"
            />
          </svg>
        </button>
      </div>
    </div>

    <div class="action-buttons" v-if="files.length > 0">
      <button class="btn btn-secondary">取消</button>
      <button class="btn btn-primary">附加文件</button>
    </div>
  </div>
</template>

<style scoped>
.file-uploader-container {
  max-width: 623px;
  margin: 0 auto;
  padding: 32px;
  background: #ffffff;
  border-radius: 10px;
  box-shadow: 0px 8px 50px rgba(0, 0, 0, 0.04);
}

.upload-area {
  border: 1px dashed #d8daeb;
  border-radius: 10px;
  padding: 40px 20px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  background-color: #f4f8fe;
  margin-bottom: 32px;
}

.upload-area.dragging {
  border-color: #5046fa;
  background-color: rgba(80, 70, 250, 0.05);
}

.upload-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
}

.upload-title {
  font-family: Inter;
  font-weight: 600;
  font-size: 20px;
  line-height: 1;
  color: #101111;
  margin: 0;
}

.upload-description {
  font-family: Inter;
  font-weight: 400;
  font-size: 16px;
  line-height: 1.5;
  color: #7d7d7d;
  margin: 0;
}

.upload-hint {
  font-family: Inter;
  font-weight: 400;
  font-size: 14px;
  line-height: 1.5;
  color: #7d7d7d;
  margin: 0;
}

.file-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-bottom: 32px;
}

.file-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 16px;
  background: #fefefe;
  border: 1px solid #d8daeb;
  border-radius: 10px;
}

.file-info {
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 1;
}

.file-details {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.file-name {
  font-family: Inter;
  font-weight: 500;
  font-size: 16px;
  line-height: 1.5;
  color: #101111;
}

.file-meta {
  display: flex;
  align-items: center;
  gap: 8px;
  font-family: Inter;
  font-weight: 400;
  font-size: 14px;
  line-height: 1.5;
  color: #7d7d7d;
}

.file-success {
  color: #06bf5c;
}

.file-error {
  color: #e56051;
}

.progress-bar {
  width: 100%;
  height: 6px;
  background: #e5e7eb;
  border-radius: 3px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: #5046fa;
  border-radius: 3px;
  transition: width 0.3s ease;
}

.remove-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 8px;
  border-radius: 6px;
  transition: background-color 0.2s;
}

.remove-btn:hover {
  background-color: #f5f5f5;
}

.action-buttons {
  display: flex;
  gap: 24px;
}

.btn {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 12px 16px;
  border-radius: 10px;
  font-family: Inter;
  font-weight: 500;
  font-size: 16px;
  line-height: 1;
  text-transform: uppercase;
  cursor: pointer;
  border: 1px solid transparent;
  transition: all 0.2s ease;
  height: 48px;
}

.btn-secondary {
  background: #ffffff;
  color: #2e3037;
  border-color: #d5d3e0;
  box-shadow: 0px 5px 20px rgba(0, 0, 0, 0.02);
}

.btn-secondary:hover {
  background: #f5f5f5;
}

.btn-primary {
  background: #5046fa;
  color: #ffffff;
  box-shadow: 0px 5px 20px rgba(0, 0, 0, 0.02);
}

.btn-primary:hover {
  background: #4036e0;
}

@media (max-width: 768px) {
  .file-uploader-container {
    padding: 20px;
  }

  .file-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 12px;
  }

  .action-buttons {
    flex-direction: column;
  }
}
</style>
