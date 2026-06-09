---
name: 小章AI公众号推文Pro
description: 小章AI广告×刘润公众号风格合体技能包。专门为「小章AI广告」品牌创作公众号推文，支持：1)刘润风格深度文章撰写 2)调用小章AI广告平台API生成专业广告配图 3)全inline style公众号排版 4)封面合成ZAI Logo+小程序码 5)自动推送草稿箱。当用户提到"公众号"、"推文"、"小章AI文章"、"写篇推文"、"出一篇推文"、"配图"等时触发此技能。
version: 2.0.0
---

# 小章AI公众号推文Pro

## 技能定位

本技能专为「小章AI广告」品牌服务，整合以下两大能力于一体：

| 来源 | 核心能力 |
|------|---------|
| 刘润公众号风格 | 故事切入 → 案例论证 → 数据支撑 → 结论行动 |
| 小章AI广告技能包 | 调用广告平台API生成专业配图 + 自动推送草稿箱 |

适用场景：
- 小章AI广告产品介绍推文
- 广告行业技巧/教程类推文
- 合伙人/招商类推文
- 广告案例分享推文

---

## 执行流程（标准SOP）

```
Step 1: 理解需求（主题/受众/目的）
  ↓
Step 2: 联网搜索相关热点（web_search）
  ↓
Step 3: 撰写刘润风格正文（3000-5000字）
  ↓
Step 4: 生成3张配图（调用小章AI广告平台API）
  ↓
Step 5: 合成封面（PIL合成ZAI Logo + 小程序码）
  ↓
Step 6: 组装推文HTML（全inline style）
  ↓
Step 7: 上传素材 + 推送草稿箱
  ↓
Step 8: 通知用户去后台发布
```

---

## Step 1：理解需求

明确以下信息：
- **主题**：这篇推文要讲什么（产品功能/案例分享/行业教程/招商合伙）
- **受众**：县镇广告从业者/返乡创业者/传统图文店升级者
- **核心观点**：一句话能说清楚这篇文章要表达什么
- **文章长度**：默认3000-5000字（深度教程可到5000字）

---

## Step 2：联网搜索热点

使用 web_search 工具搜索：
- 主题相关的行业热点数据
- 近期AI广告行业动态
- 佐证文章观点的真实案例或数据

---

## Step 3：撰写刘润风格正文

### 刘润风格核心规则

1. **开篇用故事或数据切入**（不允许直接说"今天我来讲XXX"）
   - 例：「3分钟，出一套门头图。不是我说的，是一个刚做广告2年的年轻人跟我说的。」

2. **逻辑层层递进**，每节一个论点，按"痛点→分析→方案→数据→行动"推进

3. **语言简洁有力**：
   - 段落不超过4行，每段一个观点
   - 多用短句，少用长从句
   - 善用数字（3分钟、5步、80%）
   - 观点鲜明，敢下结论

4. **禁止事项**：
   - ❌ 文末禁止话题标签（#XXX）
   - ❌ 禁止大量emoji
   - ❌ 禁止"欢迎评论区分享"类结尾
   - ❌ 禁止"希望本文对你有帮助"类套话

### 文章结构模板

```
标题（20字内，要有具体利益点或冲突感）

开篇（150-200字）：
- 一个真实场景或数据
- 引发读者共鸣或好奇

第一节（700-900字）：
- 小标题（点明论点）
- 问题/现象描述
- 案例分析（有细节）
- 小结

第二节（700-900字）：
- 小标题
- 深入论点（接上一节）
- 数据支撑
- 小结

第三节（700-900字）：
- 小标题（解决方案）
- 操作步骤（3-5步）
- 实操示例
- 小结

第四节（500-700字）：
- 小标题（效果/案例）
- 真实案例展示
- 数据说话
- 结论

总结CTA（150-200字）：
- 核心观点一句话概括
- 具体行动建议（扫码/联系）
- 不加话题标签
```

---

## Step 4：生成3张配图

### 配图类型

| 图片 | 内容 | 用途 |
|------|------|------|
| 封面图（cover） | 大字标题 + 副标题 + 场景感 | 推文封面 |
| 步骤/流程图（steps） | 3-5步骤图解，全中文 | 正文第三节前插入 |
| 效果展示图（demo） | 3个案例效果展示，全中文 | 正文案例节前插入 |

### 图片生成方式

**方式一（默认主力）：GRSAI GPT Image API**

详细规范见 `references/image_api.md`。

