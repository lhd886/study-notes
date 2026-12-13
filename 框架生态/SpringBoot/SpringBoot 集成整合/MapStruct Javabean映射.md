# MapStruct Javabean映射



## 一、简介

> 官网操作文档：[MapStruct 1.5.5.Final Reference Guide](https://mapstruct.org/documentation/stable/reference/html/#Preface)
>
> 学习借鉴文章：[MapStruct使用指南 - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/368731266)



MapStruct 的主要功能是 Java Bean 映射，此 API 包含自动在两个 Java Bean 之间映射的函数。使用 MapStruct，我们只需要创建接口，库会在编译时自动创建一个具体的实现。

主要解决的问题：前端展示页面数据的复制，通常会使用到BeanUtil方法通过反射方式操作

```java
public class AppUpgradeVO {
    private Boolean hasNewVersion;
    private String version;
    private String fileUrl;
    private String feature;
    private Boolean forceUpdate;
}
public class AppVersionEntity extends BaseEntity{
    @TableId(value = "id",type = IdType.AUTO)
    private Long id;
    private Integer systemType;
    private String fileUrl;
    private String version;
    private String version_size;
    private String feature;
    private Integer forceUpdate;
    
}
```





## 二、基本映射使用



### 1.  依赖引入

pom文件引入

```xml
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>1.5.5.Final</version> 
</dependency>
```

这个依赖项会导入MapStruct的核心注释。由于MapStruct在编译时工作，并且会集成到像Maven和Gradle这样的构建工具上，我们还必须在<build中/>标签中添加一个插件`maven-compiler-plugin`，并在其配置中添加`annotationProcessorPaths`，该插件会在构建时生成对应的代码。

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.5.1</version>
            <configuration>
                <source>1.8</source>
                <target>1.8</target>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.mapstruct</groupId>
                        <artifactId>mapstruct-processor</artifactId>
                        <version>${org.mapstruct.version}</version>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```



### 2. 基本映射

现在，我们需要让 `DoctorConvert` 知道这里的不一致。我们可以使用 `@Mapping` 注解，并设置其内部的 `source` 和 `target` 标记分别指向不一致的两个字段。

```java
/**
 * 类型转换
 */
@Mapper
public interface DoctorConvert {
    DoctorConvert INSTANCE = Mappers.getMapper(DoctorConvert.class);

    // 直接映射，错误写法，Dto没有的值会将Entity中的字段覆盖为null值
    Doctor toEntity(DoctorDto dto);

    // 只会替换Dto有的值
    @BeanMapping(nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
    void updateEntityFromDto(UserUpdateDTO dto, @MappingTarget User entity);

    // 拥有不同的字段
    @Mapping(source = "doctor.specialty", target = "specialization")
    DoctorDto toDto(Doctor doctor);

}
```

> 这个注解代码的含义是：`Doctor`中的`specialty`字段对应于`DoctorDto`类的 `specialization`



编译之后，会生成如下实现代码：

```java
public class DoctorMapperImpl implements DoctorConvert {
@Override
    public DoctorDto toDto(Doctor doctor) {
        if (doctor == null) {
            return null;
        }

        DoctorDtoBuilder doctorDto = DoctorDto.builder();

        doctorDto.specialization(doctor.getSpecialty());
        doctorDto.id(doctor.getId());
        doctorDto.name(doctor.getName());

        return doctorDto.build();
    }
}
```





### 3. 多个源映射

> 功能：将两个类的属性映射到一个对象属性上面去

创建源实体类

```java
public class Doctor {
    private int id;
    private String name;
    private String specialty;
    // getters and setters or builder
}
public class Education {
    private String degreeName;
    private String institute;
    private Integer yearOfPassing;
    // getters and setters or builder
}
```

创建对应的映射类

```java
public class DoctorDto {
    private int id;
    private String name;
    private String degree;
    private String specialization;
    // getters and setters or builder
}
```



编写转换的映射接口

```java
@Mapper
public interface DoctorMapper {
    DoctorMapper INSTANCE = Mappers.getMapper(DoctorMapper.class);

    @Mapping(source = "doctor.specialty", target = "specialization")
    @Mapping(source = "education.degreeName", target = "degree")
    DoctorDto toDto(Doctor doctor, Education education);
}
```

> 说明：
>
> - doctor.specialty 映射到 DoctorDto的specialization
>
> - education.degreeName 映射到 DoctorDto 的 degree



### 4.  含有的子类的映射

有些POJO的变量属性中含有对象属性，不只是单纯的变量

```java
public class Patient {
    private int id;
    private String name;
    // getters and setters or builder
}
```

比如Doctor含有患者类的列表

```java
public class Doctor {
    private int id;
    private String name;
    private String specialty;
    private List<Patient> patientList;
    // getters and setters or builder
}
```



创建Patient的映射类PatientDto

```java
public class PatientDto {
    private int id;
    private String name;
    // getters and setters or builder
}
```

创建Doctor的映射类DoctorDto

```java
public class DoctorDto {
    private int id;
    private String name;
    private String degree;
    private String specialization;
    private List<PatientDto> patientDtoList;
    // getters and setters or builder
}
```

创建一个Patient与PatientDto映射转换接口：这个映射转换只处理了基本的接口

```java
@Mapper
public interface PatientMapper {
    PatientMapper INSTANCE = Mappers.getMapper(PatientMapper.class);
    PatientDto toDto(Patient patient);
}
```



创建Doctor与DoctorDto的复杂映射转换接口

```java
@Mapper(uses = {PatientMapper.class})
public interface DoctorMapper {

    DoctorMapper INSTANCE = Mappers.getMapper(DoctorMapper.class);

    @Mapping(source = "doctor.patientList", target = "patientDtoList")
    @Mapping(source = "doctor.specialty", target = "specialization")
    DoctorDto toDto(Doctor doctor);
}
```

> 说明：
>
> - **@Mapper(uses = {PatientMapper.class})**：为了处理patientList的映射在@Mapper做了处理，使用了uses注解

编译以后的源码

```java
public class DoctorMapperImpl implements DoctorMapper {
    private final PatientMapper patientMapper = Mappers.getMapper( PatientMapper.class );

    @Override
    public DoctorDto toDto(Doctor doctor) {
        if ( doctor == null ) {
            return null;
        }

        DoctorDtoBuilder doctorDto = DoctorDto.builder();

        doctorDto.patientDtoList( patientListToPatientDtoList(doctor.getPatientList()));
        doctorDto.specialization( doctor.getSpecialty() );
        doctorDto.id( doctor.getId() );
        doctorDto.name( doctor.getName() );

        return doctorDto.build();
    }

    protected List<PatientDto> patientListToPatientDtoList(List<Patient> list) {
        if ( list == null ) {
            return null;
        }

        List<PatientDto> list1 = new ArrayList<PatientDto>( list.size() );
        for ( Patient patient : list ) {
            list1.add( patientMapper.toDto( patient ) );
        }

        return list1;
    }
}
```



### 5. dto数据更新给实例

有时，我们希望用DTO的最新值去更新实例的值，会使用到@MappingTarget 

功能：将doctorDto的数据更新给doctor

```java
@Mapper(uses = {PatientMapper.class})
public interface DoctorMapper {

    DoctorMapper INSTANCE = Mappers.getMapper(DoctorMapper.class);

    @Mapping(source = "doctorDto.patientDtoList", target = "patientList")
    @Mapping(source = "doctorDto.specialization", target = "specialty")
    void updateModel(DoctorDto doctorDto, @MappingTarget Doctor doctor);
}
```





## 三、数据类型转换

### 1. 数据类型映射

MapStruct支持`source`和`target`属性之间的数据类型转换。它还提供了基本类型及其相应的包装类之间的自动转换。

> **自动类型转换适用于：**
>
> - 基本类型及其对应的包装类之间。比如， `int` 和 `Integer`， `float` 和 `Float`， `long` 和 `Long`，`boolean` 和 `Boolean` 等。
> - 任意基本类型与任意包装类之间。如 `int` 和 `long`， `byte` 和 `Integer` 等。
> - 所有基本类型及包装类与`String`之间。如 `boolean` 和 `String`， `Integer` 和 `String`， `float` 和 `String` 等。
> - 枚举和`String`之间。
> - Java大数类型(`java.math.BigInteger`， `java.math.BigDecimal`) 和Java基本类型(包括其包装类)与`String`之间。



创建一个模型实体类Patient

```java
public class Patient {
    private int id;
    private String name;
    private String dateOfBirth;
    // getters and setters or builder
}
```

创建一个PatientDto

```java
public class PatientDto {
    private int id;
    private String name;
    private LocalDate dateOfBirth;
    // getters and setters or builder
}
```

创建转换映射器

```java
@Mapper
public interface PatientMapper {

    @Mapping(source = "dateOfBirth", target = "dateOfBirth", dateFormat = "dd/MMM/yyyy")
    Patient toModel(PatientDto patientDto);
}
```

对日期进行转换的时候，可以使用`dateFormat` 设置格式声明，代码的处理方式如下

```java
public class PatientMapperImpl implements PatientMapper {

    @Override
    public Patient toModel(PatientDto patientDto) {
        if (patientDto == null) {
            return null;
        }

        PatientBuilder patient = Patient.builder();
		// 	将字符串转换为相应的对象，并有相应的格式
        if (patientDto.getDateOfBirth() != null) {
            patient.dateOfBirth(DateTimeFormatter.ofPattern("dd/MMM/yyyy")
                                .format(patientDto.getDateOfBirth()));
        }
        patient.id(patientDto.getId());
        patient.name(patientDto.getName());

        return patient.build();
    }
}
```

`LocalDate`的默认的格式处理如下，调用的DateTimeFormatter.ISO_LOCAL_DATE .format()

```java
if (patientDto.getDateOfBirth() != null) {
    patient.dateOfBirth(DateTimeFormatter.ISO_LOCAL_DATE
                        .format(patientDto.getDateOfBirth()));
}
```



### 2. 数字格式转换

可以使用`numberFormat `指定对应的格式进行转换。

```java
@Mapping(source = "price", target = "price", numberFormat = "$#.00")
```



### 3. 枚举映射

枚举映射的工作方式与字段映射相同。MapStruct会对具有相同名称的枚举进行映射，这一点没有问题。但是，对于具有不同名称的枚举项，我们需要使用`@ValueMapping`注解。同样，这与普通类型的`@Mapping`注解也相似。

创建两个枚举类

```java
public enum PaymentType {
    CASH,
    CHEQUE,
    CARD_VISA,
    CARD_MASTER,
    CARD_CREDIT
}
```

```java
public enum PaymentTypeView {
    CASH,
    CHEQUE,
    CARD
}
```

创建两个枚举类的接口

```java
@Mapper
public interface PaymentTypeMapper {

    PaymentTypeMapper INSTANCE = Mappers.getMapper(PaymentTypeMapper.class);

    @ValueMappings({
        @ValueMapping(source = "CARD_VISA", target = "CARD"),
        @ValueMapping(source = "CARD_MASTER", target = "CARD"),
        @ValueMapping(source = "CARD_CREDIT", target = "CARD")
    })
    PaymentTypeView paymentTypeToPaymentTypeView(PaymentType paymentType);
}
```



另外一种方式，使用`MappingConstants`进行处理，将所有剩余的枚举可选项直接转换到另外一个枚举上

```java
@ValueMapping(source = MappingConstants.ANY_REMAINING, target = "CARD")
PaymentTypeView paymentTypeToPaymentTypeView(PaymentType paymentType);
```

> 除了对应的CASH，CHEQUE枚举，将PaymentType的其他枚举转换到PaymentTypeView的CARD枚举上，下面是对应的代码原理

```java
@Override
public PaymentTypeView paymentTypeToPaymentTypeView(PaymentType paymentType) {
    if ( paymentType == null ) {
        return null;
    }

    PaymentTypeView paymentTypeView;

    switch ( paymentType ) {
        case CASH: paymentTypeView = PaymentTypeView.CASH;
            break;
        case CHEQUE: paymentTypeView = PaymentTypeView.CHEQUE;
            break;
        default: paymentTypeView = PaymentTypeView.CARD;
    }
    return paymentTypeView;
}
```



## 四、集合映射



### 1. List映射

```java
@Mapper
public interface DoctorMapper {
    List<DoctorDto> map(List<Doctor> doctor);
}
```

下面是生成的代码

```java
public class DoctorMapperImpl implements DoctorMapper {

    @Override
    public List<DoctorDto> map(List<Doctor> doctor) {
        if ( doctor == null ) {
            return null;
        }

        List<DoctorDto> list = new ArrayList<DoctorDto>( doctor.size() );
        for ( Doctor doctor1 : doctor ) {
            list.add( doctorToDoctorDto( doctor1 ) );
        }

        return list;
    }

    protected DoctorDto doctorToDoctorDto(Doctor doctor) {
        if ( doctor == null ) {
            return null;
        }

        DoctorDto doctorDto = new DoctorDto();

        doctorDto.setId( doctor.getId() );
        doctorDto.setName( doctor.getName() );
        doctorDto.setSpecialization( doctor.getSpecialization() );

        return doctorDto;
    }
}
```

> 注意：如果DTO中新增一个字段`fullName`，生成代码时就会出现错误

```
警告: Unmapped target property: "fullName".
```

需要自己编写转换映射接口，并使用`uses`



### 2. Set和Map映射

Set与Map型数据的处理方式与List相似。按照以下方式修改`DoctorMapper`：

```java
@Mapper
public interface DoctorMapper {

    Set<DoctorDto> setConvert(Set<Doctor> doctor);

    Map<String, DoctorDto> mapConvert(Map<String, Doctor> doctor);
}
```



### 3. 集合映射策略

详细的解释：[MapStruct文档（五）——集合映射_@mapper#collectionmappingstrategy设置集合的映射策略:-CSDN博客](https://blog.csdn.net/sinat_32787481/article/details/110927957)

> CollectionMappingStrategy.ACCESSOR_ONLY：默认、CollectionMappingStrategy.SETTER_PREFERRED、CollectionMappingStrategy.ADDER_PREFERRED、CollectionMappingStrategy.TARGET_IMMUTABLE。
>

|                  | 只有set方法修改集合 | 只有add方法修改集合   | set、add方法都有修改集合 | set、add方法都没有    | 已经存在的集合对象    |
| ---------------- | :-----------------: | --------------------- | ------------------------ | --------------------- | --------------------- |
| ACCESSOR_ONLY    |     直接set集合     | 先get获取集合再addAll | 直接set集合              | 先get获取集合再addAll | 先get获取集合再addAll |
| SETTER_PREFERRED |     直接set集合     | add集合一项           | 直接set集合              | 先get获取集合再addAll | 先get获取集合再addAll |
| ADDER_PREFERRED  |     直接set集合     | add集合一项           | add集合一项              | 先get获取集合再addAll | 先get获取集合再addAll |
| TARGET_IMMUTABLE |     直接set集合     | 异常                  | 直接set集合              | 异常                  | 直接set集合           |



## 五、常用注解使用

> 学习借鉴网站
>
> [MapStruct系列（10）-注解汇总大全_mapstruct注解-CSDN博客](https://blog.csdn.net/qq_43437874/article/details/124191101)

### 1. @Mapper

```java
public @interface Mapper {
	// 引入其他其他映射器
    Class<?>[] uses() default {};
	// 将类import 到生成的实现类中
	// 可以使用 {@link mapping#expression（）}表达式中引用这些类型，{@link Mapping#defaultExpression（）}使用他们简单的名字，而不是完全限定的名字。
    Class<?>[] imports() default {};
	// 源类型未被映射时的策略，默认忽略
    ReportingPolicy unmappedSourcePolicy() default ReportingPolicy.IGNORE;
	// 目标类型未被映射时的策略，默认警告
    ReportingPolicy unmappedTargetPolicy() default ReportingPolicy.WARN;
	// 转换存在精度损失的的策略
    ReportingPolicy typeConversionPolicy() default ReportingPolicy.IGNORE;
	// 指定生成的映射器应该使用的组件模型，比如Spring bean、CDI等
    String componentModel() default "default";
	// 指定实现类的名称。默认加上Impl 后缀
    String implementationName() default "<CLASS_NAME>Impl";
	//  指定生成实现类的包名。默认当前包
    String implementationPackage() default "<PACKAGE_NAME>";
	// 引入一个用 {@link MapperConfig} 注解的配置
    Class<?> config() default void.class;
	// 集合类型属性的值时应用的策略。
    CollectionMappingStrategy collectionMappingStrategy() default CollectionMappingStrategy.ACCESSOR_ONLY;
	// 当 {@code null} 作为源参数值传递给此映射器的方法时要应用的策略。
    NullValueMappingStrategy nullValueMappingStrategy() default NullValueMappingStrategy.RETURN_NULL;
	// 当 {@code null} 作为源参数值传递给 {@link IterableMapping} 时应用的策略
    NullValueMappingStrategy nullValueIterableMappingStrategy() default NullValueMappingStrategy.RETURN_NULL;
	//  当 {@code null} 作为源参数值传递给 {@link MapMapping} 时应用的策略
    NullValueMappingStrategy nullValueMapMappingStrategy() default NullValueMappingStrategy.RETURN_NULL;
	// 当源属性为 {@code null} 或不存在时应用的策略。
    NullValuePropertyMappingStrategy nullValuePropertyMappingStrategy() default NullValuePropertyMappingStrategy.SET_TO_NULL;
	//  用于在接口中应用原型方法的方法级配置注解的策略
    MappingInheritanceStrategy mappingInheritanceStrategy() default MappingInheritanceStrategy.EXPLICIT;
	// 确定何时对 bean 映射的源属性值进行空检查。
    NullValueCheckStrategy nullValueCheckStrategy() default NullValueCheckStrategy.ON_IMPLICIT_CONVERSION;
	// 确定在使用 {@link SubclassMapping} 时如何处理超类的缺失实现。
    SubclassExhaustiveStrategy subclassExhaustiveStrategy() default SubclassExhaustiveStrategy.COMPILE_ERROR;
	//  确定是使用字段注入还是构造函数注入
    InjectionStrategy injectionStrategy() default InjectionStrategy.FIELD;
	// 是否禁用自动生成子映射方法
    boolean disableSubMappingMethodsGeneration() default false;
	// 构建器信息
    Builder builder() default @Builder;
	// 允许详细控制映射过程。
    Class<? extends Annotation> mappingControl() default MappingControl.class;
	// 如果没有与枚举匹配的映射，则生成的代码应抛出异常。
    Class<? extends Exception> unexpectedValueMappingException() default IllegalArgumentException.class;
	// 指示是否应禁止在 {@code @Generated} 注释中添加时间戳的标志。
    boolean suppressTimestampInGenerated() default false;
}
```





### 2. @Mapping

```java
public @interface Mapping {
    // JavaBeans 规范定义的目标帝乡配置属性的名称
    String target();
    // 用于此映射的源
    String source() default "";
    // 可被 {@link SimpleDateFormat} 处理的日期格式字符串。
    String dateFormat() default "";
    //  可被 {@link DecimalFormat} 处理的十进制格式字符串。
    String numberFormat() default "";
    // 一个常量 {@link String} 将基于它来设置指定的目标属性。
    String constant() default "";
    // 一个表达式 {@link String} 将基于它来设置指定的目标属性。
    String expression() default "";
    // 一个 defaultExpression {@link String}，基于它来设置指定的目标属性， 当且仅当指定的源属性为空时。
    String defaultExpression() default "";
    // 通过 {@link #target()} 指定的属性是否应该被生成的映射方法忽略。
    boolean ignore() default false;
    // 可以指定限定符以帮助选择合适的映射器。
    Class<? extends Annotation>[] qualifiedBy() default {};
    // 一个或多个限定符名称
    String[] qualifiedByName() default {};
    // 指定在多个映射方法符合条件时要使用的映射方法的结果类型。
    Class<?> resultType() default void.class;
    // 映射属性的依赖关系
    String[] dependsOn() default {};
    // 在源属性为 {@code null} 的情况下设置的默认值。
    String defaultValue() default "";
    // 确定何时对 bean 映射的源属性值进行空检查。
    NullValueCheckStrategy nullValueCheckStrategy() default NullValueCheckStrategy.ON_IMPLICIT_CONVERSION;
    //  {@code null} 作为源属性值或源属性传递时应用的策略
    NullValuePropertyMappingStrategy nullValuePropertyMappingStrategy() default NullValuePropertyMappingStrategy.SET_TO_NULL;
}
```