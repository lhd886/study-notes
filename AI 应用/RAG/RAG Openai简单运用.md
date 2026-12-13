# RAG  Openai简单运用

## 一、前置准备

1. 大模型的APP-KEY

![image-20260321140908841](https://minio.opentoolbox.cn/md-images/md/RAG%20Openai%E7%AE%80%E5%8D%95%E8%BF%90%E7%94%A8/2026_05_02_513939.png)

2. pip 安装 openai库

   ```shell
   pip install openai
   
   # 临时换源 可选操作
   pip install 包名 -i https://pypi.tuna.tsinghua.edu.cn/simple/ --trusted-host pypi.tuna.tsinghua.edu.cn
   
   # 永久换源
   pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
   pip config set install.trusted-host pypi.tuna.tsinghua.edu.cn
   pip config list
   ```

3. 测试代码

   官方一般会给API的示例

   ```python
   from openai import OpenAI
   import os
   
   client = OpenAI(
       # 如果没有配置环境变量，请用阿里云百炼API Key替换：api_key="sk-xxx"
       api_key=os.getenv("DASHSCOPE_API_KEY"),
       base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
   )
   
   messages = [{"role": "user", "content": "你是谁"}]
   completion = client.chat.completions.create(
       model="qwen3.5-plus",  # 您可以按需更换为其它深度思考模型
       messages=messages,
       extra_body={"enable_thinking": True},
       stream=True
   )
   is_answering = False  # 是否进入回复阶段
   print("\n" + "=" * 20 + "思考过程" + "=" * 20)
   for chunk in completion:
       delta = chunk.choices[0].delta
       if hasattr(delta, "reasoning_content") and delta.reasoning_content is not None:
           if not is_answering:
               print(delta.reasoning_content, end="", flush=True)
       if hasattr(delta, "content") and delta.content:
           if not is_answering:
               print("\n" + "=" * 20 + "完整回复" + "=" * 20)
               is_answering = True
           print(delta.content, end="", flush=True)
   ```

   ![image-20260321163255318](https://minio.opentoolbox.cn/md-images/md/RAG%20Openai%E7%AE%80%E5%8D%95%E8%BF%90%E7%94%A8/2026_05_02_037634.png)

4. 运行后的结果

   ![image-20260321163455486](https://minio.opentoolbox.cn/md-images/md/RAG%20Openai%E7%AE%80%E5%8D%95%E8%BF%90%E7%94%A8/2026_05_02_359649.png)



##  二、代码实现

```python
from openai import OpenAI
import os

client = OpenAI(
    # 读取电脑的环境变量DASHSCOPE_API_KEY
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

messages = [{"role": "user", "content": "设计一个通用的user数据库表，只输出建表语句，而且为纯文本"}]
completion = client.chat.completions.create(
    model="qwen3.5-plus",
    messages=messages,
    extra_body={"enable_thinking": False},
    stream=False
)
is_answering = False  # 是否进入回复阶段

# 非流式输出
print(completion.choices[0].message.content)

# 流式输出版本
# print("\n" + "=" * 20 + "思考过程" + "=" * 20)
# for chunk in completion:
#     delta = chunk.choices[0].delta
#     if hasattr(delta, "reasoning_content") and delta.reasoning_content is not None:
#         if not is_answering:
#             print(delta,
#                   end="", # 每一段之间以空格分隔
#                   flush=True # 立刻刷新缓冲区
#                   )
#     if hasattr(delta, "content") and delta.content:
#         if not is_answering:
#             print("\n" + "=" * 20 + "完整回复" + "=" * 20)
#             is_answering = True
#         print(delta, end="", flush=True)

```

运行结果

![image-20260321211704448](https://minio.opentoolbox.cn/md-images/md/RAG%20Openai%E7%AE%80%E5%8D%95%E8%BF%90%E7%94%A8/2026_05_02_054441.png)

