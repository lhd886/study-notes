# Java 文件操作

## 一、文件的读写

### 1. 写入文件数据

> **将数据写入文件**
>
> 注意：
>
> - public FileOutputStream(String name, boolean append)：`append`为true时不会清空文件原本的数据，直接后续接着写

```java
@Test
public void writeFile() throws IOException {
    // 1. 创建文件对象, 会清空文件
    FileOutputStream fos =
        new FileOutputStream("C:\\Code\\Java_Code\\Test\\mvn_test\\src\\main\\resources\\data");
    // 2. 初始化数据
    String data = "data";

    // 3. 写入数据
    byte[] bytes = data.getBytes();
    fos.write(bytes);
    
    // 4. 释放资源
    fos.close();
}
```





> **文本的换行**

```java
@Test
public void writeFile() throws IOException {
    // 1. 创建文件对象
    FileOutputStream fos =
        new FileOutputStream("C:\\Code\\Java_Code\\Test\\mvn_test\\src\\main\\resources\\data");

    // 2. 写入第一行数据
    String data1 = "data1";
    byte[] bytes1 = data1.getBytes();
    fos.write(bytes1);

    // 3. 换行 windows: \r\n  linux: \n mac: \r
    String data2 = "\r\ndata2";
    byte[] bytes2 = data2.getBytes();
    fos.write(bytes2);

    // 4. 资源关闭
    fos.close();
}
```





### 2. 读取文件数据

> **循环读取数据**

```java
@Test
public void readFile() throws IOException {
    // 1. 创建文件对象
    FileInputStream fis = new FileInputStream("C:\\Code\\Java_Code\\Test\\mvn_test\\src\\main\\resources\\data");

    // 2. 读取数据
    int d;
    while((d = fis.read())!=-1){
        System.out.println((char)d);
    }

    // 3. 关闭文件
    fis.close();
}
```





## 二、文件的复制

### 1. 文件复制

> 一次读写了一个字节，

```java
public void copyFile(String srcFilePath,String dimFilePath){

    try (FileInputStream fis = new FileInputStream(srcFilePath);FileOutputStream fos = new FileOutputStream(dimFilePath)){
        int b;
        while((b=fis.read())!=-1){
            fos.write(b);
        }
    } catch (IOException e) {
        throw new RuntimeException(e);
    }

}
```



### 2. 大文件复制(常用)

```java
public void copyBigFile(String srcFilePath,String dimFilePath){

    try (FileInputStream fis = new FileInputStream(srcFilePath);FileOutputStream fos = new FileOutputStream(dimFilePath)){
        int len;
        byte[] bytes  = new byte[1024];
        while((len = fis.read(bytes))!=-1){
            fos.write(bytes,0,len);
        }
    } catch (IOException e) {
        throw new RuntimeException(e);
    }
}
```



### 3. 中文字符复制

```java
public void copyCharFile(String srcFilePath,String dimFilePath){
    try (
        FileReader fr = new FileReader(srcFilePath);
        FileWriter fw = new FileWriter(dimFilePath))
    {
        int len;
        char[] chars = new char[1024];
        while((len=fr.read(chars))!=-1){
            fw.write(chars,0,len);
        }
    }catch (IOException e){
        e.printStackTrace();
    }
}
```





### 4. 拷贝文件夹

```java
/**
     * 拷贝文件夹
     * @param src 被拷贝文件夹
     * @param dest 目的地文件夹
     */
public void copyDir(File src,File dest) throws IOException {
    // 创建文件夹
    dest.mkdirs();

    // 进入数据源
    File[] files = src.listFiles();

    for (File file : files) {

        if(file.isFile()){
            // 判断如果文件类型为文件

            // 获得数据
            FileInputStream fis = new FileInputStream(file);
            FileOutputStream fos = new FileOutputStream(new File(dest,file.getName())); // 复制的时目录下的子文件

            // 数据拷贝
            int len;
            byte[] bytes = new byte[1024];
            while ((len=fis.read(bytes))!=-1){
                fos.write(bytes,0,len);
            }

            // 关闭资源
            fos.close();
            fis.close();
           
        }else if(file.isDirectory()){
            // 判断如果文件类型为文件目录 ===> 循环创建文件
            copyDir(file,new File(dest,file.getName()));

        }
    }
}
```





## 三、文件的处理

