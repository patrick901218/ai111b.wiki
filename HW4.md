* https://github.com/ccccourse/ai111b/issues/6

使用openAI進行文本生成

ex 輸入蔬菜，他會輸出一些關於蔬菜的文本，輸入書本，他會輸出一些關於書本的文本

![image](https://github.com/patrick901218/ai111b/assets/79677951/aac6aa75-c35d-42fe-9924-db1cfbb309a8)

```
import openai

# 設定您的 API 密鑰
openai.api_key = '你的API KEY'

# 定義生成文本的 prompt
prompt = input("請輸入您的提示文本: ")

# 使用 OpenAI API 進行文本生成
response = openai.Completion.create(
  engine="text-davinci-003",
  prompt=prompt,
  max_tokens=100,
  temperature=0.7,
  top_p=1.0,
  frequency_penalty=0.0,
  presence_penalty=0.0,
  n=1,
  log_level="info"
)

# 提取生成的文本
generated_text = response['choices'][0]['text'].strip()

# 輸出生成的文本
print(generated_text)
```
