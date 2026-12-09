# Identificador de Peixes por Foto

**Trabalho Final — Disciplina de Inteligência Artificial**  
*Soluções de IA para problemas do mundo real: Aprendizagem Baseada em Projetos*

## Integrantes da Equipe
- Carlos Eduardo Monteiro de Medeiros
- Keven Willians
- Henrique Camilo Felippe

---

## Proposta e Objetivos
A identificação visual de espécies marinhas costuma depender de conhecimento técnico ou guias manuais. Este projeto propõe uma prova de conceito (MVP) de classificação automática de espécies de peixes a partir de fotografias, validando todo o ciclo de aprendizado de máquina:

1. **Coleta e limpeza de dados** a partir de uma base pública;
2. **Extração de atributos visuais** leve e reprodutível;
3. **Treinamento, validação e avaliação** com métricas de classificação;
4. **Entrega de protótipo funcional** executável tanto no Google Colab quanto diretamente no navegador, sem necessidade de servidor.

### Espécies Reconhecidas
- *Caranx melampygus* (26 imagens)
- *Lutjanus bohar* (21 imagens)
- *Oxymonacanthus longirostris* (26 imagens)

---

## Base de Dados
- **Fonte:** [Fish Species Image Data — Kaggle](https://www.kaggle.com/datasets/sripaadsrinivasan/fish-species-image-data) (Sripaad Srinivasan).
- **Pré-processamento:** utilização das imagens recortadas (`cropped`), remoção de ilustrações/desenhos (`sketches`) e eliminação de duplicatas exatas por hash SHA-256.
- **Divisão estratificada (`random_state=42`):** 73 imagens válidas no total, sendo **54 para treino (75%)** e **19 para teste reservado (25%)**.

---

## Tecnologias e Bibliotecas
- **Ambiente de desenvolvimento:** Google Colab e navegador web
- **Linguagens:** Python 3, HTML5, CSS3 e JavaScript (Vanilla)
- **Bibliotecas Python:** `numpy`, `Pillow` (PIL), `scikit-learn`, `pandas`

---

## Como o Modelo Funciona
Para cada imagem, é feita uma amostragem uniforme em grade `72 × 72` e são extraídos histogramas de 8 faixas em 8 canais de cor (`R`, `G`, `B`, `R-G`, `G-B`, `R-B`, saturação/amplitude e luminosidade média) sobre três regiões:
1. Imagem inteira (`0:72, 0:72`)
2. Região intermediária (`18:54, 12:60`)
3. Região central (`24:48, 24:48`)

Cada histograma recebe normalização por raiz quadrada, resultando em um vetor de **192 atributos** alimentado a uma **Regressão Logística multinomial** (`C=3`). Na inferência, aplica-se a função **Softmax** para exibir a probabilidade estimada de cada espécie.

---

## Resultados (Conjunto de Teste Reservado)
- **Acurácia geral:** **84,2%** (16 acertos em 19 imagens)

| Espécie | Precisão | Recall | F1-score | Suporte |
| :--- | :---: | :---: | :---: | :---: |
| *Caranx melampygus* | 100,0% | 57,1% | 72,7% | 7 |
| *Lutjanus bohar* | 62,5% | 100,0% | 76,9% | 5 |
| *Oxymonacanthus longirostris* | 100,0% | 100,0% | 100,0% | 7 |

### Matriz de Confusão (linhas = real, colunas = previsto)

| Real \ Previsto | *Caranx melampygus* | *Lutjanus bohar* | *Oxymonacanthus longirostris* |
| :--- | :---: | :---: | :---: |
| ***Caranx melampygus*** | 4 | 3 | 0 |
| ***Lutjanus bohar*** | 0 | 5 | 0 |
| ***Oxymonacanthus longirostris*** | 0 | 0 | 7 |

> No notebook também está implementada uma rotina de **validação cruzada estratificada (5-fold)** para comparar hiperparâmetros (`C` da Regressão Logística) e modelos alternativos (`SVC` e `RandomForestClassifier`).

---

## Estrutura do Repositório
- `Identificador_de_peixes.html` — Protótipo web standalone (roda 100% offline no navegador com os pesos já embarcados).
- `Treinamento_peixes.ipynb` — Notebook do Google Colab com inferência, cálculo de métricas salvas, validação cruzada e reprodução completa do treinamento.
- `README.md` — Documentação do projeto.

---

## Como Executar

### 1. Protótipo Web (mais rápido)
1. Baixe ou clone este repositório.
2. Abra o arquivo `Identificador_de_peixes.html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge).
3. Clique em **Escolher foto** e selecione uma imagem (`.jpg`, `.png` ou `.webp`) com um único peixe em destaque.

### 2. Notebook no Google Colab
1. Abra o arquivo `Treinamento_peixes.ipynb` no [Google Colab](https://colab.research.google.com/).
2. Execute as duas primeiras células de código para testar a classificação com os pesos pré-treinados.
3. Execute a célula da **Etapa 4** para visualizar as métricas detalhadas e a matriz de confusão.
4. *(Opcional)* Para reproduzir o treinamento e a validação cruzada, envie o arquivo `.zip` original do Kaggle no painel **Arquivos** (`/content`) e execute as duas últimas células.

---

## Limitações e Trabalhos Futuros
- O modelo é restrito às três espécies treinadas (outras espécies ou imagens sem peixe também receberão uma dessas classes; há um alerta automático quando a confiança fica abaixo de 60%).
- Por se basear em histogramas de cor e em uma amostra reduzida (73 imagens), variações fortes de iluminação, fundo ou enquadramento podem causar confusões — como observado entre *Caranx melampygus* e *Lutjanus bohar*.
- **Próximos passos:** ampliar o conjunto de dados e o número de espécies, aplicar aumento de dados (*data augmentation*) e avaliar redes neurais convolucionais com *Transfer Learning* (ex.: MobileNetV2) para capturar forma e textura além da cor.

---

## Referências
- PEDREGOSA, F. et al. *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research, v. 12, p. 2825–2830, 2011.
- SRINIVASAN, S. *Fish Species Image Data*. Kaggle. Disponível em: https://www.kaggle.com/datasets/sripaadsrinivasan/fish-species-image-data.
- SWAIN, M. J.; BALLARD, D. H. *Color Indexing*. International Journal of Computer Vision, v. 7, n. 1, p. 11–32, 1991.

