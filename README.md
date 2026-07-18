# 参数化作品集网站 -- 维护指南

> 本指南面向设计师用户，无需编程基础也能看懂。

---

## 一、目录结构示意

```
parametric-portfolio/
│
├── data.json                  ← 所有内容都在这里（作品、简介、联系方式等）
├── colors_and_type.css        ← 网站配色和字体样式
├── portfolio-standalone.html  ← 完整的单页版网站（打开即可预览）
├── parametric-portfolio.design
├── generation-tree.json       ← （内部文件，不需要管）
├── orchestration-summary.json ← （内部文件，不需要管）
│
├── pages/                     ← 网站的各个页面
│   ├── index.html             ← 首页
│   ├── works.html             ← 作品展示页
│   ├── about.html             ← 关于我
│   └── contact.html           ← 联系方式页
│
└── assets/                    ← 图片素材文件夹
    ├── hero-parametric.jpg    ← 首页顶部大图
    └── covers/                ← 作品封面图存放处
        ├── cover_01.webp
        ├── cover_02.webp
        ├── ...
        └── cover_15.webp
```

**简单来说：你只需要关心两个地方：**
- `data.json` -- 修改文字内容（作品信息、个人简介、联系方式）
- `assets/covers/` -- 放作品封面图

---

## 二、文件说明

| 文件 | 用途 | 需要编辑吗？ |
|------|------|:---:|
| `data.json` | 网站所有文字内容的"数据库" | **需要** |
| `portfolio-standalone.html` | 单页版完整网站，双击即可在浏览器打开 | 不需要 |
| `colors_and_type.css` | 网站的颜色、字体风格 | 一般不需要 |
| `pages/*.html` | 各个页面的模板代码 | 不需要 |
| `assets/covers/*.webp` | 每个作品的封面图 | **需要替换/新增** |
| `assets/hero-parametric.jpg` | 首页大背景图 | 可以替换 |
| `generation-tree.json` | 生成记录（内部用） | 不需要 |
| `orchestration-summary.json` | 生成记录（内部用） | 不需要 |
| `parametric-portfolio.design` | 设计画布配置文件 | 不需要 |

---

## 三、如何添加新作品

只需要编辑 `data.json` 文件，其他所有页面会自动读取更新。

### 步骤 1：打开 data.json

用任意文本编辑器打开 `data.json`（推荐 VS Code，记事本也可以）。

### 步骤 2：找到"作品"部分

文件中有一个 `"作品": [...]` 的区域，里面是所有作品的列表。

### 步骤 3：复制一个现有作品条目，修改内容

每个作品条目长这样：

```json
{
  "id": 1,
  "标题": "VibeCoding: GH 文件生成插件",
  "分类": "Grasshopper 插件开发",
  "标签": ["Grasshopper", "Python"],
  "描述": "基于 vibecoding 理念开发的 Grasshopper 文件自动生成工具",
  "封面图": "assets/covers/cover_01.webp",
  "小红书链接": ""
}
```

**字段说明：**

| 字段 | 说明 | 示例 |
|------|------|------|
| `id` | 作品编号，每件作品不能重复 | `16`（新作品就接着编号） |
| `标题` | 作品名称 | `"我的新作品"` |
| `分类` | 作品所属分类 | `"参数化设计探索"` |
| `标签` | 技术标签，可填多个 | `["Grasshopper", "C#"]` |
| `描述` | 简短介绍（一两句话） | `"用 GH 做了一个超酷的东西"` |
| `封面图` | 封面图的文件路径 | `"assets/covers/cover_16.webp"` |
| `小红书链接` | 对应小红书笔记链接，没有就留空 `""` | `"https://..."` |

### 步骤 4：添加到列表末尾

在 `"作品"` 数组的最后一个 `}` 后面，加一个逗号 `,`，然后粘贴你修改好的新条目：

```json
"作品": [
  {
    "id": 1,
    "标题": "第一个作品",
    ...
  },
  {
    "id": 15,
    "标题": "最后一个旧作品",
    ...
  },
  {
    "id": 16,
    "标题": "我的新作品",
    "分类": "参数化设计探索",
    "标签": ["Grasshopper"],
    "描述": "这是新添加的作品描述",
    "封面图": "assets/covers/cover_16.webp",
    "小红书链接": ""
  }
]
```

**注意事项：**
- 注意逗号！每个条目之间必须有英文逗号 `,`，但最后一个条目后面**不要加逗号**。
- `id` 不能和已有的重复（当前已有 1-15，新作品从 16 开始）。
- 修改完保存文件后，刷新浏览器即可看到变化。

---

## 四、如何更新封面图

### 替换现有封面图

1. 准备好你的新图片（推荐宽高比 16:9，格式用 `.webp` 或 `.jpg`）
2. 把新图片重命名为对应的文件名，例如替换第 3 个作品的封面：
   ```
   把新图片命名为 → cover_03.webp
   ```
