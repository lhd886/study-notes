# 国密Sm2加密算法

> 属于非对称加密，公钥加密，私钥解密
>
> 模式：加密算法有两种模式 C1C2C3  C1C3C2，下面使用的是C1C2C3

## 一、maven配置

```xml
<!-- 国密算法支持 -->
<dependency>
    <groupId>org.bouncycastle</groupId>
    <artifactId>bcprov-jdk15on</artifactId>
    <version>1.67</version>
</dependency>
```



## 二、java 工具类

```java
import lombok.Data;
import org.bouncycastle.asn1.gm.GMNamedCurves;
import org.bouncycastle.asn1.x9.X9ECParameters;
import org.bouncycastle.crypto.AsymmetricCipherKeyPair;
import org.bouncycastle.crypto.engines.SM2Engine;
import org.bouncycastle.crypto.generators.ECKeyPairGenerator;
import org.bouncycastle.crypto.params.*;
import org.bouncycastle.jce.provider.BouncyCastleProvider;
import org.bouncycastle.math.ec.ECPoint;
import org.bouncycastle.util.encoders.Hex;

import java.math.BigInteger;
import java.nio.charset.StandardCharsets;
import java.security.NoSuchAlgorithmException;
import java.security.SecureRandom;
import java.security.Security;

/**
 * 国米加密算法工具类
 *
 * @author lhd
 * @since 2025/3/12 11:09
 */

public class Sm2EncDecUtil {

    static {
        // 添加 BouncyCastle 支持
        Security.addProvider(new BouncyCastleProvider());
    }

    /**
     * 生成公钥和私钥
     *
     * @return 公钥和私钥
     * @throws NoSuchAlgorithmException 异常
     */
    public static KeyVO sm2GenerateKeyPair() throws NoSuchAlgorithmException {
        X9ECParameters sm2Parameters = GMNamedCurves.getByName("sm2p256v1");
        ECDomainParameters domainParameters = new ECDomainParameters(sm2Parameters.getCurve(), sm2Parameters.getG(), sm2Parameters.getN());
        ECKeyPairGenerator keyPairGenerator = new ECKeyPairGenerator();
        keyPairGenerator.init(new ECKeyGenerationParameters(domainParameters, SecureRandom.getInstance("SHA1PRNG")));
        AsymmetricCipherKeyPair asymmetricCipherKeyPair = keyPairGenerator.generateKeyPair();

        //私钥，16进制格式
        BigInteger privateKeyInt = ((ECPrivateKeyParameters) asymmetricCipherKeyPair.getPrivate()).getD();
        String privateKeyHex = privateKeyInt.toString(16);
        System.out.println("private Key :" + privateKeyHex);

        //公钥，16进制格式
        ECPoint ecPoint = ((ECPublicKeyParameters) asymmetricCipherKeyPair.getPublic()).getQ();
        String publicKeyHex = Hex.toHexString(ecPoint.getEncoded(false));
        System.out.println("Public Key :" + publicKeyHex);

        KeyVO keyVO = new KeyVO();
        keyVO.setPublicKey(publicKeyHex);
        keyVO.setPrivateKey(privateKeyHex);
        return keyVO;
    }


    /**
     * 国密SM2加密
     *
     * @param publicKeyStrHex 公钥
     * @param plaintext       明文
     * @return 密文
     * @throws Exception 异常
     */
    public static String sm2Encrypt(String publicKeyStrHex, String plaintext) throws Exception {
        // 获取 SM2 曲线参数
        X9ECParameters sm2Parameters = GMNamedCurves.getByName("sm2p256v1");
        ECDomainParameters domainParameters = new ECDomainParameters(
            sm2Parameters.getCurve(),
            sm2Parameters.getG(),
            sm2Parameters.getN()
        );

        // 将公钥字符串转换为 ECPoint
        byte[] publicKeyBytes = Hex.decode(publicKeyStrHex);
        ECPoint publicPoint = sm2Parameters.getCurve().decodePoint(publicKeyBytes);
        ECPublicKeyParameters publicKeyParameters = new ECPublicKeyParameters(publicPoint, domainParameters);

        // 创建 SM2 引擎并初始化
        SM2Engine sm2Engine = new SM2Engine();
        sm2Engine.init(true, new ParametersWithRandom(publicKeyParameters, new SecureRandom()));

        // 执行加密操作
        byte[] plaintextBytes = plaintext.getBytes(StandardCharsets.UTF_8);
        return Hex.toHexString((sm2Engine.processBlock(plaintextBytes, 0, plaintextBytes.length)));
    }

    /**
     * 国密SM2解密(模式 C1C2C3)
     *
     * @param privateKeyStr 私钥
     * @param ciphertext    密文
     * @return 明文的Hex
     * @throws Exception
     */
    private static byte[] sm2Decrypt(String privateKeyStr, byte[] ciphertext) throws Exception {
        // 获取 SM2 曲线参数
        X9ECParameters sm2Parameters = GMNamedCurves.getByName("sm2p256v1");
        ECDomainParameters domainParameters = new ECDomainParameters(
            sm2Parameters.getCurve(),
            sm2Parameters.getG(),
            sm2Parameters.getN()
        );

        // 将私钥字符串转换为 BigInteger
        BigInteger privateKeyInt = new BigInteger(privateKeyStr, 16);
        ECPrivateKeyParameters privateKeyParameters = new ECPrivateKeyParameters(privateKeyInt, domainParameters);

        // 创建 SM2 引擎并初始化
        SM2Engine sm2Engine = new SM2Engine();
        sm2Engine.init(false, privateKeyParameters);

        // 执行解密操作
        return sm2Engine.processBlock(ciphertext, 0, ciphertext.length);
    }

    public static String sm2Decrypt(String privateKeyStrHex, String ciphertextHex) throws Exception {
        byte[] ciphertextBytes = Hex.decode(ciphertextHex);
        return new String(sm2Decrypt(privateKeyStrHex, ciphertextBytes), StandardCharsets.UTF_8);
    }


    @Data
    public static class KeyVO {

        private String publicKey;

        private String privateKey;

    }
}
```



## 三、前端加密

> 注意：前端加密后的字符串，后端接收的时候需要加上前缀 04 作为公共的标识

```java
  <script setup>
  import { ref } from 'vue';
  import sm2 from 'sm-crypto';
  
  // 假设的公钥字符串
  const publicKey = '041d4966b2208a958735093a08c4938dddc81f164eeaab32365f10b3bc75bb4ec9622d376900053504a5bc91de8bde3a756a16e5601e52d29d2ebe3334b0fd9baa';
  const plaintext = ref('');
  const ciphertext = ref('');
  
  const encrypt = () => {
    if (plaintext.value) {
      // 使用公钥进行加密 0-C1C2C3 1-C1C3C2
      ciphertext.value = sm2.sm2.doEncrypt(plaintext.value, publicKey,0);
      console.log(ciphertext.value)
    }
  };
  
  </script>
```

