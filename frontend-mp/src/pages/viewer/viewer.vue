<template>
  <view class="share-redirect" />
</template>

<script setup>
import { onLoad } from '@dcloudio/uni-app'

onLoad(options => {
  const query = Object.entries(options || {}).map(([key, value]) => {
    let decoded = value
    try {
      decoded = decodeURIComponent(value)
    } catch (error) {}
    return `${key}=${encodeURIComponent(decoded)}`
  }).join('&')
  uni.redirectTo({ url: `/pages/index/index${query ? `?${query}` : ''}` })
})
</script>

<style scoped>
.share-redirect {
  min-height: 100vh;
  background: #fdf2f8;
}
</style>
