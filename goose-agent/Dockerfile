# 使用 Debian 基礎鏡像，因為編譯與字體支援較完善
FROM python:3.11-slim

# 設定環境變數
ENV DEBIAN_FRONTEND=noninteractive
ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8
ENV PATH="/root/.local/bin:${PATH}"

WORKDIR /app

# 1. 安裝系統依賴、Pandoc 與 XeLaTeX 核心套件
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    git \
    fontconfig \
    # Pandoc 文件轉換核心
    pandoc \
    # PDF 轉換所需的最小化 LaTeX 引擎 (XeTeX 支援中文字體效果最好)
    texlive-xetex \
    texlive-fonts-recommended \
    texlive-plain-generic \
    # 中文字體支援
    fonts-noto-cjk \
    && rm -rf /var/lib/apt/lists/*

RUN apt-get update && apt-get install -y --no-install-recommends bzip2 libgomp1 && rm -rf /var/lib/apt/lists/*

# 2. 安裝 Goose AI
RUN pip install --upgrade pip
RUN curl -fsSL https://github.com/block/goose/releases/download/stable/download_cli.sh | CONFIGURE=false bash

# 3. 確保權限與路徑正確
RUN chmod +x /root/.local/bin/goose && \
    mkdir -p /root/.config/goose

# 注入完整的設定內容
# 這裡預設使用 Google AI Studio (Gemini)
RUN echo '{ \
  "telemetry": false, \
  "version": "1.0.0", \
  "provider": "google", \
  "model": "gemini-1.5-flash", \
  "providers": { \
    "google": { \
      "model": "gemini-1.5-flash" \
    } \
  } \
}' > /root/.config/goose/config.json

# 4. 確保思源黑體被系統識別 (fonts-noto-cjk 內含思源黑體)
RUN fc-cache -fv

RUN pip install python-pptx

# 預設執行指令
ENTRYPOINT ["goose"]
