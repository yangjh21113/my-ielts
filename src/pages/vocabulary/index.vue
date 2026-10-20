<!-- eslint-disable eslint-comments/no-unlimited-disable -->
<script setup generic="T extends any, O extends any">
import vocabulary from './vocabulary'
import { isImmersive } from '~/composables/immersive'

const CHAPTER_KEY = 'vocabulary_chapter'

const isTrainingModel = ref(false)
const isSentenceModel = ref(false)
const isShowMeaning = ref(true)
const isAutoPlayWordAudio = ref(true)
const isOnlyShowErrors = ref(false)
const isOnlyShowCompleted = ref(false)
const isFinishTraining = ref(false)
const isShowSource = ref(false)
// 沉浸模式：共享全局状态（同时隐藏全局导航/页头/页脚）
const isImmersiveModel = isImmersive

// 是否处于练习模式（单词或句子），两个开关互斥，但模板里统一按「练习中」处理
const isPracticeModel = computed(() => isTrainingModel.value || isSentenceModel.value)

// 每个单词是否点开「眼睛」显示原词，用响应式 Map 记录（item 本身来自原始数据对象，不是响应式的）
const showSourceMap = reactive({})

// 乱序触发器：点击「打乱顺序」时自增，驱动 wordList computed 重新随机。不持久化，刷新回 0 即恢复原序
const shuffleTrigger = ref(0)

// Fisher-Yates 洗牌：返回新数组，不 mutate 原数组（保护 vocabulary 源数据）
function shuffleArray(arr) {
  const a = [...arr]
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[a[i], a[j]] = [a[j], a[i]]
  }
  return a
}

// 点击「打乱顺序」：触发器自增，wordList computed 随之重新洗牌一次
function shuffleNow() {
  shuffleTrigger.value++
}

// 把一组单词按给定的大小切回多个分组（保持分组数量/颜色条带不动，但单词已被整体打散）
function chunkWords(allItems, sizes) {
  const chunks = []
  let idx = 0
  for (const size of sizes) {
    chunks.push(allItems.slice(idx, idx + size))
    idx += size
  }
  return chunks
}

// 打散当前章节内所有单词，再按原分组大小切回：单词可落到整章任意位置，不再局限于原小词群
function shuffleChapterWords(chapter) {
  const sizes = chapter.words.map(g => g.length)
  return { ...chapter, words: chunkWords(shuffleArray(chapter.words.flat()), sizes) }
}

const trainingStats = ref('')
const keyword = ref('')
const chapters = Object.keys(vocabulary)
const category = ref(localStorage.getItem(CHAPTER_KEY) || chapters[0])

const loaded = ref(false)
const refVocabulary = reactive(vocabulary)
const wordList = computed(() => {
  const keywordValue = keyword.value.trim().toLowerCase()
  const categoryValue = category.value
  // 读取触发器以建立响应式依赖；> 0 时对分组内单词顺序随机打乱
  const shouldShuffle = shuffleTrigger.value > 0

  // 先按章节选择过滤
  let targetChapters = {}
  if (categoryValue)
    targetChapters = { [categoryValue]: vocabulary[categoryValue] }
  else
    targetChapters = vocabulary

  // 无关键词时直接返回所有章节
  if (!keywordValue) {
    if (!shouldShuffle)
      return targetChapters

    // 乱序态：章节顺序随机 + 每个章节内所有单词整体打散后按原分组大小切回，
    // 单词可落到整章任意位置，不再只在小词群内活动
    const shuffled = {}
    const chapterKeys = shuffleArray(Object.keys(targetChapters))
    for (const chapterKey of chapterKeys)
      shuffled[chapterKey] = shuffleChapterWords(targetChapters[chapterKey])
    return shuffled
  }

  // 有关键词时，模糊匹配 word、meaning、example
  const result = {}
  for (const [chapterKey, chapter] of Object.entries(targetChapters)) {
    const filteredGroups = []
    for (const group of chapter.words) {
      const filteredItems = group.filter((item) => {
        // 匹配单词数组
        const wordMatch = item.word.some(w => w.toLowerCase().includes(keywordValue))
        // 匹配词义
        const meaningMatch = item.meaning.includes(keywordValue)
        // 匹配例句
        const exampleMatch = item.example?.toLowerCase().includes(keywordValue)
        return wordMatch || meaningMatch || exampleMatch
      })
      if (filteredItems.length > 0)
        filteredGroups.push(filteredItems)
    }
    if (filteredGroups.length > 0) {
      const sizes = filteredGroups.map(g => g.length)
      result[chapterKey] = {
        ...chapter,
        words: shouldShuffle ? chunkWords(shuffleArray(filteredGroups.flat()), sizes) : filteredGroups,
        groupCount: filteredGroups.length,
        wordCount: filteredGroups.reduce((sum, g) => sum + g.length, 0),
      }
    }
  }
  return result
})

