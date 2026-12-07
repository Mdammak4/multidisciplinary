FROM python:3.11-slim
WORKDIR /app
COPY shared/ ./shared/
COPY contracts/ ./contracts/
COPY config/ ./config/
COPY a6_prediction/ ./a6_prediction/
CMD ["python", "a6_prediction/src/main.py"]
