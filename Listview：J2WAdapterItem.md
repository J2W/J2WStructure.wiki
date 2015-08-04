### J2WAdapterItem 写法说明

#### 单布局写法

###### 继承 Adapter

    //泛型1.数据类型
    public class TextAdapterItem extends J2WAdapterItem<String> {

		//布局ID
        @Override public int getItemLayout() {
            return 0;
        }
		//初始化
        @Override public void init(View view) {

        }

        //绑定数据
        @Override public void bindData(String s, int i, int i1) {

        }
    }

    //使用
	@Override protected J2WBuilder build(J2WBuilder j2WBuilder) {
		j2WBuilder.layoutId(R.layout.fragment_a);
		j2WBuilder.listViewId(R.id.lv_test, new TextAdapterItem());
		return j2WBuilder;
	}

#### 多布局写法

###### 继承 Adapter

    // 提供的layout里控件ID 要一致
    //泛型1.数据类型
    public class TextAdapterItem1 extends J2WAdapterItem<String> {

		//布局ID
        @Override public int getItemLayout() {
            return 0;
        }
		//初始化
        @Override public void init(View view) {

        }

        //绑定数据
        @Override public void bindData(String s, int i, int i1) {

        }
    }

    //泛型1.数据类型
    public class TextAdapterItem2 extends J2WAdapterItem<String> {

		//布局ID
        @Override public int getItemLayout() {
            return 0;
        }
		//初始化
        @Override public void init(View view) {

        }

        //绑定数据
        @Override public void bindData(String s, int i, int i1) {

        }
    }

###### 实现多布局接口 J2WListViewMultiLayout

    public static final TYPE_COUNT = 2;
    
    public static final TYPE_TEST_1 = 0;
    
    public static final TYPE_TEST_2 = 1;

	public class aFragment extends J2WFragment<AndroidIDisplay> implements J2WListViewMultiLayout {

		@Override protected J2WBuilder build(J2WBuilder j2WBuilder) {
			j2WBuilder.layoutId(R.layout.fragment_a);
		    j2WBuilder.listViewId(R.id.lv_test, this);
			return j2WBuilder;
		}

        //根据下标获取数据-根据数据类型返回
		@Override public int getJ2WViewType(int position) {
		    if(position % 2 == 0){
		        return TYPE_TEST_1;
		    }else{
		        return TYPE_TEST_2;
		    }
		}

		@Override public int getJ2WViewTypeCount() {
			return TYPE_COUNT;
		}

		@Override public J2WAdapterItem getJ2WAdapterItem(int type) {
            switch (type) {
                case TYPE_TEST_1:
                    j2WAdapterItem = new TextAdapterItem();
                    break;
                case TYPE_TEST_2:
                    j2WAdapterItem = new TextAdapterItem2();
                    break;
    
            }
			return null;
		}
	}
