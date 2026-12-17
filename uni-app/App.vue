<script>
	/* #ifdef H5 */
	// H5 端 rpx 会被编译成固定 px（设计宽约 800px）。
	// 浏览器窗口比设计宽更窄时（高 DPI 缩放、窄窗口），整体按比例缩小，避免内容溢出被裁切。
	const H5_DESIGN_WIDTH = 800
	function applyH5Scale() {
		const appEl = document.querySelector('uni-app')
		if (!appEl) return
		const width = document.documentElement.clientWidth
		appEl.style.zoom = width < H5_DESIGN_WIDTH ? width / H5_DESIGN_WIDTH : ''
	}
	/* #endif */

	export default {
		onLaunch: function() {
			/* #ifdef H5 */
			setTimeout(applyH5Scale, 0)
			window.addEventListener('resize', applyH5Scale)
			/* #endif */
		},
		onShow: function() {
			console.log('App Show')
		},
		onHide: function() {
			console.log('App Hide')
		}
	}
</script>

<style>
	/* 每个页面公共css */
	page {
		background-color: #f5f6f8;
		color: #222222;
		font-size: 28rpx;
		overflow-x: hidden;
	}

	view,
	text,
	image,
	input,
	textarea,
	scroll-view,
	button {
		box-sizing: border-box;
	}

	/* 去掉 uni-app 按钮默认的灰色描边 */
	button::after {
		border: none;
	}

	/* H5 桌面浏览器下，页面主体固定为设计宽度（800px）并居中 */
	/* #ifdef H5 */
	@media screen and (min-width: 800px) {
		body {
			background-color: #e6e9ef;
		}

		uni-page-body,
		.uni-page-body {
			max-width: 800px;
			margin: 0 auto;
			background-color: #f5f6f8;
			min-height: 100vh;
		}

		/* 底部 tabBar 跟随 800px 居中（顶部导航保持全宽，避免布局错位） */
		body uni-tabbar {
			width: 800px;
			max-width: 800px;
			left: 50%;
			right: auto;
			transform: translateX(-50%);
		}
	}
	/* #endif */
</style>
