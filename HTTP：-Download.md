### Download
#### 功能:  上传和下载 接口

	/**
	 * 取消请求
	 * 
	 * @param downloadId
	 *            请求ID
	 * @return int
	 */
	int cancel(int downloadId);

	/**
	 * 取消所有请求
	 */
	void cancelAll();

	/**
	 * 查询请求指令
	 * 
	 * @param downloadId
	 *            请求ID
	 * @return
	 */
	int query(int downloadId);

	/**
	 * 释放
	 */
	void release();

	/**
	 * 下载 默认路径 /storage/emulated/0/Android/data/APP包
	 * 
	 * @param url
	 *            下载地址
	 * @param fileName
	 *            文件名
	 * @param j2WDownloadListener
	 *            事件
	 */
	int download(String url, String fileName, J2WDownloadListener j2WDownloadListener);

	/**
	 * 下载
	 * 
	 * @param url
	 *            下载地址
	 * @param destination
	 *            路径
	 * @param fileName
	 *            文件名
	 * @param j2WDownloadListener
	 *            事件
	 */
	int download(String url, String destination, String fileName, J2WDownloadListener j2WDownloadListener);

	/**
	 * 下载
	 * 
	 * @param downloadUri
	 *            下载地址
	 * @param destinationUri
	 *            路径
	 * @param j2WDownloadListener
	 *            事件
	 */
	int download(Uri downloadUri, Uri destinationUri, J2WDownloadListener j2WDownloadListener);

	/**
	 * 上传
	 *
	 * @param uploadUri
	 *            上传地址
	 * @param j2WUploadHeader
	 * @param j2WUploadBody
	 *            请求体
	 * @param j2WUploadListener
	 *            上传事件
	 * @return
	 */
	int upload(Uri uploadUri, J2WUploadHeader j2WUploadHeader, J2WUploadBody j2WUploadBody, J2WUploadListener j2WUploadListener);

	/**
	 * 上传
	 *
	 * @param uploadUri
	 *            上传地址
	 * @param j2WUploadHeaders
	 *            上传头信息
	 * @param j2WUploadBody
	 *            上传体
	 * @param j2WContentType
	 *            类型
	 * @param j2WUploadListener
	 *            事件
	 * @return
	 */
	int upload(Uri uploadUri, List<J2WUploadHeader> j2WUploadHeaders, J2WUploadBody j2WUploadBody, J2WContentType j2WContentType, J2WUploadListener j2WUploadListener);

	/**
	 * 上传
	 *
	 * @param uploadUri
	 *            上传地址
	 * @param file
	 *            文件
	 * @param j2WUploadListener
	 *            事件
	 * @return
	 */
	int upload(String uploadUri, File file, J2WUploadListener j2WUploadListener);

	/**
	 * 上传
	 *
	 * @param uploadUri
	 *            上传地址
	 * @param file
	 *            文件
	 * @param j2WUploadHeader
	 *            请求头信息
	 * @param j2WUploadListener
	 *            事件
	 * @return
	 */
	int upload(String uploadUri, File file, J2WUploadHeader j2WUploadHeader, J2WUploadListener j2WUploadListener);

	/**
	 * 上传
	 *
	 * @param uploadUri
	 *            上传地址
	 * @param j2WUploadHeaders
	 *            请求头信息 数组
	 * @param file
	 *            文件
	 * @param j2WUploadListener
	 *            事件
	 * @return
	 */
	int upload(String uploadUri, List<J2WUploadHeader> j2WUploadHeaders, File file, J2WUploadListener j2WUploadListener);
	
	