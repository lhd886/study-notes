# FastDFS 文件上传



## 一、引入依赖

```xml
<!-- fastDFS 文件上传 -->
<dependency>
    <groupId>com.github.tobato</groupId>
    <artifactId>fastdfs-client</artifactId>
    <version>1.27.2</version>
</dependency>
```

## 二、文件配置

### 1. application.yml

```yaml
fdfs:
  # storage服务器的HTTP访问地址（含端口）
  web-server-url: http://192.168.1.100:8888/
  so-timeout: 1501
  connect-timeout: 601
  # 缩略图生成参数
  thumb-image:             
    width: 150
    height: 150
  # tracker服务器地址，多个用逗号分隔
  tracker-list:            
    - 192.168.1.100:22122
    - 192.168.1.101:22122
```



### 2. config配置类

```java
import com.github.tobato.fastdfs.FdfsClientConfig;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Import;

@Configuration
@Import(FdfsClientConfig.class)
public class FastDFSConfig {
    // 无需额外代码，FdfsClientConfig会自动配置相关Bean
}
```



## 三、工具类

```java
import com.github.tobato.fastdfs.domain.conn.FdfsWebServer;
import com.github.tobato.fastdfs.domain.fdfs.StorePath;
import com.github.tobato.fastdfs.domain.proto.storage.DownloadByteArray;
import com.github.tobato.fastdfs.service.FastFileStorageClient;
import org.apache.commons.io.FilenameUtils;
import org.apache.commons.lang3.StringUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;
import org.springframework.web.multipart.MultipartFile;

import javax.servlet.http.HttpServletResponse;
import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;

/**
 * FastDFS工具类
 */
@Component
public class FastDFSUtil {

    private static final Logger logger = LoggerFactory.getLogger(FastDFSUtil.class);
    private static FastFileStorageClient storageClient;
    private static FdfsWebServer fdfsWebServer;

    public FastDFSUtil(FastFileStorageClient storageClient, FdfsWebServer fdfsWebServer) {
        FastDFSUtil.storageClient = storageClient;
        FastDFSUtil.fdfsWebServer = fdfsWebServer;
    }

    /**
     * 上传文件
     *
     * @param file 文件对象
     * @return 文件地址 group1/M00/00/01/xxx.jpg
     * @throws IOException IO异常
     */
    public static String uploadFile(MultipartFile file) throws IOException {
        StorePath storePath = storageClient.uploadFile(
                file.getInputStream(),
                file.getSize(),
                FilenameUtils.getExtension(file.getOriginalFilename()),
                null);
        return storePath.getFullPath();
    }

    /**
     * 上传文件
     *
     * @param bytes         文件字节数组
     * @param fileExtension 文件扩展名
     * @return 文件地址 group1/M00/00/01/xxx.jpg
     */
    public static String uploadFile(byte[] bytes, String fileExtension) {
        ByteArrayInputStream stream = new ByteArrayInputStream(bytes);
        StorePath storePath = storageClient.uploadFile(
                stream,
                bytes.length,
                fileExtension,
                null);
        return storePath.getFullPath();
    }

    /**
     * 上传文本文件
     *
     * @param content       文本内容
     * @param fileExtension 文件扩展名
     * @return 文件地址 group1/M00/00/01/xxx.jpg
     */
    public static String uploadTextFile(String content, String fileExtension) {
        byte[] bytes = content.getBytes(StandardCharsets.UTF_8);
        return uploadFile(bytes, fileExtension);
    }

    /**
     * 下载文件
     *
     * @param fileUrl 文件地址 group1/M00/00/01/xxx.jpg
     * @return 文件字节数组
     */
    public static byte[] downloadFile(String fileUrl) {
        if (StringUtils.isEmpty(fileUrl)) {
            logger.error("文件URL为空，无法下载");
            return null;
        }

        try {
            StorePath storePath = StorePath.parseFromUrl(fileUrl);
            byte[] bytes = storageClient.downloadFile(
                    storePath.getGroup(),
                    storePath.getPath(),
                    new DownloadByteArray());
            logger.info("文件下载成功，URL：{}", fileUrl);
            return bytes;
        } catch (Exception e) {
            logger.error("文件下载失败，URL：{}，错误信息：{}", fileUrl, e.getMessage(), e);
            return null;
        }
    }

    /**
     * 大文件下载（流式输出到HttpServletResponse）
     *
     * @param fileUrl  文件地址 group1/M00/00/01/xxx.jpg
     * @param response 响应对象
     * @param fileName 下载后的文件名（可选，为null则使用原文件名）
     */
    public void downloadLargeFile(String fileUrl, HttpServletResponse response, String fileName) {
        if (StringUtils.isEmpty(fileUrl)) {
            logger.error("文件URL为空，无法下载");
            return;
        }

        // 解析文件路径
        StorePath storePath = StorePath.parseFromUrl(fileUrl);
        // 获取文件扩展名
        String fileExt = FilenameUtils.getExtension(storePath.getPath());

        // 处理文件名
        if (fileName == null || fileName.trim().isEmpty()) {
            fileName = "download." + fileExt;
        } else if (!fileName.contains(".")) {
            fileName += "." + fileExt;
        }

        InputStream inputStream = null;
        OutputStream outputStream = null;

        try {
            // 设置响应头
            response.setContentType(getContentType(fileExt));
            response.setHeader("Content-Disposition",
                    "attachment;filename=" + URLEncoder.encode(fileName, StandardCharsets.UTF_8.name()));
            response.setHeader("Content-Transfer-Encoding", "binary");

            // 获取文件输入流（FastDFS提供的流式下载）
            inputStream = storageClient.downloadFile(
                    storePath.getGroup(),
                    storePath.getPath(),
                    // 直接返回InputStream，不读取到字节数组
                    ins -> ins);

            outputStream = response.getOutputStream();

            // 缓冲区读写
            byte[] buffer = new byte[8192];
            int bytesRead;
            while ((bytesRead = inputStream.read(buffer)) != -1) {
                outputStream.write(buffer, 0, bytesRead);
                // 强制刷新，避免缓冲区堆积
                outputStream.flush();
            }
            logger.info("文件下载成功，URL：{}，文件名：{}", fileUrl, fileName);
        } catch (Exception e) {
            logger.error("文件下载失败，URL：{}，错误信息：{}", fileUrl, e.getMessage(), e);
            response.setStatus(HttpServletResponse.SC_INTERNAL_SERVER_ERROR);
        } finally {
            // 关闭流
            try {
                if (outputStream != null) {
                    outputStream.close();
                }
                if (inputStream != null) {
                    inputStream.close();
                }
            } catch (IOException e) {
                logger.error("关闭流失败", e);
            }
        }
    }

    /**
     * 删除文件
     *
     * @param fileUrl 文件地址 group1/M00/00/01/xxx.jpg
     * @return 是否删除成功
     */
    public static boolean deleteFile(String fileUrl) {
        if (StringUtils.isEmpty(fileUrl)) {
            logger.error("文件URL为空，无法删除");
            return false;
        }
        try {
            StorePath storePath = StorePath.parseFromUrl(fileUrl);
            storageClient.deleteFile(storePath.getGroup(), storePath.getPath());
            logger.info("文件删除成功，URL：{}", fileUrl);
            return true;
        } catch (Exception e) {
            logger.error("文件删除失败，URL：{}，错误信息：{}", fileUrl, e.getMessage(), e);
            return false;
        }
    }

    /**
     * 获取文件访问地址
     *
     * @param fileUrl 文件地址 group1/M00/00/01/xxx.jpg
     * @return 文件访问地址 http://xxxx:port/group1/M00/00/01/xxx.jpg
     */
    private static String getResAccessUrl(String fileUrl) {
        return fdfsWebServer.getWebServerUrl() + fileUrl;
    }

    /**
     * 根据文件扩展名获取Content-Type
     */
    private static String getContentType(String fileExt) {
        if (fileExt == null) {
            return "application/octet-stream";
        }
        switch (fileExt.toLowerCase()) {
            case "jpg":
            case "jpeg":
                return "image/jpeg";
            case "png":
                return "image/png";
            case "pdf":
                return "application/pdf";
            case "doc":
                return "application/msword";
            case "docx":
                return "application/vnd.openxmlformats-officedocument.wordprocessingml.document";
            case "xls":
                return "application/vnd.ms-excel";
            case "xlsx":
                return "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet";
            case "zip":
                return "application/zip";
            case "txt":
                return "text/plain";
            default:
                return "application/octet-stream";
        }
    }
}

```



