<template>
	<view class="container">
		<!-- 左侧分类 -->
		<view class="left-category">
			<view v-for="(item,index) in categories" :key="index"
				:class="['category-item', {active: currentIndex === index}]" @click="selectCategory(index)">
				{{item.name}}
			</view>
		</view>

		<!-- 右侧商品 -->
		<view class="right-content">
			<view class="category-title">{{currentCategory.name}}</view>
			<view class="product-list">
				<view class="product-item" v-for="product in currentCategory.products" :key="product.id"
					@click="selectdetail(product.id)">
					<image class="product-image" :src="product.image" mode="aspectFill"></image>
					<view class="product-name">{{product.name}}</view>
					<view class="product-price">¥{{product.price}}</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				currentIndex: 0, //当前选中分类下标
				categories: [{
						name: '家居日用',
						products: [{
								id: '1',
								name: '北欧陶瓷马克杯',
								price: '39.00',
								image: '/static/images/p1.jpg'
							},
							{
								id: '5',
								name: '便携保温随行杯',
								price: '99.00',
								image: '/static/images/p5.jpg'
							}
						]
					},
					{
						name: '数码办公',
						products: [{
								id: '2',
								name: '无线蓝牙降噪耳机',
								price: '199.00',
								image: '/static/images/p2.jpg'
							},
							{
								id: '7',
								name: '护眼 LED 台灯',
								price: '219.00',
								image: '/static/images/p7.jpg'
							}
						]
					},
					{
						name: '收纳配件',
						products: [{
								id: '3',
								name: '简约帆布托特包',
								price: '89.00',
								image: '/static/images/p3.jpg'
							},
							{
								id: '6',
								name: '多功能桌面收纳盒',
								price: '159.00',
								image: '/static/images/p6.jpg'
							}
						]
					},
					{
						name: '舒适生活',
						products: [{
								id: '4',
								name: '香薰蜡烛礼盒',
								price: '129.00',
								image: '/static/images/p4.jpg'
							},
							{
								id: '8',
								name: '棉麻记忆靠垫',
								price: '69.00',
								image: '/static/images/p8.jpg'
							}
						]
					}
				]
			}
		},
		computed: {
			currentCategory() {
				return this.categories[this.currentIndex]
			}
		},
		methods: {
			selectCategory(index) { //点击左侧分类，刷新列表
				this.currentIndex = index
			},
			selectdetail(id) {
				uni.navigateTo({
					url: '/pages/detail/info?id=' + id
				})
			}
		}
	}
</script>

<style>
	.container {
		display: flex;
		align-items: flex-start;
		width: 100%;
		padding-bottom: 140rpx;
	}

	.left-category {
		flex: 0 0 200rpx;
		width: 200rpx;
		background-color: #f0f1f3;
		position: sticky;
		top: 0;
	}

	.category-item {
		height: 96rpx;
		line-height: 96rpx;
		text-align: center;
		font-size: 28rpx;
		color: #666666;
		border-bottom: 1px solid #e6e7ea;
	}

	.category-item.active {
		background-color: #ffffff;
		color: #ff5722;
		font-weight: bold;
	}

	.right-content {
		flex: 1;
		padding: 24rpx 20rpx;
	}

	.category-title {
		font-size: 30rpx;
		font-weight: bold;
		color: #222222;
		margin-bottom: 20rpx;
	}

	.product-list {
		display: flex;
		flex-wrap: wrap;
	}

	.product-item {
		width: 50%;
		padding: 0 8rpx 24rpx;
	}

	.product-image {
		width: 100%;
		height: 220rpx;
		border-radius: 12rpx;
		background-color: #f0f0f0;
	}

	.product-name {
		margin-top: 10rpx;
		font-size: 26rpx;
		color: #333333;
		line-height: 34rpx;
		height: 68rpx;
		overflow: hidden;
		display: -webkit-box;
		-webkit-line-clamp: 2;
		-webkit-box-orient: vertical;
	}

	.product-price {
		margin-top: 4rpx;
		font-size: 28rpx;
		color: #ff5722;
		font-weight: bold;
		line-height: 36rpx;
	}
</style>
