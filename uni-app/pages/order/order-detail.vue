<template>
	<view class="detail-wrap">
		<!-- 自定义导航栏（含返回键） -->
		<view class="nav-bar">
			<view class="nav-back" @click="goBack">‹ 返回</view>
			<view class="nav-title">订单详情</view>
			<view class="nav-right"></view>
		</view>

		<view v-if="!orderInfo.orderId" class="empty-tip">订单不存在或已被删除</view>

		<block v-else>
			<!-- 订单状态 -->
			<view class="status-bar">
				<text class="status-text">{{orderInfo.statusText}}</text>
				<text class="time">下单时间：{{orderInfo.createTime}}</text>
			</view>

			<!-- 商品列表 -->
			<view class="goods-box">
				<view class="goods-item" v-for="(item,gIdx) in orderInfo.goodsList" :key="gIdx">
					<image :src="item.image" class="goods-img" mode="aspectFill"></image>
					<view class="goods-right">
						<text class="goods-title">{{item.title}}</text>
						<view class="price-row">
							<text class="price">¥{{item.price}}</text>
							<text class="num">x{{item.quantity}}</text>
						</view>
					</view>
				</view>
				<!-- 合计行 -->
				<view class="total-row">
					<text>共 {{totalCount}} 件商品</text>
					<text class="total-price">合计：¥{{orderInfo.totalPrice}}</text>
				</view>
			</view>

			<!-- 订单基础信息 -->
			<view class="info-box">
				<view class="info-row">
					<text class="label">订单编号</text>
					<text class="val">{{orderInfo.orderId}}</text>
				</view>
				<view class="info-row">
					<text class="label">下单时间</text>
					<text class="val">{{orderInfo.createTime}}</text>
				</view>
				<view class="info-row">
					<text class="label">支付方式</text>
					<text class="val">微信支付</text>
				</view>
			</view>

			<!-- 底部按钮 -->
			<view class="bottom-btns">
				<button class="btn-del" size="mini" @click="delOrder">删除订单</button>
				<button class="btn-service" size="mini" @click="contactService">联系客服</button>
			</view>
		</block>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				orderInfo: {} // 订单详情数据
			}
		},
		onLoad(option) {
			// 接收列表传过来的订单id
			this.getOrderDetail(option.id)
		},
		computed: {
			totalCount() {
				if (!this.orderInfo.goodsList) return 0
				return this.orderInfo.goodsList.reduce((total, item) => total + item.quantity, 0)
			}
		},
		methods: {
			goBack() { //返回上一页，没有上一页时回订单列表
				const pages = getCurrentPages()
				if (pages.length > 1) {
					uni.navigateBack({
						delta: 1
					})
				} else {
					uni.redirectTo({
						url: '/pages/order/list'
					})
				}
			},
			getOrderDetail(orderId) {
				const orders = uni.getStorageSync('order_list') || []
				const order = orders.find(item => item.orderId === orderId)
				if (!order) {
					this.orderInfo = {}
					return
				}
				const statusText = {
					0: '待发货',
					1: '待收货',
					2: '已完成'
				}
				this.orderInfo = {
					...order,
					statusText: statusText[order.status] || '未知状态'
				}
			},
			delOrder() {
				uni.showModal({
					title: '提示',
					content: '确定删除该订单？',
					success: (res) => {
						if (!res.confirm) return
						const orders = uni.getStorageSync('order_list') || []
						const rest = orders.filter(item => item.orderId !== this.orderInfo.orderId)
						uni.setStorageSync('order_list', rest)
						uni.showToast({
							title: '已删除',
							icon: 'none'
						})
						setTimeout(() => {
							uni.navigateBack({
								delta: 1
							})
						}, 500)
					}
				})
			},
			contactService() {
				uni.showModal({
					title: '联系我们',
					content: '客服电话：400-800-8888\n服务时间：9:00 - 21:00',
					showCancel: false
				})
			}
		}
	}
</script>

<style>
	.detail-wrap {
		min-height: 100vh;
		padding-bottom: 180rpx;
		background-color: #f5f6f8;
	}

	.nav-bar {
		display: flex;
		align-items: center;
		height: 88rpx;
		padding: 0 24rpx;
		background-color: #ffffff;
	}

	.nav-back {
		width: 140rpx;
		font-size: 30rpx;
		color: #333333;
	}

	.nav-title {
		flex: 1;
		text-align: center;
		font-size: 32rpx;
		font-weight: bold;
		color: #222222;
	}

	.nav-right {
		width: 140rpx;
	}

	.empty-tip {
		padding-top: 200rpx;
		text-align: center;
		font-size: 28rpx;
		color: #999999;
	}

	/* 状态栏 */
	.status-bar {
		background-color: #ffffff;
		padding: 28rpx 24rpx;
	}

	.status-text {
		font-size: 34rpx;
		font-weight: bold;
		color: #ff5722;
	}

	.time {
		font-size: 24rpx;
		color: #999999;
		display: block;
		margin-top: 10rpx;
	}

	/* 商品模块 */
	.goods-box {
		background-color: #ffffff;
		margin-top: 20rpx;
	}

	.goods-item {
		display: flex;
		padding: 24rpx;
		border-bottom: 1rpx solid #f4f4f4;
	}

	.goods-img {
		width: 140rpx;
		height: 140rpx;
		border-radius: 12rpx;
		margin-right: 20rpx;
		background-color: #f0f0f0;
		flex-shrink: 0;
	}

	.goods-right {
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

	.price-row {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-top: 16rpx;
	}

	.price {
		color: #ff5722;
		font-size: 30rpx;
		font-weight: bold;
	}

	.num {
		color: #999999;
		font-size: 24rpx;
	}

	.total-row {
		padding: 20rpx 24rpx;
		display: flex;
		justify-content: flex-end;
		align-items: center;
		font-size: 26rpx;
		color: #666666;
	}

	.total-price {
		margin-left: 40rpx;
		font-weight: bold;
		color: #333333;
	}

	/* 订单信息 */
	.info-box {
		background-color: #ffffff;
		margin-top: 20rpx;
		padding: 0 24rpx;
	}

	.info-row {
		display: flex;
		justify-content: space-between;
		padding: 24rpx 0;
		border-bottom: 1rpx solid #f4f4f4;
		font-size: 28rpx;
	}

	.info-row:last-child {
		border-bottom: none;
	}

	.label {
		color: #999999;
	}

	.val {
		font-size: 26rpx;
		color: #333333;
	}

	/* 底部按钮固定 */
	.bottom-btns {
		position: fixed;
		bottom: 0;
		left: 0;
		right: 0;
		max-width: 800px;
		margin: 0 auto;
		background-color: #ffffff;
		padding: 16rpx 24rpx;
		padding-bottom: calc(16rpx + constant(safe-area-inset-bottom));
		padding-bottom: calc(16rpx + env(safe-area-inset-bottom));
		display: flex;
		justify-content: flex-end;
		box-shadow: 0 -4rpx 12rpx rgba(0, 0, 0, 0.06);
	}

	.btn-del,
	.btn-service {
		margin: 0 0 0 20rpx;
		height: 64rpx;
		line-height: 64rpx;
		padding: 0 32rpx;
		font-size: 26rpx;
		border-radius: 32rpx;
		background-color: #f0f1f3;
		color: #444444;
	}
</style>
