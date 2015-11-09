### J2WRVAdapterItem 写法说明

#### 单布局写法

###### 数据类型定义

    public class TextBean {
        private String text;
        public TextBean(int type, String text) {
            super();
            this.type = type;
            this.text = text;
        }
    }

###### 定义Holder

    // 提供的layout里控件ID 要一致
    static class TextHolder extends J2WViewHolder {
		@Bind(R.id.iv_bg) ImageView	iv_bg;
		@Bind(R.id.tv_name) TextView	tv_name;
		public TextHolder(View itemView) {
			super(itemView);
			ButterKnife.bind(this, itemView);
		}
	}

###### 继承 Adapter

    //泛型1.数据类型  2.Holder
    public class TextRecyclerAdapter extends J2WRVAdapterItem<TextBean, TextHolder> {

    	public TextRecyclerAdapter(J2WActivity j2WActivity) {
    		super(j2WActivity);
    	}

        @Override public void bindData(TextHolder textHolder, TextBean s, int i, int i1) {
		    textHolder.tv_name.setText(s.getText());
		    J2WHelper.picassoHelper().load("http://pic.nipic.com/2007-11-09/2007119122519868_2.jpg").placeholder(R.drawable.ic_launcher).into(textHolder.iv_bg);
		}

		@Override public TextHolder newViewHolder(ViewGroup viewGroup, int viewtype) {
        	View v = mLayoutInflater..inflate(R.layout.textitem, viewGroup, false);
        	TextHolder holer = new TextHolder(v);
        	return holer;
        }
	}

#### 多布局写法

###### 数据类型定义

    public class TextBean {
        public static final int Y_TYPE = 0; //view类型0
        public static final int X_TYPE = 1; //view类型2
        public static final int Z_TYPE = 2;//view 类型3
        private String text;
        public TextBean(int type, String text) {
            super();
            this.type = type;
            this.text = text;
        }
    }

###### 定义Holder

    // 提供的layout里控件ID 要一致
    static class TextHolder extends J2WViewHolder {
		@Bind(R.id.iv_bg) ImageView	iv_bg;
		@Bind(R.id.tv_name) TextView	tv_name;
		public TextHolder(View itemView) {
			super(itemView);
			ButterKnife.bind(this, itemView);
		}
	}

	static class TextHolderTwo extends J2WViewHolder {
		@Bind(R.id.tvnametwww) TextView	tvtwo;
		public TextHolderTwo(View itemView) {
			super(itemView);
			ButterKnife.bind(this, itemView);
		}
	}

###### 继承 Adapter

	@Override public void bindData(J2WViewHolder textHolder, TextBean textBean, int position, int i1) {
		switch (getItemViewType(position)) {
			case TextBean.X_TYPE:
				((TextHolder) textHolder).tv_name.setText(textBean.getText());
				J2WHelper.picassoHelper().load("http://pic.nipic.com/2007-11-09/2007119122519868_2.jpg").placeholder(R.drawable.ic_launcher).into(((TextHolder) textHolder).iv_bg);
				break;
			case TextBean.Y_TYPE:
				((TextHolderTwo) textHolder).tvtwo.setText(textBean.getText());
				break;
			case TextBean.Z_TYPE:
				break;
		}
	}
	
	@Override public J2WViewHolder newViewHolder(ViewGroup viewGroup, int viewtype) {
		View v;
		J2WViewHolder holer = null;
		switch (viewtype) {
			case TextBean.X_TYPE:
				v = mLayoutInflater.inflate(R.layout.textitem, viewGroup, false);
				holer = new TextHolder(v);
				break;
			case TextBean.Y_TYPE:
				v = mLayoutInflater.inflate(R.layout.textitemtwo, viewGroup, false);
				holer = new TextHolderTwo(v);
				break;
			case TextBean.Z_TYPE:
				break;
		}
		return holer;
	}

	// 根据数据类型 - 显示
	@Override public int getItemViewType(int position) {
		return getItem(position).getType();
	}
##### 头布局 和 尾布局 
	//需要实现头布局接口和尾布局接口
	public class TextRecyclerAdapter extends J2WRVAdapterItem<TextBean, J2WViewHolder>implements FooterRecyclerView<TextRecyclerAdapter.FooterHolder>, HeaderRecyclerView<TextRecyclerAdapter.HeaderHolder>
		
		// 头布局
		@Override public HeaderHolder onCreateHeaderViewHolder(ViewGroup viewGroup, int i) {
			View view = mLayoutInflater.inflate(R.layout.layout_header, viewGroup, false);
			HeaderHolder headerHolder = new HeaderHolder(view);
			return headerHolder;
		}
	
		@Override public void onBindHeaderView(HeaderHolder headerHolder, int i) {
	
		}
	
		// 尾部布局
		@Override public FooterHolder onCreateFooterViewHolder(ViewGroup viewGroup, int i) {
			View view = mLayoutInflater.inflate(R.layout.layout_footer, viewGroup, false);
			FooterHolder footerHolder = new FooterHolder(view);
			return footerHolder;
		}
	
		@Override public void onBindFooterView(FooterHolder footerHolder, int i) {
	
		}
	}

##### 悬浮标题
     //设置
     j2WBuilder.recyclerviewStickyHeader(new BigramHeaderAdapter());

    //定义
    public class BigramHeaderAdapter extends J2WStickyAdapterItem<String, BigramHeaderAdapter.ViewHolder> {
    
        @Override public ViewHolder onCreateViewHolder(ViewGroup parent) {
            View itemView = LayoutInflater.from(parent.getContext()).inflate(R.layout.top_header, parent, false);
    
            return new ViewHolder(itemView);
        }
    
        @Override public void onBindViewHolder(ViewHolder headerViewHolder, int position) {
            headerViewHolder.title.setText(getItems().get(position).subSequence(0, 2));
        }
    
        @Override public long getHeaderId(int position) {
            return getItems().get(position).subSequence(0, 2).hashCode();
        }
    
        public static class ViewHolder extends RecyclerView.ViewHolder {
    
            TextView	title;
    
            public ViewHolder(View itemView) {
                super(itemView);
    
                title = (TextView) itemView.findViewById(R.id.title);
            }
        }
    }