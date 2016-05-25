
    private static final String CACHE_FILE_STRING = "cache_file_string";
    private static final String CACHE_FILE_MAP = "cache_file_map";
    private static final String CACHE_FILE_LIST_MAP = "cache_file_list_map";
    private static final String CACHE_FILE_OBJECT = "cache_file_object";
    private static final String CACHE_FILE_LIST_OBJECT = "cache_file_list_object";

    private static Map<String, Object> getCacheFileContentMap() {
        Map<String, Object> mapData = new HashMap<>();
        mapData.put("firstItem", "item0");
        mapData.put("secondItem", 1);
        mapData.put("thirdItem", false);
        return mapData;
    }
    private static List<Map<String, Object>> getCacheFileContentListMap() {
        List<Map<String, Object>> listMapData = new ArrayList<Map<String, Object>>();

        for (int i = 0; i < 4; i++) {
            Map<String, Object> item = new HashMap<>();
            item.put("firstItemAt" + i, "item0At" + i);
            item.put("secondItemAt" + i, 1 + i);
            item.put("thirdItemAt" + i, i % 2 == 0);
            listMapData.add(item);
        }
        return listMapData;
    }
    private static List<MyClass> getCacheFileContentListObject() {
        List<MyClass> listObject = new ArrayList<>();
        listObject.add(MyClass.SAMPLE_MYCLASS_1);
        listObject.add(MyClass.SAMPLE_MYCLASS_2);
        listObject.add(MyClass.SAMPLE_MYCLASS_3);
        return listObject;
    }
    //存
    if (radioCheckId == R.id.string) {
                J2WHelper.fileCacheManage().writeFile(CACHE_FILE_STRING, CACHE_FILE_CONTENT_STRING);

            } else if (radioCheckId == R.id.map) {
                J2WHelper.fileCacheManage().writeDataMapFile(CACHE_FILE_MAP, getCacheFileContentMap());

            } else if (radioCheckId == R.id.listmap) {
                J2WHelper.fileCacheManage().writeDataMapsFile(CACHE_FILE_LIST_MAP, getCacheFileContentListMap());

            } else if (radioCheckId == R.id.object) {
                J2WHelper.fileCacheManage().writeObjectFile(CACHE_FILE_OBJECT, MyClass.SAMPLE_MYCLASS_1);

            } else if (radioCheckId == R.id.listobject) {
                J2WHelper.fileCacheManage().writeObjectFile(CACHE_FILE_LIST_OBJECT, getCacheFileContentListObject());
            }
      //读
            if (radioCheckId == R.id.string) {
                String fileContent = J2WHelper.fileCacheManage().readFile(CACHE_FILE_STRING);         
            } else if (radioCheckId == R.id.map) {
                Map<String, Object> mapData = J2WHelper.fileCacheManage().readDataMapFile(CACHE_FILE_MAP);
               
            } else if (radioCheckId == R.id.listmap) {
                List<Map<String, Object>> listMapData = J2WHelper.fileCacheManage().readDataMapsFile(CACHE_FILE_LIST_MAP);
        
            } else if (radioCheckId == R.id.object) {
                MyClass myClassSample = J2WHelper.fileCacheManage().readObjectFile(CACHE_FILE_OBJECT, new       TypeToken<MyClass(){}.getType());
            } else if (radioCheckId == R.id.listobject) {
                List<MyClass> myClassList = J2WHelper.fileCacheManage().readObjectFile(CACHE_FILE_LIST_OBJECT, new TypeToken<List<MyClass>>(){}.getType());
            }

}