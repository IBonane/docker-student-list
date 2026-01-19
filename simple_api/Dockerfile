FROM python:3.13-slim
LABEL maintainer="Djimbalinux Devops"

COPY student_age.py requirements.txt /

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3-dev \
    python-dev-is-python3 \
    gcc \
    build-essential \
    libsasl2-dev \
    libldap2-dev \
    libssl-dev \
    libffi-dev \
    && rm -rf /var/lib/apt/lists/*

RUN pip3 install -r /requirements.txt

RUN mkdir -p /data
VOLUME ["/data"]

EXPOSE 5000
CMD ["python3", "./student_age.py"]

