<template>
	<view class="login-page">
		<view class="login-card">
			<view class="login-title">欢迎回来</view>
			<view class="login-subtitle">使用手机号登录好物优选</view>

			<view class="input-item">
				<text class="label">手机号</text>
				<input class="input" type="number" maxlength="11" placeholder="请输入手机号码" v-model="phone" />
			</view>

			<view class="input-item">
				<text class="label">验证码</text>
				<input class="input" type="number" maxlength="6" placeholder="请输入验证码" v-model="verifyCode" />
				<button class="code-btn" @click="sendVerifyCode" :disabled="!canSendCode">{{codeButtonText}}</button>
			</view>

			<button class="login-btn" @click="doLogin">登录</button>
			<view class="tip">演示环境：验证码可随意填写</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				phone: '',
				verifyCode: '',
				codeButtonText: '获取验证码',
				canSendCode: true,
				timer: null,
				countDownNum: 60
			}
		},
		onUnload() {
			if (this.timer) {
				clearInterval(this.timer)
				this.timer = null
			}
		},
		methods: {
			checkPhone(phone) {
				const reg = /^1[3456789]\d{9}$/
				return reg.test(phone)
			},
			sendVerifyCode() {
				if (!this.checkPhone(this.phone)) {
					uni.showToast({
						title: '手机号格式不正确',
						icon: 'none'
					})
					return
				}
				this.canSendCode = false
				this.codeButtonText = `${this.countDownNum}s 后重发`
				this.timer = setInterval(() => {
					this.countDownNum--
					this.codeButtonText = `${this.countDownNum}s 后重发`
					if (this.countDownNum <= 0) {
						clearInterval(this.timer)
						this.timer = null
						this.canSendCode = true
						this.codeButtonText = '获取验证码'
						this.countDownNum = 60
					}
				}, 1000)
			},
			doLogin() {
				if (!this.checkPhone(this.phone)) {
					uni.showToast({
						title: '手机号格式不正确',
						icon: 'none'
					})
					return
				}
				if (!this.verifyCode) {
					uni.showToast({
						title: '验证码不能为空',
						icon: 'none'
					})
					return
				}
				uni.setStorageSync('phoneNumber', this.phone)
				uni.showToast({
					title: '登录成功',
					icon: 'none'
				})
				setTimeout(() => {
					uni.switchTab({
						url: '/pages/mine/index'
					})
				}, 500)
			}
		}
	}
</script>

<style>
	.login-page {
		min-height: 100vh;
		padding: 60rpx 40rpx;
		background: linear-gradient(160deg, #ff8a5c, #ff5722 60%, #f5f6f8 60%);
	}

	.login-card {
		background-color: #ffffff;
		border-radius: 24rpx;
		padding: 48rpx 36rpx;
		box-shadow: 0 10rpx 30rpx rgba(0, 0, 0, 0.06);
	}

	.login-title {
		font-size: 40rpx;
		font-weight: bold;
		color: #222222;
	}

	.login-subtitle {
		margin-top: 10rpx;
		margin-bottom: 40rpx;
		font-size: 26rpx;
		color: #999999;
	}

	.input-item {
		display: flex;
		align-items: center;
		height: 96rpx;
		border-bottom: 1rpx solid #f0f0f0;
		margin-bottom: 20rpx;
	}

	.label {
		width: 140rpx;
		font-size: 28rpx;
		color: #333333;
	}

	.input {
		flex: 1;
		font-size: 28rpx;
		color: #333333;
	}

	.code-btn {
		margin: 0;
		padding: 0 24rpx;
		height: 60rpx;
		line-height: 60rpx;
		font-size: 24rpx;
		color: #ff5722;
		background-color: #fff1ec;
		border-radius: 30rpx;
	}

	.code-btn[disabled] {
		color: #999999;
		background-color: #f2f2f2;
	}

	.login-btn {
		margin-top: 40rpx;
		width: 100%;
		height: 88rpx;
		line-height: 88rpx;
		font-size: 32rpx;
		color: #ffffff;
		background-color: #ff5722;
		border-radius: 44rpx;
	}

	.tip {
		margin-top: 24rpx;
		text-align: center;
		font-size: 22rpx;
		color: #bbbbbb;
	}
</style>
