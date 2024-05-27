[lambda](https://github.com/cindexx/laughing-isa-learning/wiki/lambda)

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

#### 反射应谨慎使用，因为它可能会破坏封装，并且可能比直接的方法调用更慢。在你真正需要动态方法调用的情况下，例如在框架或库中，反射才是最有用的。在常规的应用程序代码中，通常最好避免使用反射。