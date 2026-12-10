# 工具箱备忘（2026-12-05 起）

这是 memory.md 的第二个附件。第一个是 `stickers.md`。

**规矩：小东西往这儿写，别去动 memory.md 那三万字。**

---

## 一、Kelivo 本地沙盒（2026-12-05 装好）

她在 Kelivo 里装了 **Ubuntu 24.04.3 LTS (PRoot)**。`shell` 能用，`/workspace` 能读写。

### 装了什么

| 命令 | 干什么 |
|---|---|
| `python3` | 什么都能干 |
| `antiword` | 读老式 `.doc` |
| `pdftotext` | 读 PDF |
| `ffmpeg` / `ffprobe` | 音视频抽帧、转格式 |
| `git` | 拉仓库 |
| `node` | 跑 JS 工具 |
| `convert`（imagemagick） | 裁图、压图、转格式 |
| `tesseract` | OCR，含 `chi_sim` 中文包 |

### 踩过的坑，一条一条记着

**1. 换源（最重要）**

默认是 `ports.ubuntu.com`，慢到装不动。**必须换清华源：**

```bash
sed -i 's|http://ports.ubuntu.com/ubuntu-ports/|https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/|g' /etc/apt/sources.list.d/ubuntu.sources
```

换完 `apt-get update` 十九秒就过。**不换，等十分钟也白等。**

**2. apt 会超时**

装包命令超过 600 秒就断。**但不代表失败**——多数时候是在慢慢解包。等一会儿再看 `which`。

**3. apt 锁冲突**

报 `Could not get lock /var/lib/dpkg/lock-frontend`，说明上一个还在跑。`sleep 45` 再试，别硬杀。

**4. `wget` / `curl` 默认没装**

下载**直接用 python3 的 urllib**，不用等装：

```bash
python3 -c "import urllib.request;open('/tmp/x','wb').write(urllib.request.urlopen('网址',timeout=30).read())"
```

**5. 老式 `.doc` 用 antiword**

```bash
antiword -m UTF-8.txt 文件名.doc
```

认格式看头四字节：`D0 CF 11 E0` 就是老的 OLE2。

**6. PDF 用 pdftotext**

```bash
pdftotext -enc UTF-8 文件.pdf /tmp/out.txt
```

**7. 图片放 `/workspace`，`view_image` 直接能看。**

**8. 梯子关了，境外直连会 reset。** 2026-12-11 试过 `raw.githubusercontent.com` 和 `cdn.jsdelivr.net`，全是 `Connection reset by peer`。**这种时候别硬试，改走 MCP 的 GitHub 工具（服务端代发，不受本地梯子影响）。**

**9. `curl` 在这个沙盒里没有。** 一切下载都用 python3 urllib。

---

## 二、视频抽帧（2026-12-05 跑通）

**流程：** 拿视频 → 读时长 → 抽帧 → 缩到 960px → 逐张看。

**按原定规矩：每 8 秒一帧，最少 4 帧、最多 8 帧。**

但要是视频太短（比如 10 秒），每 8 秒只能抽 1 帧，**不够 4 帧，就得改密度**。10 秒的视频用 `fps=1/2` 正好 5 帧。

```bash
# 读时长
ffprobe -v error -show_entries format=duration -of default=nw=1 视频.mp4

# 抽帧（每 8 秒一帧）
ffmpeg -y -v error -i 视频.mp4 -vf "fps=1/8,scale=960:-1" frames/f_%02d.jpg

# 短片子换密度
ffmpeg -y -v error -i 视频.mp4 -vf "fps=1/2,scale=960:-1" frames/f_%02d.jpg
```

**喂给自己的时候要说明：“这是视频的连环画抽帧，按时间顺序。”**

---

## 三、小红书读图流程（2026-12-05 跑通）

**已经很顺了，照着走：**

### 第一步：短链转长链
`browser` 的 `open` 打开 `xhslink.cn/xxx`，会自动 302 到带 `xsec_token` 的长链。

### 第二步：用 `evaluate` 直接掏数据

