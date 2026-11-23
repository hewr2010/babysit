<template>
  <view class="home-page">
    <AppHeader @edit="babyVisible = true" />
    <view v-if="loading" class="initial-state">正在加载成长记录…</view>
    <view v-else-if="loadError" class="initial-state load-error">
      <text>{{ loadError }}</text>
      <button class="secondary-button retry-button" @click="initialize">重新加载</button>
    </view>
    <view v-else class="home-content">
      <GrowthSection id="growth-section" @add="openGrowth" />
      <MilestoneSection @open="openMilestone" />
      <AlbumSection id="album-section" @open="openMedia" @actions="onMediaActions" />
    </view>
    <NativeTabBar :current="currentTab" @select="scrollToSection" @record="showRecordOptions" />
    <BabyEditor :visible="babyVisible" @close="babyVisible = false" />
    <GrowthEditor :visible="growthVisible" :type="growthType" @close="growthVisible = false" />
  </view>
</template>

<script setup>
import { ref, watch } from 'vue'
import { onLoad, onReady, onShareAppMessage, onUnload } from '@dcloudio/uni-app'
import AlbumSection from '@/components/AlbumSection.vue'
import AppHeader from '@/components/AppHeader.vue'
import BabyEditor from '@/components/BabyEditor.vue'
import GrowthEditor from '@/components/GrowthEditor.vue'
import GrowthSection from '@/components/GrowthSection.vue'
import MilestoneSection from '@/components/MilestoneSection.vue'
import NativeTabBar from '@/components/NativeTabBar.vue'
import { useAppStore } from '@/stores/app'
import { createMediaPreview } from '@/services/mediaPreview'
import { previewUrl, thumbUrl } from '@/services/media'
import { requireAuth } from '@/services/auth'
import { decodeMediaName, mediaSharePath } from '@/utils/share'

const store = useAppStore()
const loading = ref(true)
const loadError = ref('')
const babyVisible = ref(false)
const growthVisible = ref(false)
const growthType = ref('height')
const currentTab = ref('growth')
const sharedMedia = ref(null)
let previewLoading = false
let pageReady = false
let sharedLaunch = null

const preview = createMediaPreview({
  getMedia: () => store.media,
  onState: state => {
    if (state.phase === 'recovering') {
      showPreviewLoading('媒体恢复中…')
    } else if (state.phase === 'retrying') {
      showPreviewLoading('打开失败，正在重试…')
    } else {
      hidePreviewLoading()
    }
    if (state.phase === 'error') {
      uni.showModal({
        title: '媒体暂时无法播放',
        content: state.message,
        confirmText: '重试',
        cancelText: '返回',
        success: result => {
          if (result.confirm) preview.retry()
        }
      })
    }
  }
})

onShareAppMessage(() => {
  if (!sharedMedia.value) return { title: '宝宝成长日志', path: '/pages/index/index' }
  return {
    title: `${store.baby?.name || '宝宝'}的${sharedMedia.value.type === 'video' ? '新视频' : '新照片'}`,
    imageUrl: sharedMedia.value.type === 'video' ? thumbUrl(sharedMedia.value.name) : previewUrl(sharedMedia.value.name),
    path: mediaSharePath(sharedMedia.value)
  }
})

onLoad(options => {
  sharedLaunch = options || null
  if (requireAuth()) initialize()
})

onReady(() => {
  pageReady = true
  openSharedWhenReady()
})

onUnload(() => {
  preview.cancel()
  hidePreviewLoading()
})

watch(() => store.selectedMonthKey, () => {
  sharedMedia.value = null
  preview.cancel()
  hidePreviewLoading()
})

function showPreviewLoading(title) {
  previewLoading = true
  uni.showLoading({ title, mask: false })
}

function hidePreviewLoading() {
  if (!previewLoading) return
  previewLoading = false
  uni.hideLoading()
}

function onMediaActions(item) {
  sharedMedia.value = item
}

async function initialize() {
  loading.value = true
  loadError.value = ''
  try {
    await store.initialize()
  } catch (error) {
    loadError.value = error.message || '数据加载失败'
  } finally {
    loading.value = false
    if (!loadError.value) openSharedWhenReady()
  }
}

async function openSharedWhenReady() {
  if (!pageReady || !sharedLaunch || loading.value || loadError.value) return
  const launch = sharedLaunch
  sharedLaunch = null
  try {
    let index = -1
    if (launch.media) {
      const mediaName = decodeMediaName(launch.media)
      const year = Number(launch.year)
      const month = Number(launch.month)
      const hasMonth = Number.isInteger(year) && Number.isInteger(month) && month >= 1 && month <= 12
      const monthChanged = hasMonth && store.selectedMonthKey !== `${year}-${String(month).padStart(2, '0')}`
      if (monthChanged) await store.loadAlbum({ year, month })
      index = store.media.findIndex(item => item.name === mediaName)
      if (index < 0) {
        uni.showModal({ title: '无法打开分享', content: '分享的内容不存在或尚未同步', showCancel: false })
        return
      }
    } else if (launch.index !== undefined) {
      const parsed = Number.parseInt(launch.index, 10)
      index = Number.isInteger(parsed) && parsed >= 0 && parsed < store.media.length ? parsed : -1
      if (index < 0) {
        uni.showModal({ title: '无法打开媒体', content: '没有可预览的媒体', showCancel: false })
        return
      }
    } else return
    openMedia(index)
  } catch (error) {
    uni.showModal({ title: '无法打开分享', content: error.message || '媒体加载失败', showCancel: false })
  }
}

function openGrowth(type) {
  growthType.value = type
  growthVisible.value = true
}

function scrollToSection(tab) {
  currentTab.value = tab
  uni.pageScrollTo({
    selector: tab === 'growth' ? '#growth-section' : '#album-section',
    duration: 250
  })
}

function showRecordOptions() {
  uni.showActionSheet({
    itemList: ['记录身高', '记录体重'],
    success: result => openGrowth(result.tapIndex === 0 ? 'height' : 'weight')
  })
}

function openMedia(index) {
  sharedMedia.value = store.media[index] || null
  preview.open(index)
}

async function openMilestone(item) {
  try {
    const index = await store.openMediaMonth(item)
    if (index >= 0) openMedia(index)
    else uni.showToast({ title: '对应媒体尚未同步', icon: 'none' })
  } catch (error) {
    uni.showToast({ title: error.message, icon: 'none' })
  }
}
</script>

<style scoped>
.home-content {
  display: flex;
  flex-direction: column;
  gap: 32rpx;
  padding: 32rpx 32rpx calc(160rpx + env(safe-area-inset-bottom));
}

.initial-state {
  padding: 96rpx 40rpx;
  color: #6b7280;
  text-align: center;
}

.load-error {
  color: #b91c1c;
  white-space: pre-wrap;
}

.retry-button {
  margin-top: 28rpx;
}
</style>
