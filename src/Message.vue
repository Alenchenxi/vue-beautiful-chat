<template>
  <div :id="message.id" class="sc-message">
    <div
      class="sc-message--content"
      :class="{
        sent: message.author === 'me',
        received: message.author !== 'me' && message.type !== 'system',
        system: message.type === 'system'
      }"
    >
      <div v-if="showMessageHeader" class="sc-message--header">
        <span v-if="showAssistantNickname" class="sc-message--nickname">{{ authorName }}</span>
        <span class="sc-message--time">{{ formattedMessageTime }}</span>
      </div>
      <div class="sc-message--content-wrapper" :class="{sent: message.author === 'me'}">
        <slot name="user-avatar" :message="message" :user="user">
          <div
            v-if="message.type !== 'system' && authorName && authorName !== 'me'"
            v-tooltip="authorName"
            :title="authorName"
            class="sc-message--avatar"
            :style="{
              backgroundImage: `url(${chatImageUrl})`
            }"
          ></div>
        </slot>

        <TextMessage
          v-if="message.type === 'text'"
          :message="message"
          :message-colors="messageColors"
          :message-styling="messageStyling"
          @remove="$emit('remove')"
        >
          <template v-slot:default="scopedProps">
            <slot
              name="text-message-body"
              :message="scopedProps.message"
              :messageText="scopedProps.messageText"
              :messageColors="scopedProps.messageColors"
              :me="scopedProps.me"
            >
            </slot>
          </template>
          <template v-slot:text-message-toolbox="scopedProps">
            <slot name="text-message-toolbox" :message="scopedProps.message" :me="scopedProps.me">
            </slot>
          </template>
        </TextMessage>
        <EmojiMessage v-else-if="message.type === 'emoji'" :data="message.data" />
        <FileMessage
          v-else-if="message.type === 'file'"
          :data="message.data"
          :message-colors="messageColors"
        />
        <TypingMessage v-else-if="message.type === 'typing'" :message-colors="messageColors" />
        <SystemMessage
          v-else-if="message.type === 'system'"
          :data="message.data"
          :message-colors="messageColors"
        >
          <slot name="system-message-body" :message="message.data"> </slot>
        </SystemMessage>
      </div>
    </div>
  </div>
</template>

<script>
import TextMessage from './messages/TextMessage.vue'
import FileMessage from './messages/FileMessage.vue'
import EmojiMessage from './messages/EmojiMessage.vue'
import TypingMessage from './messages/TypingMessage.vue'
import SystemMessage from './messages/SystemMessage.vue'
import chatIcon from './assets/chat-icon.svg'

export default {
  components: {
    TextMessage,
    FileMessage,
    EmojiMessage,
    TypingMessage,
    SystemMessage
  },
  props: {
    message: {
      type: Object,
      required: true
    },
    colors: {
      type: Object,
      required: true
    },
    messageStyling: {
      type: Boolean,
      required: true
    },
    user: {
      type: Object,
      required: true
    }
  },
  computed: {
    authorName() {
      return this.user && this.user.name
    },
    chatImageUrl() {
      return (this.user && this.user.imageUrl) || chatIcon
    },
    messageColors() {
      return this.message.author === 'me' ? this.sentColorsStyle : this.receivedColorsStyle
    },
    showAssistantNickname() {
      const name = (this.authorName || '').toLowerCase().replace(/\s+/g, '')
      return (
        this.message.author !== 'me' && this.message.type !== 'system' && name.includes('ai小助手')
      )
    },
    showMessageHeader() {
      return this.message.type !== 'system' && !!this.formattedMessageTime
    },
    formattedMessageTime() {
      const dt = this.resolveMessageDate()
      if (!dt) return ''
      const now = new Date()
      const pad2 = (n) => String(n).padStart(2, '0')
      const hhmmss = `${pad2(dt.getHours())}:${pad2(dt.getMinutes())}:${pad2(dt.getSeconds())}`
      const mmdd = `${pad2(dt.getMonth() + 1)}-${pad2(dt.getDate())}`
      const yy = String(dt.getFullYear()).slice(-2)
      if (
        dt.getFullYear() === now.getFullYear() &&
        dt.getMonth() === now.getMonth() &&
        dt.getDate() === now.getDate()
      ) {
        return hhmmss
      }
      if (dt.getFullYear() === now.getFullYear()) {
        return `${mmdd} ${hhmmss}`
      }
      return `${yy}-${mmdd} ${hhmmss}`
    },
    receivedColorsStyle() {
      return {
        color: this.colors.receivedMessage.text,
        backgroundColor: this.colors.receivedMessage.bg
      }
    },
    sentColorsStyle() {
      return {
        color: this.colors.sentMessage.text,
        backgroundColor: this.colors.sentMessage.bg
      }
    }
  },
  methods: {
    resolveMessageDate() {
      const parseToDate = (v) => {
        if (v == null || v === '') return null
        if (v instanceof Date) return isNaN(v.getTime()) ? null : v
        if (typeof v === 'number') {
          const d = new Date(v)
          return isNaN(d.getTime()) ? null : d
        }
        const s = String(v).trim()
        if (!s) return null
        if (/^\d+$/.test(s)) {
          const d = new Date(Number(s))
          return isNaN(d.getTime()) ? null : d
        }
        const d = new Date(s.replace(' ', 'T'))
        return isNaN(d.getTime()) ? null : d
      }
      const data = this.message && this.message.data ? this.message.data : {}
      let dt =
        parseToDate(this.message.timestamp) ||
        parseToDate(this.message.time) ||
        parseToDate(this.message.createdAt) ||
        parseToDate(data.timestamp) ||
        parseToDate(data.time) ||
        parseToDate(data.createdAt)
      if (dt) return dt
      if (this.message && this.message.id) {
        const m = String(this.message.id).match(/msg-(\d{10,13})/)
        if (m) {
          const n = Number(m[1])
          dt = new Date(m[1].length === 10 ? n * 1000 : n)
          if (!isNaN(dt.getTime())) return dt
        }
      }
      return null
    }
  }
}
</script>

