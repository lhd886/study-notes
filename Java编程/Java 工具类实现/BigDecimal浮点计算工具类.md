# BigDecimal浮点计算工具类

> BigDecimal自己没有处理null的能力，所以需要封装一个工具类，排除这种情况。

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

/**
 * BigDecimal 工具类，处理高精度数值运算
 *
 * @author lhd
 */
public class BigDecimalUtil {

    // 默认除法运算精度
    private static final int DEFAULT_SCALE = 2;

    /**
     * 将对象转换为BigDecimal
     *
     * @param obj 待转换对象（支持Number、String等）
     * @return 转换后的BigDecimal，null则返回0
     */
    public static BigDecimal toBigDecimal(Object obj) {
        if (obj == null) {
            return BigDecimal.ZERO;
        }
        if (obj instanceof BigDecimal) {
            return (BigDecimal) obj;
        }
        if (obj instanceof Number) {
            return new BigDecimal(obj.toString());
        }
        if (obj instanceof String) {
            return new BigDecimal((String) obj);
        }
        throw new IllegalArgumentException("不支持的类型转换: " + obj.getClass());
    }

    /**
     * 加法运算
     *
     * @param v1 被加数
     * @param v2 加数
     * @return 结果
     */
    public static BigDecimal add(Object v1, Object v2) {
        BigDecimal b1 = toBigDecimal(v1);
        BigDecimal b2 = toBigDecimal(v2);
        return b1.add(b2);
    }

    /**
     * 减法运算
     *
     * @param v1 被减数
     * @param v2 减数
     * @return 结果
     */
    public static BigDecimal subtract(Object v1, Object v2) {
        BigDecimal b1 = toBigDecimal(v1);
        BigDecimal b2 = toBigDecimal(v2);
        return b1.subtract(b2);
    }

    /**
     * 乘法运算
     *
     * @param v1 被乘数
     * @param v2 乘数
     * @return 结果
     */
    public static BigDecimal multiply(Object v1, Object v2) {
        BigDecimal b1 = toBigDecimal(v1);
        BigDecimal b2 = toBigDecimal(v2);
        return b1.multiply(b2);
    }

    /**
     * 除法运算（默认保留2位小数，四舍五入）
     *
     * @param v1 被除数
     * @param v2 除数
     * @return 结果
     */
    public static BigDecimal divide(Object v1, Object v2) {
        return divide(v1, v2, DEFAULT_SCALE, RoundingMode.HALF_UP);
    }

    /**
     * 除法运算（自定义精度和舍入模式）
     *
     * @param v1           被除数
     * @param v2           除数
     * @param scale        保留小数位数
     * @param roundingMode 舍入模式
     * @return 结果
     */
    public static BigDecimal divide(Object v1, Object v2, int scale, RoundingMode roundingMode) {
        if (scale < 0) {
            throw new IllegalArgumentException("保留小数位数不能为负数");
        }
        BigDecimal b1 = toBigDecimal(v1);
        BigDecimal b2 = toBigDecimal(v2);
        if (b2.compareTo(BigDecimal.ZERO) == 0) {
            throw new ArithmeticException("除数不能为0");
        }
        return b1.divide(b2, scale, roundingMode);
    }

    /**
     * 四舍五入（默认保留2位小数）
     *
     * @param v 待处理数值
     * @return 处理后结果
     */
    public static BigDecimal round(Object v) {
        return round(v, DEFAULT_SCALE, RoundingMode.HALF_UP);
    }

    /**
     * 自定义舍入处理
     *
     * @param v            待处理数值
     * @param scale        保留小数位数
     * @param roundingMode 舍入模式
     * @return 处理后结果
     */
    public static BigDecimal round(Object v, int scale, RoundingMode roundingMode) {
        if (scale < 0) {
            throw new IllegalArgumentException("保留小数位数不能为负数");
        }
        BigDecimal b = toBigDecimal(v);
        return b.setScale(scale, roundingMode);
    }

    /**
     * 比较两个数是否相等
     *
     * @param v1 第一个数
     * @param v2 第二个数
     * @return 相等返回true，否则false
     */
    public static boolean equals(Object v1, Object v2) {
        BigDecimal b1 = toBigDecimal(v1);
        BigDecimal b2 = toBigDecimal(v2);
        return b1.compareTo(b2) == 0;
    }

    /**
     * 判断v1是否大于v2
     *
     * @param v1 第一个数
     * @param v2 第二个数
     * @return v1 > v2返回true
     */
    public static boolean greaterThan(Object v1, Object v2) {
        BigDecimal b1 = toBigDecimal(v1);
        BigDecimal b2 = toBigDecimal(v2);
        return b1.compareTo(b2) > 0;
    }

    /**
     * 判断v1是否小于v2
     *
     * @param v1 第一个数
     * @param v2 第二个数
     * @return v1 < v2返回true
     */
    public static boolean lessThan(Object v1, Object v2) {
        BigDecimal b1 = toBigDecimal(v1);
        BigDecimal b2 = toBigDecimal(v2);
        return b1.compareTo(b2) < 0;
    }

    /**
     * 转换为字符串（避免科学计数法）
     *
     * @param v 待转换数值
     * @return 字符串表示
     */
    public static String toString(Object v) {
        return toBigDecimal(v).toPlainString();
    }

    /**
     * 转换为指定小数位数的字符串
     *
     * @param v     待转换数值
     * @param scale 小数位数
     * @return 格式化后的字符串
     */
    public static String toString(Object v, int scale) {
        return round(v, scale, RoundingMode.HALF_UP).toPlainString();
    }
}
```

