FROM python:3.11-slim
WORKDIR /app
COPY shared/ ./shared/
COPY contracts/ ./contracts/
COPY config/ ./config/
COPY a2_mobile/ ./a2_mobile/
CMD ["python", "a2_mobile/src/main.py"]