// 搜索匹配到的章节数量
const searchResultCount = computed(() => {
  if (!keyword.value.trim())
    return 0
  return Object.keys(wordList.value).length
})

// 从 1 开始、按当前展示顺序给每个单词编序号（乱序后和 item.id 不同）。key 用稳定的 item.id
const displayOrderMap = computed(() => {
  const map = {}
  let n = 0
  for (const chapter of Object.values(wordList.value)) {
    for (const group of chapter.words) {
      for (const item of group) {
        n++
        map[item.id] = n
      }
    }
  }
  return map
})

watch(category, (newVal, oldVal) => {
  // console.log(newVal, oldVal)
  localStorage.setItem(CHAPTER_KEY, newVal)
})

// 清空当前练习进度：输入框内容、作答状态、眼睛展开、统计
function resetTrainingInputs() {
  isFinishTraining.value = false
  isOnlyShowErrors.value = false
  isOnlyShowCompleted.value = false
  isImmersiveModel.value = false
  for (const el of document.querySelectorAll('.word-input'))
    el.value = ''
  for (const chapter of Object.values(vocabulary)) {
    for (const group of chapter.words) {
      for (const item of group) {
        item.spellValue = ''
        item.spellError = false
      }
    }
  }
  for (const k of Object.keys(showSourceMap))
    delete showSourceMap[k]
  trainingStats.value = calcStats()
}

// 单词练习 / 句子练习互斥：开启一个时关掉另一个，并清空旧进度
watch(isTrainingModel, (v) => {
  if (v) {
    isSentenceModel.value = false
    resetTrainingInputs()
  }
})
watch(isSentenceModel, (v) => {
  if (v) {
    isTrainingModel.value = false
    resetTrainingInputs()
  }
})

function calcStats() {
  let error = 0
  let missing = 0
  let correct = 0
  if (isPracticeModel.value) {
    for (const chapter of Object.values(wordList.value)) {
      for (const group of chapter.words) {
        for (const item of group) {
          if (item.spellValue) {
            if (item.spellError)
              error++
            else
              correct++
          }
          else { missing++ }
        }
      }
    }
  }
  return `${missing} 个未完成，${correct} 个正确，${error} 个错误`
}

onMounted(() => {
  loaded.value = true

  // 只能同时播放一个音频
  const audioTags = document.getElementsByTagName('audio')
  for (const audio of audioTags) {
    audio.onplay = () => {
      for (const _audio of audioTags) {
        _audio.blur()
        if (audio !== _audio)
          _audio.pause()
      }
    }
  }
})

onUpdated(() => {
  // 音频再切换 SRC 之后需要调用一下 load() 不然看不到效果
  for (const el of document.getElementsByTagName('audio'))
    el.load()
})

document.addEventListener('keydown', (ev) => {
  // 激活的那个音频可以通过方向键进行快进/退
  if (['ArrowLeft', 'ArrowRight', ' '].includes(ev.key)) {
    ev.preventDefault()
    const audioTags = document.getElementsByTagName('audio')
    const keyMap = {
      ArrowLeft: -5,
      ArrowRight: 5,
    }
    for (const audioTag of audioTags) {
      audioTag.blur()
      if (keyMap[ev.key]) {
        const step = keyMap[ev.key]
        audioTag.currentTime = audioTag.currentTime + step
        // console.log(step, audioT ag.currentTime)
      }
      if (ev.key === ' ') {
        if (audioTag.paused)
          audioTag.play()
        else
          audioTag.pause()
      }
    }
  }
})

