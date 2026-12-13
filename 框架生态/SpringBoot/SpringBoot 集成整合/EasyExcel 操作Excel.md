# EasyExcel 操作Excel

> 官网：https://easyexcel.opensource.alibaba.com

## 一、引入依赖

```xml
<!-- 操作excel -->
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>easyexcel</artifactId>
    <version>4.0.3</version>
</dependency>
```

## 二、工具类

```java
package com.simple.boot.utils;

import com.alibaba.excel.EasyExcel;
import com.alibaba.excel.context.AnalysisContext;
import com.alibaba.excel.read.listener.ReadListener;
import com.alibaba.excel.write.style.column.LongestMatchColumnWidthStyleStrategy;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;
import java.io.InputStream;
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;
import java.util.function.Function;

/**
 * EasyExcel 工具类
 *
 * @author lhd
 * @since 2025/9/25 14:18
 */

@Slf4j
public class EasyExcelUtil {

    /**
     * 导出excel
     *
     * @param fileName  文件名称
     * @param sheetName sheet名称
     * @param response  响应
     * @param dataList  数据
     * @param clazz     数据的类型
     */
    public static <t> void exportExcel(String fileName, String sheetName, HttpServletResponse response, List<t> dataList, Class<t> clazz) {
        try {
            // 请求头设置
            response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
            response.setCharacterEncoding("utf-8");
            // 防止中文乱码
            fileName = URLEncoder.encode(fileName, StandardCharsets.UTF_8).replaceAll("\\+", "%20");
            //response.setHeader("Content-disposition", "attachment;filename*=utf-8''" + fileName + ".xlsx");
            response.setHeader("Content-disposition", "attachment;filename=" + fileName + ".xlsx");
            response.setHeader("Access-Control-Expose-Headers", "Content-Disposition");

            // 数据写入
            EasyExcel
                    .write(response.getOutputStream(), clazz)
                    .registerWriteHandler(new LongestMatchColumnWidthStyleStrategy())
                    .sheet(sheetName)
                    .needHead(true)
                    .doWrite(dataList);

        } catch (IOException e) {
            log.error("导出Excel异常", e);
            throw new RuntimeException(e);
        }
    }

    /**
     * 导入 excel
     *
     * @param inputStream 输入流
     * @param clazz       数据类型
     * @param saveData    保存数据
     * @param <t>         数据类型
     */
    public static <t> void importExcel(InputStream inputStream, Class<t> clazz, Function<List<t>, Void> saveData) {
        final int batchCount = 1000;
        final List<t> cachedDataList = new ArrayList<>(batchCount);
        try {
            EasyExcel.read(inputStream, clazz, new ReadListener<t>() {
                        @Override
                        public void invoke(t data, AnalysisContext analysisContext) {
                            // 处理excel每一条数据
                            cachedDataList.add(data);
                            if (cachedDataList.size() >= batchCount) {
                                // 保存数据
                                saveData.apply(cachedDataList);
                                cachedDataList.subList(0, batchCount).clear();
                            }
                        }

                        @Override
                        public void doAfterAllAnalysed(AnalysisContext analysisContext) {
                            // 确保最后一批数据也保存
                            saveData.apply(cachedDataList);
                        }
                    })
                    .sheet()
                    .doRead();
        } catch (Exception e) {
            log.error("导入Excel异常", e);
            throw new RuntimeException(e);
        }
    }

    /**
     * 下载模板
     *
     * @param fileName         文件名称
     * @param resourceFilePath 文件资源路径：resource下相对路径
     * @param response         响应
     * @throws Exception 抛出异常
     */
    public static void downloadTemplate(String fileName, String resourceFilePath, HttpServletResponse response) throws Exception {
        // 文件名称
        response.setContentType("application/octet-stream");
        response.setCharacterEncoding("utf-8");
        // 防止中文乱码
        fileName = URLEncoder.encode(fileName, "UTF-8").replaceAll("\\+", "%20");
        response.setHeader("Content-disposition", "attachment;filename=" + fileName + ".xlsx");

        // 循环取出流中的数据
        byte[] b = new byte[8192];
        int len;
        try (
                // 获得模板数据文件
                InputStream inputStream = EasyExcelUtil.class.getClassLoader().getResourceAsStream(resourceFilePath);
        ) {
            if (inputStream == null) {
                throw new IllegalArgumentException("模板文件不存在");
            }
            while ((len = inputStream.read(b)) > 0) {
                response.getOutputStream().write(b, 0, len);
            }

        } catch (Exception e) {
            log.error(e.getMessage(), e);
            throw new RuntimeException(e);
        }
    }

}

```



## 三、常用注解

> 下面是常用的注解，其他的注解都在**com.alibaba.excel.annotation.write.style**下面，使用时直接查看即可

- **@ExcelProperty(value = "品名", index = 1)**：设置字段的命名和排序，排序不能重复
- **@ExcelIgnore**：不进行导出的序列化
- **@DateTimeFormat("yyyy-MM-dd")**：时间格式的转化
- **@ColumnWidth(10)**：列的宽度

