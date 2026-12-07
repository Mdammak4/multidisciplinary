FROM python:3.11-slim
WORKDIR /app
COPY shared/ ./shared/
COPY contracts/ ./contracts/
COPY config/ ./config/
COPY a4_history/ ./a4_history/
CMD ["python", "a4_history/src/main.py"]
