FROM python:3.11-slim
WORKDIR /app
COPY shared/ ./shared/
COPY contracts/ ./contracts/
COPY config/ ./config/
COPY a1_legal/ ./a1_legal/
CMD ["python", "a1_legal/src/main.py"]