let audio = null
function play(audioPath) {
  if (audio) {
    audio.pause()
    audio.currentTime = 0
  }
  audio = document.createElement('audio')
  audio.src = audioPath
  audio.play()
}

function copyText(item) {
  // 句子练习模式：复制例句；其它模式复制「单词 词性 词义」
  const text = isSentenceModel.value ? (item.example || '') : `${item.word} ${item.pos} ${item.meaning}`
  navigator.clipboard.writeText(text)
}

function onInputKeydown(e) {
  e.stopPropagation()
  const { key, target } = e
  // console.log(key, target.id)
  if (key === 'Enter') {
    // textarea 里 Enter 默认换行，这里统一阻止，只用于跳下一个练习框
    e.preventDefault()
    // 按当前 DOM 顺序切换到下一个可见的练习输入框（乱序后不能再用 id 加 1，那还是原始顺序）
    const inputs = [...document.querySelectorAll('.word-input')].filter(el => el.offsetParent !== null)
    const next = inputs[inputs.indexOf(target) + 1]
    if (next)
      next.focus()
  }
}

function onInputFocusIn(e, audioPath) {
  if (isAutoPlayWordAudio.value)
    play(audioPath)
}

// 归一化答案：小写、合并连续空白、去首尾空白（标点保留，用于例句对比）
function normalizeAnswer(s) {
  return s.trim().toLowerCase().replace(/\s+/g, ' ')
}

// 判断当前输入是否等于目标：句子模式比例句，单词模式比单词
function isCorrectAnswer(item, raw) {
  if (isSentenceModel.value)
    return normalizeAnswer(raw) === normalizeAnswer(item.example || '')
  return item.word.map(v => v.toLowerCase().trim()).includes(raw.toLowerCase().trim())
}

function onInputFocusOut(e, item) {
  const { target } = e
  const raw = target.value
  if (raw.trim().length < 1) {
    item.spellValue = ''
    item.spellError = false
  }
  else {
    item.spellValue = isSentenceModel.value ? normalizeAnswer(raw) : raw.toLowerCase().trim()
    item.spellError = !isCorrectAnswer(item, raw)
  }
  trainingStats.value = calcStats()
}

function getInputStyleClass(item) {
  const cls = {
    error: 'ml-4 bg-red-50 border border-red-500 text-red-900 placeholder-red-700 text-sm rounded-lg focus:ring-red-500 dark:bg-gray-700 focus:border-red-500 inline-block p-2.5 dark:text-red-500 dark:placeholder-red-500 dark:border-red-500',
    normal: 'ml-4 inline-block border border-gray-300 rounded-lg bg-gray-50 p-2.5 text-sm text-gray-900 dark:border-gray-600 focus:border-blue-500 dark:bg-gray-700 dark:text-white focus:ring-blue-500 dark:focus:border-blue-500 dark:focus:ring-blue-500 dark:placeholder-gray-400',
    success: 'ml-4 bg-green-50 border border-green-500 text-green-900 dark:text-green-400 placeholder-green-700 dark:placeholder-green-500 text-sm rounded-lg focus:ring-green-500 focus:border-green-500 inline-block p-2.5 dark:bg-gray-700 dark:border-green-500',
  }
  if (isFinishTraining.value) {
    if (item.spellError)
      return cls.error
    if (item.spellValue.length > 0 && !item.spellError)
      return cls.success
  }
  return cls.normal
}

