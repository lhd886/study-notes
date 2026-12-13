# EasyCode 代码生成

## 一、基础使用

### 1. 基础使用

```velocity
说明文档：
    属性
    $author 设置中的作者 java.lang.String
    $modulePath 选中的module路径 java.lang.String
    $projectPath 项目绝对路径 java.lang.String

    对象
    $tableInfo 表对象
        obj 表原始对象 com.intellij.database.model.DasTable
        preName 表前缀 java.lang.String
        name 表名（转换后的首字母大写）java.lang.String
        comment 表注释 java.lang.String
        fullColumn 所有列 java.util.List<ColumnInfo>
        pkColumn 主键列 java.util.List<ColumnInfo>
        otherColumn 其他列 java.util.List<ColumnInfo>,除主键以外的列
        savePackageName 保存的包名 java.lang.String
        savePath 保存路径 java.lang.String
        saveModelName 保存的model名称 java.lang.String
    columnInfo 列对象
        obj 列原始对象 com.intellij.database.model.DasColumn
        name 列名（首字母小写） java.lang.String
        comment 列注释 java.lang.String
        type 列类型（类型全名） java.lang.String
        shortType 列类型（短类型） java.lang.String
        custom 是否附加列 java.lang.Boolean
        ext 附加字段（Map类型） java.lang.Map<java.lang.String, java.lang.Object>
    $tableInfoList java.util.List<TableInfo>所有选中的表
    $importList 所有需要导入的包集合 java.util.Set<java.lang.String>

    回调
    &callback 回调对象
        setFileName(String) 设置文件储存名字
        setSavePath(String) 设置文件储存路径，默认使用选中路径
        setReformat(Boolean) 设置是否重新格式化生成后的代码，默认为界面选定值
        setWriteFile(Boolean) 设置是否生成文件，默认为true
    工具
    $tool
        firstUpperCase(String name) 首字母大写方法
        firstLowerCase(String name) 首字母小写方法
        getClsNameByFullName(String fullName) 通过包全名获取类名
        getJavaName(String name) 将下划线分割字符串转驼峰命名(属性名)
        getClassName(String name) 将下划线分割字符串转驼峰命名(类名)
        hump2Underline(String str) 将驼峰字符串转下划线字符串
        append(Object... objs) 多个数据进行拼接
        newHashSet(Object... objs) 创建一个HashSet对象
        newArrayList(Object... objs) 创建一个ArrayList对象
        newLinkedHashMap() 创建一个LinkedHashMap()对象
        newHashMap() 创建一个HashMap()对象
        getField(Object obj, String fieldName) 获取对象的属性值,可以访问任意修饰符修饰的属性.配合debug方法使用.
        call(Object... objs) 空白执行方法,用于调用某些方法时消除返回值
        debug(Object obj) 调式方法,用于查询对象结构.可查看对象所有属性与public方法
        serial() 随机获取序列化的UID
        service(String serviceName, Object... param)远程服务调用
        parseJson(String) 将字符串转Map对象
        toJson(Object, Boolean) 将对象转json对象，Boolean：是否格式化json，不填时为不格式化。
        toUnicode(String, Boolean) 将String转换为unicode形式，Boolean：是否转换所有符号，不填时只转换中文及中文符号。
    $time
        currTime(String format) 获取当前时间，指定时间格式（默认：yyyy-MM-dd HH:mm:ss）
    $generateService
        run(String, Map<String,Object>) 代码生成服务，参数1：模板名称，参数2：附加参数。
    $dasUtil Database提供的工具类，具体可方法请查看源码，适用于高端玩家
        $dasUtil.
    $dbUtil  Database提供的工具类，具体可方法请查看源码，适用于高端玩家
```



### 2. IDEA 配置

