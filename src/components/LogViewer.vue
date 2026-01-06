<template>
  <div>
    <el-drawer
      :title="drawerObj.title"
      :visible.sync="drawerObj.visible"
      :class="['ps-drawer__wrapper', 'large']"
      :destroy-on-close="true"
      :before-close="closeDrawer"
      :wrapperClosable="false"
      :append-to-body="false"
    >
      <div class="ps-drawer">
        <div :class="['ps-drawer--body', 'ps-drawer--body_no_footer']">
          <!-- 滚动容器 -->
            <div
              ref="logContainer"
              class="log-container"
              @scroll="throttledScroll"
            >
              <!-- 撑开高度的占位 div -->
              <div :style="{ height: totalHeight + 'px', position: 'relative' }">
                <!-- 实际渲染层 -->
                <div :style="{ transform: `translateY(${offsetY}px)` }">
                  <div
                    v-for="(line, index) in visibleLines"
                    :key="startIndexInFull + index"
                    :data-index="startIndexInFull + index"
                    ref="lineItems"
                    class="log-line"
                  >
                    <span class="line-num">{{ startIndexInFull + index + 1 }}</span>
                    <span class="line-text">{{ line }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- 加载遮罩 -->
            <div v-if="loading" class="loading-overlay">
              <div class="spinner"></div>
              <p>正在解析日志 ...</p>
            </div>
        </div>
      </div>
    </el-drawer>
  </div>
</template>

<script>
export default {
  name: 'LogDetail',
  props: {
    drawerObj: {
      type: Object,
      default: () => ({ visible: false, title: '' }),
    },
  },
  data() {
    return {
      loading: false,
      visibleLines: [],      // 只有这几十行是响应式的
      totalHeight: 0,        // 动态计算的总高度
      offsetY: 0,            // 渲染层偏移量
      startIndexInFull: 0,   // 当前在总数据中的起始下标
      totalLines: 0,
      estimatedRowHeight: 22, // 预估行高
    };
  },
  created() {
    // 关键：非响应式变量，存储 6W+ 数据和位置信息
    this.fullLogData = [];
    this.positionCache = [];
    this.throttledScroll = this.throttle(this.handleScroll, 10);
  },
  watch: {
    'drawerObj.visible'(val) {
      if (val) {
        this.getDetail();
      } else {
        this.resetData();
      }
    },
  },
  updated() {
    // 渲染完成后，测量真实高度并修正
    this.updateHeights();
  },
  methods: {
    throttle(fn, delay) {
      let timer = null;
      return function() {
        if (timer) {
          return false;
        }
        timer = setTimeout(() => {
          fn.apply(this, arguments);
          timer = null;
        }, delay);
      };
    },
    closeDrawer() {
      this.drawerObj.visible = false;
      this.$emit('update:visible', false);
    },
    // 1. 获取详情
    getDetail() {
      this.loading = true;
      // 模拟接口请求
      this.$api.getLogDetail({ file: this.drawerObj.title }).then(res => {
        const rawData = res.data.data || '';
        this.initWorker(rawData);
      }).catch(() => {
        this.loading = false;
      });
    },

    // 2. Web Worker 解析字符串
    initWorker(rawData) {
      const workerCode = `
        self.onmessage = function(e) {
          const lines = e.data.split('\\n');
          self.postMessage(lines);
        };
      `;
      const blob = new Blob([workerCode], { type: 'application/javascript' });
      const worker = new Worker(URL.createObjectURL(blob));

      worker.onmessage = (e) => {
        const lines = e.data;
        this.fullLogData = lines;
        this.totalLines = lines.length;
        // 初始化位置缓存（先用预估高度）
        this.initPositionCache();
        this.loading = false;
        this.$nextTick(() => {
          this.handleScroll(); // 触发首次计算
        });
        worker.terminate();
        URL.revokeObjectURL(blob);
      };
      worker.postMessage(rawData);
    },

    // 3. 初始化位置信息缓存
    initPositionCache() {
      this.positionCache = this.fullLogData.map((_, index) => ({
        index,
        height: this.estimatedRowHeight,
        top: index * this.estimatedRowHeight,
        bottom: (index + 1) * this.estimatedRowHeight,
      }));
      this.totalHeight = this.positionCache[this.positionCache.length - 1].bottom;
    },
    // 4. 二分查找当前 scrollTop 对应的行索引
    binarySearch(scrollTop) {
      let start = 0;
      let end = this.positionCache.length - 1;
      let tempIndex = null;
      while (start <= end) {
        const mid = Math.floor((start + end) / 2);
        const midValue = this.positionCache[mid].bottom;
        if (midValue === scrollTop) {
          return mid + 1;
        }
        if (midValue < scrollTop) {
          start = mid + 1;
        } else {
          if (tempIndex === null || tempIndex > mid) {
            tempIndex = mid;
          }
          end = mid - 1;
        }
      }
      return tempIndex;
    },
    // 5. 核心：滚动处理
    handleScroll() {
      if (this.loading) {
        return false;
      }
      const container = this.$refs.logContainer;
      if (!container) {
        return false;
      }
      const { scrollTop, clientHeight } = container;
      const viewportHeight = clientHeight;
      // 如果已经到底部了（允许 5px 误差）
      // 找到可视区第一行索引
      let currentIdx = this.binarySearch(scrollTop);
      const buffer = 100;
      if (currentIdx === null) {
        currentIdx = this.totalLines - 100;
      }
      // 设置渲染窗口（前 100 行，后 100 行作为缓冲区）
      const renderStart = Math.max(0, currentIdx - buffer);
      const renderEnd = Math.min(this.totalLines, currentIdx + Math.ceil(viewportHeight / 20) + buffer);
      // 切分数据
      this.visibleLines = Object.freeze(this.fullLogData.slice(renderStart, renderEnd));
      // 更新偏移量和起始下标
      this.offsetY = this.positionCache[renderStart].top;
      this.startIndexInFull = renderStart;
    },
    // 6. 核心：测量真实 DOM 高度并修正位置
    updateHeights() {
      const nodes = this.$refs.lineItems;
      if (!nodes || nodes.length === 0) {
        return false;
      }
      let hasChanged = false;
      nodes.forEach((node) => {
        const rect = node.getBoundingClientRect();
        const index = parseInt(node.getAttribute('data-index'), 16);
        const oldHeight = this.positionCache[index]?.height;
        const newHeight = rect.height;
        // 增加一个阈值判断，高度变化超过 0.5px 才处理，避免浏览器次像素计算导致的抖动
        if (Math.abs(oldHeight - newHeight) > 0.5) {
          hasChanged = true;
          const diff = oldHeight - newHeight;
          this.positionCache[index].height = newHeight;
          this.positionCache[index].bottom = this.positionCache[index].bottom - diff;
          for (let i = index + 1; i < this.positionCache.length; i++) {
            this.positionCache[i].top = this.positionCache[i - 1].bottom;
            this.positionCache[i].bottom = this.positionCache[i].bottom - diff;
          }
        }
      });
      if (hasChanged) {
        const lastPos = this.positionCache[this.positionCache.length - 1];
        this.totalHeight = lastPos ? lastPos.bottom : 0;
        // 关键：通知 el-scrollbar 更新滑块状态
        this.$nextTick(() => {
          if (this.$refs.myScrollbar) {
            this.$refs.myScrollbar.update();
          }
        });
      }
    },
    resetData() {
      this.fullLogData = [];
      this.positionCache = [];
      this.visibleLines = [];
      this.totalLines = 0;
      this.totalHeight = 0;
      this.offsetY = 0;
      if (this.$refs.logContainer) {
        this.$refs.logContainer.scrollTop = 0;
      }
    },
    operaCloseEdit() {
      this.drawerObj.visible = false;
    },
  },
};
</script>

<style scoped>
/* 容器必须固定高度 */
.drawer-body-wrapper {
  height: 100%;
  position: relative;
  overflow: hidden;
}

.log-container {
  height: 100%;
  overflow-y: auto;
  background: #1e1e1e; /* 深色背景 */
  color: #d4d4d4;
  font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
  scroll-behavior: auto; /* 必须为 auto，防止平滑滚动计算滞后 */
}

.log-line {
  /* 允许换行，这是动态高度的关键 */
  white-space: pre-wrap;
  word-break: break-all;
  padding: 2px 10px;
  font-size: 14px;
  line-height: 1.5;
  border-bottom: 1px solid #2d2d2d;
  box-sizing: border-box;
  display: flex;
}

.line-num {
  color: #858585;
  width: 65px;
  flex-shrink: 0;
  border-right: 1px solid #3c3c3c;
  margin-right: 10px;
  user-select: none;
  text-align: right;
  padding-right: 8px;
}

.line-text {
  flex: 1;
}

/* 加载状态 */
.loading-overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #fff;
  z-index: 10;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #3498db;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin-bottom: 10px;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
</style>