// 句子练习的 textarea 样式：根据作答对错着色（不带 w-full，避免撑满整行导致和图标换行）
function getSentenceStyleClass(item) {
  const cls = {
    error: 'ml-4 mr-4 align-middle bg-red-50 border border-red-500 text-red-900 placeholder-red-700 text-sm rounded-lg focus:ring-red-500 dark:bg-gray-700 focus:border-red-500 inline-block p-2.5 dark:text-red-500 dark:placeholder-red-500 dark:border-red-500',
    normal: 'ml-4 mr-4 align-middle inline-block border border-gray-300 rounded-lg bg-gray-50 p-2.5 text-sm text-gray-900 dark:border-gray-600 focus:border-blue-500 dark:bg-gray-700 dark:text-white focus:ring-blue-500 dark:focus:border-blue-500 dark:focus:ring-blue-500 dark:placeholder-gray-400',
    success: 'ml-4 mr-4 align-middle bg-green-50 border border-green-500 text-green-900 dark:text-green-400 placeholder-green-700 dark:placeholder-green-500 text-sm rounded-lg focus:ring-green-500 focus:border-green-500 inline-block p-2.5 dark:bg-gray-700 dark:border-green-500',
  }
  if (isFinishTraining.value) {
    if (item.spellError)
      return cls.error
    if (item.spellValue.length > 0 && !item.spellError)
      return cls.success
  }
  return cls.normal
}

function toggleOnlyCompleted() {
  isOnlyShowCompleted.value = !isOnlyShowCompleted.value
  if (isOnlyShowCompleted.value)
    isOnlyShowErrors.value = false
}

// 是否显示某一行：练习模式下按「仅展示错词 / 仅展示已完成」过滤，非练习模式全部显示
function isRowVisible(item) {
  if (!isPracticeModel.value)
    return true
  if (isOnlyShowErrors.value)
    return item.spellError
  if (isOnlyShowCompleted.value)
    return !!item.spellValue
  return true
}

function toggleOnlyErrors() {
  isOnlyShowErrors.value = !isOnlyShowErrors.value
  if (isOnlyShowErrors.value)
    isOnlyShowCompleted.value = false
}

function toggleImmersive() {
  isImmersiveModel.value = !isImmersiveModel.value
}

function copyAllError() {
  const errorWords = []
  for (const chapter of Object.values(wordList.value)) {
    for (const group of chapter.words) {
      for (const item of group) {
        if (item.spellError) {
          if (isSentenceModel.value)
            errorWords.push(item.example)
          else
            errorWords.push(`${item.word} ${item.pos} ${item.meaning}`)
        }
      }
    }
  }
  navigator.clipboard.writeText(errorWords.join('\n\n'))
}

function scrollToChapter(chapterKey) {
  const el = document.getElementById(`chapter_${chapterKey}`)
  if (el)
    el.scrollIntoView({ behavior: 'smooth', block: 'start' })
}
</script>

