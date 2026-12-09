FROM python:3.14
WORKDIR /app
EXPOSE 8080
COPY requirements.txt /app
COPY *.py /app
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]