### Dialog
####暂时提供以下接口和实现类

##### 接口

    public interface J2WIDialogFragment {
        /**
         * 显示碎片
         *
         * @return
         */
        DialogFragment show(FragmentManager fragmentManager);

        DialogFragment show(FragmentManager fragmentManager, int mRequestCode);

        DialogFragment show(FragmentManager fragmentManager, Fragment mTargetFragment, int mRequestCode);

        /**
         * 显示碎片-不保存activity状态
         *
         * @return
         */
        DialogFragment showAllowingStateLoss(FragmentManager fragmentManager);

        DialogFragment showAllowingStateLoss(FragmentManager fragmentManager, int mRequestCode);

        DialogFragment showAllowingStateLoss(FragmentManager fragmentManager, Fragment mTargetFragment, int mRequestCode);
    }

##### 进度条 对话框
1.调用

    J2WDialogProgressFragment.getInstance(message,cancel).show(manager,targetFragment,requestCode);
    
    cancel  默认  true 可关闭
                 false 不可关闭

#####简单对话框
1.调用
    
    //说明一下,三个按钮如果text过长 从上往下排序显示，否则从左往右显示
    J2WDialogSimpleFragment.getInstance(title,message,PositiveButton,NegativeButton,NeutralButton).show(manager,targetFragment,requestCode);

2.拦截点击事件
    
    //三个按钮 - 也可以单独拦截一个按钮 三个接口:
    1.INegativeButtonDialogListener
    2.IPositiveButtonDialogListener
    3.INeutralButtonDialogListener
    
    public class MainActivity implements IDialogListener{
    
        @Override public void onNegativeButtonClicked(int i) {
            L.i("onNegativeButtonClicked" + i);
        }

        @Override public void onNeutralButtonClicked(int i) {
            L.i("onNeutralButtonClicked" + i);
        }

        @Override public void onPositiveButtonClicked(int i) {
            L.i("onPositiveButtonClicked" + i);
        }
    }

#####自定义对话框
    
    public class J2WTestDialog extends J2WDialogFragment<AndroidIDisplay> {
    
    	public static J2WIDialogFragment getInstance() {
    		J2WTestDialog j2WTestDialog = new J2WTestDialog();
    		return j2WTestDialog;
    	}
    
    	@Bind(R.id.my_image_view) SimpleDraweeView	my_image_view;
    
    	@Override protected J2WBuilder build(J2WBuilder j2WBuilder) {
    		j2WBuilder.layoutId(R.layout.item_test);
    		return j2WBuilder;
    	}
    
    	@OnClick(R.id.my_image_view) public void daasdf() {
    		biz(HomeIBiz.class).update();
    		dismiss();
    	}
    
    	@Override protected void initData(Bundle bundle) {
    		my_image_view.setImageURI(Uri.parse("http://c.hiphotos.baidu.com/image/pic/item/7c1ed21b0ef41bd537dde4bb53da81cb38db3df6.jpg"));
    	}
    }
    
#####自定义对话框 - 背景模糊
  
    public class J2WTestDialog extends J2WDialogBlurFragment<AndroidIDisplay> {

        public static J2WIDialogFragment getInstance() {
            J2WTestDialog j2WTestDialog = new J2WTestDialog();
            return j2WTestDialog;
        }

        @Bind(R.id.my_image_view) SimpleDraweeView	my_image_view;

        @Override protected J2WBuilder build(J2WBuilder j2WBuilder) {
            j2WBuilder.layoutId(R.layout.item_test);
            return j2WBuilder;
        }

        @OnClick(R.id.my_image_view) public void daasdf() {
            biz(HomeIBiz.class).update();
            dismiss();
        }

        @Override protected void initData(Bundle bundle) {
            my_image_view.setImageURI(Uri.parse("http://c.hiphotos.baidu.com/image/pic/item/7c1ed21b0ef41bd537dde4bb53da81cb38db3df6.jpg"));
        }
    }
    
    

#####统一拦截取消

    public class MainActivity implements IDialogCancelListener{
        @Override public void onCancelled(int i) {//i 是请求编码
        		L.i("取消" + i);
        }
    }
