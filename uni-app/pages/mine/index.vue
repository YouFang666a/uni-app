<template>
	<view class="container">
		<!-- 用户信息 -->
		<view class="user-card">
			<image class="avatar" src="/static/2.png" mode="aspectFill"></image>
			<view class="user-info">
				<view class="username">{{displayName}}</view>
				<view class="user-desc">{{isLoggedIn ? '好物优选会员' : '登录后可查看订单与地址'}}</view>
			</view>
		</view>

		<!-- 操作列表 -->
		<view class="operate">
			<view class="operate-item" v-for="(item,index) in list1" :key="index" @click="handleOperate(item.name)">
				<image class="operate-icon" :src="item.image_url" mode="aspectFit"></image>
				<text class="operate-title">{{item.title}}</text>
				<text class="operate-arrow">›</text>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				list1: [{
						name: 'file',
						title: '编辑资料',
						image_url: '/static/icons/edit.png'
					},
					{
						name: 'address',
						title: '收货地址',
						image_url: '/static/icons/address.png'
					},
					{
						name: 'order',
						title: '我的订单',
						image_url: '/static/icons/order.png'
					},
					{
						name: 'loginOrlogout',
						title: '登录',
						image_url: '/static/icons/logout.png'
					}
				],
				username: '游客',
				isLoggedIn: false
			}
		},
		computed: {
			displayName() {
				if (!this.isLoggedIn) return this.username
				// 手机号中间四位打码
				return this.username.replace(/(\d{3})\d{4}(\d{4})/, '$1****$2')
			}
		},
		onShow() {
			const storedPhoneNumber = uni.getStorageSync('phoneNumber')
			if (storedPhoneNumber) {
				this.username = storedPhoneNumber
				this.isLoggedIn = true
				this.list1[3].title = '退出登录'
			} else {
				this.isLoggedIn = false
				this.list1[3].title = '登录'
			}
		},
		methods: {
			handleOperate(val) {
				if (val === 'loginOrlogout') {
					if (this.isLoggedIn) {
						uni.showModal({
							title: '提示',
							content: '确定要退出登录吗？',
							success: (res) => {
								if (res.confirm) {
									uni.removeStorageSync('phoneNumber')
									uni.reLaunch({
										url: '/pages/mine/index'
									})
								}
							}
						})
					} else {
						uni.navigateTo({
							url: '/pages/login/login'
						})
					}
				} else if (val === 'file') {
					uni.navigateTo({
						url: '/pages/mine/profile'
					})
				} else if (val === 'address') {
					uni.navigateTo({
						url: '/pages/mine/address'
					})
				} else if (val === 'order') {
					uni.navigateTo({
						url: '/pages/order/list'
					})
				}
			}
		}
	}
</script>

<style>
	.container {
		min-height: 100vh;
		background-color: #f5f6f8;
	}

	.user-card {
		display: flex;
		align-items: center;
		padding: 48rpx 32rpx;
		background: linear-gradient(135deg, #ff8a5c, #ff5722);
	}

	.avatar {
		width: 120rpx;
		height: 120rpx;
		border-radius: 50%;
		background-color: #ffffff;
		border: 4rpx solid rgba(255, 255, 255, 0.7);
		flex-shrink: 0;
	}

	.user-info {
		margin-left: 28rpx;
		color: #ffffff;
	}

	.username {
		font-size: 36rpx;
		font-weight: bold;
	}

	.user-desc {
		margin-top: 10rpx;
		font-size: 24rpx;
		opacity: 0.9;
	}

	.operate {
		margin-top: 24rpx;
		background-color: #ffffff;
		border-radius: 16rpx;
		overflow: hidden;
	}

	.operate-item {
		display: flex;
		align-items: center;
		padding: 28rpx 24rpx;
		border-bottom: 1rpx solid #f2f2f2;
	}

	.operate-item:last-child {
		border-bottom: none;
	}

	.operate-icon {
		width: 44rpx;
		height: 44rpx;
		margin-right: 24rpx;
	}

	.operate-title {
		flex: 1;
		font-size: 30rpx;
		color: #333333;
	}

	.operate-arrow {
		font-size: 36rpx;
		color: #c8c8c8;
		line-height: 36rpx;
	}
</style>