![image-20251016100747653](https://minio.opentoolbox.cn/md-images/md/EasyCode%20%E4%BB%A3%E7%A0%81%E7%94%9F%E6%88%90%2F2025_10_16_fcf75e.png)

![image-20251016100801895](https://minio.opentoolbox.cn/md-images/md/EasyCode%20%E4%BB%A3%E7%A0%81%E7%94%9F%E6%88%90%2F2025_10_16_824aa0.png)

## 二、全局配置

### 1. 基础配置

#### base.vm

```velocity
##（Velocity宏定义）

##定义设置包名后缀的宏定义，调用方式：#setPackageSuffix("Test")
#macro(setPackageSuffix $suffix)
#if($suffix!="")package #end#if($tableInfo.savePackageName!="")$!{tableInfo.savePackageName}.#{end}$!suffix;
#end

##定义直接保存路径与文件名简化的宏定义，调用方式：#save("/entity",".java")
#macro(save $path $fileNameSuffix)
$!callback.setSavePath($tool.append($tableInfo.savePath, $path))
$!callback.setFileName($tool.append($className, $fileNameSuffix))
#end

##定义类名的后缀
#macro(setClassNameSuffix $suffix)
#set($className = $!tool.append($className, $suffix))
#end

##定义类名的前缀
#macro(setClassNamePrefix $prefix)
#set($className = $!tool.append($prefix,$className))
#end

## 表名
#set($table = $!tool.hump2Underline($tableInfo.name))
#set($className = $tableInfo.name)

## entity 变量名称
#set($entityName = $!tool.firstLowerCase($!tableInfo.name))

## mapper 大小写变量名称
#set($MapperName = $!tool.append($!{tableInfo.name}, "Mapper"))
#set($mapperName = $!tool.append($!tool.firstLowerCase($!tableInfo.name), "Mapper"))

## service名称
#set($serviceName = $!tool.append($!tool.firstLowerCase($!tableInfo.name), "Service"))

## 定义业务名
#set($businessName = $!tableInfo.comment.replace("表",""))

##定义表注释的宏定义，调用方式：#tableComment("注释信息")
#macro(tableComment $desc)
#if($desc)
/**
* $!{tableInfo.comment}($!{tableInfo.name})-$desc
*
* @author $!author
* @since $!time.currTime()
*/
#else
/**
* @author $!author
* @since $!time.currTime()
*/
#end
#end

## 是否生成Excel相关接口
#set($generateExcel = false)

## swagger版本
#set($swaggerVersion = 2)
${swagger.vm}

## 引入特定的模板
${common.vm}
```



#### swagger.vm

> 定义swagger的相关注解

```velocity
## 接口类的注解
#macro(swaggerApi $desc)
#if($swaggerVersion == 2)
@Api(tags = "$!{desc}接口")
#end
#if($swaggerVersion == 3)
@Tag(name = "$!{desc}接口")
#end
#end

## 接口方法注解
#macro(swaggerOperation $desc)
#if($swaggerVersion == 2)
@ApiOperation(value = "$desc")
#end
#if($swaggerVersion == 3)
@Operation(summary = "$desc")
#end
#end

## 实体类的注解
#macro(swaggerModel $desc)
#if($swaggerVersion == 2)
@ApiModel(value = "$desc")
#end
#if($swaggerVersion == 3)
@Schema(name = "$desc")
#end
#end

## 实体类字段注解(单参数)
#macro(swaggerProperty $desc)
#if($swaggerVersion == 2)
@ApiModelProperty(value = "$desc")
#end
#if($swaggerVersion == 3)
@Schema(description = "$desc")
#end
#end

## 实体类字段注解
#macro(swaggerPropertyExample $desc)
#if($swaggerVersion == 2)
@ApiModelProperty(value = "$desc", example = "")
#end
#if($swaggerVersion == 3)
@Schema(description = "$desc", example = "")
#end
#end
```



#### common.vm

> 通用基础版本

```velocity
##  版本宏定义

##定义Controller方法上的注解
#macro(controllerFunAnnotation $desc)
#end

##定义异常抛出
#macro(exception $code $desc)
throw new BusinessException($code, "$desc");
#end

###### 定义全局变量 ######
## 定义返回类的名称
#set($resultObjName = "Result")
## 定义返回类的正确函数名
#set($resultFun = "Result.ok")

## 基础mapper名称
#set($baseMapper = "BaseMapper")

## entity的基础继承类
#set($baseEntity = "BaseEntity")
## entity后缀
#set($entitySuffix = "")
## entity包
#set($entityPackage = "entity")

## page的基础继承类
#set($basePage = "BasePage")
## page查询父类
#set($pageObjName = "IPage")

## vo后缀
#set($voSuffix = "VO")
## vo变量
#set($voVariable = "vo")
## vo包
#set($voPackage = "vo")

## dto后缀
#set($dtoSuffix = "DTO")
## dto变量
#set($dtoVariable = "dto")
## dto包
#set($dtoPackage = "dto")


## 实现动态排除列
#set($temp = $tool.newHashSet("updateTime", "createTime","createBy","updateBy","delFlag"))
#foreach($item in $temp)
    #set($newList = $tool.newArrayList())
    #foreach($column in $tableInfo.fullColumn)
        #if($column.name!=$item)
            ##带有反回值的方法调用时使用$tool.call来消除返回值
            $tool.call($newList.add($column))
        #end
    #end
    ##重新保存
    $tableInfo.setFullColumn($newList)
#end
```



### 2. 不同框架配置

#### bj (星云)

```velocity
##  版本宏定义

##定义Controller方法上的注解
#macro(controllerFunAnnotation $desc)
#end

##定义异常抛出
#macro(exception $code $desc)
throw new GlobalErrorInfoRuntimeException(new DefaultErrorInfo($code,"$desc"));
#end

###### 定义全局变量 ######
## 定义返回类的名称
#set($resultObjName = "ResultMap")
## 定义返回类的正确函数名
#set($resultFun = "ResultMap.success")

## 基础mapper名称
#set($baseMapper = "BaseMapper")

## entity的基础继承类
#set($baseEntity = "BaseEntity")
## entity后缀
#set($entitySuffix = "")
## entity包
#set($entityPackage = "entity")

## page的基础继承类
#set($basePage = "PageResult")
## page查询父类
#set($pageObjName = "IPage")

## vo后缀
#set($voSuffix = "VO")
## vo变量
#set($voVariable = "vo")
## vo包
#set($voPackage = "vo")

## dto后缀
#set($dtoSuffix = "DTO")
## dto变量
#set($dtoVariable = "dto")
## dto包
#set($dtoPackage = "dto")


## 实现动态排除列
#set($temp = $tool.newHashSet("updateTime", "createTime","createBy","updateBy","delFlag"))
#foreach($item in $temp)
    #set($newList = $tool.newArrayList())
    #foreach($column in $tableInfo.fullColumn)
        #if($column.name!=$item)
            ##带有反回值的方法调用时使用$tool.call来消除返回值
            $tool.call($newList.add($column))
        #end
    #end
    ##重新保存
    $tableInfo.setFullColumn($newList)
#end
```





#### jeecg

```velocity
##  版本宏定义

##定义Controller方法上的注解
#macro(controllerFunAnnotation $desc)
@AutoLog(value = "$desc")
#end

##定义异常抛出
#macro(exception $code $desc)
throw new JeecgBootException($code, "$desc");
#end

###### 定义全局变量 ######
## 定义返回类的名称
#set($resultObjName = "Result")
## 定义返回类的正确函数名
#set($resultFun = "Result.ok")

## 基础mapper名称
#set($baseMapper = "BaseMapper")

## entity的基础继承类
#set($baseEntity = "BaseEntity")
## entity后缀
#set($entitySuffix = "")
## entity包
#set($entityPackage = "entity")

## page的基础继承类
#set($basePage = "PageResult")
## page查询父类
#set($pageObjName = "IPage")

## vo后缀
#set($voSuffix = "VO")
## vo变量
#set($voVariable = "vo")
## vo包
#set($voPackage = "vo")

## dto后缀
#set($dtoSuffix = "DTO")
## dto变量
#set($dtoVariable = "dto")
## dto包
#set($dtoPackage = "dto")


## 实现动态排除列
#set($temp = $tool.newHashSet("updateTime", "createTime","createBy","updateBy","delFlag"))
#foreach($item in $temp)
    #set($newList = $tool.newArrayList())
    #foreach($column in $tableInfo.fullColumn)
        #if($column.name!=$item)
            ##带有反回值的方法调用时使用$tool.call来消除返回值
            $tool.call($newList.add($column))
        #end
    #end
    ##重新保存
    $tableInfo.setFullColumn($newList)
#end
```



## 三、模板类

### 1. 基础模板

#### init.entity.java.vm

```velocity
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("$!{entitySuffix}")
##保存文件（宏定义）
#save("/$!{entityPackage}", ".java")
##包路径（宏定义）
#setPackageSuffix("$!{entityPackage}")
##自动导入包（全局变量）
$!{autoImport.vm}
##表注释（宏定义）
#tableComment("表实体类")

@Data
@EqualsAndHashCode(callSuper = true)
@TableName("$!tool.hump2Underline($tableInfo.name)")
#swaggerModel("$!{businessName}实体类")
public class $!{className} extends ${baseEntity} implements Serializable {
    
	private static final long serialVersionUID = 1L;
    
#foreach($column in $tableInfo.fullColumn)
    #if(${column.comment})
    #swaggerProperty(${column.comment})
    #end
    #if($column.name.equals('id'))
    @TableId(value = "$!{column.obj.name}" , type = IdType.ASSIGN_ID)
    #end
    #if($column.shortType.equals('LocalDateTime'))
    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")
    #end
    #if($column.shortType.equals('LocalDate'))
    @JsonFormat(pattern = "yyyy-MM-dd")
    #end
    private $!{tool.getClsNameByFullName($column.type)} $!{column.name};

#end
}
```

#### init.mapper.java.vm

```velocity
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("Mapper")
##保存文件（宏定义）
#save("/mapper", ".java")
##包路径（宏定义）
#setPackageSuffix("mapper")

import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Param;

##表注释（宏定义）
#tableComment("表数据库访问层")

@Mapper
public interface $!{className} extends ${baseMapper}<$!{tableInfo.name}${entitySuffix}> {
    
}
```

#### init.mapper.xml.vm

```velocity
##引入mybatis支持
$!{mybatisSupport.vm}

##设置保存名称与保存位置
$!callback.setFileName($tool.append($!{tableInfo.name}, "Mapper.xml"))
$!callback.setSavePath($tool.append($modulePath, "/src/main/resources/mapper"))

##拿到主键
#if(!$tableInfo.pkColumn.isEmpty())
    #set($pk = $tableInfo.pkColumn.get(0))
#end

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="$!{tableInfo.savePackageName}.mapper.$!{tableInfo.name}Mapper">
    
</mapper>
```

#### init.service.java.vm

```velocity
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("Service")
##设置类名前缀（宏定义）
#setClassNamePrefix("I")
##保存文件（宏定义）
#save("/service", ".java")
##包路径（宏定义）
#setPackageSuffix("service")

import com.baomidou.mybatisplus.extension.service.IService;

##表注释（宏定义）
#tableComment("表服务接口")

public interface $!{className} extends IService<$!{tableInfo.name}$!{entitySuffix}> {
    
}
```

#### init.serviceImpl.java.vm

```velocity
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("ServiceImpl")
##保存文件（宏定义）
#save("/service/impl", ".java")
##包路径（宏定义）
#setPackageSuffix("service.impl")

import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

##表注释（宏定义）
#tableComment("表服务实现类")

@Slf4j
@Service
@RequiredArgsConstructor
public class $!{className} extends ServiceImpl<$!{tableInfo.name}Mapper, $!{tableInfo.name}$!{entitySuffix}> implements I$!{tableInfo.name}Service {
    
}
```

#### init.controller.java.vm

```velocity
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("Controller")
##保存文件（宏定义）
#save("/controller", ".java")
##包路径（宏定义）
#setPackageSuffix("controller")

import org.springframework.web.bind.annotation.*;
import javax.annotation.Resource;

##表注释（宏定义）
#tableComment("表控制层")

#swaggerApi("$!{businessName}")
@RestController
@RequestMapping("/$!tool.firstLowerCase($!tableInfo.name)")
public class $!{className} {

    @Resource
    private I$!{tableInfo.name}Service $!{serviceName};
    
}
```







### 2. DTO 模板

#### dto.addDTO.java.vm

```velocity
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("Add$!{dtoSuffix}")
##保存文件（宏定义）
#save("/${dtoPackage}", ".java")
##包路径（宏定义）
#setPackageSuffix("$!{dtoPackage}")
##自动导入包（全局变量）
$!{autoImport.vm}
##表注释（宏定义）
#tableComment()

@Data
@AllArgsConstructor
@NoArgsConstructor
#swaggerModel("新增$!{businessName}-请求实体类")
public class $!{className} implements Serializable{
    
    private static final long serialVersionUID = 1L;
    
#foreach($column in $tableInfo.fullColumn)
    #if(${column.comment})
    #swaggerPropertyExample("$!{column.comment}")
    #end
    #if($column.shortType.equals('LocalDateTime'))
    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")
    #end
    #if($column.shortType.equals('LocalDate'))
    @JsonFormat(pattern = "yyyy-MM-dd")
    #end
    #if($column.shortType.equals('String'))
    @NotBlank(message = "$!{column.comment}不能为空")
    #end
    #if(!$column.shortType.equals('String'))
    @NotNull(message = "$!{column.comment}不能为空")
    #end
    private $!{tool.getClsNameByFullName($column.type)} $!{column.name};

#end
}
```



#### dto.updateDTO.java.vm

```velocity
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("Update$!{dtoSuffix}")
##保存文件（宏定义）
#save("/${dtoPackage}", ".java")
##包路径（宏定义）
#setPackageSuffix("$!{dtoPackage}")
##自动导入包（全局变量）
$!{autoImport.vm}
##表注释（宏定义）
#tableComment()

@Data
@AllArgsConstructor
@NoArgsConstructor
#swaggerModel("修改$!{businessName}-请求实体类")
public class $!{className} implements Serializable{
    
    private static final long serialVersionUID = 1L;
    
#foreach($column in $tableInfo.fullColumn)
    #if(${column.comment})
    #swaggerPropertyExample("$!{column.comment}")
    #end
    #if($column.shortType.equals('LocalDateTime'))
    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")
    #end
    #if($column.shortType.equals('LocalDate'))
    @JsonFormat(pattern = "yyyy-MM-dd")
    #end
    #if($column.shortType.equals('String'))
    @NotBlank(message = "$!{column.comment}不能为空")
    #end
    #if(!$column.shortType.equals('String'))
    @NotNull(message = "$!{column.comment}不能为空")
    #end
    private $!{tool.getClsNameByFullName($column.type)} $!{column.name};

#end
}
```



#### dto.pageDTO.java.vm

```velocity
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("Page$!{dtoSuffix}")
##保存文件（宏定义）
#save("/${dtoPackage}", ".java")
##包路径（宏定义）
#setPackageSuffix("$!{dtoPackage}")
##自动导入包（全局变量）
$!{autoImport.vm}
##表注释（宏定义）
#tableComment()

@Data
@AllArgsConstructor
@NoArgsConstructor
@EqualsAndHashCode(callSuper = false)
#swaggerModel("分页查询$!{businessName}-请求实体类")
public class $!{className} extends $!{basePage} implements Serializable {

	private static final long serialVersionUID = 1L;
    
#foreach($column in $tableInfo.fullColumn)
    #if(${column.comment})
    #swaggerPropertyExample("$!{column.comment}")
    #end
    #if($column.shortType.equals('LocalDateTime'))
    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")
    #end
    #if($column.shortType.equals('LocalDate'))
    @JsonFormat(pattern = "yyyy-MM-dd")
    #end
    private $!{tool.getClsNameByFullName($column.type)} $!{column.name};

#end
}
```



#### dto.deleteDTO.java.vm

```velocity
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("Delete$!{dtoSuffix}")
##保存文件（宏定义）
#save("/${dtoPackage}", ".java")
##包路径（宏定义）
#setPackageSuffix("$!{dtoPackage}")
##自动导入包（全局变量）
$!{autoImport.vm}
##表注释（宏定义）
#tableComment()

@Data
@AllArgsConstructor
@NoArgsConstructor
#swaggerModel("删除$!{businessName}-请求实体类")
public class $!{className} implements Serializable {
    
	private static final long serialVersionUID = 1L;
	
    #swaggerProperty("主键ID")
    @NotBlank(message = "主键ID不能为空")
    private String id;
    
}
```



### 3. VO 模板

#### vo.pageVO.java.vm

```velocity
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("Page$!{voSuffix}")
##保存文件（宏定义）
#save("/$!{voPackage}", ".java")
##包路径（宏定义）
#setPackageSuffix("$!{voPackage}")
##自动导入包（全局变量）
$!{autoImport.vm}
##表注释（宏定义）
#tableComment()

@Data
@AllArgsConstructor
@NoArgsConstructor
@EqualsAndHashCode
#swaggerModel("分页查询$!{businessName}-响应实体类")
public class $!{className} implements Serializable {

	private static final long serialVersionUID = 1L;
    
#foreach($column in $tableInfo.fullColumn)
    #if(${column.comment})
    #swaggerProperty("$!{column.comment}")
    #end
    #if($column.shortType.equals('LocalDateTime'))
    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")
    #end
    #if($column.shortType.equals('LocalDate'))
    @JsonFormat(pattern = "yyyy-MM-dd")
    #end
    private $!{tool.getClsNameByFullName($column.type)} $!{column.name};

#end
}
```



#### vo.detailVO.java.vm

```velocity
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("Detail$!{voSuffix}")
##保存文件（宏定义）
#save("/$!{voPackage}", ".java")
##包路径（宏定义）
#setPackageSuffix("$!{voPackage}")
##自动导入包（全局变量）
$!{autoImport.vm}
##表注释（宏定义）
#tableComment()

@Data
@AllArgsConstructor
@NoArgsConstructor
@EqualsAndHashCode
#swaggerModel("查询详情$!{businessName}-响应实体类")
public class $!{className} implements Serializable{

	private static final long serialVersionUID = 1L;
    
#foreach($column in $tableInfo.fullColumn)
    #if(${column.comment})
    #swaggerProperty("$!{column.comment}")
    #end
    #if($column.shortType.equals('LocalDateTime'))
    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss", timezone = "Asia/Shanghai")
    #end
    #if($column.shortType.equals('LocalDate'))
    @JsonFormat(pattern = "yyyy-MM-dd", timezone = "Asia/Shanghai")
    #end
    private $!{tool.getClsNameByFullName($column.type)} $!{column.name};

#end
}
```



#### vo.excelVO.java.vm

```velocity
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("Excel$!{voSuffix}")
##保存文件（宏定义）
#save("/$!{voPackage}", ".java")
##包路径（宏定义）
#setPackageSuffix("$!{voPackage}")
##自动导入包（全局变量）
$!{autoImport.vm}
##表注释（宏定义）
#tableComment()

@Data
@AllArgsConstructor
@NoArgsConstructor
@EqualsAndHashCode
#swaggerModel("excel导出$!{businessName}-定义实体类")
public class $!{className} implements Serializable {
    
    private static final long serialVersionUID = 1L;
    
    @ExcelProperty("序号")
    private Integer serialNumber;
    
#foreach($column in $tableInfo.fullColumn)
    #if(${column.comment})
    @ExcelProperty("${column.comment}")
    #end
    private $!{tool.getClsNameByFullName($column.type)} $!{column.name};

#end
}
```



#### vo.excelResultVO.java.vm

```velocity
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("ExcelResult$!{voSuffix}")
##保存文件（宏定义）
#save("/$!{voPackage}", ".java")
##包路径（宏定义）
#setPackageSuffix("$!{voPackage}")
##自动导入包（全局变量）
$!{autoImport.vm}
##表注释（宏定义）
#tableComment()

@Data
@AllArgsConstructor
@NoArgsConstructor
@EqualsAndHashCode(callSuper = true)
#swaggerModel("excel导出$!{businessName}-结果实体类")
public class $!{className} extends $!{tableInfo.name}Excel$!{voSuffix} implements Serializable {
    
    private static final long serialVersionUID = 1L;
    
    @ExcelProperty("导出结果")
    private String excelResult;

    @ExcelProperty("原因")
    private String excelReason;

    public void setResult(boolean result, String reason) {
        this.excelResult = result ? "成功" : "失败";
        this.excelReason = reason;
    }
}
```



### 4. 升级模板

#### upgrade.service.java.vm

```velocity
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("Service")
##设置类名前缀（宏定义）
#setClassNamePrefix("I")
##保存文件（宏定义）
#save("/service", ".java")
##包路径（宏定义）
#setPackageSuffix("service")

import com.baomidou.mybatisplus.extension.service.IService;

##表注释（宏定义）
#tableComment("表服务接口")

public interface $!{className} extends IService<$!{tableInfo.name}${entitySuffix}> {
    
    /**
     * $!{businessName}-新增
     *
     * @param ${dtoVariable}
     */
	void add$!{tableInfo.name}($!{tableInfo.name}Add${dtoSuffix} ${dtoVariable});
    
    /**
     * $!{businessName}-修改
     *
     * @param ${dtoVariable}
     */
    void update$!{tableInfo.name}($!{tableInfo.name}Update${dtoSuffix} ${dtoVariable});
    
    /**
     * $!{businessName}-删除
     *
     * @param ${dtoVariable}
     */
    void delete$!{tableInfo.name}($!{tableInfo.name}Delete${dtoSuffix} ${dtoVariable});
    
    /**
     * $!{businessName}-分页查询
     *
     * @param ${dtoVariable}
     */
    ${pageObjName}<$!{tableInfo.name}Page${voSuffix}> query$!{tableInfo.name}Page($!{tableInfo.name}Page${dtoSuffix} ${dtoVariable});
    
    /**
     * $!{businessName}-根据ID查询详情
     *
     * @param id
     */
    $!{tableInfo.name}Detail${voSuffix} query$!{tableInfo.name}Detail(String id);
    
    #if($generateExcel)
    /**
     * $!{businessName}-导出excel
     *
     * @param ${dtoVariable}
     * @param response
     */  
    void exportExcel($!{tableInfo.name}Page$!{dtoSuffix} ${dtoVariable}, HttpServletResponse response) throws IOException;
    
    /**
     * $!{businessName}-excel模板
     *
     * @param response
     */  
    void downloadTemplate(HttpServletResponse response) throws IOException;
    
    /**
     * $!{businessName}-导入excel
     *
     * @param file
     * @param response
     */  
    void importExcel(MultipartFile file, HttpServletResponse response) throws IOException;
    #end
    
}
```

#### upgrade.serviceImpl.java.vm

```java
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("ServiceImpl")
##保存文件（宏定义）
#save("/service/impl", ".java")
##包路径（宏定义）
#setPackageSuffix("service.impl")

import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
import com.baomidou.mybatisplus.core.metadata.IPage;
import com.baomidou.mybatisplus.extension.plugins.pagination.Page;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import cn.hutool.core.bean.BeanUtil;
import org.springframework.stereotype.Service;
import java.util.ArrayList;
import java.util.List;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.concurrent.atomic.AtomicInteger;
import javax.servlet.http.HttpServletResponse;
import org.springframework.web.multipart.MultipartFile;
import java.io.IOException;

##表注释（宏定义）
#tableComment("表服务实现类")

@Slf4j
@Service
@RequiredArgsConstructor
public class $!{className} extends ServiceImpl<$!{tableInfo.name}Mapper, $!{tableInfo.name}${entitySuffix}> implements I$!{tableInfo.name}Service {
    

    @Override
	public void add$!{tableInfo.name}($!{tableInfo.name}Add${dtoSuffix} ${dtoVariable}){
        $!{tableInfo.name}${entitySuffix} $!{tool.firstLowerCase($!{tableInfo.name})} = new $!{tableInfo.name}${entitySuffix}();
        
        BeanUtil.copyProperties(${dtoVariable}, $!{tool.firstLowerCase($!{tableInfo.name})});
        this.baseMapper.insert($!{tool.firstLowerCase($!{tableInfo.name})});
    }
    
    @Override
    public void update$!{tableInfo.name}($!{tableInfo.name}Update${dtoSuffix} ${dtoVariable}){
        $!{tableInfo.name}${entitySuffix} $!{tool.firstLowerCase($!{tableInfo.name})} = this.baseMapper.selectById(${dtoVariable}.getId());
        if($!{tool.firstLowerCase($!{tableInfo.name})}==null){
            #exception(404,"$!{businessName}信息不存在！")
        }
        
        BeanUtil.copyProperties(${dtoVariable}, $!{tool.firstLowerCase($!{tableInfo.name})});
        this.baseMapper.updateById($!{tool.firstLowerCase($!{tableInfo.name})});
    }
    
    @Override
    public void delete$!{tableInfo.name}($!{tableInfo.name}Delete${dtoSuffix} ${dtoVariable}){
        // 校验数据是否存在
        $!{tableInfo.name}${entitySuffix} $!{tool.firstLowerCase($!{tableInfo.name})} = this.baseMapper.selectById(${dtoVariable}.getId());
        if($!{tool.firstLowerCase($!{tableInfo.name})}==null){
             #exception(404,"$!{businessName}信息不存在！")
        }
        
        // 删除数据
        this.baseMapper.deleteById(${dtoVariable}.getId());
    }
    
    @Override
    public ${pageObjName}<$!{tableInfo.name}Page${voSuffix}> query$!{tableInfo.name}Page($!{tableInfo.name}Page${dtoSuffix} ${dtoVariable}){        
        // 初始化分页信息
        IPage<$!{tableInfo.name}Page${voSuffix}> page = new Page<>(${dtoVariable}.getPageNo(), ${dtoVariable}.getPageSize());
       	// 执行分页查询
        page = this.baseMapper.select$!{tableInfo.name}Page(page, ${dtoVariable});
        // 返回数据
        return page;
    }
    
    @Override
    public $!{tableInfo.name}Detail${voSuffix} query$!{tableInfo.name}Detail(String id){
        // 获得实体数据
        $!{tableInfo.name}${entitySuffix} $!{tool.firstLowerCase($!{tableInfo.name})} = this.baseMapper.selectById(id);
        if($!{tool.firstLowerCase($!{tableInfo.name})}==null){
            #exception(404,"$!{businessName}信息不存在！")
        }
        
        // 转换为VO
        return BeanUtil.toBean($!{tool.firstLowerCase($!{tableInfo.name})}, $!{tableInfo.name}Detail${voSuffix}.class);
    }
    
    #if($generateExcel)
    @Override
    public void exportExcel($!{tableInfo.name}Page${dtoSuffix} ${dtoVariable}, HttpServletResponse response) throws IOException{        
        // 查询数据
    	${pageObjName}<$!{tableInfo.name}Page${voSuffix}> page = this.query$!{tableInfo.name}Page(${dtoVariable});
        
        // 数据转换
       	List<$!{tableInfo.name}Excel${voSuffix}> excelDataList = new ArrayList<>();
        for (int i = 0; i < page.getRecords().size(); i++) {
            $!{tableInfo.name}Page${voSuffix} pageVO = page.getRecords().get(i);
            $!{tableInfo.name}Excel${voSuffix} excelVO =  BeanUtil.toBean(pageVO, $!{tableInfo.name}Excel${voSuffix}.class);
            excelVO.setSerialNumber(i + 1);
            excelDataList.add(excelVO);
        }
        
        // 导出文件数据
        String time = LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyyMMddHHmmss"));
        EasyExcelUtil.exportExcel("名称-" + time, "", response, excelDataList, $!{tableInfo.name}Excel${voSuffix}.class);

    }
    
    @Override
    public void downloadTemplate(HttpServletResponse response) throws IOException{
     	try {
            EasyExcelUtil.downloadTemplate("XXXX模板", "doc/xxxxx.xlsx", response);
        } catch (Exception e) {
            #exception(500, "e.getMessage()")
        }
    }
    
    @Override
    public void importExcel(MultipartFile file, HttpServletResponse response) throws IOException{
        // 文件名称
        String originalFilename = file.getOriginalFilename();
        // 异常数据
        List<$!{tableInfo.name}ExcelResult${voSuffix}> resultList = new ArrayList<>();
        // 成功和失败数量
        AtomicInteger successCount = new AtomicInteger();
        AtomicInteger failCount = new AtomicInteger();
        
        // 导入文件数据
        EasyExcelUtil.importExcel(file.getInputStream(), $!{tableInfo.name}Excel${voSuffix}.class, listData -> {
            // 将数据存入数据库
            for ($!{tableInfo.name}Excel${voSuffix} excelVO : listData) {
                $!{tableInfo.name}ExcelResult${voSuffix} excelResult = BeanUtil.toBean(excelVO, $!{tableInfo.name}ExcelResult${voSuffix}.class);
                try {
                    // 保存数据
                    // saveUser(excelVO);
                    excelResult.setResult(true, "");
                    resultList.add(excelResult);
                    successCount.getAndIncrement();
                } catch (Exception e) {
                    log.error("文件名={},导入的数据={},异常信息={}", originalFilename, excelVO, e.getMessage());
                    excelResult.setResult(false, e.getMessage());
                    resultList.add(excelResult);
                    failCount.getAndIncrement();
                }
            }
            return null;
        });
       if (!resultList.isEmpty()) {
            // 判断是部分成功还是全部失败,还是全部成功
            String result = (successCount.get() > 0 && failCount.get() > 0) ? "部分成功" : (failCount.get() > 0) ? "全部失败" : "全部成功";

            // 传输结果数据
            EasyExcelUtil.exportExcel(originalFilename + "-导入结果：数据导入" + result, "", response, resultList, $!{tableInfo.name}ExcelResult${voSuffix}.class);
        }
        
    }
    #end
    
}
```

#### upgrade.controller.java.vm

```java
##导入宏定义
$!{base.vm}
##设置类名后缀（宏定义）
#setClassNameSuffix("Controller")
##保存文件（宏定义）
#save("/controller", ".java")
##包路径（宏定义）
#setPackageSuffix("controller")

import org.springframework.web.bind.annotation.*;
import javax.annotation.Resource;

##表注释（宏定义）
#tableComment("表控制层")

#swaggerApi("$!{businessName}")
@RestController
@RequestMapping("/$!tool.firstLowerCase($!tableInfo.name)")
public class $!{className} {

    @Resource
    private I$!{tableInfo.name}Service $!{serviceName};
    
    #swaggerOperation("添加")
    @PostMapping(value = "/add")
    #controllerFunAnnotation("添加")
    public $!{resultObjName}<?> add$!{tableInfo.name}(@RequestBody @Valid $!{tableInfo.name}Add$!{dtoSuffix} ${dtoVariable}) {
         $!{serviceName}.add$!{tableInfo.name}(${dtoVariable});
         return $resultFun("新增成功");
    }
    
    #swaggerOperation("修改")
    @PostMapping("/update")
    #controllerFunAnnotation("修改")
    public $!{resultObjName}<?> update$!{tableInfo.name}(@RequestBody @Valid $!{tableInfo.name}Update$!{dtoSuffix} ${dtoVariable}) {
         $!{serviceName}.update$!{tableInfo.name}(${dtoVariable});
         return $resultFun("修改成功");
    }
    
    #swaggerOperation("删除")
    @PostMapping("/delete")
    #controllerFunAnnotation("删除")
    public $!{resultObjName}<?> delete$!{tableInfo.name}(@RequestBody @Valid $!{tableInfo.name}Delete$!{dtoSuffix} ${dtoVariable}) {
        $!{serviceName}.delete$!{tableInfo.name}(${dtoVariable});
        return $resultFun("删除成功");
    }
    
    #swaggerOperation("分页")
    @GetMapping("/page")
    #controllerFunAnnotation("分页")
    public $!{resultObjName}<${pageObjName}<$!{tableInfo.name}Page${voSuffix}>> query$!{tableInfo.name}Page($!{tableInfo.name}Page$!{dtoSuffix} ${dtoVariable}) {
         ${pageObjName}<$!{tableInfo.name}Page${voSuffix}> page = $!{serviceName}.query$!{tableInfo.name}Page(${dtoVariable});
         return $resultFun(page);
    }
    
    #swaggerOperation("详情")
    @GetMapping("/detail")
    #controllerFunAnnotation("详情")
    public $!{resultObjName}<$!{tableInfo.name}Detail${voSuffix}> query$!{tableInfo.name}Detail(@RequestParam("id") String id) {
       $!{tableInfo.name}Detail${voSuffix} ${voVariable} = $!{serviceName}.query$!{tableInfo.name}Detail(id);
       return $resultFun(${voVariable});
    }
    
    #if($generateExcel)
    #swaggerOperation("导出excel")
    @PostMapping("/export")
    #controllerFunAnnotation("导出excel")
    public void exportExcel($!{tableInfo.name}Page$!{dtoSuffix} ${dtoVariable}, HttpServletResponse response) throws IOException{
        $!{serviceName}.exportExcel(${dtoVariable},response);
    }
    
    #swaggerOperation("excel模板")
    @GetMapping("/downloadTemplate")
    #controllerFunAnnotation("excel模板")
    public void downloadTemplate(HttpServletResponse response) throws IOException{
        $!{serviceName}.downloadTemplate(response);
    }
    
    #swaggerOperation("导入excel")
    @PostMapping("/import")
    #controllerFunAnnotation("导入excel")
    public $!{resultObjName}<?> importExcel(MultipartFile file, HttpServletResponse response) throws IOException{
        $!{serviceName}.importExcel(file, response);
        return $resultFun("导入成功");
    }
    #end
    
}
```

