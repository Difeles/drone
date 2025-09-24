<template>
  <div class="file-upload">
    <div
      class="drop-zone"
      @drop="onDrop"
      @dragover.prevent
      @dragenter.prevent
      :class="{ 'drag-over': isDragOver }"
    >
      <input type="file" ref="fileInput" accept=".xlsx, .xls" @change="handleFileSelect" hidden />

      <div v-if="!file" class="drop-content">
        <p>Перетащите Excel файл сюда или</p>
        <button @click="$refs.fileInput.click()" class="btn-primary">Выберите файл</button>
      </div>

      <div v-else class="file-info">
        <p>Выбран файл: {{ file.name }}</p>
        <button @click="removeFile" class="btn-secondary">Удалить</button>
      </div>
    </div>

    <button @click="uploadFile" :disabled="!file || isLoading" class="btn-upload">
      <span v-if="isLoading">Загрузка...</span>
      <span v-else>Загрузить на сервер</span>
    </button>

    <div v-if="message" :class="['message', messageType]">
      {{ message }}
    </div>

    <div v-if="uploadProgress > 0" class="progress-bar">
      <div class="progress" :style="{ width: uploadProgress + '%' }"></div>
    </div>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  data() {
    return {
      file: null,
      isLoading: false,
      message: '',
      messageType: '',
      isDragOver: false,
      uploadProgress: 0,
      dragCounter: 0, // Счетчик для правильного определения dragleave
    }
  },
  methods: {
    handleFileSelect(event) {
      this.file = event.target.files[0]
      this.validateFile()
    },

    // Исправленные обработчики drag&drop
    onDragEnter(event) {
      event.preventDefault()
      event.stopPropagation()
      this.dragCounter++
      this.isDragOver = true
    },

    onDragOver(event) {
      event.preventDefault()
      event.stopPropagation()
      // Важно: должен возвращать false для разрешения drop
      event.dataTransfer.dropEffect = 'copy'
    },

    onDragLeave(event) {
      event.preventDefault()
      event.stopPropagation()
      this.dragCounter--

      // Dragleave срабатывает при уходе с дочерних элементов
      // Поэтому используем счетчик для точного определения
      if (this.dragCounter === 0) {
        this.isDragOver = false
      }
    },

    onDrop(event) {
      event.preventDefault()
      event.stopPropagation()

      this.isDragOver = false
      this.dragCounter = 0

      const files = event.dataTransfer.files
      if (files.length > 0) {
        this.file = files[0]
        this.validateFile()
      }

      // Очищаем данные transfer
      event.dataTransfer.clearData()
    },

    validateFile() {
      if (!this.file) return

      const allowedTypes = [
        'application/vnd.ms-excel',
        'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
        'application/octet-stream', // Для некоторых браузеров
      ]

      const fileExtension = this.file.name.split('.').pop().toLowerCase()

      if (!allowedTypes.includes(this.file.type) && !['xls', 'xlsx'].includes(fileExtension)) {
        this.showMessage('Пожалуйста, выберите файл Excel (.xls, .xlsx)', 'error')
        this.file = null
        return
      }

      if (this.file.size > 10 * 1024 * 1024) {
        this.showMessage('Файл слишком большой. Максимальный размер: 10MB', 'error')
        this.file = null
        return
      }

      this.showMessage('', '')
    },

    async uploadFile() {
      if (!this.file) return

      this.isLoading = true
      this.uploadProgress = 0

      const formData = new FormData()
      formData.append('file', this.file)
      formData.append('uploadedBy', 'user123')

      try {
        const response = await axios.post('/api/upload', formData, {
          headers: {
            'Content-Type': 'multipart/form-data',
          },
          onUploadProgress: (progressEvent) => {
            if (progressEvent.total) {
              this.uploadProgress = Math.round((progressEvent.loaded * 100) / progressEvent.total)
            }
          },
        })

        this.showMessage('Файл успешно загружен!', 'success')
        this.resetForm()
        this.$emit('file-uploaded', response.data)
      } catch (error) {
        console.error('Ошибка загрузки:', error)
        this.showMessage(error.response?.data?.message || 'Ошибка при загрузке файла', 'error')
      } finally {
        this.isLoading = false
      }
    },

    removeFile() {
      this.file = null
      this.$refs.fileInput.value = ''
      this.showMessage('', '')
      this.uploadProgress = 0
      this.isDragOver = false
      this.dragCounter = 0
    },

    resetForm() {
      this.file = null
      this.$refs.fileInput.value = ''
      this.uploadProgress = 0
      this.isDragOver = false
      this.dragCounter = 0
    },

    showMessage(text, type) {
      this.message = text
      this.messageType = type

      if (text) {
        setTimeout(() => {
          this.message = ''
          this.messageType = ''
        }, 5000)
      }
    },
  },
}
</script>

<style scoped>
.file-upload {
  max-width: 500px;
  margin: 0 auto;
}

.drop-zone {
  border: 2px dashed #ccc;
  border-radius: 8px;
  padding: 40px 20px;
  text-align: center;
  transition: all 0.3s ease;
  margin-bottom: 20px;
  min-height: 150px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.drop-zone.drag-over {
  border-color: #007bff;
  background-color: #f0f8ff;
  transform: scale(1.02);
}

.drop-content,
.file-info {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}

.btn-primary,
.btn-secondary,
.btn-upload {
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn-primary {
  background-color: #007bff;
  color: white;
}

.btn-primary:hover {
  background-color: #0056b3;
}

.btn-secondary {
  background-color: #6c757d;
  color: white;
}

.btn-secondary:hover {
  background-color: #545b62;
}

.btn-upload {
  background-color: #28a745;
  color: white;
  width: 100%;
  padding: 12px;
}

.btn-upload:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

.btn-upload:not(:disabled):hover {
  background-color: #218838;
}

.message {
  padding: 10px;
  border-radius: 4px;
  margin-top: 10px;
}

.message.success {
  background-color: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
}

.message.error {
  background-color: #f8d7da;
  color: #721c24;
  border: 1px solid #f5c6cb;
}

.progress-bar {
  width: 100%;
  height: 6px;
  background-color: #f0f0f0;
  border-radius: 3px;
  margin-top: 10px;
  overflow: hidden;
}

.progress {
  height: 100%;
  background-color: #007bff;
  transition: width 0.3s;
}
</style>
