FROM python:3.10

WORKDIR /app

RUN apt-get update && apt-get install -y libgl1 libglib2.0-0

COPY main.py .

RUN pip install fastapi uvicorn ultralytics opencv-python-headless

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]

#docker build -t fastapi-server .
#docker run -d -p 8000:8000 --name fastapi-server fastapi-server