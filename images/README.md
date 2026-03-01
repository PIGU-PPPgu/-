# 图片目录结构说明

## 目录组织

```
images/
├── chapter1/          # 第一章相关图片
├── chapter2/          # 第二章相关图片
├── general/           # 通用图片（图标、装饰等）
└── README.md         # 本说明文件
```

## 命名规则

### 章节图片命名
- `2.1.1-图片描述.png` - 对应具体小节
- `2.1.1-fig01.png` - 按顺序编号
- `2.1.1-example01.png` - 例题图片

### 通用图片命名
- `diagram-知识网络图.png` - 知识网络图
- `icon-注意.png` - 图标类
- `decoration-*.png` - 装饰性图片

## LaTeX中的引用方式

### 基本引用
```latex
\includegraphics[scale=0.8]{images/chapter2/2.1.1-fig01.png}
```

### 带图片说明的引用
```latex
\begin{figure}[h]
    \centering
    \includegraphics[width=0.6\textwidth]{images/chapter2/2.1.1-数轴图.png}
    \caption{数轴示意图}
    \label{fig:2.1.1-number-line}
\end{figure}
```

### 行内小图片
```latex
\includegraphics[scale=0.2]{images/general/icon-提示.png}
```

## 建议的图片格式
- **PNG**: 适用于图表、截图、图标
- **PDF**: 适用于矢量图形、复杂数学图形
- **JPG**: 适用于照片类图片

## 分辨率建议
- 屏幕显示: 96-150 DPI
- 打印输出: 300 DPI
- 图标类: 可以较低，但要保证清晰度

## 文件大小控制
- 单个图片尽量控制在 1MB 以内
- 如需更大图片，优先考虑压缩或格式转换
- 批量图片可考虑使用工具进行优化