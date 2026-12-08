FROM python:3.14
WORKDIR /app
EXPOSE 8080
COPY *.py /app
COPY requirements.txt /app
RUN ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]