<template>
  <div class="px-4 pt-6 2xl:px-0">
    <div v-if="!isImmersiveModel" class="mb-4 flex items-center gap-2">
      <div class="relative w-80">
        <div class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3">
          <svg
            class="h-4 w-4 text-gray-500 dark:text-gray-400" aria-hidden="true"
            xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 20 20"
          >
            <path
              stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="m19 19-4-4m0-7A7 7 0 1 1 1 8a7 7 0 0 1 14 0Z"
            />
          </svg>
        </div>
        <input
          v-model="keyword" type="search"
          class="block w-full border border-gray-300 rounded-lg bg-gray-50 p-2.5 pl-10 text-sm text-gray-900 dark:border-gray-600 focus:border-blue-500 dark:bg-gray-700 dark:text-white focus:ring-blue-500 dark:focus:border-blue-500 dark:focus:ring-blue-500 dark:placeholder-gray-400"
          placeholder="搜索单词、词义、例句..."
        >
      </div>
      <span v-if="keyword.trim()" class="text-sm text-gray-500 dark:text-gray-400">
        命中 {{ searchResultCount }} 个章节
      </span>
    </div>
    <div
      class="border border-gray-200 rounded-lg bg-white p-4 shadow-sm dark:border-gray-700 dark:bg-gray-800 sm:p-6"
      :class="isPracticeModel ? 'flex flex-col' : ''"
      :style="isPracticeModel ? (isImmersiveModel ? 'height: calc(100vh - 2rem)' : 'height: calc(100vh - 6rem)') : ''"
    >
      <!-- Card header -->
      <div v-if="!isImmersiveModel" class="shrink-0 items-center justify-between lg:flex">
        <div class="mb-4 lg:mb-0">
          <h3 class="mb-2 text-xl font-bold text-gray-900 dark:text-white">
            雅思词汇真经
          </h3>
          <span class="text-base font-normal text-gray-500 dark:text-gray-400">涵盖雅思必备核心词，逻辑词群记忆法</span>
        </div>
        <div class="items-center sm:flex">
          <div class="flex items-center">
            <select
              v-model="category"
              class="block w-full flex-1 border border-gray-300 rounded-lg bg-gray-50 p-2.5 text-sm text-gray-900 dark:border-gray-600 focus:border-blue-500 dark:bg-gray-700 dark:text-white focus:ring-blue-500 dark:focus:border-blue-500 dark:focus:ring-blue-500 dark:placeholder-gray-400"
            >
              <option value="">
                全部章节
              </option>
              <option v-for="(_, k) in refVocabulary" :key="k" :value="k">
                {{ k }}
              </option>
            </select>
            <!-- <input type="text" name="email" class="ml-3 block w-full border border-gray-300 rounded-lg bg-gray-50 p-2.5 text-gray-900 dark:border-gray-600 focus:border-primary-500 dark:bg-gray-700 sm:text-sm dark:text-white focus:ring-primary-500 dark:focus:border-primary-500 dark:focus:ring-primary-500 dark:placeholder-gray-400" placeholder="关键词"> -->
            <!-- <div class="relative ml-2 flex-1">
              <div class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3">
                <svg class="h-4 w-4 text-gray-500 dark:text-gray-400" aria-hidden="true"
                  xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 20 20">
                  <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                    d="m19 19-4-4m0-7A7 7 0 1 1 1 8a7 7 0 0 1 14 0Z" />
                </svg>
              </div>
              <input v-model="keyword" type="search"
                class="block w-full border border-gray-300 rounded-lg bg-gray-50 p-2.5 pl-10 text-sm text-gray-900 dark:border-gray-600 focus:border-blue-500 dark:bg-gray-700 dark:text-white focus:ring-blue-500 dark:focus:border-blue-500 dark:focus:ring-blue-500 dark:placeholder-gray-400"
                placeholder="Search">
            </div> -->
            <label class="ml-2 inline-flex cursor-pointer items-center">
              <input v-model="isTrainingModel" type="checkbox" class="peer sr-only">
              <div
                class="peer relative h-6 w-11 rounded-full bg-gray-200 after:absolute after:start-[2px] after:top-[2px] after:h-5 after:w-5 after:border after:border-gray-300 dark:border-gray-600 after:rounded-full after:bg-white dark:bg-gray-700 peer-checked:bg-blue-600 peer-focus:outline-none peer-focus:ring-4 peer-focus:ring-blue-300 after:transition-all after:content-[''] peer-checked:after:translate-x-full peer-checked:after:border-white dark:peer-focus:ring-blue-800 rtl:peer-checked:after:-translate-x-full"
              />
              <span class="ms-3 text-sm font-medium text-gray-900 dark:text-gray-300">单词练习</span>
            </label>
            <label class="ml-2 inline-flex cursor-pointer items-center">
              <input v-model="isSentenceModel" type="checkbox" class="peer sr-only">
              <div
                class="peer relative h-6 w-11 rounded-full bg-gray-200 after:absolute after:start-[2px] after:top-[2px] after:h-5 after:w-5 after:border after:border-gray-300 dark:border-gray-600 after:rounded-full after:bg-white dark:bg-gray-700 peer-checked:bg-blue-600 peer-focus:outline-none peer-focus:ring-4 peer-focus:ring-blue-300 after:transition-all after:content-[''] peer-checked:after:translate-x-full peer-checked:after:border-white dark:peer-focus:ring-blue-800 rtl:peer-checked:after:-translate-x-full"
              />
              <span class="ms-3 text-sm font-medium text-gray-900 dark:text-gray-300">句子练习</span>
            </label>
            <label v-if="isPracticeModel" class="ml-2 inline-flex cursor-pointer items-center">
              <input v-model="isShowMeaning" type="checkbox" class="peer sr-only">
              <div
                class="peer relative h-6 w-11 rounded-full bg-gray-200 after:absolute after:start-[2px] after:top-[2px] after:h-5 after:w-5 after:border after:border-gray-300 dark:border-gray-600 after:rounded-full after:bg-white dark:bg-gray-700 peer-checked:bg-blue-600 peer-focus:outline-none peer-focus:ring-4 peer-focus:ring-blue-300 after:transition-all after:content-[''] peer-checked:after:translate-x-full peer-checked:after:border-white dark:peer-focus:ring-blue-800 rtl:peer-checked:after:-translate-x-full"
              />
              <span class="ms-3 text-sm font-medium text-gray-900 dark:text-gray-300">释义</span>
            </label>
            <label v-if="isPracticeModel" class="ml-2 inline-flex cursor-pointer items-center">
              <input v-model="isShowSource" type="checkbox" class="peer sr-only">
              <div
                class="peer relative h-6 w-11 rounded-full bg-gray-200 after:absolute after:start-[2px] after:top-[2px] after:h-5 after:w-5 after:border after:border-gray-300 dark:border-gray-600 after:rounded-full after:bg-white dark:bg-gray-700 peer-checked:bg-blue-600 peer-focus:outline-none peer-focus:ring-4 peer-focus:ring-blue-300 after:transition-all after:content-[''] peer-checked:after:translate-x-full peer-checked:after:border-white dark:peer-focus:ring-blue-800 rtl:peer-checked:after:-translate-x-full"
              />
              <span class="ms-3 text-sm font-medium text-gray-900 dark:text-gray-300">{{ isSentenceModel ? '原句' : '原词' }}</span>
            </label>
            <label v-if="isPracticeModel" class="ml-2 inline-flex cursor-pointer items-center">
              <input v-model="isAutoPlayWordAudio" type="checkbox" class="peer sr-only">
              <div
                class="peer relative h-6 w-11 rounded-full bg-gray-200 after:absolute after:start-[2px] after:top-[2px] after:h-5 after:w-5 after:border after:border-gray-300 dark:border-gray-600 after:rounded-full after:bg-white dark:bg-gray-700 peer-checked:bg-blue-600 peer-focus:outline-none peer-focus:ring-4 peer-focus:ring-blue-300 after:transition-all after:content-[''] peer-checked:after:translate-x-full peer-checked:after:border-white dark:peer-focus:ring-blue-800 rtl:peer-checked:after:-translate-x-full"
              />
              <span class="ms-3 text-sm font-medium text-gray-900 dark:text-gray-300">自动播放</span>
            </label>
          </div>
        </div>
      </div>
      <!-- Table -->
      <div class="mt-6 flex flex-col" :class="isPracticeModel ? 'min-h-0 flex-1' : ''">
        <div class="overflow-x-auto rounded-lg" :class="isPracticeModel ? 'min-h-0 flex-1 overflow-y-auto' : ''">
          <div class="inline-block min-w-full align-middle">
            <div class="overflow-hidden shadow sm:rounded-lg">
              <table class="min-w-full divide-y divide-gray-200 dark:divide-gray-600">
                <thead v-if="!isImmersiveModel" class="bg-gray-50 dark:bg-gray-700" :class="isPracticeModel ? 'sticky top-0 z-10' : ''">
                  <tr>
                    <th class="p-4 text-left text-xs font-medium tracking-wider text-gray-500 dark:text-white">
                      序号
                    </th>
                    <th class="p-4 text-left text-xs font-medium tracking-wider text-gray-500 dark:text-white">
                      #
                    </th>
                    <th class="p-4 text-xs font-medium tracking-wider text-gray-500 dark:text-white">
                      <br>
                    </th>
                    <th class="p-4 text-left text-xs font-medium tracking-wider text-gray-500 dark:text-white">
                      词
                    </th>
                    <th class="w-0 text-left text-xs font-medium text-gray-500 dark:text-white">
                      词性
                    </th>
                    <th class="p-4 text-left text-xs font-medium tracking-wider text-gray-500 dark:text-white">
                      词义
                    </th>
                    <th v-if="!isSentenceModel" class="p-4 text-left text-xs font-medium tracking-wider text-gray-500 dark:text-white">
                      例句
                    </th>
                    <th v-if="!isSentenceModel" class="p-4 text-left text-xs font-medium tracking-wider text-gray-500 dark:text-white">
                      拓展
                    </th>
                  </tr>
                </thead>
                <tbody class="bg-white dark:bg-gray-800">
                  <template v-for="(chapter, chapterKey) in wordList" :key="chapterKey">
                    <tr v-if="!isImmersiveModel" :id="`chapter_${chapterKey}`" class="bg-hex-f3f3f3">
                      <td
                        :colspan="isSentenceModel ? 6 : 8"
                        class="px-4 py-6 text-sm font-normal text-gray-900 dark:bg-gray-500 dark:text-white"
                      >
                        <div class="flex flex-row">
                          <div class="flex flex-1 items-center">
                            <span
                              v-if="keyword.trim() && chapterKey !== category"
                              class="mr-2 cursor-pointer text-blue-600 hover:underline"
                              :title="`跳转到 ${chapterKey}`"
                              @click="scrollToChapter(chapterKey)"
                            >
                              <i class="i-ph-arrow-right-bold inline-block" />
                            </span>
                            <span class="text-lg">{{ chapterKey }}</span>
                            （ {{ chapter.groupCount }} 组 {{ chapter.wordCount }} 个词 ）
                          </div>
                          <div class="justify-items-end">
                            <audio controls class="chapter">
                              <source :src="`vocabulary/audio/${chapter.audio}`" type="audio/mpeg">
                            </audio>
                          </div>
                        </div>
                      </td>
                    </tr>
                    <template v-for="(wordGroup, i) of chapter.words" :key="wordGroup.label">
                      <tr
                        v-for="item of wordGroup"
                        v-show="isRowVisible(item)" :id="`tr_${item.id}`"
                        :key="item.id"
                        :class="{ 'bg-gray-50 dark:bg-gray-700': item.id % 2 === 0, [`group-color-${i % 15}`]: true }" class="text-sm text-gray-900 dark:text-white"
                      >
                        <td class="p-4">
                          {{ displayOrderMap[item.id] }}
                        </td>
                        <td class="p-4">
                          {{ item.id }}
                        </td>
                        <td class="whitespace-nowrap">
                          <i
                            class="i-ph-speaker-simple-high-bold inline-block cursor-pointer"
                            @click="play(`vocabulary/audio/${chapterKey}/${item.word[0]}.mp3`)"
                          />

                          <template v-if="isPracticeModel">
                            <i
                              :class="`${showSourceMap[item.id] ? 'i-ph-eye-slash-bold' : 'i-ph-eye-bold'} inline-block cursor-pointer ml-4`"
                              :title="isSentenceModel ? '显示原句' : '显示原词'" @click="showSourceMap[item.id] = !showSourceMap[item.id]"
                            />
                            <input
                              v-if="!isSentenceModel"
                              :id="item.id" autocomplete="off" class="word-input" :class="getInputStyleClass(item)"
                              type="text"
                              @focusout="onInputFocusOut($event, item)"
                              @focusin="onInputFocusIn($event, `vocabulary/audio/${chapterKey}/${item.word[0]}.mp3`)"
                              @keydown="onInputKeydown"
                            >
                            <textarea
                              v-else
                              :id="item.id" autocomplete="off" rows="2" class="word-input" style="width: calc(100% - 64px);"
                              :class="getSentenceStyleClass(item)"
                              @focusout="onInputFocusOut($event, item)"
                              @focusin="onInputFocusIn($event, `vocabulary/audio/${chapterKey}/${item.word[0]}.mp3`)"
                              @keydown="onInputKeydown"
                            />
                          </template>
                        </td>
                        <td class="group relative whitespace-nowrap p-4">
                          <div v-if="!isPracticeModel || showSourceMap[item.id] || (isPracticeModel && isOnlyShowErrors && item.spellError) || isShowSource">
                            <template v-if="isSentenceModel">
                              <p class="max-w-[300px] whitespace-normal break-words">
                                {{ item.example }}
                              </p>
                            </template>
                            <template v-else>
                              <p v-for="w in item.word" :key="w">
                                <a
                                  class="hover:underline" :title="`在剑桥词典中查询 ${w}`" target="_blank"
                                  :href="`https://dictionary.cambridge.org/dictionary/english-chinese-simplified/${w}`"
                                >{{ w }}</a>
                              </p>
                            </template>

                            <div
                              class="absolute right-0 top-0 hidden h-100% items-center group-hover:flex"
                              @click="copyText(item)"
                            >
                              <i class="i-ph-copy block cursor-pointer px-4" />
                            </div>
                          </div>
                        </td>
                        <td style="font-style: italic; font-family: times;">
                          {{ item.pos }}
                        </td>
                        <td class="p-4">
                          {{ isShowMeaning ? item.meaning : '' }}
                        </td>
                        <td v-if="!isSentenceModel" class="p-4">
                          {{ isPracticeModel ? '' : item.example }}
                        </td>
                        <td v-if="!isSentenceModel" class="p-4">
                          {{ isPracticeModel ? '' : item.extra }}
                        </td>
                      </tr>
                    </template>
                  </template>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </div>
      <!-- Card Footer -->
      <div class="flex shrink-0 items-center justify-between pt-3 sm:pt-6">
        <div v-if="!isImmersiveModel">
          <p v-if="isPracticeModel">
            {{ trainingStats }}
          </p>
        </div>
        <div v-if="isPracticeModel" class="flex-shrink-0">
          <button
            type="button"
            class="ml-2 rounded-lg px-5 py-2.5 text-sm font-medium focus:outline-none focus:ring-4"
            :class="isImmersiveModel ? 'bg-gray-600 text-white hover:bg-gray-700 focus:ring-gray-300' : 'bg-blue-700 text-white dark:bg-blue-600 hover:bg-blue-800 focus:ring-blue-300 dark:hover:bg-blue-700 dark:focus:ring-blue-800'"
            @click="toggleImmersive"
          >
            {{ isImmersiveModel ? '退出沉浸' : '沉浸模式' }}
          </button>
          <template v-if="!isImmersiveModel">
            <button
              type="button"
              class="ml-2 rounded-lg bg-blue-700 px-5 py-2.5 text-sm font-medium text-white dark:bg-blue-600 hover:bg-blue-800 focus:outline-none focus:ring-4 focus:ring-blue-300 dark:hover:bg-blue-700 dark:focus:ring-blue-800"
              @click="shuffleNow"
            >
              打乱顺序
            </button>
            <button
              type="button"
              class="ml-2 rounded-lg bg-blue-700 px-5 py-2.5 text-sm font-medium text-white dark:bg-blue-600 hover:bg-blue-800 focus:outline-none focus:ring-4 focus:ring-blue-300 dark:hover:bg-blue-700 dark:focus:ring-blue-800"
              @click="isFinishTraining = true"
            >
              完成练习
            </button>
            <button
              type="button"
              class="ml-2 rounded-lg bg-blue-700 px-5 py-2.5 text-sm font-medium text-white dark:bg-blue-600 hover:bg-blue-800 focus:outline-none focus:ring-4 focus:ring-blue-300 dark:hover:bg-blue-700 dark:focus:ring-blue-800"
              @click="toggleOnlyErrors"
            >
              {{ isOnlyShowErrors ? '展示所有' : '仅展示错词' }}
            </button>
            <button
              type="button"
              class="ml-2 rounded-lg bg-blue-700 px-5 py-2.5 text-sm font-medium text-white dark:bg-blue-600 hover:bg-blue-800 focus:outline-none focus:ring-4 focus:ring-blue-300 dark:hover:bg-blue-700 dark:focus:ring-blue-800"
              @click="toggleOnlyCompleted"
            >
              {{ isOnlyShowCompleted ? '展示所有' : '仅展示已完成' }}
            </button>
            <button
              type="button"
              class="ml-2 rounded-lg bg-blue-700 px-5 py-2.5 text-sm font-medium text-white dark:bg-blue-600 hover:bg-blue-800 focus:outline-none focus:ring-4 focus:ring-blue-300 dark:hover:bg-blue-700 dark:focus:ring-blue-800"
              @click="copyAllError"
            >
              拷贝错词
            </button>
          </template>
        </div>
      </div>
    </div>
  </div>
</template>
