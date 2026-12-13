# Word模板文本替换工具类

## 一、相关配置

- pom文件

```xml
<!--   操作office文件  -->
<dependency>
    <groupId>org.apache.poi</groupId>
    <artifactId>poi-ooxml</artifactId>
    <version>4.1.2</version>
</dependency>
```





## 二、工具类

```java
package com.bee.nj.project.utils;


import com.github.tobato.fastdfs.domain.fdfs.StorePath;
import com.github.tobato.fastdfs.service.FastFileStorageClient;
import lombok.RequiredArgsConstructor;
import org.apache.commons.io.IOUtils;
import org.apache.commons.lang3.StringUtils;
import org.apache.poi.openxml4j.exceptions.InvalidFormatException;
import org.apache.poi.util.Units;
import org.apache.poi.xwpf.usermodel.*;
import org.openxmlformats.schemas.wordprocessingml.x2006.main.*;
import org.springframework.stereotype.Component;

import javax.imageio.ImageIO;
import java.awt.image.BufferedImage;
import java.io.*;
import java.math.BigInteger;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

import static org.apache.poi.util.Units.*;

/**
 * @author lhd
 * @since 2025/5/25
 */


@Component
@RequiredArgsConstructor
public class WordTemplateUtils {


    private final FastFileStorageClient fastFileStorageClient;
    private final static String templatePath = "test.docx";

    ///**
    // * 替换Word模板中的文本变量
    // *
    // * @param templatePath    模板文件路径
    // * @param outputPath      输出文件路径
    // * @param textVariables   文本变量映射表
    // * @param imagesVariables 图片变量映射表
    // * @throws Exception 异常
    // */
    //public void replaceVariables(String templatePath, String outputPath, Map<String, String> textVariables, Map<String, String> imagesVariables) throws Exception {
    //    try (
    //            FileInputStream fis = new FileInputStream(templatePath);
    //            FileOutputStream fos = new FileOutputStream(outputPath)
    //    ) {
    //        replaceVariables(fis, fos, textVariables, imagesVariables);
    //    }
    //}


    /**
     * 替换Word模板中的文本变量
     *
     * @param inputStream   模板文件输入流
     * @param outputStream  输出文件输出流
     * @param textVariables 文本变量映射表
     * @throws Exception 异常
     */
    public void replaceVariables(InputStream inputStream, OutputStream outputStream, Map<String, String> textVariables, List<String> imagePaths, List<String> descriptions) throws Exception {
        XWPFDocument document = new XWPFDocument(inputStream);

        // 替换文本变量
        replaceInParagraphs(document, textVariables);
        replaceInTables(document, textVariables);
        replaceInHeadersAndFooters(document, textVariables);

        // 操作表格的信息
        addFullPageTableWithImagesAndDescriptions(document, imagePaths, descriptions);


        document.write(outputStream);
    }

    /**
     * 在段落中替换变量
     */
    private void replaceInParagraphs(XWPFDocument document, Map<String, String> variables) {
        for (XWPFParagraph paragraph : document.getParagraphs()) {
            replaceVariablesInParagraph(paragraph, variables);
        }
    }

    /**
     * 在表格中替换变量
     */
    private void replaceInTables(XWPFDocument document, Map<String, String> variables) {
        for (XWPFTable table : document.getTables()) {
            for (XWPFTableRow row : table.getRows()) {
                for (XWPFTableCell cell : row.getTableCells()) {
                    for (XWPFParagraph paragraph : cell.getParagraphs()) {
                        replaceVariablesInParagraph(paragraph, variables);
                    }
                }
            }
        }
    }

    /**
     * 在页眉页脚中替换变量
     */
    private void replaceInHeadersAndFooters(XWPFDocument document, Map<String, String> variables) {
        for (XWPFHeader header : document.getHeaderList()) {
            for (XWPFParagraph paragraph : header.getParagraphs()) {
                replaceVariablesInParagraph(paragraph, variables);
            }
        }
        for (XWPFFooter footer : document.getFooterList()) {
            for (XWPFParagraph paragraph : footer.getParagraphs()) {
                replaceVariablesInParagraph(paragraph, variables);
            }
        }
    }

    /**
     * 在段落中替换变量的具体实现
     */
    private void replaceVariablesInParagraph(XWPFParagraph paragraph, Map<String, String> variables) {
        String text = paragraph.getText();
        for (Map.Entry<String, String> entry : variables.entrySet()) {
            String key = "${" + entry.getKey() + "}";
            if (text.contains(key)) {
                text = text.replace(key, entry.getValue());
                // 清除原段落内容
                while (!paragraph.getRuns().isEmpty()) {
                    paragraph.removeRun(0);
                }
                // 添加新内容
                if (!text.isEmpty()) {
                    XWPFRun run = paragraph.createRun();
                    // 设置样式 小四 宋体
                    run.setFontSize(11);
                    run.setFontFamily("宋体");
                    run.setText(text);
                }
            }
        }
    }


    public InputStream readResourceFile(String fileName) {
        // 使用 ClassLoader 获取文件输入流
        InputStream inputStream = WordTemplateUtils.class.getClassLoader().getResourceAsStream(fileName);
        if (inputStream == null) {
            System.out.println("文件未找到: " + fileName);
            return null;
        }
        return inputStream;
    }

    /**
     * 在Word文档的指定字符串插入图片
     *
     * @param document           文档对象
     * @param placeholderPattern 占位符字符串
     * @param imagePath          图片文件fastdfs路径
     * @throws Exception 异常
     */
    public void insertImageAtPlaceholder(XWPFDocument document, String placeholderPattern, String imagePath) throws Exception {
        Pattern pattern = Pattern.compile(placeholderPattern);
        List<XWPFParagraph> paragraphs = new ArrayList<>(document.getParagraphs());

        for (XWPFParagraph paragraph : paragraphs) {
            List<XWPFRun> runs = paragraph.getRuns();
            if (runs != null) {
                for (XWPFRun run : runs) {
                    String text = run.getText(0);
                    if (text != null) {
                        Matcher matcher = pattern.matcher(text);
                        if (matcher.find()) {
                            // 移除占位符
                            run.setText("", 0);

                            // 在当前段落后创建新段落
                            XWPFParagraph imageParagraph = document.insertNewParagraph(paragraph.getCTP().newCursor());

                            // 插入图片
                            insertImage(imageParagraph, imagePath);
                            break;
                        }
                    }
                }
            }
        }
    }


    public void insertImage(XWPFParagraph imageParagraph, String imagePath) {
        // 设置段落属性

        // 图片居中

        imageParagraph.setAlignment(ParagraphAlignment.CENTER);

        //imageParagraph.setSpacingBefore(500);
        //imageParagraph.setSpacingAfter(500);


        // 创建新的运行
        XWPFRun newRun = imageParagraph.createRun();

        if (StringUtils.isNotEmpty(imagePath)) {
            StorePath storePath = StorePath.parseFromUrl(imagePath);

            // 使用 FastDFS 的下载回调接口
            fastFileStorageClient.downloadFile(storePath.getGroup(), storePath.getPath(), inputStream -> {
                byte[] imageBytes = IOUtils.toByteArray(inputStream);

                try (ByteArrayInputStream byteArrayInputStream = new ByteArrayInputStream(imageBytes)) {
                    // 获取图片实际尺寸
                    BufferedImage image = ImageIO.read(byteArrayInputStream);
                    int width = image.getWidth();
                    int height = image.getHeight();

                    // 计算合适的显示尺寸
                    int scaledWidth = 260;
                    //int scaledHeight = (int) ((double) height / width * scaledWidth);
                    int scaledHeight = 260;


                    // 判断图片的类型
                    int pictureType = Document.PICTURE_TYPE_PNG;
                    String fileExtension = StringUtils.substringAfterLast(imagePath, ".");
                    if ("jpg".equalsIgnoreCase(fileExtension) || "jpeg".equalsIgnoreCase(fileExtension)) {
                        pictureType = Document.PICTURE_TYPE_JPEG;
                    }else if ("png".equalsIgnoreCase(fileExtension)) {
                        pictureType = Document.PICTURE_TYPE_PNG;
                    }

                    // 插入图片
                    try (ByteArrayInputStream insertInputStream = new ByteArrayInputStream(imageBytes)) {
                        newRun.addPicture(
                                insertInputStream,
                                pictureType,
                                imagePath,
                                pixelToEMU(scaledWidth),
                                pixelToEMU(scaledHeight)
                        );
                    } catch (InvalidFormatException e) {
                        throw new RuntimeException(e);
                    }

                } catch (IOException e) {
                    throw new RuntimeException(e);
                }


                // 返回
                return null;
            });
        }
    }

    /**
     * 在新的一页添加占满整页的表格，第 1 和 3 行放图片，第 2 和 4 行放描述
     *
     * @param document     文档对象
     * @param imagePaths   图片路径数组，长度为 2
     * @param descriptions 描述信息数组，长度为 2
     * @throws Exception 异常
     */
    public void addFullPageTableWithImagesAndDescriptions(XWPFDocument document, List<String> imagePaths, List<String> descriptions) throws Exception {
        // 插入新的分页符
        //document.createParagraph().createRun().addBreak(BreakType.PAGE);

        // 创建表格
        XWPFTable table = document.createTable(0, 0);

        // 填充内容
        int minSize = Math.min(imagePaths.size(), descriptions.size());
        for (int i = 1; i < minSize; i = i + 2) {
            addDynamicRowImage(table, imagePaths.get(i - 1), imagePaths.get(i));
            addDynamicRowText(table, descriptions.get(i - 1), descriptions.get(i));
        }

        if (minSize % 2 == 1) {
            addDynamicRowImage(table, imagePaths.get(minSize - 1));
            addDynamicRowText(table, descriptions.get(minSize - 1));
        }



        // 设置表格宽度为 100%
        setTableFullWidth(table);
    }

    // 设置表格宽度为 100%（复用之前的逻辑）
    private static void setTableFullWidth(XWPFTable table) {
        table.removeRow(0);
        CTTbl ctTbl = table.getCTTbl();
        CTTblPr tblPr = ctTbl.getTblPr();
        CTTblWidth tblWidth = tblPr.isSetTblW() ? tblPr.getTblW() : tblPr.addNewTblW();
        tblWidth.setType(STTblWidth.PCT);
        tblWidth.setW(BigInteger.valueOf(100 * 50)); // 100% 宽度
    }


    // 动态添加行的方法
    private void addDynamicRowText(XWPFTable table, String... cellContents) {
        // 创建新行（复制最后一行的列数和格式）
        XWPFTableRow newRow = table.createRow();
        newRow.setHeight(centimetersToTwips(2));

        // 填充单元格内容
        for (int i = 0; i < cellContents.length; i++) {
            XWPFTableCell cell = newRow.getCell(i);
            if (cell == null) {
                cell = newRow.addNewTableCell(); // 防止列数不足时自动补全
            }
            cell.setText(cellContents[i]);
        }
    }

    private void addDynamicRowImage(XWPFTable table, String... cellImagePaths) {
        // 创建新行（复制最后一行的列数和格式）
        XWPFTableRow newRow = table.createRow();
        newRow.setHeight(centimetersToTwips(10));

        // 填充单元格内容
        for (int i = 0; i < cellImagePaths.length; i++) {
            XWPFTableCell cell = newRow.getCell(i);
            if (cell == null) {
                cell = newRow.addNewTableCell(); // 防止列数不足时自动补全
            }
            cell.setVerticalAlignment(XWPFTableCell.XWPFVertAlign.CENTER);
            XWPFParagraph paragraph = cell.addParagraph();
            insertImage(paragraph, cellImagePaths[i]);
        }
    }


    /**
     * 表格初始化
     *
     * @param table 表格对象
     */
    public void initTable(XWPFTable table) {
        // ----------------------------
        // 设置表格宽度撑满页面
        // ----------------------------
        // 1. 获取表格的底层 XML 对象
        CTTbl ctTbl = table.getCTTbl();
        CTTblPr tblPr = ctTbl.getTblPr();
        if (tblPr == null) {
            tblPr = ctTbl.addNewTblPr();
        }

        // 2. 设置表格宽度为 100% 页面宽度
        CTTblWidth tblWidth = tblPr.getTblW();
        if (tblWidth == null) {
            tblWidth = tblPr.addNewTblW();
        }
        tblWidth.setType(STTblWidth.PCT); // 使用百分比单位
        tblWidth.setW(BigInteger.valueOf(100 * 50)); // 100% 宽度（POI 中百分比以 1/20% 为单位）

        // 3. 设置表格布局为自动适应
        CTTblLayoutType layoutType = tblPr.addNewTblLayout();
        layoutType.setType(STTblLayoutType.AUTOFIT);

        // 4. 设置每列宽度为 50%（均分）
        for (XWPFTableRow row : table.getRows()) {
            for (XWPFTableCell cell : row.getTableCells()) {
                CTTc ctTc = cell.getCTTc();
                CTTcPr tcPr = ctTc.getTcPr();
                if (tcPr == null) {
                    tcPr = ctTc.addNewTcPr();
                }

                CTTblWidth cellWidth = tcPr.getTcW();
                if (cellWidth == null) {
                    cellWidth = tcPr.addNewTcW();
                }
                cellWidth.setType(STTblWidth.PCT);
                cellWidth.setW(BigInteger.valueOf(50 * 50)); // 每列占 50% 宽度
            }
        }
    }

    public static int centimetersToTwips(double centimeters) {
        return (int) (centimeters * 1440 / 2.54);
    }


}
```

