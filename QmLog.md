# 简单易用的日志输出

> 对log4j进行封装简单调用，且为静态常驻。不浪费系统资源。

## 调用封装类QmLog输出日志

- demo

    ```Java
    public void demo(){
        //普通日志输出
        QmLog.debug("=====日志输出=====");
        User user = new User();
        //对象日志输出（以json形式输出）
        QmLog.debugToBean(user);
    }
    ```

