<template>
	<view class="container">
		<!-- 空购物车 -->
		<view class="empty-cart" v-if="cart.length === 0">
			<image class="empty-image" src="/static/images/empty-cart.jpg" mode="aspectFit"></image>
			<view class="empty-text">购物车还是空的，去挑几件好物吧～</view>
			<button class="empty-btn" @click="goShopping">去逛逛</button>
		</view>

		<!-- 购物车列表 -->
		<view class="cart-list" v-else>
			<view class="cart-item" v-for="(item,index) in cart" :key="item.id">
				<image :src="item.image" mode="aspectFill" class="cart-item-image"></image>
				<view class="cart-item-info">
					<view class="cart-item-title">{{item.title}}</view>
					<view class="cart-item-price">¥{{item.price}}</view>
					<view class="cart-item-actions">
						<view class="quantity-btn" @click="changeQuantity(index,-1)">-</view>
						<view class="quantity">{{item.quantity}}</view>
						<view class="quantity-btn" @click="changeQuantity(index,1)">+</view>
						<view class="delete-btn" @click="removeItem(index)">删除</view>
					</view>
				</view>
			</view>
		</view>

		<!-- 结算栏 -->
		<view class="footer-bar" v-if="cart.length > 0">
			<view class="total-price">合计：<text class="price">¥{{totalPrice.toFixed(2)}}</text></view>
			<button class="checkout-btn" @click="checkout">去结算</button>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				cart: []
			}
		},
		onShow() {
			this.loadCart()
		},
		computed: {
			totalPrice() {
				return this.cart.reduce((total, item) => total + item.price * item.quantity, 0)
			}
		},
		methods: {
			loadCart() {
				try {
					this.cart = uni.getStorageSync('cart') || []
				} catch (e) {
					console.error('加载购物车失败', e)
					uni.showToast({
						title: '加载购物车失败',
						icon: 'none'
					})
				}
			},
			saveCart() {
				try { //存入本地缓存
					uni.setStorageSync('cart', this.cart)
				} catch (e) {
					console.error('保存购物车失败', e)
					uni.showToast({
						title: '保存购物车失败',
						icon: 'none'
					})
				}
			},
			changeQuantity(index, delta) {
				if (this.cart[index].quantity + delta < 1) {
					uni.showToast({
						title: '数量不能少于 1',
						icon: 'none'
					})
					return
				}
				this.cart[index].quantity += delta
				this.saveCart()
			},
			removeItem(index) {
				uni.showModal({
					title: '确认删除',
					content: '确定要删除这件商品吗？',
					success: (res) => {
						if (res.confirm) {
							this.cart.splice(index, 1)
							this.saveCart()
						}
					}
				})
			},
			goShopping() {
				uni.switchTab({
					url: '/pages/index/index'
				})
			},
			checkout() {
				uni.navigateTo({
					url: '/pages/detail/checkout'
				})
			}
		}
	}
</script>

<style>
	.container {
		padding: 24rpx;
		padding-bottom: 200rpx;
	}

	.empty-cart {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		padding-top: 160rpx;
	}

	.empty-image {
		width: 300rpx;
		height: 300rpx;
	}

	.empty-text {
		margin-top: 20rpx;
		font-size: 28rpx;
		color: #999999;
	}

	.empty-btn {
		margin-top: 40rpx;
		width: 260rpx;
		height: 76rpx;
		line-height: 76rpx;
		font-size: 28rpx;
		color: #ffffff;
		background-color: #ff5722;
		border-radius: 38rpx;
	}

	.cart-item {
		display: flex;
		padding: 24rpx;
		margin-bottom: 20rpx;
		background-color: #ffffff;
		border-radius: 16rpx;
	}

	.cart-item-image {
		width: 160rpx;
		height: 160rpx;
		border-radius: 12rpx;
		margin-right: 20rpx;
		background-color: #f0f0f0;
		flex-shrink: 0;
	}

	.cart-item-info {
		flex: 1;
		display: flex;
		flex-direction: column;
		justify-content: space-between;
	}

	.cart-item-title {
		font-size: 30rpx;
		font-weight: bold;
		color: #222222;
		overflow: hidden;
		white-space: nowrap;
		text-overflow: ellipsis;
	}

	.cart-item-price {
		font-size: 30rpx;
		color: #ff5722;
		font-weight: bold;
	}

	.cart-item-actions {
		display: flex;
		align-items: center;
	}

	.quantity-btn {
		width: 52rpx;
		height: 52rpx;
		line-height: 48rpx;
		text-align: center;
		font-size: 32rpx;
		color: #333333;
		border: 1rpx solid #dddddd;
		border-radius: 50%;
	}

	.quantity {
		min-width: 70rpx;
		text-align: center;
		font-size: 28rpx;
	}

	.delete-btn {
		margin-left: auto;
		padding: 8rpx 24rpx;
		font-size: 24rpx;
		color: #999999;
		border: 1rpx solid #eeeeee;
		border-radius: 30rpx;
	}

	.footer-bar {
		position: fixed;
		bottom: 0;
		bottom: var(--window-bottom, 0);
		left: 0;
		right: 0;
		max-width: 800px;
		margin: 0 auto;
		display: flex;
		align-items: center;
		justify-content: space-between;
		background-color: #ffffff;
		padding: 16rpx 24rpx;
		box-shadow: 0 -4rpx 12rpx rgba(0, 0, 0, 0.06);
		z-index: 100;
	}

	.total-price {
		font-size: 28rpx;
		color: #333333;
	}

	.total-price .price {
		font-size: 38rpx;
		font-weight: bold;
		color: #ff5722;
	}

	.checkout-btn {
		margin: 0;
		padding: 0 60rpx;
		height: 76rpx;
		line-height: 76rpx;
		font-size: 30rpx;
		color: #ffffff;
		background-color: #ff5722;
		border-radius: 38rpx;
	}
</style>
