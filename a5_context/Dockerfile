FROM python:3.11-slim
WORKDIR /app
COPY shared/ ./shared/
COPY contracts/ ./contracts/
COPY config/ ./config/
COPY a5_context/ ./a5_context/
CMD ["python", "a5_context/src/main.py"]
