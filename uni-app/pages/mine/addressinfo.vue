<template>
	<view class="add-address-page">
		<view class="form-item">
			<input class="input" type="text" placeholder="请输入收货人姓名" v-model="formData.name" />
		</view>
		<view class="form-item">
			<input class="input" type="number" maxlength="11" placeholder="请输入收货人手机号码" v-model="formData.phone" />
		</view>
		<view class="form-item">
			<textarea class="textarea" placeholder="请输入收货地址（省 / 市 / 区 / 详细地址）" v-model="formData.address" />
		</view>
		<button class="save-btn" @click="saveAddress">保存地址</button>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				formData: {
					name: '',
					phone: '',
					address: ''
				}
			}
		},
		methods: {
			saveAddress() {
				if (!this.formData.name || !this.formData.phone || !this.formData.address) {
					uni.showToast({
						title: '请填写完整信息',
						icon: 'none'
					})
					return
				}
				if (!/^1[3456789]\d{9}$/.test(this.formData.phone)) {
					uni.showToast({
						title: '请输入正确的手机号码',
						icon: 'none'
					})
					return
				}
				let addressList = uni.getStorageSync('addressList')
				addressList = addressList ? JSON.parse(addressList) : []
				addressList.unshift(this.formData)
				uni.setStorageSync('addressList', JSON.stringify(addressList))
				uni.showToast({
					title: '保存成功',
					icon: 'none'
				})
				setTimeout(() => {
					uni.navigateBack({
						delta: 1
					})
				}, 500)
			}
		}
	}
</script>

<style>
	.add-address-page {
		min-height: 100vh;
		padding: 24rpx 24rpx 180rpx;
		background-color: #f5f6f8;
	}

	.form-item {
		margin-bottom: 20rpx;
	}

	.input {
		width: 100%;
		height: 96rpx;
		padding: 0 24rpx;
		font-size: 28rpx;
		color: #333333;
		background-color: #ffffff;
		border-radius: 14rpx;
	}

	.textarea {
		width: 100%;
		height: 200rpx;
		padding: 24rpx;
		font-size: 28rpx;
		color: #333333;
		background-color: #ffffff;
		border-radius: 14rpx;
	}

	.save-btn {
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
