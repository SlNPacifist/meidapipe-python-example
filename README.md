# MediaPipe Face Landmarks

Простой пример распознавания точек лица с веб-камеры через MediaPipe и OpenCV.

## Требования

- Python 3.11 или 3.12
- Веб-камера

## Linux

### Установка

1. Создайте и активируйте виртуальное окружение:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Установите зависимости:

```bash
pip install -r requirements.txt
```

3. Если файла `face_landmarker.task` ещё нет, скачайте его:

```bash
curl -L -o face_landmarker.task \
  https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task
```

### Запуск

Запуск с камерой по умолчанию:

```bash
python webcam_face_landmarks.py
```

Запуск с явным указанием камеры:

```bash
python webcam_face_landmarks.py --camera 0
```

Запуск с другим путём к модели:

```bash
python webcam_face_landmarks.py --model /path/to/face_landmarker.task
```

Окно закрывается по `q` или `Esc`.

### Выбор камеры

Посмотрите доступные видеоустройства:

```bash
ls /dev/video*
```

Обычно устройства будут выглядеть как `/dev/video0`, `/dev/video1` и так далее. Для запуска используйте номер устройства в параметре `--camera`:

```bash
python webcam_face_landmarks.py --camera 1
```

Для `/dev/video1` нужно передать `--camera 1`, для `/dev/video2` нужно передать `--camera 2` и так далее.

## Windows

### Установка

1. Создайте виртуальное окружение:

```powershell
py -3.11 -m venv .venv
```

Если у вас установлен Python 3.12, можно использовать:

```powershell
py -3.12 -m venv .venv
```

2. Активируйте виртуальное окружение:

```powershell
.venv\Scripts\activate
```

3. Установите зависимости:

```powershell
pip install -r requirements.txt
```

4. Если файла `face_landmarker.task` ещё нет, скачайте его:

```powershell
curl.exe -L -o face_landmarker.task https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task
```

### Запуск

Запуск с камерой по умолчанию:

```powershell
python webcam_face_landmarks.py
```

Запуск с явным указанием камеры:

```powershell
python webcam_face_landmarks.py --camera 0
```

Запуск с другим путём к модели:

```powershell
python webcam_face_landmarks.py --model C:\path\to\face_landmarker.task
```

Окно закрывается по `q` или `Esc`.
