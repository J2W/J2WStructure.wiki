### Fresco
#### 功能: 图片架构

[官方资料](http://fresco-cn.org/docs/index.html#_)

##### 支持格式

	本地文件	     		file://		FileInputStream

    Content provider	content://	ContentResolver

    asset目录下的资源		asset://	AssetManager

    res目录下的资源		res://		Resources.openRawResource
    	//例子
		Uri uri = Uri.parse("res://包名(实际可以是任何字符串甚至留空)/" + R.drawable.ic_launcher);

##### 定制Fresco


    说明: 以下的设置都有默认值，如果没必要可以不写 直接 return builder.build();

    //重写Application initImagePipelineConfig方法
    @Override
	protected ImagePipelineConfig initImagePipelineConfig(ImagePipelineConfig.Builder builder) {
		builder.setAnimatedImageFactory(AnimatedImageFactory animatedImageFactory)//图片加载动画
		builder.setBitmapMemoryCacheParamsSupplier(mSupplierMemoryCacheParams)//内存缓存配置（一级缓存，已解码的图片）
		builder.setCacheKeyFactory(cacheKeyFactory)//缓存Key工厂
        builder.setEncodedMemoryCacheParamsSupplier(encodedCacheParamsSupplier)//内存缓存和未解码的内存缓存的配置（二级缓存）
        builder.setExecutorSupplier(executorSupplier)//线程池配置
        builder.setImageCacheStatsTracker(imageCacheStatsTracker)//统计缓存的命中率
        builder.setImageDecoder(ImageDecoder imageDecoder) //图片解码器配置
        builder.setIsPrefetchEnabledSupplier(Supplier<Boolean> isPrefetchEnabledSupplier)//图片预览（缩略图，预加载图等）预加载到文件缓存
		builder.setMainDiskCacheConfig(diskCacheConfig)//磁盘缓存配置（总，三级缓存）
        builder.setMemoryTrimmableRegistry(memoryTrimmableRegistry) //内存用量的缩减,有时我们可能会想缩小内存用量。比如应用中有其他数据需要占用内存，不得不把图片缓存清除或者减小 或者我们想检查看看手机是否已经内存不够了。
        builder.setNetworkFetchProducer(networkFetchProducer)//自定的网络层配置：如OkHttp，Volley
        builder.setPoolFactory(poolFactory)//线程池工厂配置
        builder.setProgressiveJpegConfig(progressiveJpegConfig)//渐进式JPEG图
        builder.setRequestListeners(requestListeners)//图片请求监听
        builder.setResizeAndRotateEnabledForNetwork(boolean resizeAndRotateEnabledForNetwork)//调整和旋转是否支持网络图片
		builder.setSmallImageDiskCacheConfig(diskSmallCacheConfig)//磁盘缓存配置（小图片，可选～三级缓存的小图优化缓存）
		return builder.build();
	}


##### ImagePipelineConfig 常量

     private static final int MAX_HEAP_SIZE = (int) Runtime.getRuntime().maxMemory();//分配的可用内存
     public static final int MAX_MEMORY_CACHE_SIZE = MAX_HEAP_SIZE / 4;//使用的缓存数量

     public static final int MAX_SMALL_DISK_VERYLOW_CACHE_SIZE = 5 * ByteConstants.MB;//小图极低磁盘空间缓存的最大值（特性：可将大量的小图放到额外放在另一个磁盘空间防止大图占用磁盘空间而删除了大量的小图）
     public static final int MAX_SMALL_DISK_LOW_CACHE_SIZE = 10 * ByteConstants.MB;//小图低磁盘空间缓存的最大值（特性：可将大量的小图放到额外放在另一个磁盘空间防止大图占用磁盘空间而删除了大量的小图）
     public static final int MAX_SMALL_DISK_CACHE_SIZE = 20 * ByteConstants.MB;//小图磁盘缓存的最大值（特性：可将大量的小图放到额外放在另一个磁盘空间防止大图占用磁盘空间而删除了大量的小图）

     public static final int MAX_DISK_CACHE_VERYLOW_SIZE = 10 * ByteConstants.MB;//默认图极低磁盘空间缓存的最大值
     public static final int MAX_DISK_CACHE_LOW_SIZE = 30 * ByteConstants.MB;//默认图低磁盘空间缓存的最大值
     public static final int MAX_DISK_CACHE_SIZE = 50 * ByteConstants.MB;//默认图磁盘缓存的最大值

     private static final String IMAGE_PIPELINE_SMALL_CACHE_DIR = "imagepipeline_cache";//小图所放路径的文件夹名
     private static final String IMAGE_PIPELINE_CACHE_DIR = "imagepipeline_cache";//默认图所放路径的文件夹名


###### builder.setBitmapMemoryCacheParamsSupplier

    //内存配置
	final MemoryCacheParams bitmapCacheParams = new MemoryCacheParams(
	    ConfigConstants.MAX_MEMORY_CACHE_SIZE, // 内存缓存中总图片的最大大小,以字节为单位。
	    Integer.MAX_VALUE,                     // 内存缓存中图片的最大数量。
	    ConfigConstants.MAX_MEMORY_CACHE_SIZE, // 内存缓存中准备清除但尚未被删除的总图片的最大大小,以字节为单位。
	    Integer.MAX_VALUE,                     // 内存缓存中准备清除的总图片的最大数量。
	    Integer.MAX_VALUE);                    // 内存缓存中单个图片的最大大小。

	//修改内存图片缓存数量，空间策略（这个方式有点恶心）
	Supplier<MemoryCacheParams>  mSupplierMemoryCacheParams= new Supplier<MemoryCacheParams>() {
	    @Override
	    public MemoryCacheParams get() {
	    return bitmapCacheParams;
	    }
	};

	builder.setBitmapMemoryCacheParamsSupplier(mSupplierMemoryCacheParams)//内存缓存配置（一级缓存，已解码的图片）

###### builder.setSmallImageDiskCacheConfig

	//小图片的磁盘配置
	DiskCacheConfig diskSmallCacheConfig =  DiskCacheConfig.newBuilder()
			  .setBaseDirectoryPath(context.getApplicationContext().getCacheDir())//缓存图片基路径
			  .setBaseDirectoryName(IMAGE_PIPELINE_SMALL_CACHE_DIR)//文件夹名
    		  .setCacheErrorLogger(cacheErrorLogger)//日志记录器用于日志错误的缓存。
    		  .setCacheEventListener(cacheEventListener)//缓存事件侦听器。
    		  .setDiskTrimmableRegistry(diskTrimmableRegistry)//类将包含一个注册表的缓存减少磁盘空间的环境。
			  .setMaxCacheSize(ConfigConstants.MAX_DISK_CACHE_SIZE)//默认缓存的最大大小。
			  .setMaxCacheSizeOnLowDiskSpace(MAX_SMALL_DISK_LOW_CACHE_SIZE)//缓存的最大大小,使用设备时低磁盘空间。
			  .setMaxCacheSizeOnVeryLowDiskSpace(MAX_SMALL_DISK_VERYLOW_CACHE_SIZE)//缓存的最大大小,当设备极低磁盘空间
    		  .setVersion(version)
			  .build();

    builder.setSmallImageDiskCacheConfig(diskSmallCacheConfig)//磁盘缓存配置（小图片，可选～三级缓存的小图优化缓存）

###### builder.setMainDiskCacheConfig

	//默认图片的磁盘配置
	DiskCacheConfig diskCacheConfig =  DiskCacheConfig.newBuilder()
			  .setBaseDirectoryPath(Environment.getExternalStorageDirectory().getAbsoluteFile())//缓存图片基路径
		      .setBaseDirectoryName(IMAGE_PIPELINE_CACHE_DIR)//文件夹名
		      .setCacheErrorLogger(cacheErrorLogger)//日志记录器用于日志错误的缓存。
              .setCacheEventListener(cacheEventListener)//缓存事件侦听器。
		      .setDiskTrimmableRegistry(diskTrimmableRegistry)//类将包含一个注册表的缓存减少磁盘空间的环境。
		      .setMaxCacheSize(ConfigConstants.MAX_DISK_CACHE_SIZE)//默认缓存的最大大小。
		      .setMaxCacheSizeOnLowDiskSpace(MAX_DISK_CACHE_LOW_SIZE)//缓存的最大大小,使用设备时低磁盘空间。
		      .setMaxCacheSizeOnVeryLowDiskSpace(MAX_DISK_CACHE_VERYLOW_SIZE)//缓存的最大大小,当设备极低磁盘空间
		      .setVersion(version)
		      .build();

	builder.setMainDiskCacheConfig(diskCacheConfig)//磁盘缓存配置（总，三级缓存）



##### builder.setProgressiveJpegConfig

	//渐进式JPEG图 仅仅支持网络图
	//默认 SimpleProgressiveJpegConfig

	ProgressiveJpegConfig pjpegConfig = new ProgressiveJpegConfig() {
      @Override
      public int getNextScanNumberToDecode(int scanNumber) {
        return scanNumber + 2;
      }

      public QualityInfo getQualityInfo(int scanNumber) {
        boolean isGoodEnough = (scanNumber >= 5);
        return ImmutableQualityInfo.of(scanNumber, isGoodEnough, false);
      }
    }

    builder.setProgressiveJpegConfig(pjpegConfig);

    //默认 SimpleProgressiveJpegConfig



##### 固定宽高比

	说明：Drawees 不支持 wrap_content 属性

    <com.facebook.drawee.view.SimpleDraweeView
        android:id="@+id/my_image_view"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />


    mSimpleDraweeView.setAspectRatio(1.33f);

##### XML中使用 Drawees 和 代码中使用 Drawees

    XML

	<com.facebook.drawee.view.SimpleDraweeView
        android:id="@+id/my_image_view"
        android:layout_width="20dp"
        android:layout_height="20dp"
        fresco:fadeDuration="300"   //显示透明度动画
        fresco:actualImageScaleType="focusCrop" //显示类型
        fresco:placeholderImage="@color/wait_color" //默认图片
        fresco:placeholderImageScaleType="fitCenter" //默认图片类型
        fresco:failureImage="@drawable/error" //错误图片
        fresco:failureImageScaleType="centerInside" //错误图片类型
        fresco:retryImage="@drawable/retrying" //重试图片
        fresco:retryImageScaleType="centerCrop" //重试图片类型
        fresco:progressBarImage="@drawable/progress_bar" //进度图片
        fresco:progressBarImageScaleType="centerInside" //进度图片类型
        fresco:progressBarAutoRotateInterval="1000" //进图图片旋转间隔
        fresco:backgroundImage="@color/blue" //背景图片
        fresco:overlayImage="@drawable/watermark" //叠加图
        fresco:pressedStateOverlayImage="@color/red" //按压状态下的叠加图

        //圆角
        fresco:roundAsCircle="false" //圆角切图开关
        fresco:roundedCornerRadius="1dp" //圆角
        fresco:roundTopLeft="true" //左上角是否是圆角
        fresco:roundTopRight="false" //右上角是否是圆角
        fresco:roundBottomLeft="false"//左下角是否是圆角
        fresco:roundBottomRight="true"//右下角是否是圆角
        fresco:roundWithOverlayColor="@color/corner_color" //圆角颜色
        fresco:roundingBorderWidth="2dp" //边框宽度
        fresco:roundingBorderColor="@color/border_color" //边框颜色
      />

    CODE

    说明:  对于同一个View，请不要多次调用setHierarchy，即使这个View是可回收的。创建 DraweeHierarchy 的较为耗时的一个过程，应该多次利用
    //创建
    GenericDraweeHierarchyBuilder builder = J2WHelper.frescoHelper().hierarchyBuilder(getResources());
    builder.setFadeDuration()
    builder.setActualImageScaleType()
    builder.setPlaceholderImage()
    builder.setFailureImage()
    builder.setRetryImage()
    builder.setProgressBarImage()
    builder.setBackground()
    builder.setOverlay()
    builder.setPressedStateOverlay()
    //圆角
    RoundingParams roundingParams = RoundingParams.fromCornersRadius(7f);
    builder.setRoundingParams(roundingParams)

    mSimpleDraweeView.setHierarchy(buider.build());

    //修改  -- mSimpleDraweeView 控件
    GenericDraweeHierarchyBuilder builder ＝ mSimpleDraweeView.getHierarchy();
    builder.setFadeDuration()
    builder.setActualImageScaleType()
    builder.setPlaceholderImage()
    builder.setFailureImage()
    builder.setRetryImage()
    builder.setProgressBarImage()
    builder.setBackground()
    builder.setOverlay()
    builder.setPressedStateOverlay()
    builder.setRoundingParams()
    //圆角
    RoundingParams roundingParams = RoundingParams.fromCornersRadius(7f);
    builder.setRoundingParams(roundingParams)

    mSimpleDraweeView.setHierarchy(buider.build());

##### 缩放

    XML

    fresco:actualImageScaleType="focusCrop"

    CODE

    GenericDraweeHierarchyBuilder builder ＝ mSimpleDraweeView.getHierarchy();
    builder.setActualImageFocusPoint(focusPoint);

#### ImageDecodeOptions

	  ImageDecodeOptions decodeOptions = ImageDecodeOptions.newBuilder()
			  .setBackgroundColor(Color.TRANSPARENT)//图片的背景颜色
			  .setDecodeAllFrames(decodeAllFrames)//解码所有帧
			  .setDecodePreviewFrame(decodePreviewFrame)//解码预览框
			  .setForceOldAnimationCode(forceOldAnimationCode)//使用以前动画
			  .setFrom(options)//使用已经存在的图像解码
			  .setMinDecodeIntervalMs(intervalMs)//最小解码间隔（分位单位）
			  .setUseLastFrameForPreview(true)//使用最后一帧进行预览
			  .build();
			   
### 获取 ImageRequest Builder

	  ImageRequest imageRequest = J2WHelper.frescoHelper().imageRequestBuilder(uri)
			  .setAutoRotateEnabled(true)//自动旋转图片方向
			  .setImageDecodeOptions(getImageDecodeOptions())//  图片解码库
			  .setImageType(ImageType.SMALL)//图片类型，设置后可调整图片放入小图磁盘空间还是默认图片磁盘空间
			  .setLocalThumbnailPreviewsEnabled(true)//缩略图预览，影响图片显示速度（轻微）
			  .setLowestPermittedRequestLevel(RequestLevel.FULL_FETCH)//请求经过缓存级别  BITMAP_MEMORY_CACHE，ENCODED_MEMORY_CACHE，DISK_CACHE，FULL_FETCH
			  .setPostprocessor(postprocessor)//修改图片
			  .setProgressiveRenderingEnabled(true)//渐进加载，主要用于渐进式的JPEG图，影响图片显示速度（普通）
			  .setResizeOptions(new ResizeOptions(view.getLayoutParams().width, view.getLayoutParams().height))//调整大小
			  .setSource(Uri uri)//设置图片地址
			  .build();

### 获取 PipelineDraweeController Builder

	  DraweeController draweeController = J2WHelper.frescoHelper().controllerBuilder()
			  .reset()//重置
			  .setAutoPlayAnimations(true)//自动播放图片动画
			  .setCallerContext(callerContext)//回调
			  .setControllerListener(view.getListener())//监听图片下载完毕等
			  .setDataSourceSupplier(dataSourceSupplier)//数据源
			  .setFirstAvailableImageRequests(firstAvailableImageRequests)//本地图片复用，可加入ImageRequest数组
			  .setImageRequest(imageRequest)//设置单个图片请求～～～不可与setFirstAvailableImageRequests共用，配合setLowResImageRequest为高分辨率的图
			  .setLowResImageRequest(ImageRequest.fromUri(lowResUri))//先下载显示低分辨率的图
			  .setOldController(view.getController())//DraweeController复用
			  .setTapToRetryEnabled(true)//点击重新加载图
			  .build();
## 功能使用


	/**
	 * 初始化
	 */
	void initialize();

	/**
	 * 获取 自定义视图
	 * 
	 * @return
	 */
	GenericDraweeHierarchyBuilder hierarchyBuilder(Resources resources);

	/**
	 * 获取 图片请求 地址
	 * 
	 * @return
	 */
	ImageRequestBuilder imageRequestBuilder(Uri uri);

	ImageRequestBuilder imageRequestBuilder(int res);

	/**
	 * 获取 控制器
	 * 
	 * @return
	 */
	PipelineDraweeControllerBuilder controllerBuilder();

	/**
	 * 功能 - 渐进式加载图片 - 影响显示速度
	 *
	 *
	 * @param simpleDraweeView
	 *            控件
	 * @param uri
	 *            地址
	 */
	void intoProgressive(SimpleDraweeView simpleDraweeView, Uri uri);

	/**
	 * 功能 - 多图请求
	 * 
	 * @param simpleDraweeView
	 *            控件
	 * @param lowResUri
	 *            低分辨率图
	 * @param highResUri
	 *            高分辨率图
	 */
	void into(SimpleDraweeView simpleDraweeView, Uri lowResUri, Uri highResUri);

	/**
	 * 功能 - 缩略图 - 仅支持本地 jpeg格式
	 * 
	 * @param simpleDraweeView
	 * @param uri
	 */
	void intoThumbnails(SimpleDraweeView simpleDraweeView, Uri uri);

	/**
	 * 功能 - 动态图
	 * 
	 * @param simpleDraweeView
	 * @param uri
	 */
	void intoGIF(SimpleDraweeView simpleDraweeView, Uri uri);
