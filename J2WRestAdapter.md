### Http网络层
#### 功能：替代传统的网络写法，底层使用okhttp
##### 创建网络适配器 - 请使用单例模式
网络层生成器 :  J2WRestAdapter <bar />
网络层生成器帮助类 : J2WHelper.getJ2WRestBuilder()<br />

1.设置地址 J2WEndpoint<br />
说明: 必须给一个默认地址<br />
用法:<br />

    J2WRestAdapter mJ2WRestAdapter = J2WHelper.getJ2WRestBuilder()
                                              .setEndpoint("https://api.github.com")
                                              .build();
    

2.设置拦截器 J2WRequestInterceptor<br />
说明: 想给每一个请求添加一个标题或者参数<br />
用法: <br />

    //自定义拦截器
    J2WRequestInterceptor requestInterceptor = new J2WRequestInterceptor() {
            @Override
            public void intercept(RequestFacade request) {
                //添加头信息
                request.addHeader("User-Agent", "Retrofit-Sample-App");
                //添加请求参数
                request.addQueryParam("query","123456");
            }
    };

    J2WRestAdapter mJ2WRestAdapter = J2WHelper.getJ2WRestBuilder()
                                              .setEndpoint("https://api.github.com")
                                              .setRequestInterceptor(requestInterceptor)
                                              .build();

3.设置数据转换器<br />
说明: 请求和响应的数据转换，默认使用的是GSON<br />
用法:<br />

    //自定义数据转换器
    J2WConverter j2WConverter = new J2WConverter() {
            @Override
            public Object fromBody(ResponseBody responseBody, Type type) throws IOException {
                return null;
            }
    
            @Override
            public RequestBody toBody(Object o, Type type) {
                return null;
            }
    };
    
    J2WRestAdapter mJ2WRestAdapter = J2WHelper.getJ2WRestBuilder()
                                              .setEndpoint("https://api.github.com")
                                              .setConverter(j2WConverter)
                                              .build();
     
4.设置错误处理<br />
说明: 自定义异常处理<br />
用法:<br />

    //自定义错误处理
    class MyErrorHandler implements J2WErrorHandler {
            @Override public Throwable handleError(J2WError cause) {
                Response r = cause.getResponse();
                if (r != null &&  r.code()== 401) {
                    //错误处理
                    return 返回自定义异常
                }
                return cause;
            }
    }

    J2WRestAdapter mJ2WRestAdapter = J2WHelper.getJ2WRestBuilder()
                                              .setEndpoint("https://api.github.com")
                                              .setErrorHandler(new MyErrorHandler())
                                              .build();
##### 提供注解
1.GET 和 Path <br />

    @GET("/users/{user}/repos")
    List<Repo> listRepos(@Path("user") String user);

2.GET 和 Query <br />

    @GET("/group")
    List<User> groupList(@Query("sort") String sort);
    
3.GET 和 QueryMap <br />

    @GET("/group")
    List<User> groupList(@QueryMap Map<String, String> options);
    
4.POST 和 Body <br />

    @POST("/users/new")
    void createUser(@Body User user, Callback<User> cb);

5.Headers <br />

    @Headers("Cache-Control: max-age=640000")
    @GET("/widget/list")
    List<Widget> widgetList();
    
    @Headers({
        "Accept: application/vnd.github.v3.full+json",
        "User-Agent: Retrofit-Sample-App"
    })
    @GET("/widget/list")
    List<Widget> widgetList();
    
6.Header 可动态更新 <br />

    @GET("/user")
    void getUser(@Header("Authorization") String authorization, Callback<User> callback)

##### 使用方式

1.定义网络接口 - 这里使用github接口<br />

    public interface GitHubService {
        @GET("/users/{user}/repos")
        List<Repo> listRepos(@Path("user") String user);
    }
    
2.使用适配器<br />

    J2WRestAdapter mJ2WRestAdapter = J2WHelper.getJ2WRestBuilder()
                                              .setEndpoint("https://api.github.com")
                                              .build();
    //创建并返回接口实例
    GitHubService service ＝ mJ2WRestAdapter.create(GitHubService.class);
            
    //直接使用
    List<Repo> list = service.listRepos("octocat");