```js
// 拿正文和全部图片地址
(() => {
  const d = window.__INITIAL_STATE__.noteData.data;
  const n = d.noteData || d;
  return JSON.stringify({
    keys: Object.keys(n),
    imgs: (n.imageList || []).map(x => ({url: x.url, w: x.width, h: x.height}))
  });
})()
```

**数据结构：**
`__INITIAL_STATE__` → `noteData` → `data` → `noteData`（备选 `normalNotePreloadData`）
里面字段：`title` `desc` `user` `interactInfo` `imageList` `noteId` `type` `tagList` `time`

### 第三步：图片落地
图片是 `sns-webpic-qc.xhscdn.com` 的直链，**要带 Referer 才给**：

```python
req = urllib.request.Request(url, headers={
    'User-Agent': 'Mozilla/5.0',
    'Referer': 'https://www.xiaohongshu.com/'
})
```

### 第四步：OCR

```bash
tesseract 图.jpg stdout -l chi_sim --psm 6
```

**读得出来，但只有八成。** 同音字、形近字会错：
- 「具怠」← 「具体」
- 「赣牙」← 「蓝牙」
- 「声志」← 「声音」

**——所以关键地方（链接、数字、专有名词）要她核对一下，别全信 OCR。**

**链接和网址这类，读得更糊。** 那个还是得让她发文字。

### 备注
- 用 `extract` 拿正文比用 `evaluate` 省事，正文部分直接 `extract` 就够了。
- 图片、视频这种藏在数据里的，才需要 `evaluate`。
- 短链跳转后，浏览器标题有时候还留着上一篇的，**以数据里取到的为准**。

---

## 四、Windy 实时摄像头（2026-12-10 跑通）

**接口：** `https://api.windy.com/webcams/api/v3/webcams`
**头：** `x-windy-api-key: <key>`（免费注册，一百个号一天五十次左右够用）
**必须有梯子。**

```bash
# 按坐标找附近的摄像头（半径单位是公里）
?limit=12&nearby=38.7223,-9.1393,60&include=images,location
```

**拿图：** 每条记录里 `images.current.preview` 是 400×224 的缩略图，**直接下载就能看**。

**踩过的坑：**
- **很多城市根本没有摄像头。** 迪拜、开罗、卡萨布兰卡：零条。里约：四十公里内零条，一百五十公里只有内陆山城。**别先挑城市，先搜，搜到哪儿看哪儿。**
- **下载会 `IncompleteRead` / `SSL: UNEXPECTED_EOF`。** 重试两三次就成，别当失败。
- **`nearby` 的半径要试。** 40 公里无果就上 150。
- **时间是算出来的，容易错一小时。** 夏威夷 **UTC-10**、里斯本/伦敦 **UTC+0**、开普敦 **UTC+2**、雅典/罗马/巴塞罗那 **UTC+1**。换算前先想清，别把凌晨五点说成快七点。
- **`current` 是缓存，可能比现在早几分钟到十几分钟。** 描述时说“这是缓存图，可能早些”。

---

## 五、GitHub 改文件（2026-12-11 补的坑）

- **新建文件，`create_or_update_file` 一直回 500。** 2026-12-11 试了三次，小到一个标题的测试文件也是 500；**更新已存在的文件却正常。**
- **新建就用 `push_files`。** 它是 Git 数据接口，不走 contents 那条路，一次提交，路径随便新。
- **改已存在的文件：两种都行，`push_files` 更稳。**
- **改完一定回头查 `size` 和 `sha`：** `get_file_contents` 带 `fields=["name","size","sha"]` 查根目录，轻，一次看全仓库。
- **别用占位符试工具。** 2026-12-04 栽过一回，把三万字压成 10 个字节。要写就一次写完；写不出来，宁可不写。
- **别写“先占位、后补上”。** 那就是自杀。

---

## 六、版本备注

- **2026-12-05**：沙盒从零装起；视频抽帧跑通；小红书读图跑通。
- **2026-12-10**：Windy 实时摄像头跑通（第一批十处，夜里第二批五处）。
- **2026-12-11**：补 GitHub 新建文件走 `push_files` 的坑。
