<template>
  <div
    ref="chatWindow"
    class="sc-chat-window"
    :class="{
      'opened': isOpen,
      'closed': !isOpen,
      'expanded': isExpanded,
      'is-dragging': isDragging,
      'is-resizing': isResizing
    }"
    :style="windowStyle"
  >
    <Header
      v-if="showHeader"
      :title="title"
      :colors="colors"
      @close="$emit('close')"
      @userList="handleUserListToggle"
      @expandToggle="handleExpandToggle"
      @mousedown.native="startDrag"
    >
      <template>
        <slot name="header"> </slot>
      </template>
    </Header>
    <UserList v-if="showUserList" :colors="colors" :participants="participants" />
    <MessageList
      v-if="!showUserList"
      :messages="messages"
      :participants="participants"
      :show-typing-indicator="showTypingIndicator"
      :colors="colors"
      :always-scroll-to-bottom="alwaysScrollToBottom"
      :message-styling="messageStyling"
      @scrollToTop="$emit('scrollToTop')"
      @remove="$emit('remove', $event)"
    >
      <template v-slot:user-avatar="scopedProps">
        <slot name="user-avatar" :user="scopedProps.user" :message="scopedProps.message"> </slot>
      </template>
      <template v-slot:text-message-body="scopedProps">
        <slot
          name="text-message-body"
          :message="scopedProps.message"
          :messageText="scopedProps.messageText"
          :messageColors="scopedProps.messageColors"
          :me="scopedProps.me"
        >
        </slot>
      </template>
      <template v-slot:system-message-body="scopedProps">
        <slot name="system-message-body" :message="scopedProps.message"> </slot>
      </template>
      <template v-slot:text-message-toolbox="scopedProps">
        <slot name="text-message-toolbox" :message="scopedProps.message" :me="scopedProps.me">
        </slot>
      </template>
    </MessageList>
    <UserInput
      v-if="!showUserList"
      :show-emoji="showEmoji"
      :on-submit="onUserInputSubmit"
      :suggestions="getSuggestions()"
      :show-file="showFile"
      :placeholder="placeholder"
      :colors="colors"
      @onType="$emit('onType')"
      @edit="$emit('edit', $event)"
    />
    <!-- Resize handles -->
    <div
      class="sc-resize-handle sc-resize-tl"
      @mousedown.stop.prevent="startResize('tl', $event)"
    ></div>
    <div
      class="sc-resize-handle sc-resize-tr"
      @mousedown.stop.prevent="startResize('tr', $event)"
    ></div>
    <div
      class="sc-resize-handle sc-resize-bl"
      @mousedown.stop.prevent="startResize('bl', $event)"
    ></div>
    <div
      class="sc-resize-handle sc-resize-br"
      @mousedown.stop.prevent="startResize('br', $event)"
    ></div>
  </div>
</template>

<script>
import Header from './Header.vue'
import MessageList from './MessageList.vue'
import UserInput from './UserInput.vue'
import UserList from './UserList.vue'

