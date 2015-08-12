### J2WToast
#### 功能: 提示信息
##### 默认
    J2WHelper.toast().show("提示信息");

##### 定制

	public class MyToast extends J2WCusomToast {

		@Override public int layoutId() {
			return R.layout.toast_show;
		}

		@Override public void init(View view, String s) {

		}
	}