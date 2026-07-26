<template>
  <div class="glass-card ticker-card">
    <div class="ticker-wrapper">
      <div v-for="(item, index) in tickerItems" :key="index" class="ticker-item">
        <span>{{ item.text }}</span>
        <span style="color: var(--success-color); font-weight: bold;">[生成完成]</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tickerItems = ref([
  {
    "text": "用户 138****3399 完成了局机关年中工作总结讲话稿生成"
  },
  {
    "text": "用户 189****1122 取得了干部任前谈话表态发言材料"
  },
  {
    "text": "用户 131****4455 完成了向分管领导汇报项目推进请示"
  },
  {
    "text": "用户 156****8800 生成了青年干部座谈会扎根基层发言"
  },
  {
    "text": "用户 173****7766 取得了国标公文排版字号与版心规范"
  }
]);
</script>