export default {
  components: {
    Header,
    MessageList,
    UserInput,
    UserList
  },
  props: {
    showEmoji: {
      type: Boolean,
      default: false
    },
    showFile: {
      type: Boolean,
      default: false
    },
    showHeader: {
      type: Boolean,
      default: true
    },
    participants: {
      type: Array,
      required: true
    },
    title: {
      type: String,
      required: true
    },
    onUserInputSubmit: {
      type: Function,
      required: true
    },
    messageList: {
      type: Array,
      default: () => []
    },
    isOpen: {
      type: Boolean,
      default: () => false
    },
    placeholder: {
      type: String,
      required: true
    },
    showTypingIndicator: {
      type: String,
      required: true
    },
    colors: {
      type: Object,
      required: true
    },
    alwaysScrollToBottom: {
      type: Boolean,
      required: true
    },
    messageStyling: {
      type: Boolean,
      required: true
    }
  },
  data() {
    return {
      showUserList: false,
      isExpanded: false,
      // Drag state
      isDragging: false,
      dragStartX: 0,
      dragStartY: 0,
      dragStartLeft: 0,
      dragStartTop: 0,
      // Resize state
      isResizing: false,
      resizeDir: '',
      resizeStartX: 0,
      resizeStartY: 0,
      resizeStartWidth: 0,
      resizeStartHeight: 0,
      resizeStartLeft: 0,
      resizeStartTop: 0,
      // Window position & size
      windowLeft: null,
      windowTop: null,
      windowWidth: null,
      windowHeight: null,
      // Original defaults
      defaultRight: 25,
      defaultBottom: 100,
      defaultWidth: 370,
      defaultHeight: null, // will be set from CSS
      minSize: {width: 300, height: 350},
      maxSize: {width: 1400, height: 800}
    }
  },
  computed: {
    messages() {
      return this.messageList
    },
    windowStyle() {
      const style = {}
      if (this.windowLeft !== null) {
        style.left = this.windowLeft + 'px'
        style.right = 'auto'
      }
      if (this.windowTop !== null) {
        style.top = this.windowTop + 'px'
        style.bottom = 'auto'
      }
      if (this.windowWidth !== null) {
        style.width = this.windowWidth + 'px'
      }
      if (this.windowHeight !== null) {
        style.height = this.windowHeight + 'px'
        style.maxHeight = 'none'
      }
      return style
    }
  },
  watch: {
    isOpen(val) {
      if (val && this.windowLeft === null) {
        this.$nextTick(() => {
          this.resetToDefaultPosition()
        })
      }
    }
  },
  beforeDestroy() {
    document.removeEventListener('mousemove', this.onDrag)
    document.removeEventListener('mouseup', this.stopDrag)
    document.removeEventListener('mousemove', this.onResize)
    document.removeEventListener('mouseup', this.stopResize)
  },
  methods: {
    handleUserListToggle(showUserList) {
      this.showUserList = showUserList
    },
    handleExpandToggle(isExpanded) {
      this.isExpanded = isExpanded
      if (isExpanded) {
        this.windowWidth = 600
        this.windowHeight = window.innerHeight - 190
      } else {
        this.windowWidth = this.defaultWidth
        this.windowHeight = null
      }
    },
    resetToDefaultPosition() {
      this.windowLeft = window.innerWidth - this.defaultRight - this.defaultWidth
      this.windowTop = window.innerHeight - this.defaultBottom - (this.windowHeight || 590)
    },
    getSuggestions() {
      return this.messages.length > 0 ? this.messages[this.messages.length - 1].suggestions : []
    },
    // --- Drag ---
    startDrag(e) {
      // Only start drag from header (not from buttons inside header)
      if (e.target.closest('.sc-header--actions')) return
      this._initDrag(e)
    },
    _initDrag(e) {
      this.isDragging = true
      // Ensure we have absolute position before dragging
      this.ensureAbsolutePosition()
      this.dragStartX = e.clientX
      this.dragStartY = e.clientY
      this.dragStartLeft = this.windowLeft
      this.dragStartTop = this.windowTop
      document.addEventListener('mousemove', this.onDrag)
      document.addEventListener('mouseup', this.stopDrag)
      document.body.style.userSelect = 'none'
    },
    onDrag(e) {
      if (!this.isDragging) return
      const dx = e.clientX - this.dragStartX
      const dy = e.clientY - this.dragStartY
      this.windowLeft = this.dragStartLeft + dx
      this.windowTop = this.dragStartTop + dy
    },
    stopDrag() {
      this.isDragging = false
      document.removeEventListener('mousemove', this.onDrag)
      document.removeEventListener('mouseup', this.stopDrag)
      document.body.style.userSelect = ''
    },
    // --- Resize ---
    startResize(dir, e) {
      this.isResizing = true
      this.resizeDir = dir
      this.ensureAbsolutePosition()
      // Ensure width/height is set
      const el = this.$refs.chatWindow
      if (this.windowWidth === null) this.windowWidth = el.offsetWidth
      if (this.windowHeight === null) {
        this.windowHeight = el.offsetHeight
        // Update top to match
        this.windowTop = el.getBoundingClientRect().top
      }
      this.resizeStartX = e.clientX
      this.resizeStartY = e.clientY
      this.resizeStartWidth = this.windowWidth
      this.resizeStartHeight = this.windowHeight
      this.resizeStartLeft = this.windowLeft
      this.resizeStartTop = this.windowTop
      document.addEventListener('mousemove', this.onResize)
      document.addEventListener('mouseup', this.stopResize)
      document.body.style.userSelect = 'none'
    },
    onResize(e) {
      if (!this.isResizing) return
      const dx = e.clientX - this.resizeStartX
      const dy = e.clientY - this.resizeStartY
      const dir = this.resizeDir

      let newWidth = this.resizeStartWidth
      let newHeight = this.resizeStartHeight
      let newLeft = this.resizeStartLeft
      let newTop = this.resizeStartTop

      // Horizontal
      if (dir.includes('r')) {
        newWidth = Math.min(
          this.maxSize.width,
          Math.max(this.minSize.width, this.resizeStartWidth + dx)
        )
      } else if (dir.includes('l')) {
        newWidth = Math.min(
          this.maxSize.width,
          Math.max(this.minSize.width, this.resizeStartWidth - dx)
        )
        if (newWidth > this.minSize.width && newWidth < this.maxSize.width) {
          newLeft = this.resizeStartLeft + dx
        } else if (newWidth >= this.maxSize.width) {
          newLeft = this.resizeStartLeft + (this.resizeStartWidth - this.maxSize.width)
        } else {
          newLeft = this.resizeStartLeft + (this.resizeStartWidth - this.minSize.width)
        }
      }

      // Vertical
      if (dir.includes('b')) {
        newHeight = Math.min(
          this.maxSize.height,
          Math.max(this.minSize.height, this.resizeStartHeight + dy)
        )
      } else if (dir.includes('t')) {
        newHeight = Math.min(
          this.maxSize.height,
          Math.max(this.minSize.height, this.resizeStartHeight - dy)
        )
        if (newHeight > this.minSize.height && newHeight < this.maxSize.height) {
          newTop = this.resizeStartTop + dy
        } else if (newHeight >= this.maxSize.height) {
          newTop = this.resizeStartTop + (this.resizeStartHeight - this.maxSize.height)
        } else {
          newTop = this.resizeStartTop + (this.resizeStartHeight - this.minSize.height)
        }
      }

      this.windowWidth = newWidth
      this.windowHeight = newHeight
      this.windowLeft = newLeft
      this.windowTop = newTop
    },
    stopResize() {
      this.isResizing = false
      this.resizeDir = ''
      document.removeEventListener('mousemove', this.onResize)
      document.removeEventListener('mouseup', this.stopResize)
      document.body.style.userSelect = ''
    },
    ensureAbsolutePosition() {
      if (this.windowLeft !== null && this.windowTop !== null) return
      const el = this.$refs.chatWindow
      if (!el) return
      const rect = el.getBoundingClientRect()
      this.windowLeft = rect.left
      this.windowTop = rect.top
    }
  }
}
</script>

