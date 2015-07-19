### 主线程 
#### 功能: 子线程需要更新UI时
##### 使用

      J2WHelper.mainLooper().execute(new Runnable() {
			@Override
			public void run() {	
			}
		});