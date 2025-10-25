FROM ubuntu

RUN apt update

RUN apt install -y python3

COPY app.py /

CMD ["python3", "-u", "app.py"]