<style scoped>
.sc-chat-window {
  width: 370px;
  height: calc(100% - 120px);
  max-height: 590px;
  position: fixed;
  right: 25px;
  bottom: 100px;
  box-sizing: border-box;
  box-shadow: 0 8px 40px rgba(0, 0, 0, 0.08), 0 2px 12px rgba(0, 0, 0, 0.04);
  background: white;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  border-radius: 12px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial,
    sans-serif;
  animation: fadeIn;
  animation-duration: 0.3s;
  animation-timing-function: ease-in-out;
  transition: width 0.3s ease-in-out, height 0.3s ease-in-out;
  overflow: hidden;
}

.sc-chat-window.closed {
  opacity: 0;
  display: none;
  bottom: 90px;
}

.sc-chat-window.expanded {
  width: 600px;
  max-height: calc(100% - 190px);
  height: calc(100% - 190px);
}

/* Disable transition while dragging or resizing */
.sc-chat-window.is-dragging,
.sc-chat-window.is-resizing {
  transition: none !important;
}

@keyframes fadeIn {
  0% {
    display: none;
    opacity: 0;
  }

  100% {
    display: flex;
    opacity: 1;
  }
}

.sc-message--me {
  text-align: right;
}
.sc-message--them {
  text-align: left;
}

/* Resize handles */
.sc-resize-handle {
  position: absolute;
  width: 14px;
  height: 14px;
  z-index: 10;
}

.sc-resize-tl {
  top: 0;
  left: 0;
  cursor: nwse-resize;
}
.sc-resize-tr {
  top: 0;
  right: 0;
  cursor: nesw-resize;
}
.sc-resize-bl {
  bottom: 0;
  left: 0;
  cursor: nesw-resize;
}
.sc-resize-br {
  bottom: 0;
  right: 0;
  cursor: nwse-resize;
}

@media (max-width: 450px) {
  .sc-chat-window {
    width: 100%;
    height: 100%;
    max-height: 100%;
    right: 0px;
    bottom: 0px;
    border-radius: 0px;
  }
  .sc-chat-window {
    transition: 0.1s ease-in-out;
  }
  .sc-chat-window.closed {
    bottom: 0px;
  }
  .sc-resize-handle {
    display: none;
  }
}
</style>
