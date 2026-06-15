<template>
  <div class="card">
    <div class="heatmap-header">
      <button class="nav-btn" @click="prevYear">← 上年</button>
      <div class="heatmap-title">
        {{ year }}年 年度热力图
      </div>
      <button class="nav-btn" @click="nextYear">下年 →</button>
    </div>

    <div v-if="stats" class="stats-panel">
      <div class="stat-card green">
        <div class="stat-num">{{ stats.totalAnswered }}</div>
        <div class="stat-label">✓ 已回答</div>
      </div>
      <div class="stat-card purple">
        <div class="stat-num">{{ stats.totalWords }}</div>
        <div class="stat-label">📝 总字数</div>
      </div>
      <div class="stat-card orange">
        <div class="stat-num">{{ stats.avgWords }}</div>
        <div class="stat-label">📊 平均字数</div>
      </div>
      <div class="stat-card blue">
        <div class="stat-num">{{ stats.maxStreak }}</div>
        <div class="stat-label">🔥 最长连续</div>
      </div>
    </div>

    <div class="heatmap-container">
      <div class="heatmap-months">
        <div v-for="m in months" :key="m" class="month-label">{{ m }}月</div>
      </div>
      
      <div class="heatmap-wrapper">
        <div class="heatmap-weekdays">
          <div v-for="w in weekdays" :key="w" class="weekday-label">{{ w }}</div>
        </div>
        
        <div class="heatmap-grid">
          <div
            v-for="(day, idx) in heatmapDays"
            :key="idx"
            class="heatmap-cell"
            :class="getCellClass(day)"
            :style="getCellStyle(day)"
            :title="getTooltip(day)"
            :tabindex="day.isEmpty ? -1 : 0"
            role="button"
            @click="selectDay(day)"
            @keyup.enter="selectDay(day)"
          ></div>
        </div>
      </div>
    </div>

    <div class="heatmap-legend">
      <span class="legend-label">少</span>
      <div v-for="i in 5" :key="i" class="legend-cell" :style="getLegendStyle(i)"></div>
      <span class="legend-label">多</span>
    </div>

    <div v-if="selectedDay && selectedDay.hasData" class="day-detail">
      <h4>📌 {{ formatFullDate(selectedDay.date) }}</h4>
      <p class="q-text">❓ {{ selectedDay.question }}</p>
      <div v-if="selectedDay.answered">
        <p class="a-text">{{ truncateText(selectedDay.answer, 200) }}</p>
        <p class="word-count">字数：{{ selectedDay.wordCount }}</p>
      </div>
      <div v-else class="empty-note">这一天没有回答</div>
    </div>

    <div v-if="!selectedDay && heatmapDays.length > 0" class="empty-note">
      点击格子查看当天详情
    </div>

    <div v-if="loading" class="empty-note">加载中...</div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

const props = defineProps({
  yearData: Object,
  loading: Boolean,
  year: Number
})

const emit = defineEmits(['prev-year', 'next-year'])

const weekdays = ['日', '一', '二', '三', '四', '五', '六']
const months = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
const selectedDay = ref(null)

const heatmapDays = computed(() => {
  if (!props.yearData?.days) return []
  
  const y = props.year
  const firstDay = new Date(y, 0, 1)
  const lastDay = new Date(y, 11, 31)
  
  const days = []
  const startPadding = firstDay.getDay()
  const endPadding = 6 - lastDay.getDay()
  
  for (let i = 0; i < startPadding; i++) {
    days.push({ isEmpty: true })
  }
  
  const answers = props.yearData.days
  for (let d = new Date(firstDay); d <= lastDay; d.setDate(d.getDate() + 1)) {
    const dateStr = formatDateStr(d)
    const entry = answers[dateStr]
    if (entry) {
      days.push({
        date: dateStr,
        hasData: true,
        answered: entry.answered,
        answer: entry.answer || '',
        question: entry.question || '',
        wordCount: (entry.answer || '').length,
        month: d.getMonth() + 1,
        day: d.getDate()
      })
    } else {
      days.push({
        date: dateStr,
        hasData: false,
        answered: false,
        answer: '',
        question: '',
        wordCount: 0,
        month: d.getMonth() + 1,
        day: d.getDate()
      })
    }
  }
  
  for (let i = 0; i < endPadding; i++) {
    days.push({ isEmpty: true })
  }
  
  return days
})

const stats = computed(() => {
  if (!props.yearData?.stats) return null
  return props.yearData.stats
})

function formatDateStr(date) {
  const y = date.getFullYear()
  const m = String(date.getMonth() + 1).padStart(2, '0')
  const d = String(date.getDate()).padStart(2, '0')
  return `${y}-${m}-${d}`
}

function getMaxWordCount() {
  if (!heatmapDays.value) return 0
  let max = 0
  heatmapDays.value.forEach(day => {
    if (day.wordCount && day.wordCount > max) {
      max = day.wordCount
    }
  })
  return max || 500
}

function getCellClass(day) {
  if (day.isEmpty) return 'empty'
  if (!day.hasData) return 'no-data'
  if (!day.answered) return 'unanswered'
  return 'answered'
}

function getCellStyle(day) {
  if (day.isEmpty || !day.hasData || !day.answered) return {}
  
  const maxWords = getMaxWordCount()
  const words = day.wordCount || 0
  let intensity = 1
  
  if (maxWords > 0) {
    intensity = Math.min(1, Math.max(0.2, words / maxWords))
  }
  
  const r = Math.round(72 + (56 * intensity))
  const g = Math.round(187 - (20 * intensity))
  const b = Math.round(120 - (20 * intensity))
  
  return {
    backgroundColor: `rgb(${r}, ${g}, ${b})`
  }
}

function getLegendStyle(level) {
  const intensity = level * 0.2
  const r = Math.round(72 + (56 * intensity))
  const g = Math.round(187 - (20 * intensity))
  const b = Math.round(120 - (20 * intensity))
  return {
    backgroundColor: `rgb(${r}, ${g}, ${b})`
  }
}

function getTooltip(day) {
  if (day.isEmpty) return ''
  if (!day.hasData) return `${day.date}: 无记录`
  if (!day.answered) return `${day.date}: 未回答`
  return `${day.date}: ${day.wordCount} 字`
}

function selectDay(day) {
  if (day.isEmpty) return
  selectedDay.value = day
}

function prevYear() {
  emit('prev-year')
}

function nextYear() {
  emit('next-year')
}

function formatFullDate(dateStr) {
  if (!dateStr) return ''
  const d = new Date(dateStr)
  const weekdays = ['周日', '周一', '周二', '周三', '周四', '周五', '周六']
  return `${d.getFullYear()}年${d.getMonth() + 1}月${d.getDate()}日 ${weekdays[d.getDay()]}`
}

function truncateText(text, maxLen) {
  if (!text) return ''
  if (text.length <= maxLen) return text
  return text.substring(0, maxLen) + '...'
}

watch(() => props.yearData, () => {
  selectedDay.value = null
})
</script>