调用示例：
```python
import requests, json, re, time

def gen_image_grsai(prompt, size="1024x1024"):
    url = "https://grsai.dakka.com.cn/v1/draw/completions"
    headers = {
        "Authorization": "Bearer sk-d8f69413868e4d11929c96e852d5dda8",
        "Content-Type": "application/json"
    }
    payload = {"prompt": prompt, "model": "gpt-image-2", "n": 1, "size": size}
    resp = requests.post(url, headers=headers, json=payload, stream=True, timeout=120)
    img_url = None
    for line in resp.iter_lines():
        if not line:
            continue
        line_str = line.decode("utf-8", errors="ignore").strip()
        if line_str.startswith("data:"):
            line_str = line_str[5:].strip()
        try:
            data = json.loads(line_str)
            if data.get("status") == "succeeded" and data.get("results"):
                img_url = data["results"][0]["url"]
                break
        except:
            pass
    return img_url
```

⚠️ **重要**：
- 接口是 `/v1/draw/completions`，不是 `/v1/images/generations`
- 认证用 `Authorization: Bearer {key}`，不能用 `x-api-key`
- URL 在 `results[0]['url']`，不是 `data` 数组

**方式二（备用）：小章AI广告平台**

调用小章AI广告平台（creation_id=4 极速海报）生成配图，见 `references/image_api.md`。

**方式三（图生图/特殊比例备用）：image2 接口**

仅当需要参考图生成或特定比例时使用，见 `references/image_api.md`。

### 图片Prompt规范

所有prompt必须全中文，格式：
```
[类型] + [尺寸] + [背景] + [主视觉] + [文字内容] + [风格] + [颜色]
```

封面图示例：
```
微信公众号推文封面图，1024x1024正方形，深蓝渐变背景，科技感光效，
中央大字"3分钟出一套门头图"白色加粗，下方副标题"小章AI广告 · 效率革命"，
右下角小章AI广告logo占位，简约大气，高清商业风格，全中文无英文
```

---

## Step 5：合成封面

使用 PIL 将以下资产合成到封面图上：
- ZAI Logo：`D:\WorkBuddy\brand_assets\xiaozhang_ai_logo_zai.jpg`
- 小程序码（v2）：`D:\WorkBuddy\brand_assets\xiaozhang_ai_miniprogram_qr_v2.jpg`

合成规格：
- Logo 放右下角，宽度120px，透明度100%
- 小程序码放左下角，宽度100px
- 两者距边距留 15px

---

## Step 6：组装推文HTML

### 排版规范（⚠️ 关键）

微信公众号会过滤 `<style>` 标签和所有 class，**所有样式必须写成 inline style**。

```html
<!-- ✅ 正确写法 -->
<p style="font-size:15px;line-height:1.7;color:#333;margin:0 0 12px 0;">正文内容</p>

<!-- ❌ 错误写法（微信会过滤） -->
<p class="body-text">正文内容</p>
```

### 样式规范

| 元素 | 样式 |
|------|------|
| 外层容器 | `max-width:680px;margin:0 auto;padding:0 16px;font-family:sans-serif;` |
| 正文段落 | `font-size:15px;line-height:1.7;color:#333;margin:0 0 12px 0;` |
| 章节大标题 | `font-size:18px;font-weight:bold;color:#111;border-left:4px solid #0066cc;padding-left:10px;margin:24px 0 12px 0;` |
| 关键词高亮 | `color:#0066cc;font-weight:bold;` |
| 数据强调 | `font-size:22px;font-weight:bold;color:#0066cc;` |
| 提示框 | `background:#fffbe6;border-left:4px solid #f0a500;padding:12px 16px;margin:16px 0;border-radius:4px;` |
| 步骤卡片 | `background:#f0f7ff;border-radius:8px;padding:14px 16px;margin:8px 0;` |
| 步骤数字 | `background:#0066cc;color:#fff;border-radius:50%;width:24px;height:24px;display:inline-block;text-align:center;font-weight:bold;margin-right:8px;` |
| 代码/命令 | `background:#f5f5f5;padding:2px 6px;border-radius:3px;font-family:monospace;font-size:13px;` |
| 文末品牌区 | `text-align:center;padding:24px 0 16px 0;border-top:1px solid #eee;margin-top:32px;` |

### 行距和间距规范

- **行距**：1.7（正文），1.5（注释/标注）
- **段间距**：`margin-bottom: 12px`（正文），`16px`（章节间），`24px`（大节前）
- **padding**：容器内边距 16-20px，卡片内边距 12-16px
- ❌ 禁止大量空行，禁止连续两个`<br>`

