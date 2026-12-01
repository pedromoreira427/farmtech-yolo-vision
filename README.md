# Detecção de animais com YOLOv5: fine-tuning vs. modelo pré-treinado vs. CNN do zero

**Compara três abordagens de visão computacional no mesmo dataset rotulado à mão (gatos e cachorros, cenário de controle de acesso em fazendas): YOLOv5 com fine-tuning, YOLO com pesos COCO e uma CNN treinada do zero.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![YOLOv5](https://img.shields.io/badge/YOLOv5-00FFFF?style=flat-square&logo=yolo&logoColor=black) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)

## ✨ Destaques

- **Dataset próprio:** 80 imagens anotadas com bounding boxes no Make Sense AI e divididas em treino, validação e teste (64 / 8 / 8).
- **Fine-tuning do YOLOv5s:** o mAP@0.5 na validação subiu de **0,585 (30 épocas) para 0,859 (60 épocas)**.
- **Comparação de abordagens:** o YOLO customizado localiza e classifica o animal; o YOLO com pesos COCO funciona sem treino; a CNN do zero só classifica e ficou em 62,5% de acurácia no teste.
- **Análise de trade-offs:** custo de rotulação, tempo de treino, velocidade de inferência e risco de overfitting em dataset pequeno.

## 📈 Resultados (validação, 8 imagens)

| Modelo | Precisão | Recall | mAP@0.5 | mAP@0.5:0.95 |
|---|---|---|---|---|
| YOLOv5s, 30 épocas | 0,649 | 0,615 | 0,585 | 0,307 |
| YOLOv5s, 60 épocas | 0,757 | 0,732 | **0,859** | 0,628 |

O conjunto de avaliação é muito pequeno (8 imagens), então os números servem para comparar as abordagens entre si, não como estimativa de desempenho em produção.

## 📦 Dataset

As imagens e os rótulos estão nesta [pasta do Google Drive](https://drive.google.com/drive/folders/1EcCMwtKdspceaPWTzK_MMad4mzTS7vnD?usp=sharing).

| Classe | Imagens | Treino | Validação | Teste |
|---|---|---|---|---|
| 0, gato | 40 | 32 | 4 | 4 |
| 1, cachorro | 40 | 32 | 4 | 4 |

## 🔧 Como executar

1. Copie a pasta do Drive para `MyDrive/FarmTech_Fase6/`.
2. Abra `yolo_vision.ipynb` no Google Colab e ative a GPU (*Ambiente de execução → Alterar o tipo → T4 GPU*).
3. Execute as células em ordem. O notebook clona o YOLOv5, treina com 30 e 60 épocas, roda o YOLO pré-treinado e a CNN e gera os comparativos.

## ⚠️ Limitações

- 80 imagens é pouco para produção; o próximo passo seria ampliar o dataset e usar data augmentation.
- Avaliação em poucas imagens, sem validação cruzada.

---

## 🎓 Contexto acadêmico

Projeto do curso de Inteligência Artificial da FIAP (FarmTech Solutions, Fase 6). Coordenador: André Godoi.

## 👤 Autor

**Pedro Gustavo França Moreira** · [LinkedIn](https://www.linkedin.com/in/pedrogu-moreira) · [GitHub](https://github.com/pedromoreira427)

## 📄 Licença

Código sob licença [MIT](LICENSE).
