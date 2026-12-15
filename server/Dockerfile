FROM python:3.7-slim
RUN mkdir -p /usr/local/http-server
WORKDIR /usr/local/http-server
ADD ./application.py /usr/local/http-server/application.py
EXPOSE 8000
CMD ["python", "/usr/local/http-server/application.py"]
