<template>
	<view class="container">
		<view class="form-item">
			<text class="label">用户名</text>
			<input class="input" type="text" placeholder="请输入用户名" v-model="username" />
		</view>

		<view class="form-item">
			<text class="label">手机号</text>
			<input class="input" type="number" maxlength="11" placeholder="请输入手机号" v-model="phoneNumber" />
		</view>

		<view class="form-item">
			<text class="label">学校名称</text>
			<input class="input" type="text" placeholder="请输入学校名称" v-model="school" />
		</view>

		<view class="form-item">
			<text class="label">职业</text>
			<input class="input" type="text" placeholder="请输入职业" v-model="job" />
		</view>

		<view class="error-message" v-if="errorMessage">{{errorMessage}}</view>

		<button class="save-btn" @click="savephoneNumber">保存</button>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				username: '',
				phoneNumber: '',
				school: '',
				job: '',
				errorMessage: ''
			}
		},
		onLoad() {
			this.phoneNumber = uni.getStorageSync('phoneNumber') || ''
		},
		methods: {
			vaildataphoneNumber(phoneNumber) {
				const reg = /^1[3456789]\d{9}$/
				return reg.test(phoneNumber)
			},
			savephoneNumber() {
				if (!this.phoneNumber) {
					this.errorMessage = '手机号不能为空'
					return
				}
				if (!this.vaildataphoneNumber(this.phoneNumber)) {
					this.errorMessage = '请输入正确的手机号码'
					return
				}
				uni.setStorageSync('phoneNumber', this.phoneNumber)
				this.errorMessage = ''
				uni.showToast({
					title: '保存成功',
					icon: 'none'
				})
				setTimeout(() => {
					uni.switchTab({
						url: '/pages/mine/index'
					})
				}, 600)
			}
		}
	}
</script>

<style>
	.container {
		padding: 24rpx;
	}

	.form-item {
		display: flex;
		align-items: center;
		background-color: #ffffff;
		border-radius: 14rpx;
		padding: 0 24rpx;
		margin-bottom: 20rpx;
		height: 96rpx;
	}

	.label {
		width: 160rpx;
		font-size: 28rpx;
		color: #333333;
	}

	.input {
		flex: 1;
		font-size: 28rpx;
		color: #333333;
	}

	.error-message {
		color: #f5222d;
		font-size: 24rpx;
		margin: 0 8rpx 20rpx;
	}

	.save-btn {
		margin-top: 20rpx;
		width: 100%;
		height: 88rpx;
		line-height: 88rpx;
		font-size: 32rpx;
		color: #ffffff;
		background-color: #ff5722;
		border-radius: 44rpx;
	}
</style>
