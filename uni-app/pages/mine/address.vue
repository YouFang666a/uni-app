<template>
	<view class="address-page">
		<view class="address-list" v-if="addressList.length > 0">
			<view class="address-item" v-for="(item,index) in addressList" :key="index">
				<view class="info">
					<text class="name">{{item.name}}</text>
					<text class="phone">{{item.phone}}</text>
				</view>
				<view class="detail">{{item.address}}</view>
			</view>
		</view>
		<view class="empty" v-else>暂无收货地址，添加一个吧～</view>

		<button class="add-btn" @click="goToAddress">添加收货地址</button>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				addressList: []
			}
		},
		onShow() {
			this.loadAddressList()
		},
		methods: {
			loadAddressList() {
				try {
					const savedAddress = uni.getStorageSync('addressList')
					this.addressList = savedAddress ? JSON.parse(savedAddress) : []
				} catch (e) {
					console.error('加载收货地址失败', e)
					this.addressList = []
				}
			},
			goToAddress() {
				uni.navigateTo({
					url: '/pages/mine/addressinfo'
				})
			}
		}
	}
</script>

<style>
	.address-page {
		min-height: 100vh;
		padding: 24rpx 24rpx 180rpx;
		background-color: #f5f6f8;
	}

	.empty {
		padding-top: 200rpx;
		text-align: center;
		font-size: 28rpx;
		color: #999999;
	}

	.address-list {
		display: flex;
		flex-direction: column;
	}

	.address-item {
		background-color: #ffffff;
		border-radius: 16rpx;
		padding: 24rpx;
		margin-bottom: 20rpx;
	}

	.info {
		display: flex;
		align-items: center;
		font-size: 30rpx;
		font-weight: bold;
		color: #222222;
		margin-bottom: 12rpx;
	}

	.phone {
		margin-left: 20rpx;
		font-size: 26rpx;
		font-weight: normal;
		color: #666666;
	}

	.detail {
		font-size: 26rpx;
		color: #666666;
		line-height: 38rpx;
	}

	.add-btn {
		position: fixed;
		bottom: 40rpx;
		left: 50%;
		transform: translateX(-50%);
		width: 80%;
		max-width: 600rpx;
		height: 88rpx;
		line-height: 88rpx;
		font-size: 30rpx;
		color: #ffffff;
		background-color: #ff5722;
		border-radius: 44rpx;
	}
</style>
