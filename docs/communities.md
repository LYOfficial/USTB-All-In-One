---
title: 同好社群
aside: false
---

<script setup>
import { computed, ref } from 'vue'
import qqGroups from './.vitepress/data/qqGroups.js'

const query = ref('')

// 兼容全角输入和 Pokémon 等带重音的名称。
const normalize = (text) => text.normalize('NFKD').replace(/[\u0300-\u036f]/g, '').toLowerCase()

const filteredGroups = computed(() => {
  if (!query.value.trim()) return qqGroups

  const terms = normalize(query.value.trim()).split(/\s+/).map(term => {
    // 避免 BA 命中 BanG、NTE 命中 Counter，同时保留 LOL 对 LOLM 的匹配。
    if (/^[a-z]{2}$/.test(term)) return new RegExp(`\\b${term}\\b`)
    if (/^[a-z]{3}$/.test(term)) return new RegExp(`\\b${term}`)
    return term
  })
  return qqGroups.filter(({ name, number, remark, aliases = [] }) => {
    const text = normalize([name, number, remark, ...aliases].join(' '))
    return terms.every(term => typeof term === 'string' ? text.includes(term) : term.test(text))
  })
})
</script>

## QQ群列表 {#communities-groups}

<div class="qq-group-search">
  <label>
    <span class="vpi-search" aria-hidden="true"></span>
    <input
      v-model="query"
      type="search"
      aria-label="搜索 QQ 群"
      placeholder="搜群名、群号或别名"
      @keydown.esc="query = ''"
    />
  </label>
  <span role="status">{{ query.trim() ? `找到 ${filteredGroups.length} 个` : `共 ${qqGroups.length} 个` }}</span>
</div>

<SiteSection v-if="filteredGroups.length">
  <QqGroupCard
    v-for="group in filteredGroups"
    :key="group.number"
    :number="group.number"
    :name="group.name"
    :remark="group.remark || (query.trim() ? group.aliases?.[0] : '')"
    :join-url="group.joinUrl"
  />
</SiteSection>

<p v-else>没有找到匹配的群，试试游戏全名、缩写或群号。</p>
