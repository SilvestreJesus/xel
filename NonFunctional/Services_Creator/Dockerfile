FROM ubuntu:22.04

# 1. Instalar dependencias del sistema de una sola vez

RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    git \
    python3 \
    python3-pip \
    python3-dev \
    libcurl4-openssl-dev \
    libboost-all-dev \
    libjsoncpp-dev \
    nlohmann-json3-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /home/app/

# 2. Instalar dependencias de Python
ADD ./app/requirements.txt .
RUN pip3 install --no-cache-dir -r requirements.txt \
    && pip3 install plotly==5.3.1 kaleido Flask-Cors psutil waitress==1.0.1

# 3. Copiar el resto del código
ADD ./app .

# 4. Compilar puzzlemesh
WORKDIR /home/app/puzzlemesh
RUN rm -f CMakeCache.txt && rm -rf CMakeFiles && cmake . && make

# 5. Volver al directorio principal y ejecutar
WORKDIR /home/app
EXPOSE 5000
CMD ["python3", "app.py"]