<script setup lang="ts">
import { computed, ref } from "vue";

const project = {
  "id": "hxwin-61706",
  "port": 61706,
  "framework": "vue",
  "title": "兽医疫苗免疫计划",
  "subtitle": "犬猫档案、免疫规则、批号追踪与未来接种提醒。",
  "stack": "Vue3 + Vite + TypeScript",
  "accent": "#8a5a44",
  "filters": [
    "全部",
    "幼犬幼猫",
    "成年加强",
    "狂犬疫苗",
    "过敏史"
  ],
  "metrics": [
    [
      "动物档案",
      "92只"
    ],
    [
      "两周待接种",
      "17只"
    ],
    [
      "逾期提醒",
      "4只"
    ],
    [
      "过敏记录",
      "3条"
    ]
  ],
  "fields": [
    "宠物名",
    "物种",
    "年龄",
    "疫苗类型",
    "批号",
    "下次接种"
  ],
  "records": [
    [
      "布丁",
      "犬",
      "4月龄",
      "四联",
      "VAX-D2406",
      "2026-07-01"
    ],
    [
      "小橘",
      "猫",
      "2岁",
      "猫三联",
      "VAX-C2405",
      "2026-06-28"
    ],
    [
      "Lucky",
      "犬",
      "6岁",
      "狂犬",
      "RAB2404",
      "2026-07-12"
    ]
  ],
  "details": [
    [
      "规则生成",
      "按幼龄首免、加强免疫和狂犬疫苗周期生成建议日期。"
    ],
    [
      "医生调整",
      "医生可修改系统建议，保留禁忌和延期原因。"
    ],
    [
      "不良反应",
      "接种后过敏、发热、精神状态异常可追加记录。"
    ]
  ],
  "chart": [
    31,
    46,
    72,
    39,
    58
  ],
  "form": [
    "宠物名",
    "疫苗类型",
    "批号",
    "下次接种日期"
  ]
} as const;
const filter = ref<string>(project.filters[0]);
const selected = ref(0);
const visibleRecords = computed(() => {
  if (filter.value === project.filters[0]) return project.records;
  return project.records.filter((row) => row.join(" ").includes(filter.value));
});
const rows = computed(() => visibleRecords.value.length ? visibleRecords.value : project.records);
</script>

<template>
  <main class="app-shell" :style="{ '--accent': project.accent }">
    <header class="topbar">
      <div>
        <p class="eyebrow">{{ project.stack }}</p>
        <h1>{{ project.title }}</h1>
        <p class="subtitle">{{ project.subtitle }}</p>
      </div>
      <div class="port-card">
        <span>本地开发端口</span>
        <strong>{{ project.port }}</strong>
        <span>{{ project.id }}</span>
      </div>
    </header>

    <section class="workspace">
      <div>
        <div class="metric-grid">
          <article class="metric" v-for="item in project.metrics" :key="item[0]">
            <span>{{ item[0] }}</span>
            <strong>{{ item[1] }}</strong>
          </article>
        </div>

        <section class="panel">
          <h2>专业记录列表</h2>
          <div class="filters">
            <button v-for="item in project.filters" :key="item" :class="['chip', { active: filter === item }]" @click="filter = item">
              {{ item }}
            </button>
          </div>
          <table class="data-table">
            <thead>
              <tr><th v-for="field in project.fields" :key="field">{{ field }}</th></tr>
            </thead>
            <tbody>
              <tr v-for="(row, index) in rows" :key="row.join('-')" :class="{ selected: selected === index }" @click="selected = index">
                <td v-for="cell in row" :key="cell">{{ cell }}</td>
              </tr>
            </tbody>
          </table>
        </section>

        <section class="panel">
          <h2>指标趋势</h2>
          <div class="chart" aria-label="指标趋势图">
            <div class="bar" v-for="(value, index) in project.chart" :key="index" :style="{ height: value + '%' }">
              <span>{{ value }}</span>
            </div>
          </div>
          <p class="mini-note">图表使用前端mock数据展示关键指标变化，适合作为后续接口联调的UI骨架。</p>
        </section>
      </div>

      <aside>
        <section class="panel">
          <h2>详情工作区</h2>
          <div class="detail-list">
            <div class="detail-item" v-for="item in project.details" :key="item[0]">
              <strong>{{ item[0] }}</strong>
              <p>{{ item[1] }}</p>
            </div>
          </div>
        </section>

        <section class="panel">
          <h2>快速录入</h2>
          <div class="form-grid">
            <label v-for="field in project.form" :key="field">{{ field }}<input :placeholder="'填写' + field" /></label>
            <textarea placeholder="补充专业备注"></textarea>
          </div>
          <div class="actions">
            <button class="primary">保存记录</button>
            <button class="secondary">导出JSON</button>
          </div>
        </section>
      </aside>
    </section>
  </main>
</template>
