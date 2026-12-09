FROM python:3.14
WORKDIR /app
EXPOSE 8080
COPY requirements.txt /app
COPY *.py /app
RUN pip install -r requirements.txt
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]