<style lang="scss">
.sc-message {
  margin-bottom: 8px;
  display: flex;
  .sc-message--edited {
    opacity: 0.7;
    word-wrap: normal;
    font-size: xx-small;
    text-align: center;
  }
}

.sc-message--content {
  width: 100%;
  display: flex;
  flex-wrap: wrap;
}

.sc-message--content.sent {
  justify-content: flex-end;
}

.sc-message--content.system {
  justify-content: center;
}

.sc-message--header {
  width: 100%;
  margin-bottom: 4px;
  font-size: 11px;
  line-height: 1.2;
  color: #aaa;
  display: flex;
  align-items: center;
  gap: 8px;
}

.sc-message--content-wrapper {
  display: flex;
}

.sc-message--content-wrapper.sent {
  width: inherit;
  flex-wrap: inherit;
  justify-content: flex-end;
}

.sc-message--content.sent .sc-message--header {
  justify-content: flex-end;
}

.sc-message--content.received .sc-message--header {
  justify-content: flex-start;
  padding-left: 44px;
}

.sc-message--nickname {
  color: #888;
  font-weight: 500;
}

.sc-message--time {
  font-variant-numeric: tabular-nums;
}

.sc-message--content.sent .sc-message--avatar {
  display: none;
}

.sc-message--avatar {
  background-repeat: no-repeat;
  background-size: 100%;
  background-position: center;
  min-width: 32px;
  min-height: 32px;
  border-radius: 50%;
  align-self: flex-end;
  margin-right: 10px;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.08);
}

.sc-message--meta {
  font-size: xx-small;
  margin-bottom: 0px;
  color: white;
  text-align: center;
}

@media (max-width: 450px) {
  .sc-message {
    width: 80%;
  }
}

.tooltip {
  display: block !important;
  z-index: 10000;
  .tooltip-inner {
    background: black;
    color: white;
    border-radius: 16px;
    padding: 5px 10px 4px;
  }
  .tooltip-arrow {
    width: 0;
    height: 0;
    border-style: solid;
    position: absolute;
    margin: 5px;
    border-color: black;
    z-index: 1;
  }
  &[x-placement^='top'] {
    margin-bottom: 5px;
    .tooltip-arrow {
      border-width: 5px 5px 0 5px;
      border-left-color: transparent !important;
      border-right-color: transparent !important;
      border-bottom-color: transparent !important;
      bottom: -5px;
      left: calc(50% - 5px);
      margin-top: 0;
      margin-bottom: 0;
    }
  }
  &[x-placement^='bottom'] {
    margin-top: 5px;
    .tooltip-arrow {
      border-width: 0 5px 5px 5px;
      border-left-color: transparent !important;
      border-right-color: transparent !important;
      border-top-color: transparent !important;
      top: -5px;
      left: calc(50% - 5px);
      margin-top: 0;
      margin-bottom: 0;
    }
  }
  &[x-placement^='right'] {
    margin-left: 5px;
    .tooltip-arrow {
      border-width: 5px 5px 5px 0;
      border-left-color: transparent !important;
      border-top-color: transparent !important;
      border-bottom-color: transparent !important;
      left: -5px;
      top: calc(50% - 5px);
      margin-left: 0;
      margin-right: 0;
    }
  }
  &[x-placement^='left'] {
    margin-right: 5px;
    .tooltip-arrow {
      border-width: 5px 0 5px 5px;
      border-top-color: transparent !important;
      border-right-color: transparent !important;
      border-bottom-color: transparent !important;
      right: -5px;
      top: calc(50% - 5px);
      margin-left: 0;
      margin-right: 0;
    }
  }
  &[aria-hidden='true'] {
    visibility: hidden;
    opacity: 0;
    transition: opacity 0.15s, visibility 0.15s;
  }
  &[aria-hidden='false'] {
    visibility: visible;
    opacity: 1;
    transition: opacity 0.15s;
  }
  &.info {
    $color: rgba(#004499, 0.9);
    .tooltip-inner {
      background: $color;
      color: white;
      padding: 24px;
      border-radius: 5px;
      box-shadow: 0 5px 30px rgba(black, 0.1);
    }
    .tooltip-arrow {
      border-color: $color;
    }
  }
  &.popover {
    $color: #f9f9f9;
    .popover-inner {
      background: $color;
      color: black;
      padding: 24px;
      border-radius: 5px;
      box-shadow: 0 5px 30px rgba(black, 0.1);
    }
    .popover-arrow {
      border-color: $color;
    }
  }
}
</style>
