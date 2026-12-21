FROM python:3.12-slim

WORKDIR /app

COPY guess_game/ .

RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 5000
CMD ["flask", "--app", "run", "run", "--host=0.0.0.0", "--port=5000"]