3. 把新图片放进 `assets/covers/` 文件夹，覆盖旧文件
4. 刷新浏览器即可

### 添加新作品的封面图

1. 准备好新图片
2. 按照编号命名，比如第 16 个作品就命名为 `cover_16.webp`
3. 把图片放进 `assets/covers/` 文件夹
4. 在 `data.json` 中对应作品的 `"封面图"` 字段填写：`"assets/covers/cover_16.webp"`

### 图片格式建议

- 推荐格式：`.webp`（体积小、加载快）
- 备选格式：`.jpg` 或 `.png` 也可以
- 推荐尺寸：宽度 800-1200px，高度 450-675px（16:9 比例）
- 图片命名：**只用小写字母、数字和下划线**，不要用中文或空格

---

## 五、如何修改个人信息

所有个人信息都在 `data.json` 中，直接编辑即可：

### 修改个人简介

找到 `"个人简介"` 字段，直接改文字：

```json
"个人简介": "这里写你自己的介绍..."
```

### 修改联系方式

找到 `"联系方式"` 部分：

```json
"联系方式": {
  "电话": "你的手机号",
  "邮箱": "你的邮箱",
  "小红书": "你的小红书昵称",
  "小红书主页": "https://你的小红书主页链接",
  "所在地": "你所在的城市"
}
```

### 修改工作经历

找到 `"工作经历"` 部分，按照同样的格式添加或修改：

```json
"工作经历": [
  {
    "公司": "公司名称",
    "职位": "你的职位",
    "时间": "入职时间 - 至今",
    "项目": [
      {
        "名称": "项目名称",
        "时间": "项目时间",
        "描述": "项目描述"
      }
    ]
  }
]
```

### 修改技能

找到 `"技能"` 部分，`"水平"` 是 0-100 的数值：

```json
"技能": [
  { "名称": "Grasshopper 参数化建模", "水平": 95 },
  { "名称": "你的新技能", "水平": 80 }
]
```

---

## 六、如何部署到 GitHub Pages

部署后你会得到一个类似 `https://你的用户名.github.io/仓库名/` 的网址，任何人都能访问。

### 前置准备

1. 在 [github.com](https://github.com) 注册一个 GitHub 账号
2. 下载并安装 [Git](https://git-scm.com/downloads)

### 第一步：在 GitHub 上创建仓库

1. 打开 github.com，登录后点击右上角 **"+"** → **"New repository"**
2. 填写仓库信息：
   - **Repository name**：填 `parametric-portfolio`（或你喜欢的名字）
   - **Description**：可以填 "我的参数化设计作品集"
   - **Public**：选这个（公开仓库才能用免费的 GitHub Pages）
   - **不要勾选** "Add a README file"
3. 点击 **"Create repository"**

### 第二步：开启 GitHub Pages

1. 在仓库页面点击 **Settings**（设置）
2. 左侧菜单找到 **Pages**
3. **Source** 选择 **Deploy from a branch**
4. **Branch** 选择 **main**，文件夹选 **/ (root)**
5. 点击 **Save**

### 第三步：上传网站文件

**方法 A：在网页上直接上传（最简单，推荐新手）**

1. 进入你的仓库主页
2. 点击 **"Add file"** → **"Upload files"**
3. 把以下所有文件和文件夹拖进去：
   - `data.json`
   - `colors_and_type.css`
   - `portfolio-standalone.html`
   - `pages/`（整个文件夹）
   - `assets/`（整个文件夹）
4. 点击 **"Commit changes"**
5. 等待 1-2 分钟，访问 `https://你的用户名.github.io/仓库名/portfolio-standalone.html` 即可看到网站

**方法 B：用 Git 命令行上传**

打开命令行（Windows 按 Win+R 输入 `powershell`），依次执行：

```bash
# 进入你的项目文件夹
cd "e:\浪漫储存日记\working_life\desigh\Protfolio\AItry\parametric-portfolio"

# 初始化 Git
git init

# 关联你的 GitHub 仓库（把下面的地址换成你自己的）
git remote add origin https://github.com/你的用户名/仓库名.git

# 添加所有文件
git add .

# 提交
git commit -m "初始版本"

# 推送到 GitHub
git branch -M main
git push -u origin main
```

### 第四步：访问你的网站

部署成功后，过 1-2 分钟访问：

```
https://你的用户名.github.io/仓库名/portfolio-standalone.html
```

例如用户名是 `xiaoming`，仓库名是 `parametric-portfolio`，那就是：

```
https://xiaoming.github.io/parametric-portfolio/portfolio-standalone.html
```

---

## 七、日常更新流程

以后每次想更新网站内容，只需要三步：

1. **改内容** -- 编辑 `data.json` 或替换 `assets/covers/` 里的图片
2. **推送到 GitHub** -- 上传修改后的文件（参考上面"方法 A"或"方法 B"）
3. **等待生效** -- 1-2 分钟后刷新你的网址即可看到更新

就这么简单。
