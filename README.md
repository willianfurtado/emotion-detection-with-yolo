# Descrição 

- Projeto de Visão Computacional voltado para a detecção de emoções faciais usando modelos YOLO e OpenCV.

# Dataset

- Para a tarefa de detecção e classificação de emoções faciais, o modelo foi alimentado utilizando o dataset público Emotion Detection, disponibilizado na plataforma Roboflow Universe (A, 2024). Em seu estado nativo, a base de dados conta com um universo de 2.319 imagens originais distribuídas entre 11 classes distintas de expressões.

# Arquitetura utilizada

- Para a execução do experimento, utilizou-se a arquitetura YOLO26n na sua variação Nano, documentada oficialmente pela Ultralytics. O processo de treinamento baseou-se na técnica de aprendizado por transferência (Transfer Learning), utilizando os pesos pré-treinados no dataset COCO2 para acelerar a convergência.

# Pipeline de Inferência em tempo real

A arquitetura de captura e manipulação dos fluxos de vídeo baseou-se na biblioteca de código
aberto OpenCV. O fluxo acontece da seguinte forma:
1. Captura de Vídeo: A biblioteca OpenCV realiza a interface direta com o hardware de
captura local, instanciando o sensor da webcam para realizar a varredura do ambiente.
2. Inferência e Renderização: O arquivo de pesos otimizado processa a matriz de pixels
gerada pelo OpenCV, retornando as coordenadas espaciais das caixas delimitadoras e os
índices probabilísticos das emoções faciais detectadas.