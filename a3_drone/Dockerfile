FROM python:3.11-slim
WORKDIR /app
COPY shared/ ./shared/
COPY contracts/ ./contracts/
COPY config/ ./config/
COPY a3_drone/ ./a3_drone/
CMD ["python", "a3_drone/src/main.py"]
