<template>
	<view class="container">
		<!-- 商品清单 -->
		<view class="card" v-if="cartList.length > 0">
			<view class="card-title">商品清单</view>
			<view class="goods-item" v-for="(item,index) in cartList" :key="item.id">
				<image class="goods-image" :src="item.image" mode="aspectFill"></image>
				<view class="goods-info">
					<text class="goods-title">{{item.title}}</text>
					<view class="goods-bottom">
						<text class="goods-price">¥{{item.price}}</text>
						<text class="goods-count">x{{item.quantity}}</text>
					</view>
				</view>
			</view>
		</view>

		<!-- 空清单 -->
		<view class="empty" v-else>
			<image class="empty-image" src="/static/images/empty-cart.jpg" mode="aspectFit"></image>
			<text class="empty-text">还没有要结算的商品</text>
		</view>

		<!-- 金额明细 -->
		<view class="card" v-if="cartList.length > 0">
			<view class="row">
				<text>商品件数</text>
				<text>{{totalCount}} 件</text>
			</view>
			<view class="row">
				<text>运费</text>
				<text>包邮</text>
			</view>
			<view class="row">
				<text>合计</text>
				<text class="total-price">¥{{totalPrice.toFixed(2)}}</text>
			</view>
		</view>

		<!-- 底部提交栏 -->
		<view class="footer-bar" v-if="cartList.length > 0">
			<view class="total-price">合计：¥{{totalPrice.toFixed(2)}}</view>
			<button class="checkout-btn" @click="submitOrder">提交订单</button>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				cartList: []
			}
		},
		onLoad() {
			this.loadCart()
		},
		computed: {
			totalPrice() {
				return this.cartList.reduce((total, item) => total + item.price * item.quantity, 0)
			},
			totalCount() {
				return this.cartList.reduce((total, item) => total + item.quantity, 0)
			}
		},
		methods: {
			loadCart() {
				try {
					this.cartList = uni.getStorageSync('cart') || []
				} catch (e) {
					console.error('加载购物车失败', e)
				}
			},
			getNowFormatDate() {
				const date = new Date()
				const year = date.getFullYear()
				const month = (date.getMonth() + 1).toString().padStart(2, '0')
				const day = date.getDate().toString().padStart(2, '0')
				const hour = date.getHours().toString().padStart(2, '0')
				const minute = date.getMinutes().toString().padStart(2, '0')
				const second = date.getSeconds().toString().padStart(2, '0')
				return `${year}-${month}-${day} ${hour}:${minute}:${second}`
			},
			submitOrder() {
				const newOrder = {
					orderId: 'ORD' + Date.now(),
					goodsList: [...this.cartList],
					totalPrice: this.totalPrice.toFixed(2),
					status: 0,
					createTime: this.getNowFormatDate()
				}
				const allOrders = uni.getStorageSync('order_list') || []
				allOrders.unshift(newOrder)
				try {
					uni.setStorageSync('order_list', allOrders)
					// 下单成功后清空购物车
					uni.removeStorageSync('cart')
					uni.showToast({
						title: '下单成功',
						icon: 'none'
					})
					setTimeout(() => {
						uni.redirectTo({
							url: '/pages/order/list'
						})
					}, 800)
				} catch (e) {
					console.error('提交订单失败', e)
					uni.showToast({
						title: '提交订单失败',
						icon: 'none'
					})
				}
			}
		}
	}
</script>

<style>
	.container {
		padding: 24rpx;
		padding-bottom: 220rpx;
	}

	.card {
		background-color: #ffffff;
		border-radius: 16rpx;
		padding: 24rpx;
		margin-bottom: 20rpx;
	}

	.card-title {
		font-size: 30rpx;
		font-weight: bold;
		color: #222222;
		margin-bottom: 16rpx;
	}

	.goods-item {
		display: flex;
		padding: 16rpx 0;
		border-bottom: 1rpx solid #f2f2f2;
	}

	.goods-item:last-child {
		border-bottom: none;
	}

	.goods-image {
		width: 150rpx;
		height: 150rpx;
		border-radius: 12rpx;
		margin-right: 20rpx;
		background-color: #f0f0f0;
		flex-shrink: 0;
	}

	.goods-info {
		flex: 1;
		display: flex;
		flex-direction: column;
		justify-content: space-between;
	}

	.goods-title {
		font-size: 28rpx;
		color: #333333;
		line-height: 40rpx;
	}

	.goods-bottom {
		display: flex;
		justify-content: space-between;
		align-items: center;
	}

	.goods-price {
		font-size: 30rpx;
		color: #ff5722;
		font-weight: bold;
	}

	.goods-count {
		font-size: 24rpx;
		color: #999999;
	}

	.row {
		display: flex;
		justify-content: space-between;
		padding: 12rpx 0;
		font-size: 28rpx;
		color: #666666;
	}

	.total-price {
		color: #ff5722;
		font-weight: bold;
	}

	.empty {
		display: flex;
		flex-direction: column;
		align-items: center;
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
		padding-bottom: calc(16rpx + constant(safe-area-inset-bottom));
		padding-bottom: calc(16rpx + env(safe-area-inset-bottom));
		box-shadow: 0 -4rpx 12rpx rgba(0, 0, 0, 0.06);
		z-index: 100;
	}

	.footer-bar .total-price {
		font-size: 34rpx;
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
