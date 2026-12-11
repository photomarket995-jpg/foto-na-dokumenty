FROM python:3.10-slim

# Фиксируем проверенную версию HivisionIDPhotos (Apache-2.0)
ARG HIVISION_REF=5c191e2577f14755a69d9df6db415fab23aca484
# 1 = скачать и BiRefNet lite (MIT, лучше края волос, нужно >= 8 ГБ ОЗУ)
ARG WITH_BIREFNET=1

RUN apt-get update && apt-get install -y --no-install-recommends \
    git curl ca-certificates libgl1 libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
RUN git clone https://github.com/Zeyi-Lin/HivisionIDPhotos.git . \
    && git checkout ${HIVISION_REF}

# gradio<6: в Gradio 6 убран параметр show_api, который использует app.py
RUN pip install --no-cache-dir -r requirements.txt -r requirements-app.txt pillow "gradio>=5,<6"

# Только модели с разрешённым коммерческим использованием.
# RMBG-1.4 (BRIA) намеренно НЕ скачивается: лицензия некоммерческая.
WORKDIR /app/hivision/creator/weights
RUN curl -fsSL -o hivision_modnet.onnx \
      https://github.com/Zeyi-Lin/HivisionIDPhotos/releases/download/pretrained-model/hivision_modnet.onnx \
 && curl -fsSL -o modnet_photographic_portrait_matting.onnx \
      https://github.com/Zeyi-Lin/HivisionIDPhotos/releases/download/pretrained-model/modnet_photographic_portrait_matting.onnx \
 && if [ "$WITH_BIREFNET" = "1" ]; then \
      curl -fsSL -o birefnet-v1-lite.onnx \
      https://github.com/ZhengPeng7/BiRefNet/releases/download/v1/BiRefNet-general-bb_swin_v1_tiny-epoch_232.onnx; \
    fi

WORKDIR /app
EXPOSE 7860 8080
CMD ["python3", "-u", "deploy_api.py"]
