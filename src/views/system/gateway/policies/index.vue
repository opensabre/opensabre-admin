<template>
  <div>
    <div class="app-container policy-tabs">
      <el-card shadow="never">
        <el-tabs v-model="activeTabName" aria-label="网关策略">
          <el-tab-pane v-for="tab in tabs" :key="tab.name" :label="tab.label" :name="tab.name" />
        </el-tabs>
      </el-card>
    </div>
    <Traffic v-if="activeTab?.group === 'traffic'" :embedded-tab="activeTab.name" />
    <Security v-else-if="activeTab?.group === 'security'" :embedded-tab="activeTab.name" />
    <GlobalRules v-else-if="activeTab?.group === 'global'" :embedded-tab="activeTab.name" />
  </div>
</template>

<script setup lang="ts">
import Traffic from "../traffic/index.vue";
import Security from "../security/index.vue";
import GlobalRules from "../global/index.vue";

defineOptions({ name: "GatewayPolicies" });

const policyTabs = [
  { group: "traffic", name: "rate-limits", label: "限流默认值" },
  { group: "traffic", name: "circuit-breakers", label: "熔断与降级默认值" },
  { group: "traffic", name: "fallbacks", label: "超时默认值" },
  { group: "security", name: "authentication", label: "认证配置" },
  { group: "security", name: "access-lists", label: "黑白名单" },
  { group: "global", name: "filters", label: "全局过滤器" },
  { group: "global", name: "cors", label: "跨域规则" },
] as const;

type PolicyTab = (typeof policyTabs)[number];
const props = defineProps<{ groups: PolicyTab["group"][] }>();
const tabs = computed(() => policyTabs.filter(({ group }) => props.groups.includes(group)));
const activeTabName = ref(tabs.value[0]?.name);
const activeTab = computed(() => tabs.value.find(({ name }) => name === activeTabName.value));
</script>

<style scoped>
.policy-tabs {
  padding-bottom: 0;
}

.policy-tabs :deep(.el-card__body) {
  padding-bottom: 0;
}
</style>