### 1. 文件转码

> JDK8 转换流处理

```java
// 文件的编码转换
public void copyFile(String srcPath,String destPath){
    // 造文件
    File srcFile = new File(srcPath);
    File destFile = new File(destPath);

    // 造流
    FileInputStream fis = new FileInputStream(srcFile);
    FileOutputStream fos = new FileOutputStream(destFile);

    // 处理流
    InputStreamReader isr = new InputStreamReader(fis,"utf-8"); //用utf-8编码格式输入
    OutputStreamWriter osw = new OutputStreamWriter(fos,"gbk"); //用gbk格式输出

    // 读取数据
    char[] cbuf = new char[1024];
    int len;
    while((len = isr.read(cbuf)) != -1){
        osw.write(cbuf,0,len);
    }

    // 关闭资源
    osw.close();
    isr.close();
   
}
```





> JDk 11 

```java
public void copyFile(File srcFile,File destFile) throws IOException {
    FileReader fileReader = new FileReader(srcFile, Charset.forName("UTF-8"));
    FileWriter fileWriter = new FileWriter(destFile,Charset.forName("GBK"));

    int len;
    char[] chars = new char[1024*4];
    while((len = fileReader.read(chars))!=-1){
        fileWriter.write(chars,0,len);
    }

    fileWriter.close();
    fileReader.close();
}
```





### 2. 文件的压缩

```java
package com.nobody.zip;

import java.io.*;
import java.util.zip.ZipEntry;
import java.util.zip.ZipInputStream;
import java.util.zip.ZipOutputStream;

public class ZipUtils {

    /**
     * 压缩文件或文件夹（包括所有子目录文件）
     *
     * @param sourceFile 源文件
     * @param format 格式（zip或rar）
     * @throws IOException 异常信息
     */
    public static void zipFileTree(File sourceFile, String format) throws IOException {
        ZipOutputStream zipOutputStream = null;
        try {
            String zipFileName;
            if (sourceFile.isDirectory()) { // 目录
                zipFileName = sourceFile.getParent() + File.separator + sourceFile.getName() + "."
                    + format;
            } else { // 单个文件
                zipFileName = sourceFile.getParent()
                    + sourceFile.getName().substring(0, sourceFile.getName().lastIndexOf("."))
                    + "." + format;
            }
            // 压缩输出流
            zipOutputStream = new ZipOutputStream(new FileOutputStream(zipFileName));
            zip(sourceFile, zipOutputStream, "");
        } finally {
            if (null != zipOutputStream) {
                // 关闭流
                try {
                    zipOutputStream.close();
                } catch (IOException ex) {
                    ex.printStackTrace();
                }
            }
        }
    }

    /**
     * 递归压缩文件
     * 
     * @param file 当前文件
     * @param zipOutputStream 压缩输出流
     * @param relativePath 相对路径
     * @throws IOException IO异常
     */
    private static void zip(File file, ZipOutputStream zipOutputStream, String relativePath)
        throws IOException {

        FileInputStream fileInputStream = null;
        try {
            if (file.isDirectory()) { // 当前为文件夹
                // 当前文件夹下的所有文件
                File[] list = file.listFiles();
                if (null != list) {
                    // 计算当前的相对路径
                    relativePath += (relativePath.length() == 0 ? "" : "/") + file.getName();
                    // 递归压缩每个文件
                    for (File f : list) {
                        zip(f, zipOutputStream, relativePath);
                    }
                }
            } else { // 压缩文件
                // 计算文件的相对路径
                relativePath += (relativePath.length() == 0 ? "" : "/") + file.getName();
                // 写入单个文件
                zipOutputStream.putNextEntry(new ZipEntry(relativePath));
                fileInputStream = new FileInputStream(file);
                int readLen;
                byte[] buffer = new byte[1024];
                while ((readLen = fileInputStream.read(buffer)) != -1) {
                    zipOutputStream.write(buffer, 0, readLen);
                }
                zipOutputStream.closeEntry();
            }
        } finally {
            // 关闭流
            if (fileInputStream != null) {
                try {
                    fileInputStream.close();
                } catch (IOException ex) {
                    ex.printStackTrace();
                }
            }
        }
    }

    public static void main(String[] args) throws Exception {
        String path = "D:/test";
        String format = "zip";
        zipFileTree(new File(path), format);
    }
}
```