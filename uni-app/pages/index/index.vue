<template>
	<view class="page">
		<!-- 轮播图 -->
		<view class="banner-wrap">
			<swiper class="banner" :indicator-dots="true" :autoplay="true" :circular="true" :interval="4000"
				:duration="500" indicator-color="rgba(255,255,255,0.6)" indicator-active-color="#ffffff">
				<swiper-item v-for="(item,index) in swiperlist" :key="index">
					<image class="banner-image" :src="item.image" mode="aspectFill"></image>
				</swiper-item>
			</swiper>
		</view>

		<!-- 标签栏 -->
		<view class="tabs">
			<view :class="['tab',{active: currenttab === 'hot'}]" @click="currenttab = 'hot'">热销</view>
			<view :class="['tab',{active: currenttab === 'recommend'}]" @click="currenttab = 'recommend'">推荐</view>
		</view>

		<!-- 商品列表，标签与滑动同步 -->
		<swiper class="goods-swiper" :current="currenttabindex" :duration="300" @change="tabchange">
			<swiper-item>
				<view class="goods-grid">
					<view class="goods-item" v-for="item in hotgoods" :key="item.id" @click="gotopage(item.id)">
						<image class="goods-image" :src="item.image" mode="aspectFill"></image>
						<view class="goods-title">{{item.title}}</view>
						<view class="goods-sales">{{item.sales}}</view>
						<view class="goods-price">¥{{item.price}}</view>
					</view>
				</view>
			</swiper-item>
			<swiper-item>
				<view class="goods-grid">
					<view class="goods-item" v-for="item in recommendgoods" :key="item.id" @click="gotopage(item.id)">
						<image class="goods-image" :src="item.image" mode="aspectFill"></image>
						<view class="goods-title">{{item.title}}</view>
						<view class="goods-sales">{{item.sales}}</view>
						<view class="goods-price">¥{{item.price}}</view>
					</view>
				</view>
			</swiper-item>
		</swiper>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				swiperlist: [{
						image: '/static/images/banner1.jpg'
					},
					{
						image: '/static/images/banner2.jpg'
					}
				],
				currenttab: 'hot',
				hotgoods: [{
						id: '1',
						title: '北欧陶瓷马克杯',
						sales: '月销 320',
						price: '39.00',
						image: '/static/images/p1.jpg'
					},
					{
						id: '2',
						title: '无线蓝牙降噪耳机',
						sales: '月销 186',
						price: '199.00',
						image: '/static/images/p2.jpg'
					},
					{
						id: '3',
						title: '简约帆布托特包',
						sales: '月销 240',
						price: '89.00',
						image: '/static/images/p3.jpg'
					},
					{
						id: '4',
						title: '香薰蜡烛礼盒',
						sales: '月销 98',
						price: '129.00',
						image: '/static/images/p4.jpg'
					}
				],
				recommendgoods: [{
						id: '5',
						title: '便携保温随行杯',
						sales: '月销 152',
						price: '99.00',
						image: '/static/images/p5.jpg'
					},
					{
						id: '6',
						title: '多功能桌面收纳盒',
						sales: '月销 76',
						price: '159.00',
						image: '/static/images/p6.jpg'
					},
					{
						id: '7',
						title: '护眼 LED 台灯',
						sales: '月销 205',
						price: '219.00',
						image: '/static/images/p7.jpg'
					},
					{
						id: '8',
						title: '棉麻记忆靠垫',
						sales: '月销 134',
						price: '69.00',
						image: '/static/images/p8.jpg'
					}
				]
			}
		},
		computed: {
			currenttabindex() {
				return this.currenttab === 'hot' ? 0 : 1;
			}
		},
		methods: {
			tabchange(e) { //滑动切换回调
				this.currenttab = e.detail.current === 0 ? 'hot' : 'recommend';
			},
			gotopage(id) {
				uni.navigateTo({
					url: '/pages/detail/info?id=' + id
				})
			}
		}
	}
</script>

<style>
	.page {
		padding-bottom: 140rpx;
	}

	/* 轮播图 */
	.banner-wrap {
		padding: 20rpx 20rpx 0;
	}

	.banner {
		width: 100%;
		height: 300rpx;
		border-radius: 16rpx;
		overflow: hidden;
	}

	.banner-image {
		width: 100%;
		height: 100%;
		display: block;
	}

	/* 标签栏 */
	.tabs {
		display: flex;
		align-items: center;
		justify-content: space-between;
		width: 400rpx;
		margin: 24rpx auto 12rpx;
		padding: 6rpx;
		background-color: #ffffff;
		border-radius: 40rpx;
		box-shadow: 0 2rpx 10rpx rgba(0, 0, 0, 0.04);
	}

	.tab {
		flex: 1;
		height: 58rpx;
		line-height: 58rpx;
		text-align: center;
		font-size: 28rpx;
		color: #666666;
		border-radius: 30rpx;
	}

	.tab.active {
		background-color: #ff5722;
		color: #ffffff;
		font-weight: bold;
	}

	/* 商品列表 */
	.goods-swiper {
		height: 920rpx;
	}

	.goods-grid {
		display: flex;
		flex-wrap: wrap;
		padding: 8rpx 14rpx;
	}

	.goods-item {
		width: 50%;
		padding: 8rpx;
	}

	.goods-image {
		width: 100%;
		height: 290rpx;
		border-radius: 14rpx;
		background-color: #f0f0f0;
	}

	.goods-title {
		margin-top: 14rpx;
		font-size: 28rpx;
		color: #222222;
		line-height: 40rpx;
		overflow: hidden;
		white-space: nowrap;
		text-overflow: ellipsis;
	}

	.goods-sales {
		font-size: 22rpx;
		color: #999999;
		line-height: 30rpx;
	}

	.goods-price {
		margin-top: 6rpx;
		color: #ff5722;
		font-size: 34rpx;
		font-weight: bold;
		line-height: 46rpx;
	}
</style>
