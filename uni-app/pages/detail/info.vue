<template>
	<view class="container">
		<view class="goods-main">
			<image class="goods-image" :src="goods.image" mode="aspectFill"></image>
			<view class="goods-body">
				<view class="goods-price">¥{{goods.price}}</view>
				<view class="goods-title">{{goods.title}}</view>
				<view class="goods-tags">
					<text class="tag">包邮</text>
					<text class="tag">7 天无理由</text>
					<text class="tag">官方正品</text>
				</view>
			</view>
		</view>

		<view class="goods-detail">
			<view class="section-title">商品详情</view>
			<rich-text :nodes="detailHtml"></rich-text>
		</view>

		<view class="footer-bar">
			<button class="add-cart" @click="addToCart">加入购物车</button>
			<button class="buy-now" @click="buyNow">立即购买</button>
		</view>
	</view>
</template>

<script>
	const GOODS_LIST = [{
			id: '1',
			title: '北欧陶瓷马克杯',
			price: '39.00',
			image: '/static/images/p1.jpg'
		},
		{
			id: '2',
			title: '无线蓝牙降噪耳机',
			price: '199.00',
			image: '/static/images/p2.jpg'
		},
		{
			id: '3',
			title: '简约帆布托特包',
			price: '89.00',
			image: '/static/images/p3.jpg'
		},
		{
			id: '4',
			title: '香薰蜡烛礼盒',
			price: '129.00',
			image: '/static/images/p4.jpg'
		},
		{
			id: '5',
			title: '便携保温随行杯',
			price: '99.00',
			image: '/static/images/p5.jpg'
		},
		{
			id: '6',
			title: '多功能桌面收纳盒',
			price: '159.00',
			image: '/static/images/p6.jpg'
		},
		{
			id: '7',
			title: '护眼 LED 台灯',
			price: '219.00',
			image: '/static/images/p7.jpg'
		},
		{
			id: '8',
			title: '棉麻记忆靠垫',
			price: '69.00',
			image: '/static/images/p8.jpg'
		}
	]

	export default {
		data() {
			return {
				goodsId: '',
				goods: GOODS_LIST[0]
			}
		},
		onLoad(option) {
			this.goodsId = option.id || '1'
			const matched = GOODS_LIST.find(item => item.id === String(this.goodsId))
			this.goods = matched || GOODS_LIST[0]
			uni.setNavigationBarTitle({
				title: this.goods.title
			})
		},
		computed: {
			detailHtml() {
				return '<p style="margin:0 0 10px;">' + this.goods.title +
					'，精选材质、做工细致，适合日常家居与办公场景使用。</p>' +
					'<p style="margin:0 0 6px;">· 材质：环保材质，安全耐用</p>' +
					'<p style="margin:0 0 6px;">· 规格：标准规格，详见商品包装</p>' +
					'<p style="margin:0 0 6px;">· 发货：48 小时内发货，全国包邮</p>' +
					'<p style="margin:0;">· 售后：支持 7 天无理由退换</p>'
			}
		},
		methods: {
			addToCart() {
				try {
					let cart = uni.getStorageSync('cart') || []
					let exists = cart.find(item => item.id === this.goods.id)
					if (exists) {
						exists.quantity = (exists.quantity || 1) + 1
					} else {
						cart.push({
							...this.goods,
							quantity: 1
						})
					}
					uni.setStorageSync('cart', cart)
					uni.showToast({
						title: '已加入购物车',
						icon: 'none'
					})
				} catch (e) {
					console.error('添加购物车失败', e)
					uni.showToast({
						title: '添加失败，请重试',
						icon: 'none'
					})
				}
			},
			buyNow() {
				this.addToCart()
				uni.navigateTo({
					url: '/pages/detail/checkout'
				})
			}
		}
	}
</script>

<style>
	.container {
		padding-bottom: 180rpx;
	}

	.goods-main {
		background-color: #ffffff;
	}

	.goods-image {
		width: 100%;
		height: 560rpx;
		display: block;
		background-color: #f0f0f0;
	}

	.goods-body {
		padding: 24rpx;
	}

	.goods-price {
		color: #ff5722;
		font-size: 44rpx;
		font-weight: bold;
	}

	.goods-title {
		margin-top: 12rpx;
		font-size: 34rpx;
		font-weight: bold;
		color: #222222;
		line-height: 46rpx;
	}

	.goods-tags {
		display: flex;
		margin-top: 16rpx;
	}

	.tag {
		margin-right: 16rpx;
		padding: 4rpx 16rpx;
		font-size: 22rpx;
		color: #ff5722;
		background-color: #fff1ec;
		border-radius: 20rpx;
	}

	.goods-detail {
		margin-top: 20rpx;
		padding: 24rpx;
		background-color: #ffffff;
		font-size: 28rpx;
		color: #555555;
		line-height: 1.8;
	}

	.section-title {
		font-size: 30rpx;
		font-weight: bold;
		color: #222222;
		margin-bottom: 16rpx;
	}

	.footer-bar {
		position: fixed;
		bottom: 0;
		left: 0;
		right: 0;
		max-width: 800px;
		margin: 0 auto;
		display: flex;
		align-items: center;
		background-color: #ffffff;
		padding: 16rpx 24rpx;
		padding-bottom: calc(16rpx + constant(safe-area-inset-bottom));
		padding-bottom: calc(16rpx + env(safe-area-inset-bottom));
		box-shadow: 0 -4rpx 12rpx rgba(0, 0, 0, 0.06);
		z-index: 100;
	}

	.add-cart,
	.buy-now {
		flex: 1;
		height: 82rpx;
		line-height: 82rpx;
		font-size: 30rpx;
		border-radius: 41rpx;
		border: none;
	}

	.add-cart {
		background-color: #ffe2d6;
		color: #ff5722;
		margin-right: 20rpx;
	}

	.buy-now {
		background-color: #ff5722;
		color: #ffffff;
	}
</style>
