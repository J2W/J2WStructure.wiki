### 线程池 
#### 功能:
##### 提供三种线程池
1.串行线程池
    
    //工作线程池 - 串行
    J2WHelper.threadPoolHelper().getSingleWorkExecutorService().execute(new Runnable() {
			@Override
			public void run() {
			}
		});
    
2.并行线程池
   
    //网络线程池
    J2WHelper.threadPoolHelper().getHttpExecutorService().execute(new Runnable() {
			@Override
			public void run() {
			}
		});

    //工作线程池 - 并行
    J2WHelper.threadPoolHelper().getWorkExecutorService().execute(new Runnable() {
			@Override
			public void run() {
			}
		});