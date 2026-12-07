FROM python:3.11-slim
WORKDIR /app
COPY shared/ ./shared/
COPY contracts/ ./contracts/
COPY config/ ./config/
COPY a7_server/ ./a7_server/
CMD ["python", "a7_server/src/main.py"]