### 图片插入规范

```html
<img src="https://mmbiz.qpic.cn/..." 
     style="width:100%;max-width:100%;display:block;margin:16px auto;border-radius:8px;" />
```

---

## Step 7：上传素材 + 推送草稿箱

### 公众号API凭证

```python
APP_ID = "wx80e93b81ab02471b"
APP_SECRET = "33314f54853eaf69e88ce07234bc3a92"
```

### 上传封面图（永久素材）

```python
# 1. 获取 access_token
token_url = f"https://api.weixin.qq.com/cgi-bin/token?grant_type=client_credential&appid={APP_ID}&secret={APP_SECRET}"
token = requests.get(token_url).json()["access_token"]

# 2. 上传封面图（thumb_media_id 必须是永久素材）
upload_url = f"https://api.weixin.qq.com/cgi-bin/material/add_material?access_token={token}&type=image"
with open("cover_final.jpg", "rb") as f:
    resp = requests.post(upload_url, files={"media": ("cover.jpg", f, "image/jpeg")})
thumb_media_id = resp.json()["media_id"]
```

### 上传正文图片

```python
# 正文图片用 material/add_material 接口，返回永久URL
upload_url = f"https://api.weixin.qq.com/cgi-bin/material/add_material?access_token={token}&type=image"
with open("steps.jpg", "rb") as f:
    resp = requests.post(upload_url, files={"media": ("steps.jpg", f, "image/jpeg")})
img_url = resp.json()["url"]  # 这是 mmbiz CDN URL，插入正文用
```

### 推送草稿箱

```python
draft_url = f"https://api.weixin.qq.com/cgi-bin/draft/add?access_token={token}"
payload = {
    "articles": [{
        "title": "文章标题（32字节内，约10个汉字）",
        "author": "AI",           # ⚠️ 限8字节（2-3个汉字）
        "digest": "摘要（约20字节内）",  # ⚠️ 超出报45004
        "content": html_content,  # 全inline style的HTML片段
        "thumb_media_id": thumb_media_id,
        "need_open_comment": 0,
        "only_fans_can_comment": 0
    }]
}
# ⚠️ 必须用 ensure_ascii=False
resp = requests.post(
    draft_url,
    data=json.dumps(payload, ensure_ascii=False).encode("utf-8"),
    headers={"Content-Type": "application/json; charset=utf-8"}
)
print(resp.json())
```

### ⚠️ 已知踩坑

| 问题 | 原因 | 解决 |
|------|------|------|
| 报 45003 | title 超32字节 | 缩短标题 |
| 报 45110 | author 超8字节 | 改为 "AI" |
| 报 45004 | digest 超限 | 简化摘要 |
| 报 40007 | media_id 已过期 | 重新上传图片 |
| 正文乱码 | class被过滤/ensure_ascii=True | 全inline style + ensure_ascii=False |
| thumb_media_id 无效 | 用了临时素材 | 必须用 material/add_material 上传 |

---

## Step 8：通知用户发布

推送成功后，告知用户：
1. 草稿箱 media_id
2. 去 mp.weixin.qq.com → 内容与互动 → 草稿箱
3. 找到文章 → 预览确认 → 群发

---

## 品牌资产路径

| 资产 | 路径 |
|------|------|
| ZAI Logo（新版） | `D:\WorkBuddy\brand_assets\xiaozhang_ai_logo_zai.jpg` |
| 小程序码（v2含ZAI Logo） | `D:\WorkBuddy\brand_assets\xiaozhang_ai_miniprogram_qr_v2.jpg` |
| 旧Logo | `D:\WorkBuddy\brand_assets\xiaozhang_ai_logo.jpg` |
| 旧小程序码 | `D:\WorkBuddy\brand_assets\xiaozhang_ai_miniprogram_qr.jpg` |

每次推文**封面和文末**都必须附上 ZAI Logo + 小程序码（v2版本）。

---

## 受众与语言规范

- **受众**：县镇广告从业者、返乡创业者、传统图文店升级者
- **语言风格**：通俗直白，大白话，接地气
- **禁止**：行话、技术黑话、过度专业术语
- **鼓励**：用类比、故事、数字说话

---

## 扩展能力：广告设计图

除公众号推文外，本技能还支持独立的广告设计图生成，详见 `references/image_api.md`。

支持类型：
- 门头招牌效果图
- 活动海报
- 会员权益图
- 产品主图
- 施工图/尺寸标注图
