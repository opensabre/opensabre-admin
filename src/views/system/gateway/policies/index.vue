<template>
  <div>
    <div class="app-container policy-groups">
      <el-tabs v-model="activeGroup" aria-label="网关策略分类">
        <el-tab-pane v-for="group in groups" :key="group" :label="labels[group]" :name="group" />
      </el-tabs>
    </div>
    <Traffic v-if="activeGroup === 'traffic'" />
    <Security v-else-if="activeGroup === 'security'" />
    <GlobalRules v-else-if="activeGroup === 'global'" />
  </div>
</template>

<script setup lang="ts">
import Traffic from "../traffic/index.vue";
import Security from "../security/index.vue";
import GlobalRules from "../global/index.vue";

defineOptions({ name: "GatewayPolicies" });

const labels = {
  traffic: "流量治理",
  security: "安全管理",
  global: "全局规则",
};
const props = defineProps<{ groups: (keyof typeof labels)[] }>();
const activeGroup = ref(props.groups[0]);
</script>

<style scoped>
.policy-groups {
  padding-bottom: 0;
}
</style>
