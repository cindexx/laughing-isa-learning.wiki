### Java的反射机制来调用对象的方法

    Method method = obj.getClass().getMethod("methodName", param1.class, param2.class, ...);
    Object result = method.invoke(obj, arg1, arg2, ...);

Sample:

    public static String genNum(Object model, int seq) {
        String num = "";
        String scode = null;
        try {
            Method method;
            if (model instanceof SampleModel) {
                method = model.getClass().getMethod("getMethodA");
            } else {
                method = model.getClass().getMethod("getMethodB");
            }
            scode = (String) method.invoke(model);
        } catch (NoSuchMethodException | IllegalAccessException | InvocationTargetException e) {
            e.printStackTrace();
        }

        if (scode!= null) {
            SimpleDateFormat format = new SimpleDateFormat("yyyyMMddHHmmss_SSS");
            String systime = format.format(new Date());
            num = scode + "_ID_" + systime + "_" + seq;
            return num;
        }

        return null;
    }
