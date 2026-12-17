<template>
	<view class="container">
		<!-- 自定义导航栏（含返回键） -->
		<view class="nav-bar">
			<view class="nav-back" @click="goBack">‹ 返回</view>
			<view class="nav-title">我的订单</view>
			<view class="nav-right"></view>
		</view>

		<!-- 状态标签 -->
		<view class="tabs">
			<view class="tab-item" v-for="(tab,index) in tabs" :key="index" @click="currentTab = index"
				:class="{active: currentTab === index}">
				{{tab}}
			</view>
		</view>

		<!-- 订单列表 -->
		<view class="order-list">
			<view v-if="filteredList.length === 0" class="empty-tip">暂无相关订单</view>

			<view class="order-card" v-for="order in filteredList" :key="order.orderId">
				<view class="order-head">
					<text class="order-no">订单号：{{order.orderId}}</text>
					<text class="order-status">{{getStatusText(order.status)}}</text>
				</view>

				<view class="order-body">
					<view class="goods-item" v-for="(goods,gIndex) in order.goodsList" :key="gIndex">
						<image :src="goods.image" mode="aspectFill" class="goods-image"></image>
						<view class="goods-info">
							<text class="goods-title">{{goods.title}}</text>
							<view class="goods-meta">
								<text class="price">¥{{goods.price}}</text>
								<text class="quantity">x{{goods.quantity}}</text>
							</view>
						</view>
					</view>
				</view>

				<view class="order-footer">
					<text class="total-amount">合计：¥{{order.totalPrice}}</text>
					<view class="action-btns">
						<button v-if="order.status === 0" class="btn-action primary"
							@click="handleAction(order,'ship')">发货</button>
						<button v-if="order.status === 1" class="btn-action primary"
							@click="handleAction(order,'receive')">确认收货</button>
						<button v-if="order.status === 2" class="btn-action default"
							@click="viewDetail(order)">查看详情</button>
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				currentTab: 0,
				tabs: ['全部', '待发货', '待收货', '已完成'],
				allOrders: []
			}
		},
		onShow() {
			this.loadOrders()
		},
		computed: {
			filteredList() {
				if (this.currentTab === 0) return this.allOrders
				// 标签下标 1/2/3 对应订单状态 0/1/2
				const targetStatus = this.currentTab - 1
				return this.allOrders.filter(item => item.status === targetStatus)
			}
		},
		methods: {
			goBack() { //返回上一页，没有上一页时回“我的”
				const pages = getCurrentPages()
				if (pages.length > 1) {
					uni.navigateBack({
						delta: 1
					})
				} else {
					uni.switchTab({
						url: '/pages/mine/index'
					})
				}
			},
			loadOrders() { //读取本地缓存的订单数组，最新的排在最前面
				const orders = uni.getStorageSync('order_list') || []
				this.allOrders = [...orders].reverse()
			},
			// 供订单详情页删除订单后回来刷新列表使用
			loadOrderList() {
				this.loadOrders()
			},
			getStatusText(status) {
				const map = {
					0: '待发货',
					1: '待收货',
					2: '已完成'
				}
				return map[status] || '未知状态'
			},
			viewDetail(order) {
				uni.navigateTo({
					url: '/pages/order/order-detail?id=' + order.orderId
				})
			},
			handleAction(order, type) {
				uni.showModal({ //弹出确认弹窗
					title: '提示',
					content: type === 'ship' ? '确认发货吗？' : '确认已收到商品吗？',
					success: (res) => {
						if (res.confirm) {
							const index = this.allOrders.findIndex(item => item.orderId === order.orderId)
							if (index === -1) return
							this.allOrders[index].status += 1
							// 保存时恢复成倒序后的本地顺序
							uni.setStorageSync('order_list', [...this.allOrders].reverse())
							uni.showToast({
								title: '操作成功',
								icon: 'none'
							})
						}
					}
				})
			}
		}
	}
</script>

<style>
	.container {
		min-height: 100vh;
		background-color: #f5f6f8;
	}

	.nav-bar {
		position: sticky;
		top: 0;
		z-index: 20;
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

	.tabs {
		display: flex;
		background-color: #ffffff;
		border-bottom: 1rpx solid #eeeeee;
		position: sticky;
		top: 88rpx;
		z-index: 10;
	}

	.tab-item {
		flex: 1;
		text-align: center;
		padding: 26rpx 0;
		font-size: 28rpx;
		color: #666666;
		position: relative;
	}

	.tab-item.active {
		color: #ff5722;
		font-weight: bold;
	}

	.tab-item.active::after {
		position: absolute;
		content: '';
		bottom: 0;
		left: 50%;
		transform: translateX(-50%);
		width: 60rpx;
		height: 4rpx;
		background-color: #ff5722;
		border-radius: 2rpx;
	}

	.order-list {
		padding: 20rpx;
	}

	.empty-tip {
		text-align: center;
		color: #999999;
		font-size: 28rpx;
		margin-top: 200rpx;
	}

	.order-card {
		background-color: #ffffff;
		border-radius: 16rpx;
		margin-bottom: 20rpx;
		overflow: hidden;
	}

	.order-head {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 20rpx 24rpx;
		border-bottom: 1rpx solid #f4f4f4;
	}

	.order-no {
		color: #999999;
		font-size: 24rpx;
	}

	.order-status {
		font-size: 26rpx;
		font-weight: bold;
		color: #ff5722;
	}

	.order-body {
		padding: 20rpx 24rpx;
	}

	.goods-item {
		display: flex;
		margin-bottom: 16rpx;
	}

	.goods-item:last-child {
		margin-bottom: 0;
	}

	.goods-image {
		width: 130rpx;
		height: 130rpx;
		border-radius: 10rpx;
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
		line-height: 38rpx;
	}

	.goods-meta {
		display: flex;
		justify-content: space-between;
		align-items: center;
	}

	.price {
		color: #ff5722;
		font-size: 28rpx;
		font-weight: bold;
	}

	.quantity {
		color: #999999;
		font-size: 24rpx;
	}

	.order-footer {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 18rpx 24rpx;
		border-top: 1rpx solid #f4f4f4;
		background-color: #fafafa;
	}

	.total-amount {
		font-size: 28rpx;
		color: #333333;
		font-weight: bold;
	}

	.action-btns {
		display: flex;
	}

	.btn-action {
		margin: 0 0 0 20rpx;
		font-size: 24rpx;
		line-height: 56rpx;
		height: 56rpx;
		padding: 0 30rpx;
		border-radius: 28rpx;
	}

	.btn-action.primary {
		background-color: #ff5722;
		color: #ffffff;
	}

	.btn-action.default {
		background-color: #f0f1f3;
		color: #666666;
	}
</style>
