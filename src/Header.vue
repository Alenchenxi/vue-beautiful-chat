<template>
  <div class="sc-header" :style="{background: colors.header.bg, color: colors.header.text}">
    <slot>
      <img v-if="titleImageUrl" class="sc-header--img" :src="titleImageUrl" alt="" />
      <div class="sc-header--title">{{ title }}</div>
    </slot>
    <div v-if="showCloseButton" class="sc-header--actions">
      <div v-click-outside="closeMenu" class="sc-header--menu-wrapper">
        <div class="sc-header--menu-trigger" @click.stop="toggleMenu">
          <svg width="16" height="16" viewBox="0 0 16 16" fill="currentColor">
            <circle cx="3" cy="8" r="1.5" />
            <circle cx="8" cy="8" r="1.5" />
            <circle cx="13" cy="8" r="1.5" />
          </svg>
        </div>
        <transition name="menu-fade">
          <div v-show="showMenu" class="sc-header--menu-dropdown">
            <div class="sc-header--menu-item" @click="toggleExpand">
              <svg
                v-if="isExpanded"
                width="16"
                height="16"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
                style="margin-right: 8px; flex-shrink: 0;"
              >
                <polyline points="4 14 10 14 10 20"></polyline>
                <polyline points="20 10 14 10 14 4"></polyline>
                <line x1="14" y1="10" x2="21" y2="3"></line>
                <line x1="3" y1="21" x2="10" y2="14"></line>
              </svg>
              <svg
                v-else
                width="16"
                height="16"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
                style="margin-right: 8px; flex-shrink: 0;"
              >
                <polyline points="15 3 21 3 21 9"></polyline>
                <polyline points="9 21 3 21 3 15"></polyline>
                <line x1="21" y1="3" x2="14" y2="10"></line>
                <line x1="3" y1="21" x2="10" y2="14"></line>
              </svg>
              {{ isExpanded ? '折叠窗口' : '展开窗口' }}
            </div>
          </div>
        </transition>
      </div>
      <div class="sc-header--close-button" @click="$emit('close')">
        <svg
          width="12"
          height="12"
          viewBox="0 0 12 12"
          fill="none"
          stroke="currentColor"
          stroke-width="1.8"
          stroke-linecap="round"
        >
          <line x1="1" y1="1" x2="11" y2="11" />
          <line x1="11" y1="1" x2="1" y2="11" />
        </svg>
      </div>
    </div>
  </div>
</template>

<script>
import {mapState} from './store/'

export default {
  props: {
    title: {
      type: String,
      required: true
    },
    colors: {
      type: Object,
      required: true
    }
  },
  data() {
    return {
      inUserList: false,
      showMenu: false,
      isExpanded: false
    }
  },
  computed: {
    ...mapState(['disableUserListToggle', 'titleImageUrl', 'showCloseButton'])
  },
  methods: {
    toggleUserList() {
      this.inUserList = !this.inUserList
      this.$emit('userList', this.inUserList)
    },
    toggleMenu() {
      this.showMenu = !this.showMenu
    },
    closeMenu() {
      this.showMenu = false
    },
    toggleExpand() {
      this.isExpanded = !this.isExpanded
      this.showMenu = false
      this.$emit('expandToggle', this.isExpanded)
    }
  },
  directives: {
    'click-outside': {
      bind(el, binding) {
        el._clickOutside = function (event) {
          if (!(el === event.target || el.contains(event.target))) {
            binding.value()
          }
        }
        document.addEventListener('click', el._clickOutside)
      },
      unbind(el) {
        document.removeEventListener('click', el._clickOutside)
      }
    }
  }
}
</script>

<style scoped>
.sc-header {
  min-height: 54px;
  border-top-left-radius: 10px;
  border-top-right-radius: 10px;
  padding: 0 16px;
  position: relative;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  cursor: move;
  z-index: 200;
  background-image: linear-gradient(
    135deg,
    rgba(255, 255, 255, 0.1) 0%,
    rgba(255, 255, 255, 0) 100%
  );
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
}

.sc-header--img {
  border-radius: 50%;
  padding: 6px;
  width: 38px;
  height: 38px;
}

.sc-header--title {
  padding: 0 12px;
  flex: 1;
  user-select: none;
  font-size: 15px;
  font-weight: 600;
  letter-spacing: 0.3px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.sc-header--actions {
  display: flex;
  align-items: center;
  gap: 2px;
  margin-left: auto;
  flex-shrink: 0;
}

.sc-header--menu-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.sc-header--menu-trigger {
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  border-radius: 6px;
  opacity: 0.85;
  transition: all 0.2s ease;
}

.sc-header--menu-trigger:hover {
  opacity: 1;
  background-color: rgba(255, 255, 255, 0.2);
  transform: scale(1.05);
}

.sc-header--menu-dropdown {
  position: absolute;
  top: calc(100% + 6px);
  right: 0;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12), 0 2px 8px rgba(0, 0, 0, 0.06);
  min-width: 150px;
  z-index: 100;
  overflow: hidden;
  border: 1px solid rgba(0, 0, 0, 0.06);
}

.sc-header--menu-item {
  padding: 10px 14px;
  font-size: 13px;
  color: #333;
  cursor: pointer;
  white-space: nowrap;
  transition: background-color 0.15s ease;
  display: flex;
  align-items: center;
}

.sc-header--menu-item:hover {
  background-color: #f0f4ff;
  color: #4e8cff;
}

.sc-header--close-button {
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  border-radius: 6px;
  opacity: 0.85;
  transition: all 0.2s ease;
  flex-shrink: 0;
}

.sc-header--close-button:hover {
  opacity: 1;
  background-color: rgba(255, 255, 255, 0.2);
  transform: rotate(90deg) scale(1.1);
}

/* Menu transition */
.menu-fade-enter-active {
  transition: all 0.2s ease;
}
.menu-fade-leave-active {
  transition: all 0.15s ease;
}
.menu-fade-enter,
.menu-fade-leave-to {
  opacity: 0;
  transform: translateY(-6px) scale(0.95);
}

@media (max-width: 450px) {
  .sc-header {
    border-radius: 0px;
  }
}
</style>
