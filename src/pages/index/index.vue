<template>
  <view class="content">
    <view class="text-area" >
      <view class="uni-flex uni-row">
        <view class="flex-item uni-bg-red">A</view>
        <view class="flex-item uni-bg-green">B</view>
        <view class="flex-item uni-bg-blue">C</view>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue';
const title = ref('Hello');

const onClick = () => {
  title.value = 'Clicked!';
};
</script>

<style>
.content {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}


.text-area {
  display: flex;
  justify-content: center;
}

.title {
  font-size: 36rpx;
  color: #8f8f94;
}
.uni-flex {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.uni-row {
  flex-direction: row;

}
.uni-item {
  flex: 1;
  /* padding: 20rpx; */
  text-align: center;
  /* color: #fff; */
}
.uni-bg-red {
  background-color: #ff0000;
}
.uni-bg-green {
  background-color: #00ff00;
}
.uni-bg-blue {
  background-color: #0000ff;
}
</style>
